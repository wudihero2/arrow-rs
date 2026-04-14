# Arrow-rs 專案總覽：每個資料夾在幹嘛？

> 這是 arrow-rs 學習系列的第一篇。目標是讓你從「完全看不懂這個 repo」到「知道每個資料夾的用途，以及它們之間的關係」。

---

## 1. Apache Arrow 是什麼？（用白話文解釋）

### 1.1 先從「資料怎麼存」說起

想像你有一張 Excel 表格，裡面記錄了公司全體員工的資料：

| 員工編號 | 姓名   | 年齡 | 薪水   |
|----------|--------|------|--------|
| 001      | 小明   | 28   | 50000  |
| 002      | 小華   | 32   | 62000  |
| 003      | 小美   | 25   | 45000  |

電腦要把這張表格存進記憶體裡，有兩種主要的排列方式：

#### 行式儲存（Row-oriented）

就像你平常讀 Excel 的方式——一列一列地讀：

```
記憶體中的排列：
[001, 小明, 28, 50000] [002, 小華, 32, 62000] [003, 小美, 25, 45000]
 ^^^^^^^^第一列^^^^^^^^  ^^^^^^^^第二列^^^^^^^^  ^^^^^^^^第三列^^^^^^^^
```

好處：要讀取「小明的所有資料」很快，因為它們排在一起。
壞處：要計算「全公司的平均薪水」很慢，因為薪水散落在記憶體各處，CPU 快取會一直失效（cache miss）。

#### 列式儲存（Column-oriented）—— 這就是 Arrow 的方式

把同一欄的資料排在一起：

```
記憶體中的排列：
[001, 002, 003]          ← 員工編號欄（全部排在一起）
[小明, 小華, 小美]        ← 姓名欄（全部排在一起）
[28, 32, 25]             ← 年齡欄（全部排在一起）
[50000, 62000, 45000]    ← 薪水欄（全部排在一起）
```

好處：要計算「全公司的平均薪水」超快！因為所有薪水連在一起，CPU 可以一次讀一大塊。
壞處：要取出「小明的所有資料」要從四個不同地方各取一個值。

在大數據分析的場景下（例如「計算上個月所有訂單的總金額」），我們幾乎總是在對**某幾欄**做運算，而不是取出某一列的所有欄位。所以列式儲存在分析場景下效能遠勝行式儲存。

### 1.2 那 Arrow 到底解決了什麼問題？

在 Arrow 出現之前，每個大數據工具（Spark、Pandas、Flink、DuckDB 等）都有自己的記憶體格式。當資料要從 A 工具傳到 B 工具時，必須：

1. A 把資料從自己的格式**序列化**（serialize）成中間格式
2. 透過網路或檔案傳送
3. B 把中間格式**反序列化**（deserialize）成自己的格式

這個過程很慢，而且浪費記憶體。

**Apache Arrow 定義了一套統一的列式記憶體格式**，所有工具只要都用 Arrow 格式，就可以：

- **零複製（Zero-Copy）**：A 和 B 直接共享同一塊記憶體，不需要序列化/反序列化
- **跨語言（Cross-Language）**：Python、Rust、Java、C++ 等語言的 Arrow 實作可以互相讀取對方的記憶體
- **高效率（High Performance）**：格式經過精心設計，對 CPU 快取友善、支援 SIMD 向量化運算

### 1.3 Arrow 在大數據生態系中的角色

你可以把 Arrow 想成是**大數據世界的 USB 標準**——它不是某個特定的工具，而是一個讓所有工具能互通的「共同語言」：

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│  Spark  │     │ Pandas  │     │ DuckDB  │
└────┬────┘     └────┬────┘     └────┬────┘
     │               │               │
     ▼               ▼               ▼
┌──────────────────────────────────────────┐
│        Apache Arrow（統一記憶體格式）       │
└──────────────────────────────────────────┘
     ▲               ▲               ▲
     │               │               │
┌────┴────┐     ┌────┴────┐     ┌────┴────┐
│ Parquet │     │   CSV   │     │  JSON   │
│  (磁碟) │     │  (磁碟) │     │  (磁碟) │
└─────────┘     └─────────┘     └─────────┘
```

而 **arrow-rs** 就是 Arrow 的 **Rust 語言實作**。它是整個 Apache Arrow 專案的一部分，用 Rust 寫成，提供高效能且記憶體安全的 Arrow 功能。

---

## 2. arrow-rs 專案結構一覽

打開這個 repo，你會看到一大堆資料夾。別慌，它們是有層次的。以下按照「由底層到高層」的順序來介紹：

### 第一層：基礎設施（地基）

這一層定義了最基本的「資料長什麼樣」和「記憶體怎麼管」。所有上層的 crate 都依賴它們。

| crate 名稱 | 資料夾路徑 | 用途 |
|------------|-----------|------|
| `arrow-schema` | `arrow-schema/` | 定義資料型別系統：DataType（資料型別）、Field（欄位）、Schema（表格結構） |
| `arrow-buffer` | `arrow-buffer/` | 管理底層記憶體：Buffer（不可變緩衝區）、MutableBuffer（可變緩衝區）、ScalarBuffer（帶型別的緩衝區）、NullBuffer（空值位圖）、OffsetBuffer（偏移量緩衝區） |

**`arrow-schema`** 的核心定義在：

- `arrow-schema/src/datatype.rs:96` — `DataType` 列舉（enum），定義了 Arrow 支援的所有資料型別（Int32、Float64、Utf8、List、Struct 等等）
- `arrow-schema/src/field.rs:49` — `Field` 結構體（struct），描述一個欄位的名稱、型別、是否可為 null
- `arrow-schema/src/schema.rs:187` — `Schema` 結構體，描述一整張表的結構（由多個 Field 組成）

**`arrow-buffer`** 的核心定義在：

- `arrow-buffer/src/buffer/immutable.rs:71` — `Buffer` 結構體，一塊不可變的、可跨執行緒共享的連續記憶體
- `arrow-buffer/src/buffer/mutable.rs` — `MutableBuffer`，可以修改內容的緩衝區
- `arrow-buffer/src/buffer/scalar.rs:26` — `ScalarBuffer<T>`，帶有型別資訊的緩衝區（類似 `Arc<Vec<T>>`，但支援零複製切片）
- `arrow-buffer/src/buffer/null.rs:34` — `NullBuffer`，用位元圖（bitmap）記錄哪些值是 null
- `arrow-buffer/src/buffer/offset.rs:58` — `OffsetBuffer<O>`，儲存變長資料（如字串）的偏移量

---

### 第二層：資料表示（骨架）

這一層用第一層的零件組裝出「陣列」——也就是表格中的一欄資料。

| crate 名稱 | 資料夾路徑 | 用途 |
|------------|-----------|------|
| `arrow-data` | `arrow-data/` | 低階陣列資料結構 `ArrayData`，用「無型別」的方式儲存任意 Arrow 陣列的底層資料 |
| `arrow-array` | `arrow-array/` | 高階具型別陣列，如 `Int32Array`、`StringArray`、`BooleanArray`、`ListArray`，以及 `RecordBatch`（一整張表格） |

**`arrow-data`** 的核心：

- `arrow-data/src/data.rs` — `ArrayData` 結構體，是所有陣列的底層表示。它包含 DataType、Buffer 們、NullBuffer、以及子陣列（用於巢狀型別）。你可以把它想成「還沒有貼上型別標籤的原始陣列」。

**`arrow-array`** 的核心：

- `arrow-array/src/array/` — 各種具體型別的陣列實作。例如：
  - `arrow-array/src/array/primitive_array.rs` — `PrimitiveArray<T>`（Int32Array、Float64Array 等都是它的特化版本）
  - `arrow-array/src/array/string_array.rs` — `StringArray`（字串陣列）
  - `arrow-array/src/array/boolean_array.rs` — `BooleanArray`
  - `arrow-array/src/array/list_array.rs` — `ListArray`（清單／巢狀陣列）
  - `arrow-array/src/array/struct_array.rs` — `StructArray`（結構體陣列）
- `arrow-array/src/record_batch.rs:224` — `RecordBatch` 結構體，代表一張表格。由一個 Schema 加上多個 Array 組成。

---

### 第三層：計算核心（肌肉）

這一層提供各種對陣列的運算功能。

| crate 名稱 | 資料夾路徑 | 用途 |
|------------|-----------|------|
| `arrow-select` | `arrow-select/` | 選取操作：`take`（按索引取值）、`filter`（按條件篩選）、`concat`（合併陣列）、`interleave`（交錯合併）、`zip`（拉鏈合併） |
| `arrow-ord` | `arrow-ord/` | 排序與比較：`sort`（排序）、`rank`（排名）、`partition`（分區）、`cmp`（比較） |
| `arrow-string` | `arrow-string/` | 字串操作：`like`（模糊比對，類似 SQL 的 LIKE）、`regexp`（正規表示式）、`substring`（子字串擷取）、`length`（字串長度） |
| `arrow-row` | `arrow-row/` | 把列式資料轉成可逐行比較的行格式，常用於多欄排序 |
| `arrow-arith` | `arrow-arith/` | 算術與聚合：`arithmetic`（加減乘除）、`aggregate`（sum、min、max）、`boolean`（AND、OR、NOT）、`bitwise`（位元運算）、`temporal`（時間運算） |
| `arrow-cast` | `arrow-cast/` | 型別轉換：`cast`（例如把 Int32 轉成 Float64）、`parse`（把字串解析成數值）、`display`（把陣列轉成可讀字串）、`pretty`（漂亮列印表格） |

---

### 第四層：格式支援（嘴巴——負責吃進/吐出資料）

這一層負責從各種檔案格式讀取資料（轉成 Arrow 格式），或是把 Arrow 格式的資料寫出到檔案。

| crate 名稱 | 資料夾路徑 | 用途 |
|------------|-----------|------|
| `arrow-csv` | `arrow-csv/` | CSV 檔案的讀取與寫入 |
| `arrow-json` | `arrow-json/` | JSON 檔案的讀取與寫入 |
| `arrow-ipc` | `arrow-ipc/` | Arrow IPC（Inter-Process Communication）格式，用於跨程序或跨機器傳輸 Arrow 資料。支援 streaming 和 file 兩種模式 |
| `arrow-avro` | `arrow-avro/` | Apache Avro 格式的讀取支援 |

---

### 第五層：高階服務（對外溝通）

這一層提供更完整的檔案格式支援和網路通訊協議。

| crate 名稱 | 資料夾路徑 | 用途 |
|------------|-----------|------|
| `parquet` | `parquet/` | Apache Parquet 檔案格式的完整讀寫支援。Parquet 是大數據生態系中最常用的列式儲存檔案格式，支援壓縮、欄位裁剪、述詞下推等進階功能 |
| `arrow-flight` | `arrow-flight/` | Arrow Flight 協議——基於 gRPC 的高效能資料傳輸協議，用於在網路上傳輸大量 Arrow 資料 |

---

### 聚合器（大門口）

| crate 名稱 | 資料夾路徑 | 用途 |
|------------|-----------|------|
| `arrow` | `arrow/` | 統一入口 crate。它本身幾乎不包含程式碼，只是 re-export 上面所有核心 crate 的功能。**大多數使用者只需要 `use arrow` 就好** |

看一下 `arrow/Cargo.toml:41-55`，你會發現它的 dependencies 就是把上面的 crate 全部列出來：

```toml
[dependencies]
arrow-arith = { workspace = true }
arrow-array = { workspace = true }
arrow-buffer = { workspace = true }
arrow-cast = { workspace = true }
arrow-csv = { workspace = true, optional = true }
arrow-data = { workspace = true }
arrow-ipc = { workspace = true, optional = true }
arrow-json = { workspace = true, optional = true }
arrow-ord = { workspace = true }
arrow-row = { workspace = true }
arrow-schema = { workspace = true }
arrow-select = { workspace = true }
arrow-string = { workspace = true }
```

---

### 其他輔助資料夾

你在 repo 裡還會看到一些輔助性質的資料夾，它們不是核心功能，但值得知道：

| 資料夾 | 用途 |
|--------|------|
| `parquet_derive/` | Parquet 的 derive 巨集，讓你可以用 `#[derive(ParquetRecordWriter)]` 自動生成讀寫程式碼 |
| `parquet-variant/` | Parquet Variant 型別支援（半結構化資料） |
| `parquet-variant-compute/` | Variant 型別的計算操作 |
| `parquet-variant-json/` | Variant 型別與 JSON 的互轉 |
| `parquet-geospatial/` | Parquet 地理空間資料支援 |
| `arrow-pyarrow/` | 與 Python PyArrow 的互通橋接 |
| `arrow-integration-testing/` | 跨語言整合測試工具 |
| `testing/` | 測試用的資料檔案 |
| `format/` | Arrow 格式規範的 FlatBuffers 定義檔 |

---

## 3. 依賴關係圖

以下用 ASCII art 畫出主要 crate 之間的依賴關係。箭頭方向表示「依賴」——A → B 表示 A 依賴 B：

```
                          ┌─────────────────────────────────────────────────┐
                          │              arrow （聚合器 crate）              │
                          │    re-export 所有核心功能，使用者的統一入口       │
                          └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬──────────┘
                             │  │  │  │  │  │  │  │  │  │  │  │
         ┌───────────────────┘  │  │  │  │  │  │  │  │  │  │  └──────────────────┐
         │        ┌─────────────┘  │  │  │  │  │  │  │  │  └──────────────┐      │
         ▼        ▼                ▼  ▼  ▼  ▼  ▼  ▼  ▼  ▼                ▼      ▼
    ┌─────────┬─────────┬──────────┬─────────┬──────────┬──────────┬─────────┬────────┐
    │ arrow-  │ arrow-  │ arrow-   │ arrow-  │ arrow-   │ arrow-   │ arrow-  │ arrow- │
    │  csv    │  json   │  ipc     │  cast   │ string   │  arith   │  ord    │  row   │
    │ 第四層  │ 第四層  │ 第四層   │ 第三層  │ 第三層   │ 第三層   │ 第三層  │ 第三層 │
    └────┬────┴────┬────┴────┬─────┴────┬────┴────┬─────┴────┬─────┴────┬────┴────┬───┘
         │         │         │          │         │          │          │         │
         └─────────┴─────────┴─────┬────┴─────────┴──────────┴──────────┴─────────┘
                                   │
                              ┌────┴─────────────────┐
                              ▼                      ▼
                      ┌──────────────┐       ┌──────────────┐
                      │ arrow-select │       │ arrow-array  │
                      │   第三層     │       │   第二層     │
                      └──────┬───────┘       └──────┬───────┘
                             │                      │
                             └──────────┬───────────┘
                                        │
                                   ┌────┴────┐
                                   ▼         ▼
                           ┌────────────┐ ┌────────────┐
                           │ arrow-data │ │arrow-schema│
                           │   第二層   │ │   第一層   │
                           └─────┬──────┘ └──────┬─────┘
                                 │               │
                                 ▼               │
                           ┌────────────┐        │
                           │arrow-buffer│◄───────┘
                           │   第一層   │
                           └────────────┘

  ╔══════════════════════════════════════════════════════════╗
  ║  獨立的高階服務（使用上面的 crate 作為基礎）            ║
  ║                                                          ║
  ║   ┌──────────────┐        ┌──────────────────┐          ║
  ║   │   parquet    │        │   arrow-flight   │          ║
  ║   │  Parquet     │        │  gRPC 資料傳輸   │          ║
  ║   │  檔案讀寫    │        │  協議             │          ║
  ║   └──────┬───────┘        └────────┬─────────┘          ║
  ║          │                         │                     ║
  ║          └──────────┬──────────────┘                     ║
  ║                     │                                    ║
  ║                     ▼                                    ║
  ║          arrow-array, arrow-schema, arrow-buffer ...     ║
  ╚══════════════════════════════════════════════════════════╝
```

**簡化版的依賴方向：**

```
arrow-schema + arrow-buffer        （第一層：地基）
        │
        ▼
arrow-data + arrow-array           （第二層：骨架）
        │
        ▼
arrow-select / arrow-ord / ...     （第三層：肌肉）
        │
        ▼
arrow-csv / arrow-json / ...       （第四層：嘴巴）
        │
        ▼
parquet / arrow-flight             （第五層：對外溝通）
        │
        ▼
arrow                              （聚合器：大門口）
```

---

## 4. 最重要的幾個概念（白話文預覽）

在深入程式碼之前，先建立幾個核心概念的直覺。

### 4.1 DataType —— 欄位的身分證

`DataType` 就像是每個欄位的「身分證」，告訴程式這欄資料的格式是什麼。

```
源碼位置：arrow-schema/src/datatype.rs:96
```

```rust
// 這是 DataType 的定義（簡化版）
pub enum DataType {
    Null,           // 空值型別
    Boolean,        // 布林值（true / false）
    Int8,           // 8 位元整數（-128 到 127）
    Int16,          // 16 位元整數
    Int32,          // 32 位元整數（最常用的整數型別）
    Int64,          // 64 位元整數
    Float32,        // 32 位元浮點數
    Float64,        // 64 位元浮點數（最常用的浮點型別）
    Utf8,           // UTF-8 字串
    Binary,         // 二進位資料
    List(FieldRef), // 清單型別（巢狀，像是 Vec<Vec<i32>>）
    Struct(Fields), // 結構體型別（巢狀，像是一張子表格）
    // ... 還有很多其他型別
}
```

你可以把它想成：「這一欄是整數？字串？還是浮點數？」的宣告。

### 4.2 Buffer —— 一塊連續的記憶體空間

`Buffer` 是 Arrow 的記憶體基礎。它就是一塊連續的位元組（bytes），跟 `Vec<u8>` 很像，但有幾個關鍵差異：

```
源碼位置：arrow-buffer/src/buffer/immutable.rs:71
```

- **不可變**：一旦建立就不能修改內容（要修改請用 `MutableBuffer`）
- **引用計數**：可以被多個地方同時持有（用 `Arc` 實作），不會重複複製
- **零複製切片**：切出一個子區間不需要複製記憶體，只是調整指標和長度

```rust
pub struct Buffer {
    data: Arc<Bytes>,   // 底層的位元組資料（用 Arc 做引用計數）
    ptr: *const u8,     // 指向有效資料的起始位置
    length: usize,      // 有效資料的長度
}
```

白話文：Buffer 就像圖書館裡的一本書——很多人可以同時翻閱（共享），但沒有人可以在上面塗改（不可變）。你也可以說「我只要看第 3 頁到第 7 頁」（切片），不需要把那幾頁影印出來。

### 4.3 Array —— 一整欄的資料

`Array` 代表表格中的「一欄」資料。不同的 DataType 對應不同的 Array 實作：

```
源碼位置：arrow-array/src/array/ 目錄下的各個檔案
```

| DataType | 對應的 Array 型別 | 白話文 |
|----------|-------------------|--------|
| `Int32` | `Int32Array` | 一欄整數 |
| `Float64` | `Float64Array` | 一欄浮點數 |
| `Utf8` | `StringArray` | 一欄字串 |
| `Boolean` | `BooleanArray` | 一欄布林值 |
| `List(Int32)` | `ListArray` | 一欄清單（每個值本身是一個整數陣列） |

每個 Array 內部都包含：
1. **一個（或多個）Buffer**：儲存實際的資料值
2. **一個 NullBuffer**（可選）：用位元圖記錄哪些位置是 null

舉例來說，`Int32Array` 的值 `[1, null, 3]` 在記憶體中長這樣：

```
值的 Buffer:     [1, 0, 3]       ← 0 只是佔位符，因為那個位置是 null
NullBuffer:      [1, 0, 1]       ← 1 表示有值，0 表示是 null
                  ^  ^  ^
                  │  │  │
                  │  │  └── 第 2 個元素：有值（3）
                  │  └───── 第 1 個元素：是 null
                  └──────── 第 0 個元素：有值（1）
```

### 4.4 RecordBatch —— 一整張表格

`RecordBatch` 就是一張表格。它由一個 `Schema`（描述結構）和多個 `Array`（每欄的資料）組成。

```
源碼位置：arrow-array/src/record_batch.rs:224
```

```rust
pub struct RecordBatch {
    schema: SchemaRef,           // 表格的結構定義（有哪些欄、每欄是什麼型別）
    columns: Vec<Arc<dyn Array>>,// 每一欄的資料
    row_count: usize,            // 有幾列資料
}
```

白話文：RecordBatch 就是一張完整的表格。Schema 告訴你「這張表有幾欄、每欄叫什麼名字、是什麼型別」，而 columns 裡的每個 Array 就是「那一欄的實際資料」。

```
RecordBatch 的結構（以前面的員工資料為例）：

Schema: [("員工編號", Utf8), ("姓名", Utf8), ("年齡", Int32), ("薪水", Int32)]

columns[0] (StringArray): ["001", "002", "003"]
columns[1] (StringArray): ["小明", "小華", "小美"]
columns[2] (Int32Array):  [28, 32, 25]
columns[3] (Int32Array):  [50000, 62000, 45000]
```

### 4.5 Schema —— 表格的設計圖

`Schema` 描述了表格的結構，就像建築藍圖一樣。

```
源碼位置：arrow-schema/src/schema.rs:187
```

```rust
pub struct Schema {
    pub fields: Fields,                      // 欄位清單（一個有序的 Field 集合）
    pub metadata: HashMap<String, String>,   // 額外的元資料（鍵值對）
}
```

它由多個 `Field` 組成，每個 `Field`（定義在 `arrow-schema/src/field.rs:49`）描述一個欄位：

```rust
pub struct Field {
    name: String,                           // 欄位名稱（例如 "年齡"）
    data_type: DataType,                    // 欄位型別（例如 Int32）
    nullable: bool,                         // 這欄能不能有 null 值
    metadata: HashMap<String, String>,      // 額外的元資料
}
```

白話文：Schema 就是一張「表格設計圖」，告訴你：「第一欄叫做 name，型別是字串，不可以是 null；第二欄叫做 age，型別是整數，可以是 null。」

### 五個概念的關係

把以上概念串起來：

```
Schema（設計圖）
  │
  ├── Field("name", Utf8, nullable=false)
  ├── Field("age", Int32, nullable=true)
  └── Field("salary", Float64, nullable=false)

RecordBatch（表格）= Schema + 多個 Array
  │
  ├── StringArray:  ["Alice", "Bob", "Carol"]      ← 由 Buffer + NullBuffer 組成
  ├── Int32Array:   [30, null, 25]                  ← 由 Buffer + NullBuffer 組成
  └── Float64Array: [75000.0, 82000.0, 65000.0]    ← 由 Buffer + NullBuffer 組成
```

---

## 5. 如何用 log 來觀察專案結構

學一個新框架最好的方法，就是寫點程式碼、把東西印出來看看。以下我們建立一個小型 Rust 程式，來實際體驗 Arrow 的核心型別。

### 5.1 建立專案

先在任意位置建立一個新的 Rust 專案：

```bash
cargo new arrow-explorer
cd arrow-explorer
```

在 `Cargo.toml` 中加入 arrow 依賴：

```toml
[dependencies]
arrow = "55"
```

> 請根據 arrow-rs 最新版本調整版號。

### 5.2 完整範例程式

把以下程式碼寫入 `src/main.rs`：

```rust
use std::fs::File;
use std::io::Write;
use std::sync::Arc;

// 引入 Arrow 的核心型別
// 因為 `arrow` crate 是聚合器，所以一個 `use arrow` 就能取得所有核心功能
use arrow::array::{
    Array, Float64Array, Int32Array, StringArray, ArrayRef,
};
use arrow::buffer::Buffer;
use arrow::datatypes::{DataType, Field, Schema};
use arrow::record_batch::RecordBatch;

fn main() {
    // 建立一個 log 檔案，把觀察結果寫進去
    let mut log = File::create("arrow_explore.log").unwrap();

    // ========================================
    // 第一步：觀察 DataType（資料型別）
    // ========================================
    writeln!(log, "=== DataType 觀察 ===").unwrap();

    // DataType 是一個 enum，列舉了所有 Arrow 支援的型別
    let int_type = DataType::Int32;
    let float_type = DataType::Float64;
    let string_type = DataType::Utf8;

    writeln!(log, "整數型別: {:?}", int_type).unwrap();
    writeln!(log, "浮點型別: {:?}", float_type).unwrap();
    writeln!(log, "字串型別: {:?}", string_type).unwrap();

    // 巢狀型別：一個包含 Int32 元素的清單
    let list_type = DataType::new_list(DataType::Int32, true);
    writeln!(log, "清單型別: {:?}", list_type).unwrap();
    writeln!(log).unwrap();

    // ========================================
    // 第二步：觀察 Field 和 Schema
    // ========================================
    writeln!(log, "=== Schema 觀察 ===").unwrap();

    // 建立三個 Field（欄位定義）
    // Field::new(欄位名稱, 資料型別, 是否可為null)
    let field_name = Field::new("name", DataType::Utf8, false);       // 姓名欄，不可為 null
    let field_age = Field::new("age", DataType::Int32, true);         // 年齡欄，可為 null
    let field_salary = Field::new("salary", DataType::Float64, false); // 薪水欄，不可為 null

    writeln!(log, "欄位 name: {:?}", field_name).unwrap();
    writeln!(log, "欄位 age:  {:?}", field_age).unwrap();
    writeln!(log, "欄位 salary: {:?}", field_salary).unwrap();

    // 用三個 Field 組成一個 Schema（表格設計圖）
    let schema = Schema::new(vec![field_name, field_age, field_salary]);
    writeln!(log, "完整 Schema: {:?}", schema).unwrap();
    writeln!(log, "Schema 有 {} 個欄位", schema.fields().len()).unwrap();

    // 印出每個欄位的詳細資訊
    for (i, field) in schema.fields().iter().enumerate() {
        writeln!(
            log,
            "  欄位 {}: 名稱={}, 型別={:?}, 可為null={}",
            i,
            field.name(),
            field.data_type(),
            field.is_nullable()
        )
        .unwrap();
    }
    writeln!(log).unwrap();

    // ========================================
    // 第三步：觀察 Buffer（記憶體緩衝區）
    // ========================================
    writeln!(log, "=== Buffer 觀察 ===").unwrap();

    // 從 Vec 建立 Buffer（零複製轉換）
    let values: Vec<i32> = vec![10, 20, 30, 40, 50];
    let buffer = Buffer::from_slice_ref(&values);

    writeln!(log, "Buffer 長度（位元組）: {}", buffer.len()).unwrap();
    writeln!(log, "Buffer 內容（原始位元組）: {:?}", &buffer.as_slice()[..20]).unwrap();
    // 每個 i32 佔 4 bytes，所以 5 個值 = 20 bytes

    // ScalarBuffer 是帶型別的 Buffer，使用起來更方便
    let scalar_buf = arrow::buffer::ScalarBuffer::<i32>::from(vec![100, 200, 300]);
    writeln!(log, "ScalarBuffer 內容: {:?}", scalar_buf.as_ref()).unwrap();
    writeln!(log).unwrap();

    // ========================================
    // 第四步：觀察 Array（陣列）
    // ========================================
    writeln!(log, "=== Array 觀察 ===").unwrap();

    // 建立一個 Int32Array（整數陣列），包含 null 值
    let age_array = Int32Array::from(vec![Some(28), None, Some(25)]);
    writeln!(log, "Int32Array: {:?}", age_array).unwrap();
    writeln!(log, "  長度: {}", age_array.len()).unwrap();
    writeln!(log, "  null 數量: {}", age_array.null_count()).unwrap();
    writeln!(log, "  第 0 個值: {}", age_array.value(0)).unwrap();
    writeln!(log, "  第 1 個是否為 null: {}", age_array.is_null(1)).unwrap();
    writeln!(log, "  第 2 個值: {}", age_array.value(2)).unwrap();

    // 建立一個 StringArray（字串陣列）
    let name_array = StringArray::from(vec!["Alice", "Bob", "Carol"]);
    writeln!(log, "StringArray: {:?}", name_array).unwrap();
    writeln!(log, "  第 0 個值: {}", name_array.value(0)).unwrap();

    // 建立一個 Float64Array（浮點數陣列）
    let salary_array = Float64Array::from(vec![75000.0, 82000.0, 65000.0]);
    writeln!(log, "Float64Array: {:?}", salary_array).unwrap();
    writeln!(log).unwrap();

    // ========================================
    // 第五步：觀察 RecordBatch（表格）
    // ========================================
    writeln!(log, "=== RecordBatch 觀察 ===").unwrap();

    // 重新建立 Schema（因為前面的被 move 了）
    let schema = Arc::new(Schema::new(vec![
        Field::new("name", DataType::Utf8, false),
        Field::new("age", DataType::Int32, true),
        Field::new("salary", DataType::Float64, false),
    ]));

    // 把 Schema 和三個 Array 組成一個 RecordBatch
    let batch = RecordBatch::try_new(
        schema.clone(),
        vec![
            Arc::new(name_array) as ArrayRef,
            Arc::new(age_array) as ArrayRef,
            Arc::new(salary_array) as ArrayRef,
        ],
    )
    .unwrap();

    writeln!(log, "RecordBatch:").unwrap();
    writeln!(log, "  列數（rows）: {}", batch.num_rows()).unwrap();
    writeln!(log, "  欄數（columns）: {}", batch.num_columns()).unwrap();
    writeln!(log, "  Schema: {:?}", batch.schema()).unwrap();

    // 印出每一欄的資訊
    for i in 0..batch.num_columns() {
        let col = batch.column(i);
        writeln!(
            log,
            "  第 {} 欄 ({}): 型別={:?}, 長度={}, null數={}",
            i,
            batch.schema().field(i).name(),
            col.data_type(),
            col.len(),
            col.null_count()
        )
        .unwrap();
    }
    writeln!(log).unwrap();

    // ========================================
    // 第六步：使用 pretty print 來看完整表格
    // ========================================
    writeln!(log, "=== Pretty Print 觀察 ===").unwrap();

    // arrow::util::pretty 可以把 RecordBatch 印成漂亮的表格
    let pretty = arrow::util::pretty::pretty_format_batches(&[batch.clone()]).unwrap();
    writeln!(log, "{}", pretty).unwrap();

    // ========================================
    // 完成
    // ========================================
    writeln!(log, "=== 觀察完畢 ===").unwrap();
    writeln!(
        log,
        "所有資訊已寫入此檔案。請仔細閱讀每個型別的 Debug 輸出，"
    )
    .unwrap();
    writeln!(
        log,
        "對照源碼中的 struct 定義，會對 Arrow 的資料結構有更深的理解。"
    )
    .unwrap();

    println!("完成！請查看 arrow_explore.log 檔案。");
}
```

### 5.3 執行方式

```bash
cargo run
```

執行完成後，打開 `arrow_explore.log`，你會看到類似以下的輸出：

```
=== DataType 觀察 ===
整數型別: Int32
浮點型別: Float64
字串型別: Utf8
清單型別: List(Field { data_type: Int32, nullable: true, ... })

=== Schema 觀察 ===
Schema 有 3 個欄位
  欄位 0: 名稱=name, 型別=Utf8, 可為null=false
  欄位 1: 名稱=age, 型別=Int32, 可為null=true
  欄位 2: 名稱=salary, 型別=Float64, 可為null=false

=== Array 觀察 ===
Int32Array:
  長度: 3
  null 數量: 1
  第 0 個值: 28
  第 1 個是否為 null: true
  第 2 個值: 25

=== RecordBatch 觀察 ===
RecordBatch:
  列數（rows）: 3
  欄數（columns）: 3

=== Pretty Print 觀察 ===
+-------+-----+----------+
| name  | age | salary   |
+-------+-----+----------+
| Alice | 28  | 75000.0  |
| Bob   |     | 82000.0  |
| Carol | 25  | 65000.0  |
+-------+-----+----------+
```

### 5.4 觀察重點

跑完上面的程式後，回頭去對照源碼：

1. `DataType::Int32` 的定義 → 看 `arrow-schema/src/datatype.rs:96`
2. `Field` 的結構 → 看 `arrow-schema/src/field.rs:49`
3. `Schema` 的結構 → 看 `arrow-schema/src/schema.rs:187`
4. `Buffer` 的結構 → 看 `arrow-buffer/src/buffer/immutable.rs:71`
5. `Int32Array` 其實是 `PrimitiveArray<Int32Type>` → 看 `arrow-array/src/array/primitive_array.rs`
6. `RecordBatch` 的結構 → 看 `arrow-array/src/record_batch.rs:224`

這樣一來，你就能把「程式碼跑出來的結果」和「源碼中的 struct 定義」對應起來，對 Arrow 的資料模型會有紮實的理解。

---

## 6. 下一篇預告

現在你已經知道了 arrow-rs 的整體結構，以及五個最重要的核心概念。

在下一篇 **「02 - 記憶體模型」** 中，我們將深入探討：

- Arrow 的記憶體佈局（Memory Layout）到底長什麼樣
- Buffer 和 MutableBuffer 的內部運作原理
- 為什麼 Arrow 要用位元圖（Bitmap）來處理 null 值
- 零複製（Zero-Copy）切片是怎麼實現的
- 不同 Array 型別（Primitive、String、List、Struct）的記憶體佈局差異

這些是理解 Arrow 效能優勢的關鍵，也是你要貢獻程式碼之前必須掌握的基礎。

---

> **作者備註**：本文件基於 arrow-rs 源碼撰寫，所有源碼路徑和行號以本 repo 的當前版本為準。如果版本更新後行號有偏移，請以檔案中的 struct/enum 名稱搜尋定位。
