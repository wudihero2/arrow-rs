# 資料的生命週期：從建立到消亡

> **系列文章**：arrow-rs 新手教學 第三篇
> **前置知識**：基礎 Rust 語法、第一篇與第二篇的記憶體模型概念
> **目標**：完整走過一筆資料在 arrow-rs 中「從無到有、從有到用、從用到存」的完整旅程

---

## 1. 資料的一生（全景圖）

一筆資料在 arrow-rs 裡面，會經歷以下階段。你可以把它想像成工廠的生產線：

```
┌──────────┐    ┌──────────┐    ┌──────────────┐    ┌───────────┐    ┌──────────────┐    ┌──────────┐
│ 建立資料  │───▶│ 組成陣列  │───▶│ 組成表格資料  │───▶│ 計算/轉換  │───▶│  序列化/存檔  │───▶│   輸出    │
│ (Builder) │    │ (Array)  │    │(RecordBatch) │    │ (Kernels) │    │(IPC/CSV/JSON)│    │ (檔案/網路)│
└──────────┘    └──────────┘    └──────────────┘    └───────────┘    └──────────────┘    └──────────┘
     磚塊             牆壁           整棟房子           裝潢改建           打包搬家              到新家
```

**白話文解說**：

| 階段 | 比喻 | 說明 |
|------|------|------|
| Builder | 一塊一塊砌磚 | 一筆一筆地把原始資料餵進去 |
| Array | 砌好的一面牆 | 不可變的一欄資料，已經「封頂」 |
| RecordBatch | 整棟房子 | 多個 Array 組成一張「表格」 |
| Kernels | 裝潢改建 | 對資料做篩選、排序、轉型等計算 |
| 序列化 | 打包搬家 | 把記憶體中的資料寫成檔案格式 |
| 輸出 | 送到新家 | 寫入磁碟、透過網路傳送 |

---

## 2. 建立資料：Builder 模式

### 2.1 為什麼需要 Builder？

想像你在蓋一面磚牆：

- 你不能一瞬間變出一面完整的牆——你得一塊磚一塊磚地疊上去
- 疊磚的過程中，牆是「可變的」（你還在施工）
- 直到你說「好了，封頂！」（呼叫 `finish()`），這面牆就變成「不可變的」，再也不能加磚了

在 arrow-rs 裡面：
- **Builder** = 施工中的牆（可以一直 `append`）
- **Array** = 封頂後的牆（不可變，效能最佳）

這個設計的好處是：一旦 Array 建立完成，它就是不可變的（immutable），可以安全地在多個執行緒之間共享，不需要任何鎖。

> **源碼位置**：Builder 的定義在 `arrow-array/src/builder/` 目錄下

### 2.2 PrimitiveBuilder：最基本的數值建構器

> **源碼位置**：`arrow-array/src/builder/primitive_builder.rs`

`PrimitiveBuilder` 用來建立固定寬度的數值陣列，像是 `Int32Array`、`Float64Array` 等等。

#### 完整範例

```rust
use arrow_array::builder::Int32Builder;

fn main() {
    // 建立一個 Builder，像準備一個空的磚牆框架
    let mut builder = Int32Builder::new();

    // 一塊一塊疊磚
    builder.append_value(1);   // 第 0 個位置：值 = 1
    builder.append_value(2);   // 第 1 個位置：值 = 2
    builder.append_null();     // 第 2 個位置：NULL（空值）
    builder.append_value(4);   // 第 3 個位置：值 = 4

    // 封頂！變成不可變的 Array
    let array = builder.finish();

    // array 現在是 [1, 2, NULL, 4]
    println!("Array: {:?}", array);
    println!("長度: {}", array.len());          // 4
    println!("空值數量: {}", array.null_count()); // 1
}
```

#### 內部到底發生了什麼？

當你呼叫那四行 `append` 之後，Builder 內部有兩個東西在同步記錄：

```
values_builder（值的緩衝區）:
  ┌─────┬─────┬─────┬─────┐
  │  1  │  2  │  0  │  4  │    <-- 注意！NULL 的位置放的是 0（預設值）
  └─────┴─────┴─────┴─────┘
  index: 0     1     2     3

null_buffer_builder（空值點陣圖）:
  ┌─────┬─────┬─────┬─────┐
  │  1  │  1  │  0  │  1  │    <-- 1 = 有值, 0 = NULL
  └─────┴─────┴─────┴─────┘
  index: 0     1     2     3
```

**重點觀念**：
- `values_builder` 是一個 `Vec<i32>`，收集所有的原始數值
- 就算是 NULL，`values_builder` 也會放一個預設值（0），因為要維持對齊
- `null_buffer_builder` 用 bit 來記錄「這個位置有沒有值」

這就是第一篇和第二篇提到的「validity bitmap」的實際運作方式。

> **源碼對照**（`arrow-array/src/builder/primitive_builder.rs`）：
> ```rust
> pub struct PrimitiveBuilder<T: ArrowPrimitiveType> {
>     values_builder: Vec<T::Native>,
>     null_buffer_builder: NullBufferBuilder,
>     data_type: DataType,
> }
> ```

### 2.3 StringBuilder：字串建構器

> **源碼位置**：`arrow-array/src/builder/generic_bytes_builder.rs`

字串和數值不一樣——每個字串的長度都不同。所以 `StringBuilder` 需要用「offsets + data buffer」的方式來儲存。

#### 完整範例

```rust
use arrow_array::builder::StringBuilder;

fn main() {
    let mut builder = StringBuilder::new();

    builder.append_value("hello");   // 5 個 bytes
    builder.append_value("世界");     // 6 個 bytes（UTF-8 中文每字 3 bytes）
    builder.append_null();           // NULL
    builder.append_value("!");       // 1 個 byte

    let array = builder.finish();

    println!("Array: {:?}", array);
    println!("長度: {}", array.len());          // 4
    println!("空值數量: {}", array.null_count()); // 1
}
```

#### 內部記憶體的變化

隨著每次 `append_value`，三個緩衝區同時在變化：

```
步驟 1: append_value("hello")
  data buffer:    [h, e, l, l, o]
  offsets:        [0, 5]
  null bitmap:    [1]

步驟 2: append_value("世界")
  data buffer:    [h, e, l, l, o, 228, 184, 150, 231, 149, 140]
                                   ^^^^^^^^^^^   ^^^^^^^^^^^
                                     "世"(3B)      "界"(3B)
  offsets:        [0, 5, 11]
  null bitmap:    [1, 1]

步驟 3: append_null()
  data buffer:    [h, e, l, l, o, 228, 184, 150, 231, 149, 140]
                  （不變！NULL 不會加任何資料到 data buffer）
  offsets:        [0, 5, 11, 11]    <-- 注意：11 重複了，代表長度為 0
  null bitmap:    [1, 1, 0]          <-- 0 表示 NULL

步驟 4: append_value("!")
  data buffer:    [h, e, l, l, o, 228, 184, 150, 231, 149, 140, 33]
                                                                  ^
                                                                 "!"
  offsets:        [0, 5, 11, 11, 12]
  null bitmap:    [1, 1, 0, 1]
```

**白話文**：offsets 就像一本書的目錄，告訴你「第 N 個字串從哪裡開始、到哪裡結束」。
- 第 0 個字串 = data[0..5] = "hello"
- 第 1 個字串 = data[5..11] = "世界"
- 第 2 個字串 = data[11..11] = ""（但 null bitmap 說這是 NULL）
- 第 3 個字串 = data[11..12] = "!"

> **源碼對照**（`arrow-array/src/builder/generic_bytes_builder.rs`）：
> ```rust
> pub struct GenericByteBuilder<T: ByteArrayType> {
>     value_builder: Vec<u8>,          // data buffer
>     offsets_builder: Vec<T::Offset>, // offsets
>     null_buffer_builder: NullBufferBuilder,
> }
> ```

### 2.4 ListBuilder：巢狀清單

> **源碼位置**：`arrow-array/src/builder/generic_list_builder.rs`

有時候一個欄位裡面裝的不是單一值，而是一個「清單」。比如：每個人有多個電話號碼。

這就像一個「盒子裡面裝小盒子」的概念：外層的 ListBuilder 管理每一列有幾個元素，內層的 Builder 管理實際的值。

#### 完整範例

```rust
use arrow_array::builder::{Int32Builder, ListBuilder};
use arrow_array::cast::AsArray;
use arrow_array::types::Int32Type;

fn main() {
    // 建立一個 List<Int32> 的 Builder
    // 外層是 ListBuilder，內層是 Int32Builder
    let values_builder = Int32Builder::new();
    let mut list_builder = ListBuilder::new(values_builder);

    // 第 0 列：[1, 2, 3]
    list_builder.values().append_value(1);
    list_builder.values().append_value(2);
    list_builder.values().append_value(3);
    list_builder.append(true);  // true = 這一列有值（不是 NULL）

    // 第 1 列：[]（空清單）
    list_builder.append(true);

    // 第 2 列：NULL（整列是 NULL）
    list_builder.append(false); // false = 這一列是 NULL

    // 第 3 列：[4, 5]
    list_builder.values().append_value(4);
    list_builder.values().append_value(5);
    list_builder.append(true);

    let array = list_builder.finish();

    // 結果：[[1, 2, 3], [], NULL, [4, 5]]
    println!("Array: {:?}", array);
    println!("長度: {}", array.len());  // 4

    // 取出第 0 列
    let first_list = array.value(0);
    let first_values = first_list.as_primitive::<Int32Type>();
    println!("第 0 列: {:?}", first_values);  // [1, 2, 3]
}
```

#### 內部結構

```
values（所有值攤平）:  [1, 2, 3, 4, 5]
offsets:              [0, 3, 3, 3, 5]
                       ^  ^  ^  ^  ^
                       │  │  │  │  └─ 第 3 列結束在 index 5
                       │  │  │  └──── 第 2 列結束在 index 3（NULL，跟第 1 列一樣）
                       │  │  └─────── 第 1 列結束在 index 3（空清單）
                       │  └────────── 第 0 列結束在 index 3
                       └───────────── 起始位置
null bitmap:          [1, 1, 0, 1]
```

### 2.5 StructBuilder：結構化建構器

> **源碼位置**：`arrow-array/src/builder/struct_builder.rs`

`StructBuilder` 就像在建立一張小表格，每個欄位都有自己的 Builder。想像你在填一份表單，有「姓名」和「年齡」兩個欄位——StructBuilder 就是同時管理這兩個欄位的建構器。

#### 完整範例

```rust
use arrow_array::builder::{Int32Builder, StringBuilder, StructBuilder};
use arrow_array::cast::AsArray;
use arrow_array::types::Int32Type;
use arrow_schema::{DataType, Field, Fields};

fn main() {
    // 定義結構：{ name: Utf8, age: Int32 }
    let fields = Fields::from(vec![
        Field::new("name", DataType::Utf8, false),
        Field::new("age", DataType::Int32, true),
    ]);

    // 建立 StructBuilder
    let mut struct_builder = StructBuilder::from_fields(fields, 4);

    // 第 0 列：{ name: "Alice", age: 30 }
    struct_builder
        .field_builder::<StringBuilder>(0)
        .unwrap()
        .append_value("Alice");
    struct_builder
        .field_builder::<Int32Builder>(1)
        .unwrap()
        .append_value(30);
    struct_builder.append(true);

    // 第 1 列：{ name: "Bob", age: NULL }
    struct_builder
        .field_builder::<StringBuilder>(0)
        .unwrap()
        .append_value("Bob");
    struct_builder
        .field_builder::<Int32Builder>(1)
        .unwrap()
        .append_null();
    struct_builder.append(true);

    // 第 2 列：NULL（整筆都是 NULL）
    struct_builder
        .field_builder::<StringBuilder>(0)
        .unwrap()
        .append_value("");  // 還是要填值，保持對齊
    struct_builder
        .field_builder::<Int32Builder>(1)
        .unwrap()
        .append_null();
    struct_builder.append(false);  // false = 這整筆是 NULL

    let array = struct_builder.finish();
    println!("StructArray: {:?}", array);
    println!("長度: {}", array.len());  // 3

    // 取出 "name" 欄位
    let names = array.column(0);
    println!("Names: {:?}", names);

    // 取出 "age" 欄位並轉型
    let ages = array.column(1).as_primitive::<Int32Type>();
    println!("Ages: {:?}", ages);
}
```

**重點注意**：使用 `StructBuilder` 時，即使整列是 NULL（`append(false)`），你仍然需要對每個子欄位呼叫 `append_value` 或 `append_null` 來保持所有子 Builder 的長度一致。這就像填表單一樣——就算你不想填，每一格也得寫「N/A」。

---

## 3. 陣列操作：Array trait

### 3.1 Array trait：所有陣列的共同介面

> **源碼位置**：`arrow-array/src/array/mod.rs`（第 100 行起）

在 arrow-rs 裡面，不管是 `Int32Array`、`StringArray`、`BooleanArray`，它們都實作了同一個 `Array` trait。這就像所有的車都有「方向盤、油門、煞車」，不管是轎車、休旅車還是卡車。

```rust
pub unsafe trait Array: Debug + Send + Sync {
    /// 轉成 Any，讓你可以向下轉型（downcast）
    fn as_any(&self) -> &dyn Any;

    /// 回傳資料型別（Int32、Utf8、Boolean...）
    fn data_type(&self) -> &DataType;

    /// 零複製切片：取出一段子陣列，不會複製任何資料
    fn slice(&self, offset: usize, length: usize) -> ArrayRef;

    /// 陣列長度（有幾個元素）
    fn len(&self) -> usize;

    /// 是否為空
    fn is_empty(&self) -> bool;

    /// 回傳底層的 offset（切片後的偏移量）
    fn offset(&self) -> usize;

    /// 回傳空值緩衝區（validity bitmap）
    fn nulls(&self) -> Option<&NullBuffer>;

    /// 某個位置是否為 NULL
    fn is_null(&self, index: usize) -> bool;

    /// 某個位置是否有值（is_null 的反面）
    fn is_valid(&self, index: usize) -> bool;

    /// 空值的數量
    fn null_count(&self) -> usize;
    // ... 還有其他方法
}
```

**每個方法的白話解說**：

| 方法 | 比喻 | 用途 |
|------|------|------|
| `data_type()` | 問「這面牆是用什麼材質蓋的？」 | 知道陣列裝的是什麼型別的資料 |
| `len()` | 問「這面牆有幾塊磚？」 | 知道陣列有多少元素 |
| `nulls()` | 看哪些磚是空心的 | 知道哪些位置是 NULL |
| `slice()` | 用手指框住牆的一部分 | 取出子陣列，但不複製記憶體 |
| `is_null(i)` | 敲第 i 塊磚看是不是空心的 | 檢查某個位置是否為 NULL |
| `as_any()` | 看建築許可證 | 用來做向下轉型（downcast） |

### 3.2 零複製切片（Zero-Copy Slice）

這是 Arrow 格式最厲害的特性之一。「切片」不會複製任何資料，只是改變了 offset 和 length，讓你看到原始資料的一個區間。

```rust
use arrow_array::{Array, Int32Array};

fn main() {
    let array = Int32Array::from(vec![10, 20, 30, 40, 50]);

    // 從 index 1 開始，取 3 個元素
    let sliced = array.slice(1, 3);  // [20, 30, 40]

    println!("原始陣列: {:?}", array);
    println!("切片陣列: {:?}", sliced);
    println!("切片長度: {}", sliced.len());     // 3
    println!("切片 offset: {}", sliced.offset()); // 1
}
```

#### 記憶體共享圖解

```
原始 array（offset=0, len=5）:
  ┌─────────────────────────────────────────────┐
  │  10  │  20  │  30  │  40  │  50  │          │  <-- 底層 buffer（共享）
  └─────────────────────────────────────────────┘
  ^                                              ^
  └── array 看到的範圍 ──────────────────────────┘

切片 sliced（offset=1, len=3）:
  ┌─────────────────────────────────────────────┐
  │  10  │  20  │  30  │  40  │  50  │          │  <-- 同一個底層 buffer！
  └─────────────────────────────────────────────┘
          ^                    ^
          └── sliced 看到的範圍─┘
```

**重點**：`array` 和 `sliced` 共享同一塊記憶體！不同的只是它們各自的「觀看窗口」（offset 和 length）不同。這讓切片操作的時間複雜度是 O(1)，不管陣列多大。

### 3.3 Downcast（向下轉型）

在 arrow-rs 裡面，很多 API 回傳的是 `ArrayRef`（也就是 `Arc<dyn Array>`），這是一個「通用型別」。但如果你想存取具體型別的方法（比如 `Int32Array::value(i)`），就需要「向下轉型」。

這就像你收到一個快遞箱，上面寫著「內含物品」，但你得打開箱子才知道裡面是書、衣服還是食物。

```rust
use arrow_array::{Array, ArrayRef, Int32Array};
use std::sync::Arc;

fn main() {
    // 建立一個具體的 Int32Array，然後包裝成通用的 ArrayRef
    let concrete: Int32Array = Int32Array::from(vec![1, 2, 3]);
    let array_ref: ArrayRef = Arc::new(concrete);

    // 此時 array_ref 的型別是 Arc<dyn Array>
    // 你不能直接呼叫 .value(0)，因為 Array trait 沒有這個方法
    println!("型別: {:?}", array_ref.data_type());  // Int32
    println!("長度: {}", array_ref.len());            // 3

    // 向下轉型：打開箱子，拿到具體的 Int32Array
    let int_array = array_ref
        .as_any()
        .downcast_ref::<Int32Array>()
        .expect("向下轉型失敗！型別不符");

    // 現在可以用 Int32Array 的方法了
    println!("第 0 個值: {}", int_array.value(0));  // 1
    println!("第 1 個值: {}", int_array.value(1));  // 2
    println!("第 2 個值: {}", int_array.value(2));  // 3
}
```

**為什麼需要 downcast？**

因為 Arrow 的型別系統是在「執行時期」決定的（由 `DataType` enum 表示），而 Rust 的型別系統是在「編譯時期」決定的。Downcast 就是那座橋樑，讓你從動態的世界回到靜態的世界。

---

## 4. RecordBatch：表格資料

### 4.1 什麼是 RecordBatch？

**白話文**：RecordBatch 就像 Excel 的一張工作表。它有：
- **Schema（設計圖）**：定義有哪些欄位、每個欄位叫什麼名字、是什麼型別
- **多個 Array（各欄資料）**：每個欄位是一個 Array

```
RecordBatch 的結構：

Schema: { name: Utf8, age: Int32, active: Boolean }

  name (Utf8)     age (Int32)    active (Boolean)
  ┌──────────┐    ┌──────────┐   ┌──────────┐
  │  "Alice"  │    │    30    │   │   true   │
  ├──────────┤    ├──────────┤   ├──────────┤
  │  "Bob"    │    │   NULL   │   │  false   │
  ├──────────┤    ├──────────┤   ├──────────┤
  │  "Carol"  │    │    25    │   │   true   │
  └──────────┘    └──────────┘   └──────────┘
     column 0       column 1       column 2
```

> **源碼位置**：`arrow-array/src/record_batch.rs`

### 4.2 建立 RecordBatch

```rust
use arrow_array::{Int32Array, RecordBatch, StringArray};
use arrow_schema::{DataType, Field, Schema};
use std::sync::Arc;

fn main() {
    // 步驟 1：定義 Schema（設計圖）
    let schema = Schema::new(vec![
        Field::new("name", DataType::Utf8, false),    // false = 不允許 NULL
        Field::new("age", DataType::Int32, true),      // true = 允許 NULL
    ]);

    // 步驟 2：準備各欄的資料
    let names = StringArray::from(vec!["Alice", "Bob", "Carol"]);
    let ages = Int32Array::from(vec![Some(30), None, Some(25)]);

    // 步驟 3：組合成 RecordBatch
    let batch = RecordBatch::try_new(
        Arc::new(schema),
        vec![
            Arc::new(names),
            Arc::new(ages),
        ],
    ).unwrap();

    println!("RecordBatch:\n{:?}", batch);
    println!("行數: {}", batch.num_rows());     // 3
    println!("欄數: {}", batch.num_columns());  // 2
}
```

**注意事項**：
- 所有的 Array 長度必須一致（都是 3 行），否則 `try_new` 會回傳錯誤
- Schema 和 Array 的型別必須對應，否則也會回傳錯誤
- `Arc::new(schema)` 和 `Arc::new(names)` 都是使用引用計數的智慧指標，讓多個地方可以共享同一份資料

### 4.3 存取 RecordBatch 的資料

```rust
use arrow_array::{Int32Array, RecordBatch, StringArray};
use arrow_array::cast::AsArray;
use arrow_array::types::Int32Type;
use arrow_schema::{DataType, Field, Schema};
use std::sync::Arc;

fn main() {
    let schema = Schema::new(vec![
        Field::new("name", DataType::Utf8, false),
        Field::new("age", DataType::Int32, true),
    ]);
    let batch = RecordBatch::try_new(
        Arc::new(schema),
        vec![
            Arc::new(StringArray::from(vec!["Alice", "Bob"])),
            Arc::new(Int32Array::from(vec![Some(30), None])),
        ],
    ).unwrap();

    // 方法 1：用 index 取欄
    let name_col = batch.column(0);  // 回傳 &ArrayRef
    let age_col = batch.column(1);

    println!("name 欄: {:?}", name_col);
    println!("age 欄: {:?}", age_col);

    // 方法 2：用欄位名稱取欄
    let name_col = batch.column_by_name("name").unwrap();
    println!("name 欄（用名稱取）: {:?}", name_col);

    // 方法 3：向下轉型後取具體的值
    let names = name_col.as_any().downcast_ref::<StringArray>().unwrap();
    println!("第一個名字: {}", names.value(0));  // Alice

    // 方法 4：使用 AsArray 快捷方法（更簡潔）
    let ages = age_col.as_primitive::<Int32Type>();
    println!("第一個年齡: {}", ages.value(0));   // 30

    // 取得 Schema
    let schema = batch.schema();
    println!("Schema: {:?}", schema);
}
```

---

## 5. 計算核心（Kernels）

arrow-rs 提供了一系列高效能的「計算核心」（kernels），就像工廠裡的各種加工機器。你不需要自己寫 for 迴圈——這些 kernel 已經幫你做好了向量化最佳化。

### 5.1 filter（篩選）

> **源碼位置**：`arrow-select/src/filter.rs`

`filter` 就像漏斗——只留下符合條件的元素。

```rust
use arrow_array::{BooleanArray, Int32Array};
use arrow_select::filter::filter;

fn main() {
    let array = Int32Array::from(vec![1, 2, 3, 4, 5]);

    // 布林遮罩：true = 留下, false = 丟棄
    let predicate = BooleanArray::from(vec![true, false, true, false, true]);

    let filtered = filter(&array, &predicate).unwrap();
    // filtered = [1, 3, 5]

    println!("篩選結果: {:?}", filtered);
}
```

**白話文**：想像你有一排蘋果 [1, 2, 3, 4, 5]，然後你用一個篩子 [留, 丟, 留, 丟, 留]，最後只剩下 [1, 3, 5]。

### 5.2 take（按索引取值）

> **源碼位置**：`arrow-select/src/take.rs`

`take` 就像「點菜」——你告訴它要哪幾個位置的元素，它就幫你取出來。

```rust
use arrow_array::{StringArray, UInt32Array};
use arrow_select::take::take;

fn main() {
    let array = StringArray::from(vec!["apple", "banana", "cherry", "date"]);

    // 索引：我要第 3、1、0 個元素
    let indices = UInt32Array::from(vec![3, 1, 0]);

    let taken = take(&array, &indices, None).unwrap();
    // taken = ["date", "banana", "apple"]

    println!("取值結果: {:?}", taken);
}
```

**白話文**：想像你在自助餐前面，食物編號是 [0=蘋果, 1=香蕉, 2=櫻桃, 3=棗子]。你跟服務生說「我要 3 號、1 號、0 號」，他就幫你拿 [棗子, 香蕉, 蘋果]。

### 5.3 sort（排序）

> **源碼位置**：`arrow-ord/src/sort.rs`

```rust
use arrow_array::Int32Array;
use arrow_ord::sort::sort;

fn main() {
    let array = Int32Array::from(vec![5, 3, 1, 4, 2]);

    let sorted = sort(&array, None).unwrap();
    // sorted = [1, 2, 3, 4, 5]

    println!("排序結果: {:?}", sorted);
}
```

如果想要**降序排列**，可以傳入 `SortOptions`：

```rust
use arrow_array::Int32Array;
use arrow_ord::sort::{sort, SortOptions};

fn main() {
    let array = Int32Array::from(vec![5, 3, 1, 4, 2]);

    let options = SortOptions {
        descending: true,
        nulls_first: false,
    };
    let sorted = sort(&array, Some(options)).unwrap();
    // sorted = [5, 4, 3, 2, 1]

    println!("降序排序: {:?}", sorted);
}
```

### 5.4 cast（型別轉換）

> **源碼位置**：`arrow-cast/src/cast/mod.rs`

`cast` 就像翻譯機——把一種型別的陣列轉換成另一種型別。

```rust
use arrow_array::{Int32Array, Array};
use arrow_array::cast::AsArray;
use arrow_array::types::Float64Type;
use arrow_cast::cast;
use arrow_schema::DataType;

fn main() {
    // 原始資料：整數
    let int_array = Int32Array::from(vec![1, 2, 3, 4, 5]);

    // 轉換成浮點數
    let float_array = cast(&int_array, &DataType::Float64).unwrap();

    let values = float_array.as_primitive::<Float64Type>();
    println!("轉換結果: {:?}", values);
    // [1.0, 2.0, 3.0, 4.0, 5.0]

    println!("第一個值: {}", values.value(0));  // 1.0
}
```

**白話文**：就像把「整數 1」翻譯成「浮點數 1.0」。不是所有型別都能互相轉換——比如你不能把字串 "hello" 轉成整數（會報錯）。

### 5.5 arithmetic（算術運算）

> **源碼位置**：`arrow-arith/src/numeric.rs`

arrow-rs 提供了 `add`、`sub`、`mul`、`div`、`rem` 等函式，可以直接對整個陣列做運算。

```rust
use arrow_array::Int32Array;
use arrow_arith::numeric::{add, mul, sub};

fn main() {
    let a = Int32Array::from(vec![1, 2, 3, 4, 5]);
    let b = Int32Array::from(vec![10, 20, 30, 40, 50]);

    // 加法：[1+10, 2+20, 3+30, 4+40, 5+50]
    let sum = add(&a, &b).unwrap();
    println!("加法: {:?}", sum);  // [11, 22, 33, 44, 55]

    // 減法：[10-1, 20-2, 30-3, 40-4, 50-5]
    let diff = sub(&b, &a).unwrap();
    println!("減法: {:?}", diff);  // [9, 18, 27, 36, 45]

    // 乘法：[1*10, 2*20, 3*30, 4*40, 5*50]
    let product = mul(&a, &b).unwrap();
    println!("乘法: {:?}", product);  // [10, 40, 90, 160, 250]
}
```

**白話文**：這些 kernel 就像計算機上的「批次運算」按鈕。你不需要一個一個算，它會自動把兩個陣列裡的元素一一對應計算。而且底層會利用 CPU 的 SIMD 指令做向量化加速，比手寫 for 迴圈快很多。

---

## 6. 序列化與反序列化

資料在記憶體裡面很快，但終究要存到磁碟或透過網路傳出去。這一節教你怎麼「打包」和「拆包」。

### 6.1 CSV 讀寫

> **源碼位置**：`arrow-csv/src/reader/mod.rs`（讀）、`arrow-csv/src/writer.rs`（寫）

CSV 是最常見的表格檔案格式。arrow-rs 可以把 CSV 讀成 RecordBatch，也可以把 RecordBatch 寫成 CSV。

#### 完整範例：建立資料 -> 寫入 CSV -> 讀回來

```rust
use arrow_array::{Int32Array, RecordBatch, StringArray};
use arrow_csv::{ReaderBuilder, Writer};
use arrow_schema::{DataType, Field, Schema};
use std::fs::File;
use std::sync::Arc;

fn main() {
    // ====== 步驟 1：建立 RecordBatch ======
    let schema = Arc::new(Schema::new(vec![
        Field::new("city", DataType::Utf8, false),
        Field::new("population", DataType::Int32, true),
    ]));

    let batch = RecordBatch::try_new(
        schema.clone(),
        vec![
            Arc::new(StringArray::from(vec!["Taipei", "Tokyo", "Seoul"])),
            Arc::new(Int32Array::from(vec![Some(2600000), Some(14000000), Some(9700000)])),
        ],
    ).unwrap();

    println!("原始資料:");
    println!("{:?}", batch);

    // ====== 步驟 2：寫入 CSV ======
    let file = File::create("cities.csv").unwrap();
    let mut writer = Writer::new(file);
    writer.write(&batch).unwrap();
    // Writer 在 drop 時會自動 flush，但明確 drop 可確保檔案寫完
    drop(writer);

    println!("\n已寫入 cities.csv");

    // ====== 步驟 3：讀回來 ======
    let file = File::open("cities.csv").unwrap();
    let mut reader = ReaderBuilder::new(schema)
        .with_header(true)
        .build(file)
        .unwrap();

    if let Some(Ok(read_batch)) = reader.next() {
        println!("\n讀回來的資料:");
        println!("{:?}", read_batch);
        println!("行數: {}", read_batch.num_rows());
    }

    // 清理
    std::fs::remove_file("cities.csv").unwrap();
}
```

### 6.2 JSON 讀寫

> **源碼位置**：`arrow-json/src/reader/mod.rs`（讀）、`arrow-json/src/writer/mod.rs`（寫）

JSON 格式更靈活，適合巢狀資料。

```rust
use arrow_array::{Int32Array, RecordBatch, StringArray};
use arrow_json::WriterBuilder;
use arrow_schema::{DataType, Field, Schema};
use std::sync::Arc;

fn main() {
    let schema = Arc::new(Schema::new(vec![
        Field::new("name", DataType::Utf8, false),
        Field::new("score", DataType::Int32, true),
    ]));

    let batch = RecordBatch::try_new(
        schema,
        vec![
            Arc::new(StringArray::from(vec!["Alice", "Bob"])),
            Arc::new(Int32Array::from(vec![Some(95), None])),
        ],
    ).unwrap();

    // 寫成 JSON
    let mut output = Vec::new();
    let mut writer = WriterBuilder::new().build::<_, arrow_json::LineDelimited>(&mut output);
    writer.write(&batch).unwrap();
    writer.finish().unwrap();

    let json_str = String::from_utf8(output).unwrap();
    println!("JSON 輸出:");
    println!("{}", json_str);
    // 輸出類似：
    // {"name":"Alice","score":95}
    // {"name":"Bob","score":null}
}
```

### 6.3 IPC 格式（Arrow 原生格式）

> **源碼位置**：`arrow-ipc/src/writer.rs`（寫）、`arrow-ipc/src/reader.rs`（讀）

**白話文**：IPC 格式就是「把記憶體裡的 Arrow 資料原封不動地打包」。因為不需要做格式轉換，所以讀寫速度最快。就像你搬家時，直接把整個抽屜連抽屜一起搬過去，而不是把東西一個一個拿出來再放進新抽屜。

IPC 有兩種模式：
- **File（檔案模式）**：有完整的 header 和 footer，適合存檔
- **Stream（串流模式）**：沒有 footer，適合透過網路即時傳送

```rust
use arrow_array::{Int32Array, RecordBatch, StringArray};
use arrow_ipc::writer::FileWriter;
use arrow_ipc::reader::FileReader;
use arrow_schema::{DataType, Field, Schema};
use std::fs::File;
use std::sync::Arc;

fn main() {
    // ====== 建立資料 ======
    let schema = Arc::new(Schema::new(vec![
        Field::new("id", DataType::Int32, false),
        Field::new("name", DataType::Utf8, false),
    ]));

    let batch = RecordBatch::try_new(
        schema.clone(),
        vec![
            Arc::new(Int32Array::from(vec![1, 2, 3])),
            Arc::new(StringArray::from(vec!["Alice", "Bob", "Carol"])),
        ],
    ).unwrap();

    // ====== 寫入 IPC 檔案 ======
    let file = File::create("data.arrow").unwrap();
    let mut writer = FileWriter::try_new(file, &schema).unwrap();
    writer.write(&batch).unwrap();
    writer.finish().unwrap();

    println!("已寫入 data.arrow");

    // ====== 讀回 IPC 檔案 ======
    let file = File::open("data.arrow").unwrap();
    let reader = FileReader::try_new(file, None).unwrap();

    println!("Schema: {:?}", reader.schema());

    for batch_result in reader {
        let read_batch = batch_result.unwrap();
        println!("讀到 {} 行資料", read_batch.num_rows());
        println!("{:?}", read_batch);
    }

    // 清理
    std::fs::remove_file("data.arrow").unwrap();
}
```

#### 三種格式的比較

| 特性 | CSV | JSON | IPC (Arrow) |
|------|-----|------|-------------|
| 可讀性 | 人類可讀 | 人類可讀 | 二進位（不可讀） |
| 讀寫速度 | 慢（需要解析文字） | 中等 | 最快（零轉換） |
| 檔案大小 | 大 | 最大 | 最小 |
| 支援巢狀結構 | 不支援 | 支援 | 支援 |
| 跨語言相容 | 廣泛 | 廣泛 | Arrow 生態系 |
| 比喻 | 手抄筆記 | 詳細的信件 | 直接搬抽屜 |

---

## 7. 實作：用 Log 追蹤資料流動

現在讓我們寫一個完整的程式，把整個生命週期串起來，並在每一步都印出資料的狀態。

### 7.1 設定專案

首先，建立一個新的 Rust 專案：

```bash
cargo new arrow-lifecycle
cd arrow-lifecycle
```

然後修改 `Cargo.toml`：

```toml
[package]
name = "arrow-lifecycle"
version = "0.1.0"
edition = "2024"

[dependencies]
arrow = { version = "58", features = ["csv", "json", "ipc"] }
```

> **說明**：`arrow` 是一個「傘 crate」，它會自動引入 `arrow-array`、`arrow-schema`、`arrow-select`、`arrow-ord`、`arrow-cast`、`arrow-arith`、`arrow-csv`、`arrow-json`、`arrow-ipc` 等所有子 crate。這樣你只需要一個 dependency 就夠了。

### 7.2 完整程式碼

把以下內容寫入 `src/main.rs`：

```rust
use std::fs::File;
use std::io::Write;
use std::sync::Arc;

use arrow::array::*;
use arrow::array::builder::*;
use arrow::array::cast::AsArray;
use arrow::array::types::{Float64Type, Int32Type};
use arrow::datatypes::{DataType, Field, Schema};
use arrow::record_batch::RecordBatch;

fn main() {
    let mut log = File::create("data_lifecycle.log").unwrap();
    writeln!(log, "========================================").unwrap();
    writeln!(log, " Arrow 資料生命週期追蹤").unwrap();
    writeln!(log, "========================================\n").unwrap();

    // ======================================================
    // 步驟 1: Builder 建立資料
    // ======================================================
    writeln!(log, "=== Step 1: Building Arrays ===").unwrap();

    // 建立 name 欄位
    let mut name_builder = StringBuilder::new();
    name_builder.append_value("Alice");
    name_builder.append_value("Bob");
    name_builder.append_value("Carol");
    name_builder.append_null();
    name_builder.append_value("Eve");
    writeln!(log, "name_builder.len() = {}", name_builder.len()).unwrap();

    // 建立 score 欄位
    let mut score_builder = Int32Builder::new();
    score_builder.append_value(95);
    score_builder.append_value(87);
    score_builder.append_null();
    score_builder.append_value(72);
    score_builder.append_value(91);
    writeln!(log, "score_builder.len() = {}", score_builder.len()).unwrap();

    // 封頂！
    let names = name_builder.finish();
    let scores = score_builder.finish();
    writeln!(log, "\n[After finish()]").unwrap();
    writeln!(log, "names: len={}, null_count={}", names.len(), names.null_count()).unwrap();
    writeln!(log, "scores: len={}, null_count={}", scores.len(), scores.null_count()).unwrap();
    writeln!(log, "names 的型別: {:?}", names.data_type()).unwrap();
    writeln!(log, "scores 的型別: {:?}", scores.data_type()).unwrap();

    // ======================================================
    // 步驟 2: 組成 RecordBatch
    // ======================================================
    writeln!(log, "\n=== Step 2: Creating RecordBatch ===").unwrap();

    let schema = Arc::new(Schema::new(vec![
        Field::new("name", DataType::Utf8, true),
        Field::new("score", DataType::Int32, true),
    ]));

    let batch = RecordBatch::try_new(
        schema.clone(),
        vec![Arc::new(names), Arc::new(scores)],
    ).unwrap();

    writeln!(log, "RecordBatch: {} rows x {} columns", batch.num_rows(), batch.num_columns()).unwrap();
    writeln!(log, "Schema: {:?}", batch.schema()).unwrap();
    writeln!(log, "RecordBatch 內容:\n{:?}", batch).unwrap();

    // ======================================================
    // 步驟 3: 計算操作
    // ======================================================
    writeln!(log, "\n=== Step 3: Compute Operations ===").unwrap();

    // 3a: filter - 只保留有分數的列
    let score_col = batch.column(1);
    let has_score = arrow::compute::is_not_null(score_col).unwrap();
    writeln!(log, "has_score (非 NULL 遮罩): {:?}", has_score).unwrap();

    let filtered_batch = arrow::compute::filter_record_batch(&batch, &has_score).unwrap();
    writeln!(log, "篩選後: {} rows", filtered_batch.num_rows()).unwrap();
    writeln!(log, "篩選後的 RecordBatch:\n{:?}", filtered_batch).unwrap();

    // 3b: sort - 按分數排序
    let filtered_scores = filtered_batch.column(1).as_primitive::<Int32Type>();
    let sort_indices = arrow::compute::sort_to_indices(
        filtered_scores,
        Some(arrow::compute::SortOptions {
            descending: true,
            nulls_first: false,
        }),
        None,
    ).unwrap();
    writeln!(log, "排序索引 (降序): {:?}", sort_indices).unwrap();

    // 用 take 按排序結果重排 RecordBatch
    let sorted_columns: Vec<ArrayRef> = filtered_batch
        .columns()
        .iter()
        .map(|col| arrow::compute::take(col.as_ref(), &sort_indices, None).unwrap())
        .collect();
    let sorted_batch = RecordBatch::try_new(
        filtered_batch.schema(),
        sorted_columns,
    ).unwrap();
    writeln!(log, "排序後的 RecordBatch:\n{:?}", sorted_batch).unwrap();

    // 3c: cast - 把 Int32 的分數轉成 Float64
    let scores_f64 = arrow::compute::cast(
        sorted_batch.column(1),
        &DataType::Float64,
    ).unwrap();
    let scores_f64_values = scores_f64.as_primitive::<Float64Type>();
    writeln!(log, "轉型後的分數 (Float64): {:?}", scores_f64_values).unwrap();

    // 3d: arithmetic - 算分數的加權（乘以 1.1）
    let weight = Float64Array::from(vec![1.1; scores_f64_values.len()]);
    let weighted = arrow::compute::mul(scores_f64_values, &weight).unwrap();
    writeln!(log, "加權後的分數: {:?}", weighted).unwrap();

    // ======================================================
    // 步驟 4: 序列化
    // ======================================================
    writeln!(log, "\n=== Step 4: Serialization ===").unwrap();

    // 4a: 寫成 CSV
    let csv_file = File::create("output.csv").unwrap();
    let mut csv_writer = arrow::csv::Writer::new(csv_file);
    csv_writer.write(&sorted_batch).unwrap();
    drop(csv_writer);
    writeln!(log, "已寫入 output.csv").unwrap();

    // 讀取 CSV 檔案內容來看
    let csv_content = std::fs::read_to_string("output.csv").unwrap();
    writeln!(log, "CSV 內容:\n{}", csv_content).unwrap();

    // 4b: 寫成 IPC
    let ipc_file = File::create("output.arrow").unwrap();
    let mut ipc_writer = arrow::ipc::writer::FileWriter::try_new(
        ipc_file,
        &sorted_batch.schema(),
    ).unwrap();
    ipc_writer.write(&sorted_batch).unwrap();
    ipc_writer.finish().unwrap();
    writeln!(log, "已寫入 output.arrow").unwrap();

    // 讀回 IPC
    let ipc_file = File::open("output.arrow").unwrap();
    let ipc_reader = arrow::ipc::reader::FileReader::try_new(ipc_file, None).unwrap();
    for batch_result in ipc_reader {
        let read_batch = batch_result.unwrap();
        writeln!(log, "從 IPC 讀回: {} rows", read_batch.num_rows()).unwrap();
        writeln!(log, "{:?}", read_batch).unwrap();
    }

    // ======================================================
    // 步驟 5: 清理
    // ======================================================
    writeln!(log, "\n=== Step 5: Cleanup ===").unwrap();
    std::fs::remove_file("output.csv").unwrap();
    std::fs::remove_file("output.arrow").unwrap();
    writeln!(log, "已刪除臨時檔案").unwrap();

    writeln!(log, "\n========================================").unwrap();
    writeln!(log, " 生命週期追蹤完成！").unwrap();
    writeln!(log, "========================================").unwrap();

    println!("完成！請查看 data_lifecycle.log");
}
```

### 7.3 執行

```bash
cargo run
```

你會看到一個 `data_lifecycle.log` 檔案，裡面記錄了資料在每一個階段的完整狀態。

### 7.4 預期的 Log 輸出（部分節錄）

```
========================================
 Arrow 資料生命週期追蹤
========================================

=== Step 1: Building Arrays ===
name_builder.len() = 5
score_builder.len() = 5

[After finish()]
names: len=5, null_count=1
scores: len=5, null_count=1
names 的型別: Utf8
scores 的型別: Int32

=== Step 2: Creating RecordBatch ===
RecordBatch: 5 rows x 2 columns
...

=== Step 3: Compute Operations ===
has_score (非 NULL 遮罩): BooleanArray [true, true, false, true, true]
篩選後: 4 rows
排序索引 (降序): UInt32Array [0, 3, 1, 2]
...

=== Step 4: Serialization ===
已寫入 output.csv
CSV 內容:
name,score
Alice,95
Eve,91
Bob,87
Carol,72

已寫入 output.arrow
從 IPC 讀回: 4 rows
...
```

---

## 8. 下一篇預告

在這篇文章中，我們走過了資料在 arrow-rs 裡面「從無到有」的完整旅程：

1. 用 **Builder** 一筆一筆建立資料
2. 封頂成不可變的 **Array**
3. 組合成 **RecordBatch**（表格）
4. 用 **Kernels** 做計算（filter、sort、cast、arithmetic）
5. 用 **CSV / JSON / IPC** 序列化輸出

在下一篇，我們將深入探討 **arrow-rs 的 Parquet 讀寫**——這是大數據世界中最重要的欄式儲存格式。你將學到：

- Parquet 格式的基本結構（Row Group、Column Chunk、Page）
- 如何用 arrow-rs 讀寫 Parquet 檔案
- Parquet 的壓縮與編碼策略
- 如何做 Predicate Pushdown（謂詞下推），只讀你需要的資料

---

## 附錄：本篇提到的源碼路徑一覽

| 模組 | 源碼路徑 | 說明 |
|------|---------|------|
| PrimitiveBuilder | `arrow-array/src/builder/primitive_builder.rs` | 數值型別的建構器 |
| GenericByteBuilder | `arrow-array/src/builder/generic_bytes_builder.rs` | 字串/二進位的建構器 |
| GenericListBuilder | `arrow-array/src/builder/generic_list_builder.rs` | 清單型別的建構器 |
| StructBuilder | `arrow-array/src/builder/struct_builder.rs` | 結構型別的建構器 |
| Array trait | `arrow-array/src/array/mod.rs` | 所有陣列的共同介面 |
| RecordBatch | `arrow-array/src/record_batch.rs` | 表格資料結構 |
| filter | `arrow-select/src/filter.rs` | 篩選 kernel |
| take | `arrow-select/src/take.rs` | 按索引取值 kernel |
| sort | `arrow-ord/src/sort.rs` | 排序 kernel |
| cast | `arrow-cast/src/cast/mod.rs` | 型別轉換 kernel |
| arithmetic | `arrow-arith/src/numeric.rs` | 算術運算 kernel |
| CSV reader | `arrow-csv/src/reader/mod.rs` | CSV 讀取 |
| CSV writer | `arrow-csv/src/writer.rs` | CSV 寫入 |
| JSON reader | `arrow-json/src/reader/mod.rs` | JSON 讀取 |
| JSON writer | `arrow-json/src/writer/mod.rs` | JSON 寫入 |
| IPC writer | `arrow-ipc/src/writer.rs` | IPC 寫入 |
| IPC reader | `arrow-ipc/src/reader.rs` | IPC 讀取 |
