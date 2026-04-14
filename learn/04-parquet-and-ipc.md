# Parquet 讀寫與 IPC：資料如何存檔和傳輸

> 這是 arrow-rs 系列教學的第四篇。本篇將帶你認識兩種最重要的 Arrow 資料落地（persistence）與傳輸機制——Parquet 與 IPC。我們會從「為什麼需要它們」出發，白話文拆解每一個技術概念，並深入源碼追蹤讀寫流程。

---

## 1. 為什麼需要 Parquet？（白話文解釋）

### 1.1 想像一下

你有一張 **10 億行** 的 Excel 表格，裡面有 100 個欄位（姓名、年齡、地址、薪水......），你要把它存到硬碟上。

最直覺的做法是 CSV——一行一行寫下去。但如果你想問：

> 「所有人的年齡平均值是多少？」

你只需要「年齡」這一欄，卻被迫讀完每一行的所有 100 個欄位。10 億行乘以 100 個欄位，你的硬碟讀了一堆你根本不要的資料。

**Parquet 就是為了解決這件事而生的。**

### 1.2 行式儲存 vs 列式儲存

```
【行式儲存（CSV）】              【列式儲存（Parquet）】

Row 1: 小明, 25, 台北             姓名欄: 小明, 小華, 小美, ...
Row 2: 小華, 30, 台中             年齡欄: 25, 30, 28, ...
Row 3: 小美, 28, 高雄             城市欄: 台北, 台中, 高雄, ...
...（10 億行）                    ...（每欄各自儲存）
```

**查詢「所有人的年齡平均值」：**

| 方式 | CSV（行式） | Parquet（列式） |
|------|------------|----------------|
| 讀取範圍 | 全部 100 個欄位的 10 億行 | 只讀「年齡」那一欄 |
| 磁碟 I/O | 巨大 | 只有全部的 1/100 |
| 速度 | 非常慢 | 非常快 |

### 1.3 為什麼列式儲存壓縮效果好？

同一欄的資料**類型相同、值域相似**。例如：

- 「年齡」欄：大部分是 20-60 之間的整數，壓縮率極高
- 「城市」欄：就那幾個城市名稱不斷重複，用字典編碼可以大幅縮小

而 CSV 裡每一行混著字串、數字、日期，壓縮器無法有效識別規律。

### 1.4 硬碟的物理限制也偏愛列式

現代硬碟（不論 HDD 或 SSD）的讀取方式是「**連續讀一大塊資料最快**」。列式儲存讓同一欄的資料連續排列在磁碟上，一次讀取就能拿到整欄——完美契合硬碟的物理特性。

而行式儲存中，同一欄的資料散落在不同的行裡，硬碟得到處跳著讀（隨機讀取），速度會慢很多。

---

## 2. Parquet 檔案結構

### 2.1 整體結構

一個 Parquet 檔案長這樣：

```
┌──────────────────────────────────┐
│         Magic Number             │  ← "PAR1" 4 bytes（檔案識別碼）
├──────────────────────────────────┤
│                                  │
│         Row Group 1              │  ← 一組行的所有列資料
│  ┌────────────────────────────┐  │
│  │  Column Chunk: 姓名        │  │  ← 姓名欄在這個 Row Group 的資料
│  │  ┌──────────────────────┐  │  │
│  │  │  Data Page 1         │  │  │  ← 實際資料頁（含編碼+壓縮）
│  │  │  Data Page 2         │  │  │
│  │  └──────────────────────┘  │  │
│  ├────────────────────────────┤  │
│  │  Column Chunk: 年齡        │  │  ← 年齡欄在這個 Row Group 的資料
│  │  ┌──────────────────────┐  │  │
│  │  │  Data Page 1         │  │  │
│  │  └──────────────────────┘  │  │
│  ├────────────────────────────┤  │
│  │  Column Chunk: 城市        │  │
│  │  ┌──────────────────────┐  │  │
│  │  │  Data Page 1         │  │  │
│  │  └──────────────────────┘  │  │
│  └────────────────────────────┘  │
│                                  │
├──────────────────────────────────┤
│                                  │
│         Row Group 2              │  ← 另一組行
│         ...                      │
│                                  │
├──────────────────────────────────┤
│         Footer                   │  ← 元數據：Schema、統計資訊、
│                                  │     每個 Column Chunk 的位置等
├──────────────────────────────────┤
│       Footer Length (4 bytes)    │  ← Footer 的長度
├──────────────────────────────────┤
│         Magic Number             │  ← "PAR1"（再寫一次，確認完整性）
└──────────────────────────────────┘
```

> **為什麼 Footer 在最後面？** 因為寫入時資料是一邊產生一邊寫的，等全部寫完才能知道完整的統計資訊。讀取時，程式會**先跳到檔案尾端**讀 Footer，拿到 Schema 和各 Column Chunk 的位置，再精準跳到需要的欄位讀取資料。

### 2.2 Row Group

**白話文：把 10 億行切成好幾段，每段叫一個 Row Group。**

例如一個 Row Group 裝 100 萬行。10 億行就有 1000 個 Row Group。

為什麼要分段？

1. **控制記憶體使用**：寫入時需要在記憶體中緩衝一整個 Row Group 的資料，太大會爆記憶體
2. **支援平行處理**：不同的 Row Group 可以丟給不同的 CPU 核心同時處理
3. **謂詞下推**：如果某個 Row Group 的統計資訊（min/max）顯示不符合查詢條件，整個 Row Group 可以直接跳過不讀

### 2.3 Column Chunk

**白話文：某一個欄位在某一個 Row Group 裡的所有資料。**

例如 Row Group 1 有 100 萬行，那「年齡」的 Column Chunk 就是這 100 萬個年齡值。

每個 Column Chunk 都帶有統計資訊：
- **min/max**：這一段年齡的最小值和最大值
- **null_count**：有多少筆是空值
- **distinct_count**（可選）：有多少不同的值

### 2.4 Data Page

**白話文：Column Chunk 再細分成更小的頁面。**

為什麼還要再分？

- 每個 Page 可以有自己的**編碼**（Dictionary、RLE 等）
- 每個 Page 可以獨立**壓縮**
- 讀取時可以更細粒度地跳過不需要的 Page

```
Column Chunk（年齡欄，100 萬筆）
├── Data Page 1（第 1 ~ 10000 筆）  ← Dictionary 編碼 + Snappy 壓縮
├── Data Page 2（第 10001 ~ 20000 筆）
├── ...
└── Data Page 100（第 990001 ~ 1000000 筆）
```

---

## 3. Parquet 編碼機制（白話文解釋）

編碼的目的是「**在壓縮之前先把資料表示得更緊湊**」。以下是幾種常用的編碼方式。

### 3.1 Plain 編碼

最簡單的方式：直接把原始值一個一個寫進去。

```
原始資料：[25, 30, 28, 35, 22]
Plain 編碼後：[25, 30, 28, 35, 22]  ← 沒有任何變化
```

優點：沒有編碼/解碼開銷。適合資料分布很隨機、沒有規律的情況。

### 3.2 Dictionary 編碼

**白話文：先建一本「字典」，然後資料只存字典的索引號。**

```
原始資料：["台北", "台北", "台中", "台北", "台中", "高雄", "台北"]

第一步：建字典
  字典 = {0: "台北", 1: "台中", 2: "高雄"}

第二步：資料替換為索引
  編碼後 = [0, 0, 1, 0, 1, 2, 0]
```

原本每個字串可能佔 6~9 bytes，替換後每個索引只佔 1~2 bytes。如果欄位的「不同值數量」（cardinality）很少，節省幅度驚人。

> 在 arrow-rs 中，字典編碼是 Parquet 寫入器的**預設行為**。只有在不同值數量太多時，才會自動退回 Plain 編碼。

### 3.3 Run-Length Encoding (RLE)

**白話文：連續重複的值只記錄「值」和「重複次數」。**

```
原始資料：[1, 1, 1, 1, 2, 2, 3, 3, 3]

RLE 編碼後：[(1, 出現 4 次), (2, 出現 2 次), (3, 出現 3 次)]
```

特別適合已排序的資料或 Definition/Repetition Levels（Parquet 表示巢狀結構和 NULL 值的機制）。

在 arrow-rs 中，RLE 編碼的實作位於：

**源碼路徑：** `parquet/src/encodings/rle.rs`

```rust
// 來自 parquet/src/encodings/rle.rs
pub struct RleEncoder {
    // 每個值需要多少位元來表示
    bit_width: u8,
    // 底層的位元寫入器
    bit_writer: BitWriter,
    // 緩衝區，用於暫存 bit-packed 值
    buffered_values: [u64; 8],
    num_buffered_values: usize,
    // ...
}
```

### 3.4 壓縮（Compression）

編碼之後，每個 Data Page 還可以再套一層壓縮。常見的壓縮演算法：

| 演算法 | 壓縮率 | 速度 | 適用場景 |
|--------|--------|------|----------|
| **Snappy** | 中等 | 非常快 | 預設選擇，讀寫速度優先 |
| **Gzip** | 高 | 慢 | 儲存空間有限，不常讀取 |
| **LZ4** | 中等 | 很快 | 類似 Snappy 但略有不同 |
| **Zstd** | 高 | 快 | 兼顧壓縮率和速度的好選擇 |

> **記住：** 編碼（Encoding）和壓縮（Compression）是兩回事。編碼改變資料的「表示方式」，壓縮進一步減少位元數。兩者疊加使用效果最好。

---

## 4. Parquet 寫入流程（源碼追蹤）

### 4.1 ArrowWriter 結構

**源碼路徑：** `parquet/src/arrow/arrow_writer/mod.rs`

```rust
// 來自 parquet/src/arrow/arrow_writer/mod.rs (第 177-200 行)
pub struct ArrowWriter<W: Write> {
    /// 底層的 Parquet 序列化寫入器
    writer: SerializedFileWriter<W>,

    /// 正在進行中的 Row Group（如果有的話）
    in_progress: Option<ArrowRowGroupWriter>,

    /// Arrow Schema 的副本，用於驗證每個 RecordBatch 的 Schema 是否一致
    arrow_schema: SchemaRef,

    /// 用來建立新的 ArrowRowGroupWriter
    row_group_writer_factory: ArrowRowGroupWriterFactory,

    /// 每個 Row Group 最多寫入多少行，超過就 flush
    max_row_group_row_count: Option<usize>,

    /// 每個 Row Group 最多寫入多少 bytes
    max_row_group_bytes: Option<usize>,

    /// 內容定義分塊器（Content-Defined Chunking），用於在邊界處插入頁面分割
    cdc_chunkers: Option<Vec<ContentDefinedChunker>>,
}
```

白話文翻譯：

- `writer`：真正負責把資料寫到磁碟的底層元件
- `in_progress`：目前正在組裝中的 Row Group，資料會先暫存在這裡
- `arrow_schema`：你的資料長什麼樣子（有哪些欄位、各是什麼型別）
- `max_row_group_row_count`：一個 Row Group 最多裝幾行，裝滿就自動 flush

### 4.2 寫入步驟

一筆 `RecordBatch` 從 Arrow 記憶體格式到 Parquet 檔案，要經過這些步驟：

```
RecordBatch（Arrow 記憶體中的資料）
    │
    ▼
ArrowWriter::write()             ← 入口：接收一整個 RecordBatch
    │
    ▼
拆分成各列 (calculate_array_levels)  ← 把 RecordBatch 的每一欄拆開
    │                                   並計算 Definition/Repetition Levels
    ▼
每列各自編碼 (ColumnValueEncoder)    ← Dictionary / RLE / Plain 編碼
    │
    ▼
壓縮 Data Pages                     ← Snappy / Gzip / Zstd 壓縮
    │
    ▼
寫入 Column Chunks                  ← 每一欄的編碼+壓縮結果
    │
    ▼
收集統計資訊                         ← min/max/null_count 等
    │
    ▼
flush() → 寫入 Row Group            ← 一組行完成，寫入檔案
    │
    ▼
close() → 寫入 Footer               ← Schema + 所有 Row Group 的元數據
    │
    ▼
Parquet 檔案完成
```

看看 `write()` 方法的核心邏輯：

```rust
// 來自 parquet/src/arrow/arrow_writer/mod.rs (第 349 行起)
pub fn write(&mut self, batch: &RecordBatch) -> Result<()> {
    if batch.num_rows() == 0 {
        return Ok(());
    }

    // 如果還沒有進行中的 Row Group，就建一個新的
    let in_progress = match &mut self.in_progress {
        Some(in_progress) => in_progress,
        x => x.insert(
            self.row_group_writer_factory
                .create_row_group_writer(self.writer.flushed_row_groups().len())?,
        ),
    };

    // 如果加上這批資料會超過 Row Group 行數上限，就拆分
    if let Some(max_rows) = self.max_row_group_row_count {
        if in_progress.buffered_rows + batch.num_rows() > max_rows {
            let to_write = max_rows - in_progress.buffered_rows;
            let a = batch.slice(0, to_write);
            let b = batch.slice(to_write, batch.num_rows() - to_write);
            self.write(&a)?;       // 先寫前半段（會觸發 flush）
            return self.write(&b); // 再遞迴寫後半段
        }
    }

    // 實際寫入
    in_progress.write(batch)?;

    // 判斷是否需要 flush
    let should_flush = self
        .max_row_group_row_count
        .is_some_and(|max| in_progress.buffered_rows >= max)
        || self
            .max_row_group_bytes
            .is_some_and(|max| in_progress.get_estimated_total_bytes() >= max);

    if should_flush {
        self.flush()?
    }
    Ok(())
}
```

`close()` 和 `flush()` 的關係：

```rust
// close() 內部就是先 flush 再寫 Footer
pub fn close(mut self) -> Result<ParquetMetaData> {
    self.finish()  // finish = flush + write footer
}

pub fn flush(&mut self) -> Result<()> {
    let in_progress = match self.in_progress.take() {
        Some(in_progress) => in_progress,
        None => return Ok(()),
    };
    let mut row_group_writer = self.writer.next_row_group()?;
    for chunk in in_progress.close()? {
        chunk.append_to_row_group(&mut row_group_writer)?;
    }
    row_group_writer.close()?;
    Ok(())
}
```

### 4.3 完整寫入範例

```rust
use std::sync::Arc;
use bytes::Bytes;
use arrow_array::{ArrayRef, Int64Array, StringArray, RecordBatch};
use arrow_schema::{Schema, Field, DataType};
use parquet::arrow::arrow_writer::ArrowWriter;
use parquet::file::properties::WriterProperties;

fn main() {
    // === 第一步：建立 Schema 和 RecordBatch ===
    let schema = Arc::new(Schema::new(vec![
        Field::new("name", DataType::Utf8, false),
        Field::new("age", DataType::Int64, false),
    ]));

    let names = Arc::new(StringArray::from(vec!["Alice", "Bob", "Charlie"])) as ArrayRef;
    let ages = Arc::new(Int64Array::from(vec![25, 30, 28])) as ArrayRef;

    let batch = RecordBatch::try_new(schema.clone(), vec![names, ages]).unwrap();

    // === 第二步：設定寫入屬性（可選） ===
    let props = WriterProperties::builder()
        .set_max_row_group_size(1024 * 1024)  // 每個 Row Group 最多 100 萬行
        .build();

    // === 第三步：寫入 Parquet ===
    let mut buffer = Vec::new();
    let mut writer = ArrowWriter::try_new(&mut buffer, batch.schema(), Some(props)).unwrap();
    writer.write(&batch).unwrap();
    writer.close().unwrap();  // 別忘了 close！這會寫入 Footer

    println!("Parquet 檔案大小: {} bytes", buffer.len());

    // === 第四步：驗證——讀回來看看 ===
    use parquet::arrow::arrow_reader::ParquetRecordBatchReader;
    let mut reader = ParquetRecordBatchReader::try_new(Bytes::from(buffer), 1024).unwrap();
    let read_batch = reader.next().unwrap().unwrap();
    println!("讀回的資料: {:?}", read_batch);
}
```

---

## 5. Parquet 讀取流程

### 5.1 讀取的核心元件

**源碼路徑：** `parquet/src/arrow/arrow_reader/mod.rs`

讀取 Parquet 有兩個層級的 API：

1. **簡單版**：`ParquetRecordBatchReader::try_new()` —— 一行搞定
2. **進階版**：`ParquetRecordBatchReaderBuilder` —— 可以設定投影、過濾、行選擇等

```rust
// 簡單版：直接讀取
use parquet::arrow::arrow_reader::ParquetRecordBatchReader;
use bytes::Bytes;

let reader = ParquetRecordBatchReader::try_new(
    Bytes::from(buffer),  // Parquet 檔案的 bytes
    1024                  // batch_size: 每次讀取多少行
).unwrap();

for batch in reader {
    let batch = batch.unwrap();
    println!("讀到 {} 行", batch.num_rows());
}
```

```rust
// 進階版：使用 Builder 模式
use parquet::arrow::arrow_reader::ParquetRecordBatchReaderBuilder;
use parquet::arrow::ProjectionMask;
use bytes::Bytes;

let builder = ParquetRecordBatchReaderBuilder::try_new(Bytes::from(buffer)).unwrap();

// 取得 Schema 資訊
let parquet_schema = builder.parquet_schema().clone();
println!("Schema: {:?}", builder.schema());

// 只讀取第 0 和第 1 個欄位（投影下推）
let mask = ProjectionMask::roots(&parquet_schema, [0, 1]);

let reader = builder
    .with_projection(mask)
    .with_batch_size(512)
    .build()
    .unwrap();

for batch in reader {
    let batch = batch.unwrap();
    println!("{:?}", batch);
}
```

### 5.2 讀取步驟

```
Parquet 檔案
    │
    ▼
讀取 Footer（最後幾個 bytes）       ← 拿到 Schema + 元數據
    │
    ▼
解析 Footer 中的 Row Group 資訊     ← 知道有哪些 Row Group、各在哪個位置
    │
    ▼
選擇需要的 Row Groups               ← 根據統計資訊跳過不符合條件的
    │
    ▼
選擇需要的 Columns（投影下推）       ← 只讀你需要的欄位
    │
    ▼
讀取 Data Pages                     ← 從磁碟讀入原始 bytes
    │
    ▼
解壓縮                               ← Snappy / Gzip / Zstd 解壓
    │
    ▼
解碼（Dictionary → Plain → 原始值） ← 把編碼還原成原始資料
    │
    ▼
組裝成 Arrow Array                   ← 轉換成 Arrow 的記憶體格式
    │
    ▼
組裝成 RecordBatch                   ← 多個 Array 組成一個 RecordBatch
```

### 5.3 投影下推（Projection Pushdown）

**白話文：「你只問年齡，我就只讀年齡欄。」**

```rust
// 假設 Parquet 檔案有 100 個欄位，你只需要第 3 個
let mask = ProjectionMask::roots(&parquet_schema, [3]);
let reader = builder.with_projection(mask).build().unwrap();
// 只有第 3 欄的 Column Chunk 會被讀取，其他 99 欄完全不碰
```

這不只是「讀完再丟掉」，而是**從磁碟層面就跳過了不需要的資料**。

### 5.4 謂詞下推（Predicate Pushdown / Row Filter）

**白話文：「先看看統計數據，有沒有必要讀這段資料？」**

Parquet 的每個 Row Group 和每個 Data Page 都附有統計資訊（min/max），讀取器可以利用這些資訊：

```
查詢條件：age > 50

Row Group 1 的年齡統計：min=20, max=45
→ 最大值都只有 45，不可能有 > 50 的 → 跳過整個 Row Group！

Row Group 2 的年齡統計：min=30, max=70
→ 有可能有 > 50 的 → 需要讀取
```

在 arrow-rs 中可以這樣設定 Row Filter：

```rust
use parquet::arrow::arrow_reader::{ArrowPredicateFn, RowFilter};

// 定義過濾條件：只要 age > 50 的行
let filter = ArrowPredicateFn::new(
    ProjectionMask::roots(&parquet_schema, [1]),  // 過濾條件只需要讀 age 欄
    |batch| {
        // 這個閉包在解碼過程中被呼叫
        let ages = batch.column(0).as_any().downcast_ref::<Int64Array>().unwrap();
        Ok(arrow_array::BooleanArray::from_unary(ages, |age| age > 50))
    },
);

let reader = builder
    .with_row_filter(RowFilter::new(vec![Box::new(filter)]))
    .build()
    .unwrap();
```

### 5.5 讀取流程中的關鍵結構

```rust
// 來自 parquet/src/arrow/arrow_reader/mod.rs (第 1333 行)
pub struct ParquetRecordBatchReader {
    array_reader: Box<dyn ArrayReader>,   // 負責從 Parquet Pages 解碼成 Arrow Array
    schema: SchemaRef,                     // 輸出的 Schema
    read_plan: ReadPlan,                   // 讀取計畫（包含行選擇、batch size 等）
}
```

`ParquetRecordBatchReader` 實作了 `Iterator`，所以你可以用 `for batch in reader` 的方式迭代讀取。

---

## 6. IPC 格式（arrow-ipc）

### 6.1 IPC 是什麼？

**IPC = Inter-Process Communication（跨程序通訊）**

**白話文：「把 Arrow 記憶體中的資料打包成 bytes，寄給另一個程式。」**

你可以想像成：

- **Parquet** = 把東西裝進防潮箱，放到倉庫**長期儲存**
- **IPC** = 把東西放進紙箱，用貨車**快速送到隔壁工廠**

關鍵差異：

| 特性 | Parquet | IPC |
|------|---------|-----|
| 目的 | 長期儲存 | 快速傳輸 |
| 壓縮 | 有，多層壓縮 | 可選（通常不壓縮） |
| 編碼 | Dictionary、RLE 等 | 保持 Arrow 記憶體格式 |
| 讀取速度 | 需要解碼解壓 | 接近零拷貝（zero-copy） |
| 檔案大小 | 小 | 大 |
| 隨機存取 | 支援（透過 Footer） | File 格式支援，Stream 不支援 |

IPC 的最大優勢是**幾乎不需要任何轉換**——Arrow 記憶體格式本身就是 IPC 格式的核心。接收端拿到 bytes 後，可以直接當作 Arrow Array 使用，無需解碼。

### 6.2 IPC 格式結構

**源碼路徑：** `arrow-ipc/src/writer.rs`（寫入）、`arrow-ipc/src/reader.rs`（讀取）

IPC 有兩種格式：

#### Stream 格式（適合串流傳輸）

```
┌──────────────────┐
│  Schema Message   │  ← 第一個訊息：描述資料結構
├──────────────────┤
│  Dictionary Batch │  ← （可選）字典資料
├──────────────────┤
│  RecordBatch 1   │  ← 第一批資料
├──────────────────┤
│  RecordBatch 2   │  ← 第二批資料
├──────────────────┤
│       ...        │
├──────────────────┤
│    EOS Marker    │  ← 結束標記（End of Stream）
└──────────────────┘
```

Stream 格式的特色：**只能從頭到尾順序讀取**，適合管道（pipe）或網路串流。

#### File 格式（適合隨機存取）

```
┌──────────────────┐
│   ARROW1 Magic   │  ← 檔案識別碼
├──────────────────┤
│  Schema Message   │
├──────────────────┤
│  Dictionary Batch │
├──────────────────┤
│  RecordBatch 1   │
├──────────────────┤
│  RecordBatch 2   │
├──────────────────┤
│       ...        │
├──────────────────┤
│     Footer       │  ← 包含每個 Batch 的偏移量，可以跳到任意 Batch
├──────────────────┤
│   Footer Length   │
├──────────────────┤
│   ARROW1 Magic   │
└──────────────────┘
```

File 格式多了 Footer，所以可以**隨機跳到任意一個 RecordBatch**，不用從頭讀。

### 6.3 IPC 寫入

**源碼路徑：** `arrow-ipc/src/writer.rs`

#### StreamWriter

```rust
// 來自 arrow-ipc/src/writer.rs (第 1368 行)
pub struct StreamWriter<W> {
    writer: W,                              // 輸出目標
    write_options: IpcWriteOptions,         // 寫入選項（對齊、版本等）
    finished: bool,                         // 是否已完成
    dictionary_tracker: DictionaryTracker,  // 追蹤已寫入的字典
    data_gen: IpcDataGenerator,             // 將 RecordBatch 編碼為 IPC 格式
    compression_context: CompressionContext, // 壓縮上下文
}
```

#### FileWriter

```rust
// 來自 arrow-ipc/src/writer.rs (第 1067 行)
pub struct FileWriter<W> {
    writer: W,
    write_options: IpcWriteOptions,
    schema: SchemaRef,
    block_offsets: usize,                   // 每個 Block 的偏移量（用於 Footer）
    dictionary_blocks: Vec<crate::Block>,   // 字典 Block 的位置
    record_blocks: Vec<crate::Block>,       // RecordBatch Block 的位置
    finished: bool,
    // ...
}
```

#### 寫入範例（Stream 格式）

```rust
use std::io::Cursor;
use arrow_ipc::writer::StreamWriter;
use arrow_ipc::reader::StreamReader;
use arrow_array::{Int64Array, StringArray, RecordBatch};
use arrow_schema::{Schema, Field, DataType};
use std::sync::Arc;

fn main() {
    // 建立 Schema 和 RecordBatch
    let schema = Schema::new(vec![
        Field::new("name", DataType::Utf8, false),
        Field::new("age", DataType::Int64, false),
    ]);
    let batch = RecordBatch::try_new(
        Arc::new(schema.clone()),
        vec![
            Arc::new(StringArray::from(vec!["Alice", "Bob", "Charlie"])),
            Arc::new(Int64Array::from(vec![25, 30, 28])),
        ],
    ).unwrap();

    // 寫入 IPC Stream
    let mut buffer = Vec::new();
    let mut writer = StreamWriter::try_new(&mut buffer, &schema).unwrap();
    writer.write(&batch).unwrap();
    writer.finish().unwrap();

    println!("IPC Stream 大小: {} bytes", buffer.len());
}
```

#### 寫入範例（File 格式）

```rust
use arrow_ipc::writer::FileWriter;

let mut buffer = Vec::new();
let mut writer = FileWriter::try_new(&mut buffer, &schema).unwrap();
writer.write(&batch).unwrap();
writer.finish().unwrap();

println!("IPC File 大小: {} bytes", buffer.len());
```

### 6.4 IPC 讀取

**源碼路徑：** `arrow-ipc/src/reader.rs`、`arrow-ipc/src/reader/stream.rs`

#### StreamReader

```rust
// 來自 arrow-ipc/src/reader.rs (第 1471 行)
pub struct StreamReader<R> {
    reader: MessageReader<R>,               // 底層訊息讀取器
    schema: SchemaRef,                      // 從第一個訊息讀到的 Schema
    dictionaries_by_id: HashMap<i64, ArrayRef>, // 字典快取
    finished: bool,                         // 是否已讀完
    projection: Option<(Vec<usize>, Schema)>, // 可選的投影
    // ...
}
```

#### 讀取範例（Stream）

```rust
use arrow_ipc::reader::StreamReader;
use std::io::Cursor;

let cursor = Cursor::new(buffer);
let reader = StreamReader::try_new(cursor, None).unwrap();

println!("Schema: {:?}", reader.schema());

for batch in reader {
    let batch = batch.unwrap();
    println!("讀到 {} 行 {} 列", batch.num_rows(), batch.num_columns());
}
```

#### 讀取範例（File）

```rust
use arrow_ipc::reader::FileReader;
use std::io::Cursor;

let cursor = Cursor::new(buffer);
let reader = FileReader::try_new(cursor, None).unwrap();

println!("檔案中有 {} 個 RecordBatch", reader.num_batches());

for batch in reader {
    let batch = batch.unwrap();
    println!("{:?}", batch);
}
```

---

## 7. Arrow Flight（arrow-flight）

**源碼路徑：** `arrow-flight/src/lib.rs`

### 7.1 什麼是 Arrow Flight？

**白話文：「用網路版的 IPC 來傳資料。」**

Arrow Flight 是一個基於 **gRPC** 的協定，專門用來在網路上高效傳輸 Arrow 格式的資料。

```
                    gRPC（網路）
┌──────────┐    ──────────────────>    ┌──────────┐
│  Client   │  Arrow Flight Protocol   │  Server   │
│（查詢端）  │    <──────────────────    │（資料端）  │
└──────────┘     IPC 格式的 Arrow 資料  └──────────┘
```

你可以把它想像成：

- **IPC** = 在同一台電腦上，程式之間用共享記憶體傳資料
- **Flight** = 在不同電腦之間，透過網路用 IPC 格式傳資料

### 7.2 Flight 的核心概念

| 概念 | 白話文 |
|------|--------|
| **FlightInfo** | 「這裡有一份資料，它的 Schema 是這樣，大小大概這麼大」 |
| **Ticket** | 「拿這張票去領資料」 |
| **FlightData** | 「這就是資料本身（IPC 格式）」 |
| **FlightEndpoint** | 「去這個地址領資料」（支援多個節點分散存取） |

### 7.3 適用場景

- **分散式查詢引擎**：DataFusion、Ballista 等系統用 Flight 在節點間傳輸中間結果
- **資料湖存取**：客戶端用 Flight 向伺服器查詢 Parquet 檔案中的資料
- **即時資料串流**：把即時產生的 Arrow 資料用 Flight 推送給下游消費者

### 7.4 Flight vs 傳統 REST API

| 比較項目 | REST API + JSON | Arrow Flight |
|---------|----------------|-------------|
| 序列化開銷 | 大（JSON 解析慢） | 極小（IPC 接近零拷貝） |
| 資料大小 | 大（JSON 是文字） | 小（Arrow 二進位） |
| 型別資訊 | 通常丟失 | 完整保留 |
| 串流支援 | 有限 | 原生支援 |

---

## 8. 實作：用 Log 觀察讀寫流程

以下是一個完整的範例程式，會把 Parquet 和 IPC 的讀寫過程記錄到一個 log 字串中，讓你對比兩者的差異。

### 8.1 Cargo.toml 設定

在你的專案的 `Cargo.toml` 中加入以下依賴：

```toml
[package]
name = "parquet-ipc-demo"
version = "0.1.0"
edition = "2021"

[dependencies]
arrow = "55"
arrow-array = "55"
arrow-schema = "55"
arrow-ipc = "55"
parquet = "55"
bytes = "1"
```

> **注意：** 版本號請以你使用的 arrow-rs 版本為準。這裡使用 `55` 作為範例，你可以到 [crates.io](https://crates.io/crates/arrow) 查看最新版本。

### 8.2 完整程式碼

建立 `src/main.rs`：

```rust
use std::sync::Arc;

use arrow_array::{ArrayRef, Float64Array, Int64Array, RecordBatch, StringArray};
use arrow_ipc::reader::StreamReader;
use arrow_ipc::writer::StreamWriter;
use arrow_schema::{DataType, Field, Schema};
use bytes::Bytes;
use parquet::arrow::arrow_reader::ParquetRecordBatchReader;
use parquet::arrow::arrow_writer::ArrowWriter;
use parquet::file::properties::WriterProperties;
use parquet::basic::Compression;

fn main() {
    let mut log = String::new();

    // ============================================================
    // 第一步：建立 RecordBatch
    // ============================================================
    log.push_str("=== 第一步：建立 RecordBatch ===\n");

    let schema = Arc::new(Schema::new(vec![
        Field::new("city", DataType::Utf8, false),
        Field::new("temperature", DataType::Float64, false),
        Field::new("population", DataType::Int64, false),
    ]));

    // 建立一些測試資料（注意：城市名稱重複率高，很適合 Dictionary 編碼）
    let cities: Vec<&str> = (0..10000)
        .map(|i| match i % 5 {
            0 => "台北",
            1 => "台中",
            2 => "高雄",
            3 => "台南",
            _ => "新竹",
        })
        .collect();

    let temperatures: Vec<f64> = (0..10000).map(|i| 20.0 + (i % 15) as f64).collect();
    let populations: Vec<i64> = (0..10000).map(|i| 100000 + (i * 100) as i64).collect();

    let batch = RecordBatch::try_new(
        schema.clone(),
        vec![
            Arc::new(StringArray::from(cities)) as ArrayRef,
            Arc::new(Float64Array::from(temperatures)) as ArrayRef,
            Arc::new(Int64Array::from(populations)) as ArrayRef,
        ],
    )
    .unwrap();

    log.push_str(&format!("RecordBatch: {} 行 x {} 列\n", batch.num_rows(), batch.num_columns()));
    log.push_str(&format!("Schema: {:?}\n\n", batch.schema()));

    // ============================================================
    // 第二步：寫入 Parquet（使用 Snappy 壓縮）
    // ============================================================
    log.push_str("=== 第二步：寫入 Parquet（Snappy 壓縮）===\n");

    let props = WriterProperties::builder()
        .set_compression(Compression::SNAPPY)
        .build();

    let mut parquet_buffer = Vec::new();
    let mut parquet_writer =
        ArrowWriter::try_new(&mut parquet_buffer, batch.schema(), Some(props)).unwrap();
    parquet_writer.write(&batch).unwrap();
    let metadata = parquet_writer.close().unwrap();

    log.push_str(&format!("Parquet 檔案大小: {} bytes\n", parquet_buffer.len()));
    log.push_str(&format!(
        "Row Groups 數量: {}\n",
        metadata.num_row_groups()
    ));
    for (i, rg) in metadata.row_groups().iter().enumerate() {
        log.push_str(&format!(
            "  Row Group {}: {} 行, {} 個 Column Chunks\n",
            i,
            rg.num_rows(),
            rg.num_columns()
        ));
    }
    log.push_str("\n");

    // ============================================================
    // 第三步：讀取 Parquet
    // ============================================================
    log.push_str("=== 第三步：讀取 Parquet ===\n");

    let mut reader =
        ParquetRecordBatchReader::try_new(Bytes::from(parquet_buffer.clone()), 1024).unwrap();

    let mut total_rows = 0;
    let mut batch_count = 0;
    while let Some(Ok(batch)) = reader.next() {
        batch_count += 1;
        total_rows += batch.num_rows();
    }
    log.push_str(&format!(
        "讀取完成: {} 個 batch, 共 {} 行\n\n",
        batch_count, total_rows
    ));

    // ============================================================
    // 第四步：寫入 IPC Stream
    // ============================================================
    log.push_str("=== 第四步：寫入 IPC Stream ===\n");

    // 重新建立 batch（因為上面的已經被消耗了）
    let cities: Vec<&str> = (0..10000)
        .map(|i| match i % 5 {
            0 => "台北",
            1 => "台中",
            2 => "高雄",
            3 => "台南",
            _ => "新竹",
        })
        .collect();
    let temperatures: Vec<f64> = (0..10000).map(|i| 20.0 + (i % 15) as f64).collect();
    let populations: Vec<i64> = (0..10000).map(|i| 100000 + (i * 100) as i64).collect();
    let batch = RecordBatch::try_new(
        schema.clone(),
        vec![
            Arc::new(StringArray::from(cities)) as ArrayRef,
            Arc::new(Float64Array::from(temperatures)) as ArrayRef,
            Arc::new(Int64Array::from(populations)) as ArrayRef,
        ],
    )
    .unwrap();

    let mut ipc_buffer = Vec::new();
    let mut ipc_writer = StreamWriter::try_new(&mut ipc_buffer, &schema).unwrap();
    ipc_writer.write(&batch).unwrap();
    ipc_writer.finish().unwrap();

    log.push_str(&format!("IPC Stream 大小: {} bytes\n\n", ipc_buffer.len()));

    // ============================================================
    // 第五步：讀取 IPC Stream
    // ============================================================
    log.push_str("=== 第五步：讀取 IPC Stream ===\n");

    let cursor = std::io::Cursor::new(&ipc_buffer);
    let ipc_reader = StreamReader::try_new(cursor, None).unwrap();

    let mut ipc_total_rows = 0;
    let mut ipc_batch_count = 0;
    for batch in ipc_reader {
        let batch = batch.unwrap();
        ipc_batch_count += 1;
        ipc_total_rows += batch.num_rows();
    }
    log.push_str(&format!(
        "讀取完成: {} 個 batch, 共 {} 行\n\n",
        ipc_batch_count, ipc_total_rows
    ));

    // ============================================================
    // 第六步：比較大小
    // ============================================================
    log.push_str("=== 第六步：大小比較 ===\n");
    let parquet_size = parquet_buffer.len();
    let ipc_size = ipc_buffer.len();
    log.push_str(&format!("Parquet 大小: {:>8} bytes\n", parquet_size));
    log.push_str(&format!("IPC 大小:     {:>8} bytes\n", ipc_size));
    log.push_str(&format!(
        "Parquet 是 IPC 的 {:.1}%\n",
        (parquet_size as f64 / ipc_size as f64) * 100.0
    ));
    log.push_str("\n結論：Parquet 的壓縮+編碼讓檔案小很多，適合儲存。\n");
    log.push_str("      IPC 保持原始 Arrow 格式，適合快速傳輸。\n");

    // 輸出所有 log
    println!("{}", log);
}
```

### 8.3 執行

```bash
cargo run
```

預期輸出類似：

```
=== 第一步：建立 RecordBatch ===
RecordBatch: 10000 行 x 3 列
Schema: ...

=== 第二步：寫入 Parquet（Snappy 壓縮）===
Parquet 檔案大小: 12345 bytes
Row Groups 數量: 1
  Row Group 0: 10000 行, 3 個 Column Chunks

=== 第三步：讀取 Parquet ===
讀取完成: 10 個 batch, 共 10000 行

=== 第四步：寫入 IPC Stream ===
IPC Stream 大小: 156789 bytes

=== 第五步：讀取 IPC Stream ===
讀取完成: 1 個 batch, 共 10000 行

=== 第六步：大小比較 ===
Parquet 大小:    12345 bytes
IPC 大小:       156789 bytes
Parquet 是 IPC 的 7.9%

結論：Parquet 的壓縮+編碼讓檔案小很多，適合儲存。
      IPC 保持原始 Arrow 格式，適合快速傳輸。
```

---

## 9. 總結：Parquet vs IPC vs Flight 的選擇

```
                  ┌─────────────────────────────────────────────────────┐
                  │              你的資料要去哪裡？                       │
                  └──────────────────────┬──────────────────────────────┘
                                         │
                    ┌────────────────────┼────────────────────┐
                    │                    │                    │
                    ▼                    ▼                    ▼
             存到硬碟上            傳給同機器的         傳給網路上的
             長期保存              另一個程式           另一台機器
                    │                    │                    │
                    ▼                    ▼                    ▼
              ┌──────────┐      ┌──────────────┐     ┌─────────────┐
              │ Parquet  │      │  IPC         │     │ Arrow Flight│
              │          │      │ (Stream/File)│     │ (gRPC+IPC)  │
              └──────────┘      └──────────────┘     └─────────────┘
              小檔案、            零拷貝、              網路傳輸、
              支援謂詞下推、      速度最快              分散式查詢
              壓縮率高
```

### 源碼路徑快速索引

| 元件 | 路徑 |
|------|------|
| Parquet ArrowWriter | `parquet/src/arrow/arrow_writer/mod.rs` |
| Parquet ArrowReader | `parquet/src/arrow/arrow_reader/mod.rs` |
| Parquet 編碼（RLE）| `parquet/src/encodings/rle.rs` |
| Parquet 解碼 | `parquet/src/encodings/decoding.rs` |
| Parquet 檔案寫入器 | `parquet/src/file/writer.rs` |
| Parquet 檔案讀取器 | `parquet/src/file/reader.rs` |
| Parquet 統計資訊 | `parquet/src/file/statistics.rs` |
| Parquet 寫入屬性 | `parquet/src/file/properties.rs` |
| IPC Writer | `arrow-ipc/src/writer.rs` |
| IPC Reader | `arrow-ipc/src/reader.rs` |
| IPC Stream Decoder | `arrow-ipc/src/reader/stream.rs` |
| Arrow Flight | `arrow-flight/src/lib.rs` |

---

## 10. 下一篇預告

下一篇我們將進入 **非同步讀取與 Object Store 整合**，學習如何：

- 用 `async` 非同步方式讀取 Parquet 檔案
- 從 S3、GCS 等雲端物件儲存讀取資料
- `ParquetRecordBatchStreamBuilder` 的使用方式
- 非同步讀取器如何搭配 `tokio` 運行時

這是把 arrow-rs 應用到真實生產環境中不可或缺的知識——因為在真實世界中，你的資料不會乖乖躺在本機硬碟上。
