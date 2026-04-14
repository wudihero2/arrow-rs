# Arrow-rs 架構總結：把一切串起來

> 恭喜你走到了這裡！前四篇我們分別深入了 Schema 型別系統、Buffer 記憶體管理、
> Array 資料表示，以及 Parquet 檔案格式。現在，是時候退後一步，從全景視角
> 看看這些拼圖如何組合成一幅完整的畫面。

---

## 1. 全景架構圖

讓我們用一張大圖把整個 arrow-rs 專案的層次結構展示出來：

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                         使用者應用程式 / DataFusion                         ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                                                                              ║
║   ┌─────────────────────────────────────────────────────────────────────┐    ║
║   │                    高階服務層 (High-Level Services)                  │    ║
║   │                                                                     │    ║
║   │   ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐     │    ║
║   │   │ arrow-flight  │  │   parquet    │  │   parquet-variant    │     │    ║
║   │   │  (gRPC 傳輸)  │  │ (檔案格式)   │  │  (半結構化資料)       │     │    ║
║   │   └──────┬───────┘  └──────┬───────┘  └──────────────────────┘     │    ║
║   └──────────┼─────────────────┼───────────────────────────────────────┘    ║
║              │                 │                                              ║
║   ┌──────────┼─────────────────┼───────────────────────────────────────┐    ║
║   │          │    格式轉換層 (Format I/O)                               │    ║
║   │          │                 │                                         │    ║
║   │   ┌──────┴───────┐  ┌─────┴────────┐  ┌────────────┐               │    ║
║   │   │  arrow-ipc   │  │  arrow-csv   │  │ arrow-json │               │    ║
║   │   │ (IPC 序列化)  │  │ (CSV 讀寫)   │  │ (JSON 讀寫) │               │    ║
║   │   └──────────────┘  └──────────────┘  └────────────┘               │    ║
║   └────────────────────────────────────────────────────────────────────┘    ║
║                                                                              ║
║   ┌────────────────────────────────────────────────────────────────────┐    ║
║   │                    計算核心層 (Compute Kernels)                      │    ║
║   │                                                                     │    ║
║   │  ┌────────────┐ ┌──────────┐ ┌───────────┐ ┌──────────────┐       │    ║
║   │  │arrow-select│ │arrow-ord │ │arrow-arith│ │ arrow-string │       │    ║
║   │  │ filter()   │ │ sort()   │ │ sum()     │ │ like()       │       │    ║
║   │  │ take()     │ │ rank()   │ │ add()     │ │ regexp_*()   │       │    ║
║   │  │ concat()   │ │ cmp()    │ │ mul()     │ │ substring()  │       │    ║
║   │  └────────────┘ └──────────┘ └───────────┘ └──────────────┘       │    ║
║   │                                                                     │    ║
║   │  ┌────────────┐ ┌──────────┐                                       │    ║
║   │  │ arrow-cast │ │arrow-row │                                       │    ║
║   │  │ cast()     │ │RowConvert│                                       │    ║
║   │  └────────────┘ └──────────┘                                       │    ║
║   └────────────────────────────────────────────────────────────────────┘    ║
║                                                                              ║
║   ┌────────────────────────────────────────────────────────────────────┐    ║
║   │                    資料表示層 (Data Representation)                  │    ║
║   │                                                                     │    ║
║   │   ┌───────────────────────────────────────────────────────┐         │    ║
║   │   │                    arrow-array                        │         │    ║
║   │   │  Int32Array, StringArray, BooleanArray, ListArray     │         │    ║
║   │   │  RecordBatch, Builder 系列, ArrayRef (dyn Array)      │         │    ║
║   │   └───────────────────────┬───────────────────────────────┘         │    ║
║   │                           │                                         │    ║
║   │   ┌───────────────────────┴───────────────────────────────┐         │    ║
║   │   │                    arrow-data                         │         │    ║
║   │   │         ArrayData (底層裸資料結構描述)                   │         │    ║
║   │   └───────────────────────┬───────────────────────────────┘         │    ║
║   └───────────────────────────┼─────────────────────────────────────────┘    ║
║                               │                                              ║
║   ┌───────────────────────────┼─────────────────────────────────────────┐    ║
║   │                    基礎層 (Foundation)                               │    ║
║   │                           │                                         │    ║
║   │   ┌───────────────────────┴──────────────────────────────┐          │    ║
║   │   │                  arrow-schema                        │          │    ║
║   │   │       DataType, Field, Schema, TimeUnit              │          │    ║
║   │   └──────────────────────────────────────────────────────┘          │    ║
║   │                                                                     │    ║
║   │   ┌──────────────────────────────────────────────────────┐          │    ║
║   │   │                  arrow-buffer                        │          │    ║
║   │   │   Buffer, MutableBuffer, ScalarBuffer, NullBuffer    │          │    ║
║   │   │   記憶體對齊 (ALIGNMENT=64), Arc 共享, 零複製 slice   │          │    ║
║   │   └──────────────────────────────────────────────────────┘          │    ║
║   └─────────────────────────────────────────────────────────────────────┘    ║
║                                                                              ║
╠══════════════════════════════════════════════════════════════════════════════╣
║                          硬體層 (Hardware)                                   ║
║                                                                              ║
║     ┌──────────┐    ┌──────────────────┐    ┌──────────────────────┐        ║
║     │ CPU      │    │     RAM          │    │     Disk / SSD       │        ║
║     │ L1/L2/L3 │    │ 主記憶體          │    │ 磁碟 / 網路儲存      │        ║
║     │ Cache    │    │ (Buffer 所在地)    │    │ (CSV/Parquet 所在地) │        ║
║     │ + SIMD   │    │                  │    │                      │        ║
║     └──────────┘    └──────────────────┘    └──────────────────────┘        ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

**依賴關係簡圖：**

```
arrow-flight ──→ arrow-ipc ──→ arrow-array ──→ arrow-data ──→ arrow-schema
                                    │                │         arrow-buffer
parquet ────────→ arrow-array ──────┘                │
                  arrow-schema ──────────────────────┘
arrow-csv ──────→ arrow-array
arrow-json ─────→ arrow-array

arrow-select ───→ arrow-array ──→ arrow-data ──→ arrow-buffer
arrow-ord ──────→ arrow-array                    arrow-schema
arrow-arith ────→ arrow-array
arrow-string ───→ arrow-array
arrow-cast ─────→ arrow-array
arrow-row ──────→ arrow-array
```

> 關鍵洞察：所有的路最終都通向 `arrow-buffer` 和 `arrow-schema`。
> 這兩個 crate 是整個生態系的地基。

---

## 2. 資料的完整旅程

讓我們用一個具體的商業場景，走完資料從「磁碟上的 CSV」到「網路上的 Flight」
的完整旅程。

### 場景設定

> 你是一家電商公司的資料工程師。你有一份 CSV 銷售報告，需要：
> 1. 讀入 CSV
> 2. 篩選出金額 > 100 的訂單，排序
> 3. 存成 Parquet 歸檔
> 4. 透過 Flight 提供給分析團隊查詢

### 步驟 1: 讀入 CSV

```
  sales_report.csv (磁碟上的文字檔案)
  ┌─────────────────────────────────────────┐
  │ order_id,product,amount,date            │
  │ 1001,Widget A,150.50,2024-01-15        │
  │ 1002,Widget B,42.00,2024-01-16         │
  │ 1003,Widget A,200.75,2024-01-16        │
  │ ...                                     │
  └─────────────┬───────────────────────────┘
                │
                ▼
  ┌─────────────────────────────────────────┐
  │ arrow_csv::ReaderBuilder                │
  │                                         │
  │  1. 推斷 Schema (arrow-schema)          │
  │     → order_id: Int64                   │
  │     → product:  Utf8                    │
  │     → amount:   Float64                 │
  │     → date:     Date32                  │
  │                                         │
  │  2. 分配 Buffer (arrow-buffer)          │
  │     → 每個欄位一個 MutableBuffer        │
  │     → 記憶體對齊到 ALIGNMENT (64 bytes)  │
  │                                         │
  │  3. Builder 逐行解析 (arrow-array)      │
  │     → Int64Builder.append_value(1001)   │
  │     → StringBuilder.append_value("...") │
  │     → Float64Builder.append_value(150.5)│
  │                                         │
  │  4. Builder.finish() → Array            │
  │     → MutableBuffer → Buffer (不可變)    │
  │     → 用 Arc 包裝，可共享               │
  └─────────────┬───────────────────────────┘
                │
                ▼
  ┌─────────────────────────────────────────┐
  │ RecordBatch                             │
  │                                         │
  │  Schema: {order_id, product, amount,    │
  │           date}                         │
  │                                         │
  │  ┌──────────┐ ┌────────┐ ┌──────────┐  │
  │  │ Int64    │ │ Utf8   │ │ Float64  │  │
  │  │ Array    │ │ Array  │ │ Array    │  │
  │  │          │ │        │ │          │  │
  │  │ [1001,   │ │[WdgA,  │ │[150.50,  │  │
  │  │  1002,   │ │ WdgB,  │ │  42.00,  │  │
  │  │  1003]   │ │ WdgA]  │ │ 200.75]  │  │
  │  └──────────┘ └────────┘ └──────────┘  │
  │                                         │
  │  此時資料已經在記憶體中，以列式排列       │
  └─────────────────────────────────────────┘
```

對應的 Rust 程式碼：

```rust
use arrow_csv::ReaderBuilder;
use arrow_schema::{Schema, Field, DataType};
use std::fs::File;
use std::sync::Arc;

// 定義 Schema
let schema = Arc::new(Schema::new(vec![
    Field::new("order_id", DataType::Int64, false),
    Field::new("product", DataType::Utf8, false),
    Field::new("amount", DataType::Float64, false),
    Field::new("date", DataType::Date32, true),
]));

// 讀取 CSV
let file = File::open("sales_report.csv").unwrap();
let reader = ReaderBuilder::new(schema.clone())
    .with_header(true)
    .build(file)
    .unwrap();

// 逐批讀取 RecordBatch
let batches: Vec<_> = reader.collect::<Result<_, _>>().unwrap();
```

### 步驟 2: 計算分析

```
  RecordBatch (原始資料)
  ┌──────────────────────────────────────────────┐
  │ order_id  │ product  │ amount  │ date        │
  │ [1001,    │ [WdgA,   │ [150.50,│ [2024-01-15,│
  │  1002,    │  WdgB,   │  42.00, │  2024-01-16,│
  │  1003]    │  WdgA]   │ 200.75] │  2024-01-16]│
  └──────────────────┬─────────────────────────────┘
                     │
                     ▼  arrow-select::filter()
  ┌──────────────────────────────────────────────┐
  │ 篩選: amount > 100.0                         │
  │                                               │
  │ BooleanArray: [true, false, true]             │
  │                     │                         │
  │ 結果:                                         │
  │ order_id  │ product  │ amount  │ date         │
  │ [1001,    │ [WdgA,   │ [150.50,│ [2024-01-15, │
  │  1003]    │  WdgA]   │ 200.75] │  2024-01-16] │
  └──────────────────┬────────────────────────────┘
                     │
                     ▼  arrow-ord::sort()
  ┌──────────────────────────────────────────────┐
  │ 排序: 依 amount 降序                          │
  │                                               │
  │ sort_to_indices → [1, 0]  (200.75 > 150.50) │
  │ take() 按索引重排                              │
  │                                               │
  │ order_id  │ product  │ amount  │ date         │
  │ [1003,    │ [WdgA,   │ [200.75,│ [2024-01-16, │
  │  1001]    │  WdgA]   │ 150.50] │  2024-01-15] │
  └──────────────────┬────────────────────────────┘
                     │
                     ▼  arrow-arith::sum()
  ┌──────────────────────────────────────────────┐
  │ 聚合: amount 加總                              │
  │                                               │
  │ sum(&amount_array) → Some(351.25)            │
  └──────────────────────────────────────────────┘
```

對應的 Rust 程式碼：

```rust
use arrow_array::{Float64Array, RecordBatch, cast::AsArray};
use arrow_ord::sort::{sort_to_indices, SortOptions};
use arrow_select::{filter::filter_record_batch, take::take_record_batch};
use arrow_arith::aggregate::sum;
use arrow_ord::cmp::gt;
use arrow_array::Scalar;

let batch = &batches[0];

// 1. 篩選: amount > 100.0
let amount_col = batch.column_by_name("amount").unwrap();
let threshold = Scalar::new(Float64Array::from(vec![100.0]));
let predicate = gt(amount_col.as_ref(), &threshold).unwrap();
let filtered = filter_record_batch(batch, &predicate).unwrap();

// 2. 排序: 依 amount 降序
let amount_filtered = filtered.column_by_name("amount").unwrap();
let indices = sort_to_indices(
    amount_filtered.as_ref(),
    Some(SortOptions { descending: true, nulls_first: false }),
    None,
).unwrap();
let sorted = take_record_batch(&filtered, &indices).unwrap();

// 3. 聚合: 加總 amount
let amount_sorted: &Float64Array = sorted
    .column_by_name("amount").unwrap()
    .as_primitive();
let total: f64 = sum(amount_sorted).unwrap_or(0.0);
println!("訂單總額: {}", total);
```

### 步驟 3: 存成 Parquet

```
  RecordBatch (已排序的結果)
  ┌──────────────────────────────────────────────┐
  │ order_id: [1003, 1001]                       │
  │ product:  ["Widget A", "Widget A"]           │
  │ amount:   [200.75, 150.50]                   │
  └──────────────────┬───────────────────────────┘
                     │
                     ▼  parquet::ArrowWriter
  ┌──────────────────────────────────────────────┐
  │ 1. Schema 轉換                                │
  │    Arrow Schema → Parquet SchemaDescriptor    │
  │    Float64 → DOUBLE                           │
  │    Utf8 → BYTE_ARRAY (UTF8)                   │
  │                                               │
  │ 2. 列式編碼                                    │
  │    product: "Widget A" 重複                    │
  │    → Dictionary Encoding (只存一次)            │
  │    amount: [200.75, 150.50]                   │
  │    → Plain Encoding                           │
  │                                               │
  │ 3. 壓縮                                        │
  │    → Snappy / Zstd / LZ4                      │
  │    原始 200 bytes → 壓縮後 ~80 bytes           │
  │                                               │
  │ 4. 寫入頁面 (Page) → 行群 (Row Group)          │
  │    → 檔案尾部寫入 Footer (含所有 metadata)      │
  └──────────────────┬───────────────────────────┘
                     │
                     ▼
  ┌──────────────────────────────────────────────┐
  │ sales_archive.parquet (磁碟)                  │
  │                                               │
  │  ┌─── Row Group 0 ──────────────────────┐    │
  │  │ Column Chunk: order_id (INT64)       │    │
  │  │ Column Chunk: product (BYTE_ARRAY)   │    │
  │  │ Column Chunk: amount (DOUBLE)        │    │
  │  │ Column Chunk: date (INT32/DATE)      │    │
  │  └─────────────────────────────────────-┘    │
  │  Footer: SchemaDescriptor + RowGroup Meta    │
  │  Magic: PAR1                                  │
  └──────────────────────────────────────────────┘
```

對應的 Rust 程式碼：

```rust
use parquet::arrow::ArrowWriter;
use parquet::basic::Compression;
use parquet::file::properties::WriterProperties;
use std::fs::File;

let file = File::create("sales_archive.parquet").unwrap();
let props = WriterProperties::builder()
    .set_compression(Compression::SNAPPY)
    .build();

let mut writer = ArrowWriter::try_new(file, sorted.schema(), Some(props)).unwrap();
writer.write(&sorted).unwrap();
writer.close().unwrap();

println!("Parquet 檔案寫入完成！");
```

### 步驟 4: 透過 Flight 傳輸

```
  機器 A (資料提供者)                    機器 B (分析師)
  ┌──────────────────────┐              ┌──────────────────────┐
  │                      │              │                      │
  │  RecordBatch         │              │  FlightClient        │
  │       │              │              │       │              │
  │       ▼              │   gRPC       │       ▼              │
  │  FlightDataEncoder   │◄────────────►│  do_get() 請求       │
  │       │              │   (HTTP/2)   │       │              │
  │       ▼              │              │       ▼              │
  │  IPC 序列化          │              │  IPC 反序列化        │
  │  (arrow-ipc)         │              │  (arrow-ipc)         │
  │       │              │              │       │              │
  │       ▼              │  ────────►   │       ▼              │
  │  FlightData (bytes)  │  網路傳輸    │  RecordBatch         │
  │                      │              │  (完整重建！)         │
  └──────────────────────┘              └──────────────────────┘

  傳輸流程細節：
  ┌────────────────────────────────────────────────────┐
  │                                                    │
  │  RecordBatch                                       │
  │       │                                            │
  │       ▼                                            │
  │  FlightDataEncoderBuilder::new()                   │
  │       .with_schema(schema)                         │
  │       .build(stream_of_batches)                    │
  │       │                                            │
  │       ▼                                            │
  │  ┌──────────────────────────────────┐              │
  │  │ 1. Schema → IPC Schema Message  │              │
  │  │ 2. RecordBatch → IPC Batch:     │              │
  │  │    - 列式 Buffer 序列化          │              │
  │  │    - Null bitmap 序列化          │              │
  │  │    - Offset buffer 序列化        │              │
  │  │ 3. 包裝成 FlightData protobuf   │              │
  │  └──────────────┬───────────────────┘              │
  │                 │                                  │
  │                 ▼  (gRPC stream)                   │
  │                                                    │
  │  接收端：                                           │
  │  FlightData → IPC Message → RecordBatch            │
  │  (Buffer 可以零複製地映射！)                         │
  └────────────────────────────────────────────────────┘
```

---

## 3. 核心設計原則

arrow-rs 之所以能夠高效運作，是因為它貫徹了以下五個核心設計原則。
這些原則不是獨立的，它們彼此交織，共同構成了整個架構的靈魂。

### 3.1 零複製（Zero-Copy）

```
┌─────────────────────────────────────────────────────────────┐
│                   零複製的三種表現形式                         │
│                                                             │
│  1. Buffer 共享 (Arc<Bytes>)                                │
│     ┌─────────────────────────────────────────────┐         │
│     │  原始 Buffer                                 │         │
│     │  ┌────┬────┬────┬────┬────┬────┬────┬────┐  │         │
│     │  │ 10 │ 20 │ 30 │ 40 │ 50 │ 60 │ 70 │ 80 │  │         │
│     │  └────┴────┴────┴────┴────┴────┴────┴────┘  │         │
│     │      ▲                   ▲                   │         │
│     │      │                   │                   │         │
│     │  Arc 引用計數 = 2        │                   │         │
│     │      │                   │                   │         │
│     │  slice_a (offset=0,      slice_b (offset=4,  │         │
│     │          len=4)                   len=4)     │         │
│     │  [10, 20, 30, 40]       [50, 60, 70, 80]    │         │
│     │                                              │         │
│     │  → 兩個 slice 共享同一塊記憶體，不複製！       │         │
│     └──────────────────────────────────────────────┘         │
│                                                             │
│  2. Array slice 操作                                        │
│     let array = Int32Array::from(vec![1, 2, 3, 4, 5]);     │
│     let sliced = array.slice(1, 3);  // [2, 3, 4]          │
│     // sliced 和 array 指向同一塊 Buffer！                   │
│     // 只是 offset=1, length=3                               │
│                                                             │
│  3. IPC / Flight 記憶體映射                                  │
│     let mmap = memmap2::Mmap::open("data.arrow");           │
│     // 直接把檔案映射成 Buffer，不需要讀進記憶體              │
│     // Buffer 可以直接「借用」mmap 的記憶體                   │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 列式優先（Column-First）

```
行式儲存 (傳統 RDBMS)               列式儲存 (Arrow)
┌─────────────────────┐             ┌─────────────────────┐
│ Row 1: id=1,        │             │ id:     [1, 2, 3]   │ ← 連續記憶體
│        name="Alice",│             │ name:   ["Alice",   │ ← 連續記憶體
│        age=30       │             │          "Bob",     │
│ Row 2: id=2,        │             │          "Carol"]   │
│        name="Bob",  │             │ age:    [30, 25, 28]│ ← 連續記憶體
│        age=25       │             └─────────────────────┘
│ Row 3: id=3,        │
│        name="Carol",│             ✅ CPU Cache 友好:
│        age=28       │               → sum(age) 只需讀 age 欄位
└─────────────────────┘               → 12 bytes 全部在同一條 cache line
                                    ✅ SIMD 友好:
❌ 要加總 age 需要                     → 一條指令處理 4 個 i32
   跳過 id 和 name                  ✅ 壓縮友好:
❌ 不同型別交錯，                      → 同型別資料壓縮率極高
   無法有效壓縮
```

### 3.3 型別安全（Type Safety）

```
                        DataType enum（編譯期 + 執行期型別安全）
                        ┌──────────────────────────────────────┐
                        │ Null                                 │
                        │ Boolean                              │
                        │ Int8, Int16, Int32, Int64             │
                        │ UInt8, UInt16, UInt32, UInt64         │
                        │ Float16, Float32, Float64             │
                        │ Utf8, LargeUtf8, Utf8View            │
                        │ Binary, LargeBinary, BinaryView      │
                        │ Date32, Date64                        │
                        │ Time32(unit), Time64(unit)            │
                        │ Timestamp(unit, tz)                   │
                        │ Duration(unit)                        │
                        │ Interval(unit)                        │
                        │ Decimal128(p,s), Decimal256(p,s)      │
                        │ List(field), LargeList(field)         │
                        │ Struct(fields), Map(field, sorted)    │
                        │ Union(fields, mode)                   │
                        │ Dictionary(key_type, value_type)      │
                        │ RunEndEncoded(run_ends, values)       │
                        │ ...                                   │
                        └──────────────────────────────────────┘
                                    │
                      ┌─────────────┼──────────────┐
                      ▼             ▼              ▼
              泛型具體化       動態分派        Schema 驗證
              Int32Array     dyn Array       Field 攜帶
              = Primitive    可在 runtime     DataType
              Array<Int32    做型別檢查       確保欄位匹配
              Type>

Rust 的型別系統幫你在編譯期就擋下錯誤：
  ✅ let arr: Int32Array = ...;           // 型別確定
  ✅ let val: i32 = arr.value(0);         // 回傳 i32，不是 Any
  ❌ let arr: Int32Array = StringArray...  // 編譯錯誤！
```

### 3.4 分層解耦（Layered Architecture）

```
你可以只用你需要的層：

場景 A: 只需要記憶體中的列式資料
  → 依賴: arrow-buffer, arrow-schema, arrow-data, arrow-array
  → Cargo.toml: arrow-array = "58"

場景 B: 需要讀寫 Parquet
  → 額外依賴: parquet
  → Cargo.toml: parquet = { version = "58", features = ["arrow"] }

場景 C: 只需要 Schema 定義（例如做元資料管理）
  → 依賴: arrow-schema
  → Cargo.toml: arrow-schema = "58"

場景 D: 全部都要（最簡單）
  → Cargo.toml: arrow = { version = "58", features = ["csv", "json", "ipc"] }
  → arrow 這個 umbrella crate 會幫你 re-export 所有子 crate
```

### 3.5 跨語言互通（Cross-Language）

```
┌──────────────────────────────────────────────────────────────────┐
│                Apache Arrow 跨語言生態系                          │
│                                                                  │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│   │  Rust    │  │  Python  │  │   C++    │  │   Java   │       │
│   │ arrow-rs │  │ PyArrow  │  │  Arrow   │  │  Arrow   │       │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │
│        │             │             │             │               │
│        └──────┬──────┴──────┬──────┘             │               │
│               │             │                    │               │
│               ▼             ▼                    ▼               │
│        ┌─────────────────────────────────────────────────┐      │
│        │         Arrow Columnar Format (規範)             │      │
│        │                                                  │      │
│        │  • 固定的記憶體佈局 (Memory Layout)               │      │
│        │  • 固定的 IPC 格式 (Flatbuffers)                 │      │
│        │  • 固定的型別系統 (Type System)                   │      │
│        └─────────────────────────────────────────────────┘      │
│               │             │                                    │
│               ▼             ▼                                    │
│        ┌────────────┐ ┌────────────┐                            │
│        │  C FFI     │ │  IPC /     │                            │
│        │  介面      │ │  Flight    │                            │
│        │ (同機器)   │ │ (跨機器)   │                            │
│        └────────────┘ └────────────┘                            │
│                                                                  │
│  範例: Python ←→ Rust 零複製互通                                  │
│                                                                  │
│  # Python 端                                                     │
│  import pyarrow as pa                                            │
│  table = pa.table({"x": [1, 2, 3]})                             │
│  # 透過 C FFI 傳給 Rust，不複製記憶體！                           │
│                                                                  │
│  // Rust 端 (arrow-pyarrow crate)                                │
│  let array = ArrayRef::from_pyarrow(py_array)?;                  │
│  // array 直接指向 Python 分配的記憶體                            │
└──────────────────────────────────────────────────────────────────┘
```

---

## 4. 各 Crate 速查表

| Crate | 一句話描述 | 最重要的型別 / 函式 | 類比 |
|-------|-----------|-------------------|------|
| `arrow-schema` | 資料的身分證 | `DataType`, `Field`, `Schema` | 資料庫的 DDL |
| `arrow-buffer` | 記憶體的保險箱 | `Buffer`, `MutableBuffer`, `ScalarBuffer`, `NullBuffer` | `Vec<u8>` 的進化版 |
| `arrow-data` | 資料的骨架 | `ArrayData`, `ArrayDataBuilder` | 底層裸結構 |
| `arrow-array` | 資料的血肉 | `Int32Array`, `StringArray`, `RecordBatch`, `ArrayBuilder` | 帶型別的欄位 |
| `arrow-select` | 挑選與重組資料 | `filter()`, `take()`, `concat()`, `interleave()` | SQL 的 WHERE |
| `arrow-ord` | 排序與比較 | `sort()`, `rank()`, `cmp::gt()`, `cmp::eq()` | SQL 的 ORDER BY |
| `arrow-arith` | 數學運算 | `sum()`, `add()`, `mul()`, `min()`, `max()` | SQL 的 SUM / + |
| `arrow-string` | 文字處理 | `like()`, `contains()`, `substring()`, `length()` | SQL 的 LIKE |
| `arrow-cast` | 型別轉換 | `cast()`, `cast_with_options()`, `pretty_format_batches()` | SQL 的 CAST |
| `arrow-row` | 列式轉行式 | `RowConverter`, `Rows`, `Row` | 排序用中間格式 |
| `arrow-csv` | 讀寫 CSV | `ReaderBuilder`, `Reader`, `Writer` | CSV 橋樑 |
| `arrow-json` | 讀寫 JSON | `ReaderBuilder`, `ArrayWriter`, `LineDelimitedWriter` | JSON 橋樑 |
| `arrow-ipc` | 程序間通訊 | `StreamWriter`, `StreamReader`, `FileWriter`, `FileReader` | 二進位橋樑 |
| `arrow-avro` | 讀取 Avro | `AvroReader` | Avro 橋樑 |
| `parquet` | 讀寫 Parquet | `ArrowWriter`, `ParquetRecordBatchReader`, `WriterProperties` | 列式檔案格式 |
| `arrow-flight` | 網路傳輸 | `FlightClient`, `FlightServiceServer`, `FlightDataEncoder` | Arrow 的 gRPC |

### 快速選擇指南

```
你想做什麼？                              你需要什麼 crate？
─────────────────────────────────────────────────────────────
在記憶體中操作列式資料                     arrow（umbrella）
只讀寫 Parquet 檔案                       parquet + arrow-array + arrow-schema
建立一個查詢引擎                          arrow + parquet + datafusion
寫一個 Python 擴充 (PyO3)                 arrow-array + arrow-pyarrow
只需要型別定義                            arrow-schema
高效能網路資料傳輸                         arrow-flight + arrow-ipc
```

---

## 5. 常見使用場景

### 場景 1: 資料分析 Pipeline

```
┌──────────┐     ┌───────────────────┐     ┌──────────────┐     ┌─────────┐
│  CSV /   │     │   Arrow 記憶體     │     │    計算       │     │ Parquet │
│  JSON    │────►│   RecordBatch     │────►│  filter()    │────►│  歸檔   │
│  (原始)   │     │                   │     │  sort()      │     │         │
└──────────┘     └───────────────────┘     │  sum()       │     └─────────┘
                                           └──────────────┘

使用的 crate: arrow-csv / arrow-json → arrow-array →
              arrow-select + arrow-ord + arrow-arith → parquet
```

### 場景 2: 即時串流處理

```
┌──────────┐     ┌───────────────────┐     ┌──────────────┐     ┌───────────┐
│  Kafka / │     │   Arrow Flight    │     │ 即時計算      │     │ Dashboard │
│  資料源   │────►│   gRPC Stream     │────►│ 視窗聚合      │────►│ 即時展示   │
│          │     │                   │     │ 過濾告警      │     │           │
└──────────┘     └───────────────────┘     └──────────────┘     └───────────┘

使用的 crate: arrow-flight → arrow-ipc → arrow-array →
              arrow-arith + arrow-select → 應用層
```

### 場景 3: 資料湖查詢引擎（DataFusion 的做法）

```
┌─────────────────┐     ┌────────────────┐     ┌──────────────┐
│  Parquet 檔案    │     │  Arrow 記憶體   │     │  查詢結果     │
│  (S3 / HDFS)    │────►│  RecordBatch   │────►│  RecordBatch │
│                 │     │                │     │              │
│  利用 Footer    │     │  只讀需要的     │     │  回傳給       │
│  做述詞下推      │     │  Row Group     │     │  使用者       │
│  (Predicate     │     │  和欄位         │     │              │
│   Pushdown)     │     │                │     │              │
└─────────────────┘     └────────────────┘     └──────────────┘

使用的 crate: parquet (async reader + row group filtering) →
              arrow-array → arrow-select + arrow-ord → 結果

DataFusion 就是在 arrow-rs 之上建立的完整 SQL 查詢引擎。
它使用 arrow-rs 作為記憶體中的資料格式，並利用所有計算 kernel 來執行查詢計畫。
```

### 場景 4: ETL 資料轉換

```
┌──────────┐     ┌────────────────┐     ┌──────────────┐     ┌──────────┐
│  JSON    │     │  Arrow 記憶體   │     │  轉換 / 清洗  │     │ Parquet  │
│  (API    │────►│  RecordBatch   │────►│  cast()      │────►│ (資料湖) │
│   回應)   │     │                │     │  filter()    │     │          │
└──────────┘     └────────────────┘     │  concat()    │     └──────────┘
                                        └──────────────┘

使用的 crate: arrow-json → arrow-array →
              arrow-cast + arrow-select → parquet
```

---

## 6. 與其他專案的關係

### 6.1 DataFusion

```
┌─────────────────────────────────────────────────────────┐
│                      DataFusion                         │
│  ┌───────────────────────────────────────────────────┐  │
│  │  SQL Parser → Logical Plan → Physical Plan        │  │
│  │       → Execution → Result                        │  │
│  └─────────────────────┬─────────────────────────────┘  │
│                        │ 完全建構在                       │
│                        ▼                                 │
│  ┌───────────────────────────────────────────────────┐  │
│  │                   arrow-rs                        │  │
│  │  記憶體格式 + 計算 kernel + I/O                     │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘

DataFusion 是 Apache Arrow 官方的查詢引擎，用 Rust 撰寫。
它就像是 arrow-rs 的「上層建築」：
  - 使用 RecordBatch 作為資料在 operator 之間傳遞的格式
  - 使用 arrow-select::filter 實現 FilterExec
  - 使用 arrow-ord::sort 實現 SortExec
  - 使用 parquet crate 讀寫 Parquet 資料來源
  - 使用 arrow-flight 實現分散式查詢
```

### 6.2 PyArrow

```
Python 生態系                         Rust 生態系
┌──────────────────┐                 ┌──────────────────┐
│  import pyarrow  │   C FFI 橋接    │  use arrow_array  │
│  table = pa...   │ ◄────────────► │  let batch = ...  │
│                  │   零複製傳遞     │                   │
│  pandas / polars │                 │  datafusion       │
│  spark (PySpark) │                 │  delta-rs         │
└──────────────────┘                 └──────────────────┘

arrow-rs 提供 arrow-pyarrow crate，讓 Rust 和 Python 之間
可以透過 Arrow C Data Interface 零複製地傳遞資料。
這使得用 Rust 寫的高效能引擎可以無縫整合進 Python 資料科學工作流。
```

### 6.3 Polars

```
Polars 是用 Rust 寫的高效能 DataFrame 函式庫。
它的底層使用了 Arrow2（一個 Arrow 格式的替代實現），
但近年來也逐步與 arrow-rs 生態系整合。

  - Polars 使用 Arrow 記憶體格式作為基底
  - 可以和 arrow-rs 的 RecordBatch 互轉
  - 共用 Parquet 讀寫能力
```

### 6.4 其他重要整合

```
┌─────────────────────────────────────────────────────────────┐
│  使用 arrow-rs 的知名專案                                     │
│                                                             │
│  • DataFusion  — Apache 官方 SQL 查詢引擎                    │
│  • Ballista    — 分散式查詢引擎（基於 DataFusion）             │
│  • delta-rs    — Delta Lake 的 Rust 實現                     │
│  • lance       — 向量資料庫（基於 Arrow 格式）                 │
│  • Vortex      — 下一代列式檔案格式                           │
│  • Comet       — Apache Spark 的原生向量化執行引擎             │
│  • GlareDB     — 嵌入式分析資料庫                             │
│  • InfluxDB 3  — 時序資料庫（底層使用 Arrow + DataFusion）     │
│  • Restate     — 持久化執行引擎                               │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. 如何開始貢獻

### 7.1 開發環境設置

```bash
# 1. Clone 專案
git clone https://github.com/apache/arrow-rs
cd arrow-rs

# 2. 確認 Rust 版本（專案有 rust-toolchain.toml）
rustup show

# 3. 編譯整個 workspace
cargo build

# 4. 執行測試（可能需要幾分鐘）
cargo test

# 5. 只編譯/測試某個 crate（開發時推薦）
cargo test -p arrow-array
cargo test -p parquet

# 6. 執行 clippy 靜態檢查
cargo clippy --all-targets --all-features

# 7. 格式化程式碼
cargo fmt --all
```

### 7.2 推薦的學習路徑

```
                開始
                 │
                 ▼
         ┌───────────────┐
    ①    │ arrow-schema  │  理解型別系統
         │ DataType      │  → 所有資料型別的定義
         │ Field, Schema │  → 欄位與表格結構
         └───────┬───────┘
                 │
                 ▼
         ┌───────────────┐
    ②    │ arrow-buffer  │  理解記憶體管理
         │ Buffer        │  → 不可變共享緩衝區
         │ MutableBuffer │  → 建構階段的可變緩衝區
         │ NullBuffer    │  → Null bitmap 的表示
         └───────┬───────┘
                 │
                 ▼
         ┌───────────────┐
    ③    │ arrow-array   │  理解資料表示
         │ PrimitiveArray│  → 數值型陣列
         │ StringArray   │  → 字串型陣列
         │ RecordBatch   │  → 表格（一組 Array）
         │ Builder 系列   │  → 如何高效建構 Array
         └───────┬───────┘
                 │
                 ▼
         ┌───────────────┐
    ④    │ arrow-select  │  理解計算 kernel
         │ filter, take  │  → 資料篩選與重排
         │ concat, zip   │  → 資料合併
         └───────┬───────┘
                 │
                 ▼
         ┌───────────────┐
    ⑤    │ parquet       │  理解檔案格式
         │ ArrowWriter   │  → 寫入 Parquet
         │ ArrowReader   │  → 讀取 Parquet
         │ Encoding      │  → 編碼壓縮原理
         └───────────────┘
```

### 7.3 推薦閱讀的源碼檔案

每個 crate 最值得閱讀的核心檔案：

**arrow-schema:**
| 檔案 | 為什麼值得讀 |
|------|-------------|
| `arrow-schema/src/datatype.rs` | DataType enum 的完整定義，Arrow 型別系統的核心 |
| `arrow-schema/src/field.rs` | Field 結構，理解欄位如何攜帶名稱、型別、可空性 |
| `arrow-schema/src/schema.rs` | Schema 結構，理解表格的結構描述 |

**arrow-buffer:**
| 檔案 | 為什麼值得讀 |
|------|-------------|
| `arrow-buffer/src/buffer/immutable.rs` | Buffer 核心實現，理解 Arc 共享與零複製 slice |
| `arrow-buffer/src/buffer/mutable.rs` | MutableBuffer，理解記憶體分配與對齊策略 |
| `arrow-buffer/src/alloc/alignment.rs` | ALIGNMENT 常數定義，理解為什麼要記憶體對齊 |

**arrow-array:**
| 檔案 | 為什麼值得讀 |
|------|-------------|
| `arrow-array/src/array/primitive_array.rs` | PrimitiveArray，最基礎的 Array 型別 |
| `arrow-array/src/array/byte_view_array.rs` | StringViewArray，現代化的字串表示 |
| `arrow-array/src/record_batch.rs` | RecordBatch，理解「表格」的概念 |

**arrow-select:**
| 檔案 | 為什麼值得讀 |
|------|-------------|
| `arrow-select/src/filter.rs` | filter kernel，理解如何高效篩選資料 |
| `arrow-select/src/take.rs` | take kernel，理解索引式資料重排 |
| `arrow-select/src/concat.rs` | concat kernel，理解如何合併多個 Array |

**parquet:**
| 檔案 | 為什麼值得讀 |
|------|-------------|
| `parquet/src/arrow/arrow_writer/mod.rs` | ArrowWriter，理解 Arrow → Parquet 的轉換 |
| `parquet/src/arrow/arrow_reader/mod.rs` | ArrowReader，理解 Parquet → Arrow 的轉換 |
| `parquet/src/encodings/encoding/mod.rs` | 編碼器，理解 Plain / Dictionary / RLE 編碼 |

---

## 8. 最終的完整範例：端到端 Pipeline

以下是一個可以實際編譯運行的完整範例，示範從 CSV 讀取、分析、存 Parquet、
再讀回來的完整流程。

### Cargo.toml

```toml
[package]
name = "arrow-full-pipeline"
version = "0.1.0"
edition = "2021"

[dependencies]
arrow = { version = "58", features = ["csv", "json", "ipc", "prettyprint"] }
arrow-array = "58"
arrow-schema = "58"
arrow-cast = { version = "58", features = ["prettyprint"] }
arrow-select = "58"
arrow-ord = "58"
arrow-arith = "58"
parquet = { version = "58", features = ["arrow"] }
```

### main.rs

```rust
use arrow::array::{
    ArrayRef, Float64Array, Int64Array, RecordBatch, StringArray,
};
use arrow::datatypes::{DataType, Field, Schema};
use arrow_arith::aggregate::{max, min, sum};
use arrow_cast::pretty::pretty_format_batches;
use arrow_ord::cmp::gt;
use arrow_ord::sort::{sort_to_indices, SortOptions};
use arrow_select::filter::filter_record_batch;
use arrow_select::take::take_record_batch;
use parquet::arrow::arrow_reader::ParquetRecordBatchReaderBuilder;
use parquet::arrow::ArrowWriter;
use parquet::basic::Compression;
use parquet::file::properties::WriterProperties;
use std::fs::File;
use std::io::Write;
use std::sync::Arc;

fn main() {
    let mut log = File::create("full_pipeline.log").unwrap();

    // =========================================================
    // 步驟 0: 建立測試用的 CSV 檔案
    // =========================================================
    writeln!(log, "=== 步驟 0: 建立測試 CSV ===").unwrap();
    {
        let mut csv_file = File::create("sales_report.csv").unwrap();
        writeln!(csv_file, "order_id,product,amount,region").unwrap();
        writeln!(csv_file, "1001,Widget A,150.50,North").unwrap();
        writeln!(csv_file, "1002,Widget B,42.00,South").unwrap();
        writeln!(csv_file, "1003,Widget A,200.75,North").unwrap();
        writeln!(csv_file, "1004,Widget C,89.90,East").unwrap();
        writeln!(csv_file, "1005,Widget A,310.25,West").unwrap();
        writeln!(csv_file, "1006,Widget B,55.00,North").unwrap();
        writeln!(csv_file, "1007,Widget C,175.30,South").unwrap();
        writeln!(csv_file, "1008,Widget A,420.00,East").unwrap();
        writeln!(csv_file, "1009,Widget B,33.50,West").unwrap();
        writeln!(csv_file, "1010,Widget C,99.99,North").unwrap();
    }
    writeln!(log, "CSV 檔案已建立: sales_report.csv (10 筆訂單)").unwrap();

    // =========================================================
    // 步驟 1: 讀入 CSV
    // =========================================================
    writeln!(log, "\n=== 步驟 1: 讀入 CSV ===").unwrap();

    let schema = Arc::new(Schema::new(vec![
        Field::new("order_id", DataType::Int64, false),
        Field::new("product", DataType::Utf8, false),
        Field::new("amount", DataType::Float64, false),
        Field::new("region", DataType::Utf8, false),
    ]));
    writeln!(log, "Schema 定義: {:?}", schema).unwrap();

    let csv_file = File::open("sales_report.csv").unwrap();
    let csv_reader = arrow::csv::ReaderBuilder::new(schema.clone())
        .with_header(true)
        .build(csv_file)
        .unwrap();

    let batches: Vec<RecordBatch> = csv_reader.collect::<Result<_, _>>().unwrap();
    let batch = &batches[0];

    writeln!(log, "讀取完成！RecordBatch:").unwrap();
    writeln!(log, "  - 欄位數: {}", batch.num_columns()).unwrap();
    writeln!(log, "  - 列數:   {}", batch.num_rows()).unwrap();
    writeln!(
        log,
        "  - 記憶體使用: {} bytes",
        batch.get_array_memory_size()
    )
    .unwrap();

    writeln!(log, "\n原始資料:").unwrap();
    let formatted = pretty_format_batches(&[batch.clone()]).unwrap();
    writeln!(log, "{}", formatted).unwrap();

    // =========================================================
    // 步驟 2: 篩選 — 只保留 amount > 100 的訂單
    // =========================================================
    writeln!(log, "\n=== 步驟 2: 篩選 amount > 100 ===").unwrap();

    let amount_col = batch.column_by_name("amount").unwrap();
    let threshold = arrow::array::Scalar::new(Float64Array::from(vec![100.0]));
    let predicate = gt(amount_col.as_ref(), &threshold).unwrap();

    writeln!(log, "篩選條件: amount > 100.0").unwrap();
    writeln!(
        log,
        "BooleanArray (哪些列符合): {:?}",
        predicate.values()
    )
    .unwrap();

    let filtered = filter_record_batch(batch, &predicate).unwrap();
    writeln!(log, "篩選後剩餘: {} 筆 (原 {} 筆)", filtered.num_rows(), batch.num_rows()).unwrap();

    let formatted = pretty_format_batches(&[filtered.clone()]).unwrap();
    writeln!(log, "\n篩選後資料:").unwrap();
    writeln!(log, "{}", formatted).unwrap();

    // =========================================================
    // 步驟 3: 排序 — 依 amount 降序
    // =========================================================
    writeln!(log, "\n=== 步驟 3: 排序 (amount 降序) ===").unwrap();

    let amount_filtered = filtered.column_by_name("amount").unwrap();
    let indices = sort_to_indices(
        amount_filtered.as_ref(),
        Some(SortOptions {
            descending: true,
            nulls_first: false,
        }),
        None,
    )
    .unwrap();

    writeln!(log, "排序索引: {:?}", indices.values()).unwrap();

    let sorted = take_record_batch(&filtered, &indices).unwrap();
    let formatted = pretty_format_batches(&[sorted.clone()]).unwrap();
    writeln!(log, "\n排序後資料:").unwrap();
    writeln!(log, "{}", formatted).unwrap();

    // =========================================================
    // 步驟 4: 聚合分析
    // =========================================================
    writeln!(log, "\n=== 步驟 4: 聚合分析 ===").unwrap();

    let amount_sorted: &Float64Array = sorted
        .column_by_name("amount")
        .unwrap()
        .as_any()
        .downcast_ref()
        .unwrap();

    let total: f64 = sum(amount_sorted).unwrap_or(0.0);
    let max_val: f64 = max(amount_sorted).unwrap_or(0.0);
    let min_val: f64 = min(amount_sorted).unwrap_or(0.0);
    let count = amount_sorted.len();
    let avg = total / count as f64;

    writeln!(log, "聚合結果:").unwrap();
    writeln!(log, "  - 總金額 (SUM):  {:.2}", total).unwrap();
    writeln!(log, "  - 最大值 (MAX):  {:.2}", max_val).unwrap();
    writeln!(log, "  - 最小值 (MIN):  {:.2}", min_val).unwrap();
    writeln!(log, "  - 筆數 (COUNT): {}", count).unwrap();
    writeln!(log, "  - 平均值 (AVG):  {:.2}", avg).unwrap();

    // =========================================================
    // 步驟 5: 寫入 Parquet
    // =========================================================
    writeln!(log, "\n=== 步驟 5: 寫入 Parquet ===").unwrap();

    let parquet_path = "sales_archive.parquet";
    let parquet_file = File::create(parquet_path).unwrap();
    let props = WriterProperties::builder()
        .set_compression(Compression::SNAPPY)
        .build();

    let mut writer =
        ArrowWriter::try_new(parquet_file, sorted.schema(), Some(props)).unwrap();
    writer.write(&sorted).unwrap();
    let file_metadata = writer.close().unwrap();

    writeln!(log, "Parquet 檔案寫入完成: {}", parquet_path).unwrap();
    writeln!(
        log,
        "  - Row Groups: {}",
        file_metadata.row_groups.len()
    )
    .unwrap();
    writeln!(
        log,
        "  - 總列數: {}",
        file_metadata
            .row_groups
            .iter()
            .map(|rg| rg.num_rows)
            .sum::<i64>()
    )
    .unwrap();

    // =========================================================
    // 步驟 6: 從 Parquet 讀回來
    // =========================================================
    writeln!(log, "\n=== 步驟 6: 從 Parquet 讀回 ===").unwrap();

    let parquet_file = File::open(parquet_path).unwrap();
    let reader = ParquetRecordBatchReaderBuilder::try_new(parquet_file)
        .unwrap()
        .build()
        .unwrap();

    let read_batches: Vec<RecordBatch> = reader.collect::<Result<_, _>>().unwrap();
    let read_batch = &read_batches[0];

    writeln!(log, "從 Parquet 讀回: {} 筆資料", read_batch.num_rows()).unwrap();

    let formatted = pretty_format_batches(&read_batches).unwrap();
    writeln!(log, "\n從 Parquet 讀回的資料:").unwrap();
    writeln!(log, "{}", formatted).unwrap();

    // =========================================================
    // 步驟 7: 驗證資料一致性
    // =========================================================
    writeln!(log, "\n=== 步驟 7: 驗證一致性 ===").unwrap();

    let original_amount: &Float64Array = sorted
        .column_by_name("amount")
        .unwrap()
        .as_any()
        .downcast_ref()
        .unwrap();
    let read_amount: &Float64Array = read_batch
        .column_by_name("amount")
        .unwrap()
        .as_any()
        .downcast_ref()
        .unwrap();

    let match_ok = original_amount == read_amount;
    writeln!(
        log,
        "寫入前後 amount 欄位一致: {}",
        if match_ok { "PASS" } else { "FAIL" }
    )
    .unwrap();

    // =========================================================
    // 總結
    // =========================================================
    writeln!(log, "\n========== 完整 Pipeline 總結 ==========").unwrap();
    writeln!(log, "").unwrap();
    writeln!(log, "  CSV (磁碟)").unwrap();
    writeln!(log, "    | arrow-csv::Reader").unwrap();
    writeln!(log, "    v").unwrap();
    writeln!(log, "  RecordBatch (記憶體, 列式)").unwrap();
    writeln!(log, "    | arrow-select::filter()").unwrap();
    writeln!(log, "    v").unwrap();
    writeln!(log, "  RecordBatch (已篩選)").unwrap();
    writeln!(log, "    | arrow-ord::sort()").unwrap();
    writeln!(log, "    v").unwrap();
    writeln!(log, "  RecordBatch (已排序)").unwrap();
    writeln!(log, "    | arrow-arith::sum()").unwrap();
    writeln!(log, "    v").unwrap();
    writeln!(log, "  聚合結果: total={:.2}", total).unwrap();
    writeln!(log, "    | parquet::ArrowWriter").unwrap();
    writeln!(log, "    v").unwrap();
    writeln!(log, "  Parquet 檔案 (磁碟, 壓縮)").unwrap();
    writeln!(log, "    | parquet::ParquetRecordBatchReader").unwrap();
    writeln!(log, "    v").unwrap();
    writeln!(log, "  RecordBatch (從 Parquet 讀回, 驗證通過)").unwrap();
    writeln!(log, "").unwrap();
    writeln!(log, "Pipeline 完成！").unwrap();

    println!("Pipeline 執行完成！詳細 log 請見 full_pipeline.log");
}
```

### 執行方式

```bash
# 建立專案
mkdir arrow-full-pipeline && cd arrow-full-pipeline
# (將上述 Cargo.toml 和 src/main.rs 放好)
cargo run

# 查看結果
cat full_pipeline.log
```

### 預期輸出（full_pipeline.log 節錄）

```
=== 步驟 1: 讀入 CSV ===
讀取完成！RecordBatch:
  - 欄位數: 4
  - 列數:   10
  - 記憶體使用: ... bytes

原始資料:
+----------+-----------+--------+--------+
| order_id | product   | amount | region |
+----------+-----------+--------+--------+
| 1001     | Widget A  | 150.5  | North  |
| 1002     | Widget B  | 42.0   | South  |
| 1003     | Widget A  | 200.75 | North  |
| ...      | ...       | ...    | ...    |
+----------+-----------+--------+--------+

=== 步驟 2: 篩選 amount > 100 ===
篩選後剩餘: 5 筆 (原 10 筆)

=== 步驟 4: 聚合分析 ===
聚合結果:
  - 總金額 (SUM):  1256.80
  - 最大值 (MAX):  420.00
  - 最小值 (MIN):  150.50
  - 筆數 (COUNT): 5
  - 平均值 (AVG):  251.36

=== 步驟 7: 驗證一致性 ===
寫入前後 amount 欄位一致: PASS
```

---

## 9. 結語

恭喜你讀完了整個 arrow-rs 系列！讓我們回顧一下你學到了什麼：

```
┌────────────────────────────────────────────────────────────────┐
│                   你的學習旅程                                   │
│                                                                │
│  第一篇: arrow-schema                                          │
│  ✅ 理解了 DataType, Field, Schema                              │
│  ✅ 知道 Arrow 的型別系統如何運作                                │
│                                                                │
│  第二篇: arrow-buffer                                          │
│  ✅ 理解了記憶體對齊、ALIGNMENT、Buffer 的零複製                  │
│  ✅ 知道為什麼 Arrow 能這麼快                                    │
│                                                                │
│  第三篇: arrow-array                                           │
│  ✅ 理解了 Array、Builder、RecordBatch                          │
│  ✅ 知道資料在記憶體中長什麼樣子                                  │
│                                                                │
│  第四篇: parquet                                               │
│  ✅ 理解了 Parquet 檔案格式                                     │
│  ✅ 知道列式編碼和壓縮如何讓檔案變小                              │
│                                                                │
│  第五篇: 總結 (你正在這裡！)                                     │
│  ✅ 看到了全景架構圖                                             │
│  ✅ 走完了資料的完整旅程                                         │
│  ✅ 理解了五大核心設計原則                                       │
│  ✅ 知道了各 crate 的用途和關係                                  │
│  ✅ 跑過了端到端的完整範例                                       │
└────────────────────────────────────────────────────────────────┘
```

### 下一步可以做什麼？

1. **動手跑範例**：先把本篇的完整範例跑起來，親手感受整個流程。

2. **閱讀 examples/ 目錄**：arrow-rs 的 `arrow/examples/` 目錄下有很多精簡的範例程式，包括：
   - `read_csv.rs` — CSV 讀取範例
   - `builders.rs` — Builder 模式的使用
   - `dynamic_types.rs` — 動態型別操作
   - `zero_copy_ipc.rs` — IPC 零複製範例

3. **讀源碼**：有了全景認知之後，可以從第 7.3 節推薦的檔案清單開始深入。讀源碼時的建議：
   - 先看公開 API（`pub fn`、`pub struct`）
   - 再看重要的 `impl` 區塊
   - 最後看內部的私有函式

4. **嘗試貢獻**：在 GitHub Issues 上找標記為 `good first issue` 的議題，通常是文件改進、小型 bug 修復，或是增加測試案例。

5. **探索 DataFusion**：如果你對查詢引擎感興趣，DataFusion 是接下來最好的學習目標。它完美展示了 arrow-rs 在真實查詢引擎中的應用。

### 最後的話

Apache Arrow 是現代資料基礎設施的基石之一。它不只是一個函式庫，更是一個跨語言、
跨系統的資料交換標準。當你理解了 arrow-rs，你就理解了這個標準在 Rust 生態系中
最高品質的實現。

從 Buffer 的 64 位元組對齊，到 Schema 的型別安全，到 RecordBatch 的列式佈局，
到 Parquet 的高效壓縮，到 Flight 的網路傳輸——每一層都經過精心設計，每一層
都為了同一個目標：**讓資料在現代硬體上跑得盡可能快**。

現在，你已經有了完整的地圖。去探索吧！

```
    ╔═══════════════════════════════════════════════════╗
    ║                                                   ║
    ║   "The best way to understand code is to         ║
    ║    read it, run it, break it, and fix it."       ║
    ║                                                   ║
    ║   祝你在 arrow-rs 的源碼世界中探索愉快！            ║
    ║                                                   ║
    ╚═══════════════════════════════════════════════════╝
```
