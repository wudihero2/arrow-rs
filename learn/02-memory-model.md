# Arrow 記憶體模型：從硬體到軟體

> **系列文章第 2 篇** -- 目標：徹底理解 Arrow 的記憶體佈局設計哲學，以及它如何把硬體效能榨到極致。

---

## 目錄

1. [為什麼記憶體佈局很重要？（硬體知識）](#1-為什麼記憶體佈局很重要硬體知識)
2. [Arrow 的記憶體分配策略](#2-arrow-的記憶體分配策略)
3. [Buffer 家族](#3-buffer-家族)
4. [資料型別系統](#4-資料型別系統)
5. [ArrayData：底層表示](#5-arraydata底層表示)
6. [實作 Log 觀察記憶體佈局](#6-實作-log-觀察記憶體佈局)
7. [下一篇預告](#7-下一篇預告)

---

## 1. 為什麼記憶體佈局很重要？（硬體知識）

在談 Arrow 的程式碼之前，我們先聊聊硬體。Arrow 的所有設計決策，幾乎都可以追溯到一個核心問題：**如何讓 CPU 最有效率地處理大量資料？**

### 1.1 CPU 快取層級（L1/L2/L3）

想像你在一個超大圖書館裡查資料。你不會每查一筆就跑去書庫拿書，而是會有一套「就近取用」的策略：

```
                    存取速度          容量大小         生活比喻
                ┌──────────┐     ┌──────────┐     ┌──────────────────────────┐
  CPU 暫存器    │  < 1 ns  │     │  ~ 幾 KB │     │ 你腦中正在想的東西       │
                ├──────────┤     ├──────────┤     ├──────────────────────────┤
  L1 快取       │  ~ 1 ns  │     │  ~ 64 KB │     │ 書桌上的便條紙（最快）   │
                ├──────────┤     ├──────────┤     ├──────────────────────────┤
  L2 快取       │  ~ 4 ns  │     │  ~ 256 KB│     │ 書架上常用的書           │
                ├──────────┤     ├──────────┤     ├──────────────────────────┤
  L3 快取       │  ~ 12 ns │     │  ~ 8 MB  │     │ 書房裡的大書櫃           │
                ├──────────┤     ├──────────┤     ├──────────────────────────┤
  主記憶體 RAM  │  ~ 60 ns │     │  ~ 16 GB │     │ 圖書館（走路去拿）       │
                ├──────────┤     ├──────────┤     ├──────────────────────────┤
  SSD 硬碟      │  ~25 us  │     │  ~ 1 TB  │     │ 另一棟大樓的倉庫         │
                └──────────┘     └──────────┘     └──────────────────────────┘
```

**重點**：L1 快取的速度大約是 RAM 的 60 倍！如果你的程式能讓資料盡量待在 L1/L2 快取裡，速度差異是天差地別的。

**Arrow 的對策**：把相同欄位的資料緊密排列在一起（columnar format），這樣 CPU 存取同一欄位的多筆資料時，大部分都會命中快取。

### 1.2 Cache Line 是什麼？為什麼 Arrow 要對齊記憶體？

CPU 從 RAM 讀取資料時，不是一次讀 1 byte，而是一次讀「一整塊」。這一整塊叫做 **Cache Line**。

```
    RAM 中的資料：
    ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┐
    │  A  │  B  │  C  │  D  │  E  │  F  │  G  │  H  │  I  │
    └─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┘

    CPU 讀 D 時，其實一次帶了這整塊回來：
    ┌─────────────────────────────────────────────────┐
    │  A  │  B  │  C  │  D  │  E  │  F  │  G  │  H  │  <-- 一條 Cache Line
    └─────────────────────────────────────────────────┘

    如果資料沒對齊，一筆資料可能橫跨兩條 Cache Line：
    ┌───────────────────────────────┐ ┌───────────────────────────────┐
    │  ...   │  X_前半  │           │ │  X_後半  │  ...             │
    └───────────────────────────────┘ └───────────────────────────────┘
            Cache Line #1                   Cache Line #2

    結果：讀一筆資料要載入兩條 Cache Line，浪費一半頻寬！
```

**不同 CPU 架構的 Cache Line 大小不同**，而 Arrow 針對每種架構都做了最佳對齊。

> 源碼位置：`arrow-buffer/src/alloc/alignment.rs`

```rust
// Intel x86_64：L2D 預取器以 128 bytes 的區塊為單位載入資料
// 所以 Arrow 在 x86_64 上對齊到 128 bytes
#[cfg(target_arch = "x86_64")]
pub const ALIGNMENT: usize = 1 << 7;  // = 128

// Apple M 系列 (aarch64)：Cache Line 是 64 bytes
#[cfg(target_arch = "aarch64")]
pub const ALIGNMENT: usize = 1 << 6;  // = 64

// 32 位元 x86：也是 64 bytes
#[cfg(target_arch = "x86")]
pub const ALIGNMENT: usize = 1 << 6;  // = 64

// RISC-V 64 位元：同樣是 64 bytes
#[cfg(target_arch = "riscv64")]
pub const ALIGNMENT: usize = 1 << 6;  // = 64

// IBM s390x 大型機：256 bytes
#[cfg(target_arch = "s390x")]
pub const ALIGNMENT: usize = 1 << 8;  // = 256
```

**白話文**：Arrow 的記憶體分配保證每塊資料的起始位址都是 Cache Line 大小的整數倍。就像停車位畫在固定格線上，車子停好後不會跨線佔到隔壁的位子。

### 1.3 SIMD 向量化是什麼？

SIMD = **S**ingle **I**nstruction, **M**ultiple **D**ata（一條指令，多筆資料）。

```
    傳統做法（逐一處理）：
    ┌───┐   ┌───┐   結果
    │ 1 │ + │ 5 │ = │ 6 │    第 1 次加法
    │ 2 │ + │ 6 │ = │ 8 │    第 2 次加法
    │ 3 │ + │ 7 │ = │10 │    第 3 次加法
    │ 4 │ + │ 8 │ = │12 │    第 4 次加法
    └───┘   └───┘             共 4 次運算

    SIMD 做法（一次處理四個）：
    ┌───┬───┬───┬───┐     ┌───┬───┬───┬───┐     ┌───┬───┬───┬───┐
    │ 1 │ 2 │ 3 │ 4 │  +  │ 5 │ 6 │ 7 │ 8 │  =  │ 6 │ 8 │10 │12 │
    └───┴───┴───┴───┘     └───┴───┴───┴───┘     └───┴───┴───┴───┘
         一條 SIMD 指令搞定！速度提升 4 倍！
```

**為什麼記憶體對齊能幫助 SIMD？**

SIMD 指令要求資料必須對齊到特定邊界（例如 128-bit 指令要求 16-byte 對齊，256-bit 指令要求 32-byte 對齊）。如果資料沒對齊，CPU 不是報錯就是要多做一步修正，速度就慢了。

Arrow 保證所有 Buffer 都對齊到 Cache Line 邊界（至少 64 bytes），這遠遠超過 SIMD 的最低要求，所以 SIMD 指令可以直接用，不需要擔心對齊問題。

### 1.4 Prefetcher 預取器是什麼？

CPU 裡有一個聰明的小幫手叫 **Prefetcher（預取器）**。它會觀察你的記憶體存取模式，猜你接下來要什麼資料，然後提前去 RAM 拿。

```
    你正在讀位址 0, 64, 128, 192, ...

    預取器觀察到：「哦，他在連續讀！」

    於是預取器偷偷提前去拿 256, 320, 384, ...

    等你真的要用 256 時，資料已經在快取裡了！
```

**Arrow 的對策**：
- 資料連續排列（columnar），讓預取器很容易猜到模式
- 記憶體對齊到 Cache Line 邊界，讓預取器不會浪費載入

> 源碼中的註解（`arrow-buffer/src/alloc/alignment.rs` 第 18-24 行）直接提到了這一點：
> ```
> // Memory allocation should align well with usage pattern of cache access
> // and block sizes on layers of storage levels from registers to non-volatile
> // memory. These alignments are all cache aware alignments...
> // This approach mimics Intel TBB's cache_aligned_allocator which exploits
> // cache locality and minimizes prefetch signals resulting in less round
> // trip time between the layers of storage.
> ```

---

## 2. Arrow 的記憶體分配策略

理解了硬體背景，我們來看 Arrow 的原始碼是怎麼落實這些設計的。

### 2.1 ALIGNMENT 常數

> 源碼位置：`arrow-buffer/src/alloc/alignment.rs`

這個檔案定義了一個常數 `ALIGNMENT`，它根據目標 CPU 架構在編譯時決定對齊值：

| 架構 | ALIGNMENT (bytes) | 說明 |
|------|-------------------|------|
| x86_64 (Intel/AMD 64位元) | 128 | L2D streamer 以 128 bytes 為區塊 |
| aarch64 (Apple M 系列/ARM) | 64 | 統一的 Cache Line 大小 |
| x86 (32位元 Intel) | 64 | 較舊的架構 |
| s390x (IBM 大型機) | 256 | 大型機的 Cache Line 較大 |
| riscv64 | 64 | 新興架構 |
| wasm32 | 64 | WebAssembly 虛擬機 |

**重點：所有 Arrow 的 Buffer 都會對齊到這個值。** 這是整個記憶體管理系統的基石。

### 2.2 Deallocation -- 記憶體如何被釋放

> 源碼位置：`arrow-buffer/src/alloc/mod.rs`

```rust
/// 記憶體釋放模式
pub(crate) enum Deallocation {
    /// 由 Rust 標準分配器分配的記憶體
    /// Layout 記錄了分配的大小和對齊方式
    Standard(Layout),

    /// 從外部來源（例如 C/C++ 透過 FFI）傳入的記憶體
    /// Arc<dyn Allocation> 持有外部記憶體的所有權
    /// usize 記錄分配大小（用於記憶體使用量報告）
    Custom(Arc<dyn Allocation>, usize),
}
```

**白話文解釋**：

想像你有兩種書：
- **Standard（自己買的書）**：你自己去書店買的，用完了你自己去退。Rust 的標準分配器負責 allocate 和 deallocate。
- **Custom（別人借你的書）**：朋友從他的圖書館借給你的書，你不能去書店退，要還給朋友讓他處理。這就是 FFI（外部函式介面）的場景 -- 記憶體可能是 Python、Java、C++ 分配的，Arrow 只是借來用，釋放的責任在原始擁有者。

這個設計讓 Arrow 可以實現**零複製互操作**：Python 分配的記憶體，Rust 可以直接讀，不需要複製一份。

### 2.3 Bytes 結構 -- 最底層的記憶體持有者

> 源碼位置：`arrow-buffer/src/bytes.rs`

```rust
/// 一塊連續的、固定大小的、不可變的記憶體區域，
/// 而且知道怎麼釋放自己。
pub struct Bytes {
    /// 指向記憶體區域開頭的指標
    ptr: NonNull<u8>,

    /// 這塊記憶體可見的位元組數
    len: usize,

    /// 如何釋放這塊記憶體
    deallocation: Deallocation,
}
```

`Bytes` 是整個 Buffer 體系的**地基**。它的職責很單純：

1. **持有一塊記憶體的指標**（`ptr`）
2. **知道這塊記憶體多大**（`len`）
3. **知道怎麼釋放它**（`deallocation`）

當 `Bytes` 被 `drop`（Rust 的析構函式）時，它會根據 `deallocation` 的類型決定怎麼做：

```rust
impl Drop for Bytes {
    fn drop(&mut self) {
        match &self.deallocation {
            // 自己分配的：用 Rust 的 dealloc 釋放
            Deallocation::Standard(layout) => match layout.size() {
                0 => {} // 空的就不用管
                _ => unsafe { std::alloc::dealloc(self.ptr.as_ptr(), *layout) },
            },
            // 外部分配的：什麼都不做！
            // 讓 Arc<dyn Allocation> 的引用計數歸零時自動呼叫 drop
            Deallocation::Custom(_allocation, _size) => (),
        }
    }
}
```

**完整的記憶體管理層級圖**：

```
    ┌─────────────────────────────────────────────┐
    │           使用者程式碼                        │
    │     （建立 Array、做計算）                    │
    └─────────────────┬───────────────────────────┘
                      │
    ┌─────────────────▼───────────────────────────┐
    │          Buffer / MutableBuffer              │
    │    （高階 API：切片、共享、型別安全）          │
    └─────────────────┬───────────────────────────┘
                      │
    ┌─────────────────▼───────────────────────────┐
    │               Bytes                          │
    │     （底層記憶體持有：ptr + len + dealloc）    │
    └─────────────────┬───────────────────────────┘
                      │
    ┌─────────────────▼───────────────────────────┐
    │         std::alloc / Custom                  │
    │    （實際的記憶體分配，對齊到 ALIGNMENT）      │
    └─────────────────────────────────────────────┘
```

---

## 3. Buffer 家族

Arrow 的 Buffer 體系是一個精心設計的家族，每個成員都有特定的職責。

### 3.1 MutableBuffer -- 可變的記憶體區塊

> 源碼位置：`arrow-buffer/src/buffer/mutable.rs`

**白話文**：`MutableBuffer` 就像一個可以「長大」的陣列。你可以一直往裡面塞東西，它會自動擴容。

```rust
pub struct MutableBuffer {
    // 指向記憶體的指標（如果容量為 0 則是 dangling pointer）
    data: NonNull<u8>,
    // 目前已經寫入了多少 bytes
    len: usize,
    // 記憶體佈局（包含容量和對齊方式）
    layout: Layout,
}
```

#### 容量管理策略

`MutableBuffer` 有兩個聰明的策略來管理記憶體：

**策略 1：容量向上對齊到 64 的倍數**

```rust
// 在 with_capacity 中：
let capacity = bit_util::round_upto_multiple_of_64(capacity);
```

就算你只要 1 byte，Arrow 也會分配至少 64 bytes。為什麼？因為：
- 64 是大多數架構的 Cache Line 大小
- 避免為了小量資料做太多次分配
- 保證 SIMD 友好

```
    你要求 10 bytes:
    ┌──────────────────────────────────────────────────────────────────┐
    │ 你的 10 bytes │              剩餘 54 bytes 備用空間              │
    └──────────────────────────────────────────────────────────────────┘
    ◄───────────────────── 實際分配 64 bytes ────────────────────────►
```

**策略 2：翻倍成長**

當空間不夠時，新容量是：`max(round_up_64(需要的容量), 舊容量 * 2)`

```rust
// 在 reserve 中：
pub fn reserve(&mut self, additional: usize) {
    let required_cap = self.len + additional;
    if required_cap > self.layout.size() {
        // 先算出最小需要的容量，對齊到 64
        let new_capacity = bit_util::round_upto_multiple_of_64(required_cap);
        // 再跟「舊容量翻倍」取最大值
        let new_capacity = std::cmp::max(new_capacity, self.layout.size() * 2);
        self.reallocate(new_capacity)
    }
}
```

翻倍成長的好處是**攤銷常數時間**（amortized O(1)）：每次擴容的成本分攤到之後的 push 操作中，平均下來每次 push 只花常數時間。

```
    成長過程範例：
    容量 64 → push 到滿 → 擴容到 128
    容量 128 → push 到滿 → 擴容到 256
    容量 256 → push 到滿 → 擴容到 512
    ...以此類推
```

#### 重要方法

```rust
// push：在尾端加入一個元素
let mut buf = MutableBuffer::new(0);
buf.push(42u32);   // 現在 buf 裡有 4 bytes（u32 佔 4 bytes）

// extend_from_slice：一次加入一整個切片
buf.extend_from_slice(&[1u32, 2, 3]);  // 再加 12 bytes

// reserve：預先確保有足夠空間
buf.reserve(1000);  // 確保至少還能再放 1000 bytes
```

### 3.2 Buffer -- 不可變的共享記憶體

> 源碼位置：`arrow-buffer/src/buffer/immutable.rs`

`Buffer` 是 Arrow 中最重要的記憶體單元。一旦從 `MutableBuffer` 轉換而來，它就**不可變**了，但可以被多個地方**共享**。

```rust
pub struct Buffer {
    /// 內部的 Bytes，用 Arc（原子引用計數）包裹
    /// Arc 讓多個 Buffer 可以共享同一塊記憶體
    data: Arc<Bytes>,

    /// 指向資料的指標
    /// 注意：這可能不等於 data.ptr()，因為切片操作會移動它
    ptr: *const u8,

    /// 這個 Buffer 看到的位元組長度
    length: usize,
}
```

#### 為什麼存 `ptr` 而不是 `offset`？

這是一個很精妙的優化。來看原始碼中的註解：

```rust
/// We store a pointer instead of an offset to avoid pointer arithmetic
/// which causes LLVM to fail to vectorise code correctly
```

**白話文**：如果存 `offset`，每次讀取資料時 CPU 要做一次加法（`base_ptr + offset`）。LLVM 編譯器在做向量化優化時，這個額外的加法會讓它「搞混」，無法正確生成 SIMD 指令。直接存 `ptr` 就不需要這步加法，LLVM 可以更輕鬆地向量化。

#### 零複製切片

`Buffer` 的 `slice()` 操作是 **O(1)** -- 它不複製任何資料！

```rust
pub fn slice(&self, offset: usize) -> Self {
    let mut s = self.clone();   // clone 只是增加 Arc 的引用計數，O(1)
    s.advance(offset);          // 移動指標，O(1)
    s
}

pub fn advance(&mut self, offset: usize) {
    self.length -= offset;
    self.ptr = unsafe { self.ptr.add(offset) };  // 只是移動指標！
}
```

```
    原始 Buffer：
    data (Arc<Bytes>) ──► ┌───┬───┬───┬───┬───┬───┬───┬───┐
                          │ A │ B │ C │ D │ E │ F │ G │ H │
    ptr ──────────────► ▲ └───┴───┴───┴───┴───┴───┴───┴───┘
    length = 8

    slice(3) 之後：
    data (Arc<Bytes>) ──► ┌───┬───┬───┬───┬───┬───┬───┬───┐
    （共享同一塊記憶體！）  │ A │ B │ C │ D │ E │ F │ G │ H │
    ptr ──────────────────────────────► ▲ └───┴───┴───┴───┘
    length = 5

    注意：記憶體沒有被複製！兩個 Buffer 指向同一塊 Bytes。
    Arc 的引用計數從 1 變成 2。
```

### 3.3 ScalarBuffer\<T\> -- 強型別的 Buffer

> 源碼位置：`arrow-buffer/src/buffer/scalar.rs`

`Buffer` 本身是「一堆 bytes」，沒有型別資訊。`ScalarBuffer<T>` 加上了型別：

```rust
pub struct ScalarBuffer<T: ArrowNativeType> {
    /// 底層的無型別 Buffer
    buffer: Buffer,
    /// 型別標記（PhantomData 不佔空間，只是告訴編譯器「我代表 T 型別」）
    phantom: PhantomData<T>,
}
```

**使用範例**：

```rust
// 建立一個 i32 的 ScalarBuffer
let buf = ScalarBuffer::from(vec![1i32, 2, 3, 4, 5]);

// 可以像一般的 &[i32] 使用！
assert_eq!(buf[0], 1);
assert_eq!(buf[3], 4);
assert_eq!(buf.len(), 5);  // 5 個 i32 元素（不是 20 bytes）

// 零複製切片
let sliced = buf.slice(1, 3);  // [2, 3, 4]
```

**白話文**：`ScalarBuffer<i32>` 就是一個「裝 i32 的只讀陣列」，底層仍然是 `Buffer`（一堆 bytes），但對外提供 `&[i32]` 的介面，讓你不需要手動做型別轉換。

### 3.4 BooleanBuffer -- 位元打包的布林值

> 源碼位置：`arrow-buffer/src/buffer/boolean.rs`

一般的 `bool` 在 Rust 中佔 1 byte（8 bits），但 Arrow 用**位元打包**（bit-packing）把 8 個 bool 塞進 1 byte：

```rust
pub struct BooleanBuffer {
    /// 底層的 Buffer（存放位元資料的 bytes）
    buffer: Buffer,
    /// 起始偏移量（以 bit 為單位，不是 byte！）
    bit_offset: usize,
    /// 長度（以 bit 為單位）
    bit_len: usize,
}
```

**位元打包圖解**：

```
    8 個布林值：[true, true, false, false, true, true, true, false]

    傳統做法（1 bool = 1 byte = 8 bits）：
    ┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
    │ 00000001 │ 00000001 │ 00000000 │ 00000000 │ 00000001 │ 00000001 │ 00000001 │ 00000000 │
    └──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
    佔 8 bytes！

    Arrow 的位元打包（8 bools = 1 byte = 8 bits）：
    ┌──────────┐
    │ 01110011 │   <-- 只佔 1 byte！省了 8 倍空間！
    └──────────┘
     ▲
     │
     └── 小端位元序（Least Significant Bit first）：
         bit 0 (最低位) = 1 → true   （第 1 個值）
         bit 1           = 1 → true   （第 2 個值）
         bit 2           = 0 → false  （第 3 個值）
         bit 3           = 0 → false  （第 4 個值）
         bit 4           = 1 → true   （第 5 個值）
         bit 5           = 1 → true   （第 6 個值）
         bit 6           = 1 → true   （第 7 個值）
         bit 7 (最高位) = 0 → false  （第 8 個值）
```

**小端位元序（LSB first）**：第一個布林值放在最低位，第八個放在最高位。這是 Arrow 規範定義的。

**為什麼要位元打包？**
- 省 8 倍記憶體
- 更快的 Cache 利用率（同樣的 Cache Line 能放 8 倍的布林值）
- SIMD 可以一次處理 64 個布林值（一個 u64 = 64 bits）

### 3.5 NullBuffer -- 有效性位圖

> 源碼位置：`arrow-buffer/src/buffer/null.rs`

在 Arrow 中，任何值都可能是 NULL（空值）。NullBuffer 就是記錄「哪些位置是 NULL」的位圖。

```rust
pub struct NullBuffer {
    /// 底層的 BooleanBuffer
    /// true  = 值存在（非 NULL）
    /// false = 值是 NULL
    buffer: BooleanBuffer,

    /// 緩存的 null 計數（避免每次都重新計算）
    null_count: usize,
}
```

**圖解**：

```
    資料：  [42, NULL, 7, NULL, NULL, 100]

    NullBuffer（有效性位圖）：
    ┌───┬───┬───┬───┬───┬───┐
    │ 1 │ 0 │ 1 │ 0 │ 0 │ 1 │
    └───┴───┴───┴───┴───┴───┘
      ▲   ▲   ▲   ▲   ▲   ▲
      │   │   │   │   │   │
     42  NULL  7  NULL NULL 100
    有效 空值 有效 空值 空值 有效

    null_count = 3（緩存起來，不用每次數）
```

**為什麼要緩存 null_count？**

很多操作需要知道有多少 NULL（例如決定是否需要特殊處理 NULL），如果每次都掃一遍位圖，對大量資料來說很浪費。建立 NullBuffer 時計算一次，之後就直接查。

```rust
impl NullBuffer {
    /// 建立 NullBuffer 時就計算好 null_count
    pub fn new(buffer: BooleanBuffer) -> Self {
        let null_count = buffer.len() - buffer.count_set_bits();
        Self { buffer, null_count }
    }

    /// O(1) 取得 null 的數量
    pub fn null_count(&self) -> usize {
        self.null_count
    }
}
```

### 3.6 OffsetBuffer\<O\> -- 變長資料的偏移量

> 源碼位置：`arrow-buffer/src/buffer/offset.rs`

字串、列表等「變長型別」的長度不固定，Arrow 用 **N+1 個偏移值** 來表示 N 個元素的邊界。

```rust
/// 一個非空的、單調遞增的正整數 Buffer
pub struct OffsetBuffer<O: ArrowNativeType>(ScalarBuffer<O>);
```

**圖解：字串陣列 ["hi", "world", "", "!"]**

```
    offsets（5 個值，表示 4 個字串的邊界）：
    ┌───┬───┬───┬───┬───┐
    │ 0 │ 2 │ 7 │ 7 │ 8 │
    └─┬─┴─┬─┴─┬─┴─┬─┴─┬─┘
      │   │   │   │   │
      │   │   │   │   └── 第 4 個字串結束於 offset 8
      │   │   │   └────── 第 3 個字串 "" 開始和結束都在 7（空字串！）
      │   │   └────────── 第 2 個字串結束於 offset 7
      │   └────────────── 第 1 個字串結束於 offset 2
      └────────────────── 所有字串的資料從 offset 0 開始

    data buffer（所有字串拼接在一起）：
    ┌───┬───┬───┬───┬───┬───┬───┬───┐
    │ h │ i │ w │ o │ r │ l │ d │ ! │
    └───┴───┴───┴───┴───┴───┴───┴───┘
    0   1   2   3   4   5   6   7   8

    取第 i 個字串：data[offsets[i] .. offsets[i+1]]
    取 "world"：  data[offsets[1] .. offsets[2]] = data[2..7] = "world"
    取 ""：       data[offsets[2] .. offsets[3]] = data[7..7] = ""（空的！）
```

**為什麼是 N+1 個偏移值？**

因為第 i 個元素的起始位置是 `offsets[i]`，結束位置是 `offsets[i+1]`。所以 N 個元素需要 N+1 個邊界值。這就像有 N 個房間需要 N+1 面牆。

---

## 4. 資料型別系統

### 4.1 DataType -- 所有支援的型別

> 源碼位置：`arrow-schema/src/datatype.rs`（第 96 行起）

Arrow 的 `DataType` 是一個 Rust 枚舉（enum），列出了所有支援的資料型別：

```rust
pub enum DataType {
    // ========================
    // 空值型
    // ========================
    Null,               // 所有值都是 NULL，不佔空間

    // ========================
    // 布林型
    // ========================
    Boolean,            // true / false，位元打包（8 個佔 1 byte）

    // ========================
    // 整數型（有號）
    // ========================
    Int8,               // -128 ~ 127，佔 1 byte
    Int16,              // -32,768 ~ 32,767，佔 2 bytes
    Int32,              // 約 -21 億 ~ 21 億，佔 4 bytes
    Int64,              // 超大範圍，佔 8 bytes

    // ========================
    // 整數型（無號）
    // ========================
    UInt8,              // 0 ~ 255，佔 1 byte
    UInt16,             // 0 ~ 65,535，佔 2 bytes
    UInt32,             // 0 ~ 約 42 億，佔 4 bytes
    UInt64,             // 超大範圍，佔 8 bytes

    // ========================
    // 浮點數型
    // ========================
    Float16,            // 半精度浮點數，佔 2 bytes（常用於機器學習）
    Float32,            // 單精度浮點數，佔 4 bytes（一般計算夠用）
    Float64,            // 雙精度浮點數，佔 8 bytes（需要高精度時用）

    // ========================
    // 時間型
    // ========================
    Timestamp(TimeUnit, Option<Arc<str>>),
                        // 時間戳：自 1970-01-01 以來的經過時間
                        // TimeUnit 可以是 Second/Millisecond/Microsecond/Nanosecond
                        // Option<Arc<str>> 是時區（例如 "UTC", "Asia/Taipei"）

    Date32,             // 日期：自 1970-01-01 以來的天數（佔 4 bytes）
    Date64,             // 日期：自 1970-01-01 以來的毫秒數（佔 8 bytes）
    Time32(TimeUnit),   // 一天中的時間（秒或毫秒，佔 4 bytes）
    Time64(TimeUnit),   // 一天中的時間（微秒或奈秒，佔 8 bytes）
    Duration(TimeUnit), // 持續時間
    Interval(IntervalUnit),
                        // 日曆間隔（月、日、奈秒的組合）

    // ========================
    // 精確小數型
    // ========================
    Decimal32(u8, i8),  // 32 位元精確小數（precision 精度, scale 小數位數）
    Decimal64(u8, i8),  // 64 位元精確小數
    Decimal128(u8, i8), // 128 位元精確小數（最常用，如金融場景）
    Decimal256(u8, i8), // 256 位元精確小數

    // ========================
    // 字串型
    // ========================
    Utf8,               // 可變長度 UTF-8 字串（offsets 用 i32，最大 2GB）
    LargeUtf8,          // 可變長度 UTF-8 字串（offsets 用 i64，最大超大）
    Utf8View,           // 新式字串（內聯短字串，長字串用 view 指向）

    // ========================
    // 二進位型
    // ========================
    Binary,             // 可變長度二進位資料（最大 2GB）
    LargeBinary,        // 可變長度二進位資料（超大）
    FixedSizeBinary(i32),
                        // 固定長度二進位資料（每個值佔 N bytes）
    BinaryView,         // 新式二進位資料（類似 Utf8View）

    // ========================
    // 嵌套型
    // ========================
    List(FieldRef),     // 可變長度列表（像是列表中的列表）
                        // 例如 List<Int32> = [[1,2], [3], [4,5,6]]
    LargeList(FieldRef),// 大型列表（offsets 用 i64）
    ListView(FieldRef), // 列表的另一種表示法
    LargeListView(FieldRef),
    FixedSizeList(FieldRef, i32),
                        // 固定長度列表（每個列表固定 N 個元素）
    Struct(Fields),     // 結構體（多個欄位的組合，像是資料庫的一列）
    Union(UnionFields, UnionMode),
                        // 聯合型別（多種型別之一）
    Map(FieldRef, bool),// 鍵值對映射（像是 JSON 的 object）

    // ========================
    // 特殊型
    // ========================
    Dictionary(Box<DataType>, Box<DataType>),
                        // 字典編碼（用小整數索引來代表重複的值）
                        // 例如：["apple","banana","apple","apple"]
                        //       用 [0, 1, 0, 0] + dict=["apple","banana"]

    RunEndEncoded(FieldRef, FieldRef),
                        // 行程編碼（連續重複的值壓縮存放）
}
```

**最常用的型別白話文總結**：

| 你想存什麼 | 用什麼型別 | 佔多少空間 |
|-----------|-----------|-----------|
| 整數 | Int32 | 每個值 4 bytes |
| 小數 / 金額 | Decimal128(38, 10) | 每個值 16 bytes |
| 文字 | Utf8 | 依文字長度，另加 offset 每個 4 bytes |
| 日期 | Date32 | 每個值 4 bytes |
| 時間戳 | Timestamp(Nanosecond, Some("UTC")) | 每個值 8 bytes |
| 是/否 | Boolean | 每 8 個值佔 1 byte |
| 列表 | List(Field::new("item", Int32, true)) | offset + 子陣列 |

### 4.2 Field -- 一個欄位的描述

> 源碼位置：`arrow-schema/src/field.rs`

```rust
pub struct Field {
    name: String,                      // 欄位名稱，例如 "age"
    data_type: DataType,               // 資料型別，例如 Int32
    nullable: bool,                    // 是否允許 NULL
    metadata: HashMap<String, String>, // 額外的 metadata
}
```

**白話文**：一個 `Field` 就是一個欄位的「設計圖紙」，告訴你這個欄位叫什麼名字、放什麼型別的資料、能不能是空值。

```
    Field {
        name: "age",
        data_type: Int32,
        nullable: true,     // 年齡可以是未知的
        metadata: {}
    }
```

### 4.3 Schema -- 表格的設計圖

> 源碼位置：`arrow-schema/src/schema.rs`

```rust
pub struct Schema {
    /// 多個 Field 的集合
    pub fields: Fields,
    /// 表格層級的 metadata
    pub metadata: HashMap<String, String>,
}
```

**白話文**：`Schema` 是一張表格的「設計藍圖」，定義了每個欄位的名稱、型別和規則。

```
    Schema = 表格設計圖
    ┌──────────────────────────────────────────┐
    │  fields:                                 │
    │  ┌───────────────────────────────────┐   │
    │  │ Field("name",  Utf8,    false)    │   │   名字不能是 NULL
    │  ├───────────────────────────────────┤   │
    │  │ Field("age",   Int32,   true)     │   │   年齡可以是 NULL
    │  ├───────────────────────────────────┤   │
    │  │ Field("email", Utf8,    true)     │   │   email 可以是 NULL
    │  ├───────────────────────────────────┤   │
    │  │ Field("score", Float64, false)    │   │   分數不能是 NULL
    │  └───────────────────────────────────┘   │
    │  metadata: {"source": "user_db"}         │
    └──────────────────────────────────────────┘
```

---

## 5. ArrayData：底層表示

> 源碼位置：`arrow-data/src/data.rs`（第 205 行起）

`ArrayData` 是 Arrow 陣列的**底層表示**。不管你用的是 `Int32Array`、`StringArray` 還是 `ListArray`，底層都是 `ArrayData`。

```rust
pub struct ArrayData {
    /// 什麼型別（例如 Int32, Utf8, List...）
    data_type: DataType,

    /// 幾個元素
    len: usize,

    /// 從第幾個元素開始（用於零複製切片）
    offset: usize,

    /// 實際的資料 Buffer（不同型別有不同數量的 buffer）
    buffers: Vec<Buffer>,

    /// 子陣列（只有嵌套型別才有，例如 List 的子元素）
    child_data: Vec<ArrayData>,

    /// NULL 位圖（哪些位置是 NULL）
    nulls: Option<NullBuffer>,
}
```

### 不同型別的 Buffer 組成

**Int32Array（固定長度整數）**：最簡單的情況

```
    ArrayData {
        data_type: Int32,
        len: 5,
        offset: 0,
        buffers: [ values_buffer ],    // 1 個 buffer，存放 i32 值
        child_data: [],                // 沒有子陣列
        nulls: Some(null_buffer),      // NULL 位圖
    }

    記憶體佈局：
    ┌─────────────────────────────────────────────────────────┐
    │                     values_buffer                        │
    │  ┌──────┬──────┬──────┬──────┬──────┐                   │
    │  │  42  │  0   │  7   │  0   │ 100  │                   │
    │  │(4 B) │(4 B) │(4 B) │(4 B) │(4 B) │                   │
    │  └──────┴──────┴──────┴──────┴──────┘                   │
    └─────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────┐
    │                     null_buffer                          │
    │  ┌───┬───┬───┬───┬───┐                                  │
    │  │ 1 │ 0 │ 1 │ 0 │ 1 │  (1=有效, 0=NULL)               │
    │  └───┴───┴───┴───┴───┘                                  │
    └─────────────────────────────────────────────────────────┘

    邏輯值：[42, NULL, 7, NULL, 100]
```

**StringArray（可變長度字串）**：用 offsets + data 兩個 buffer

```
    ArrayData {
        data_type: Utf8,
        len: 3,
        offset: 0,
        buffers: [ offsets_buffer, data_buffer ],  // 2 個 buffer
        child_data: [],
        nulls: None,   // 這個例子沒有 NULL
    }

    記憶體佈局：
    ┌─────────────────────────────────────────────────────────┐
    │                   offsets_buffer (i32)                    │
    │  ┌──────┬──────┬──────┬──────┐                           │
    │  │   0  │   2  │   7  │   8  │   <-- N+1 = 4 個偏移值   │
    │  └──────┴──────┴──────┴──────┘       表示 3 個字串       │
    └─────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────┐
    │                    data_buffer (u8)                       │
    │  ┌───┬───┬───┬───┬───┬───┬───┬───┐                      │
    │  │ h │ i │ w │ o │ r │ l │ d │ ! │                      │
    │  └───┴───┴───┴───┴───┴───┴───┴───┘                      │
    │   0   1   2   3   4   5   6   7                          │
    └─────────────────────────────────────────────────────────┘

    字串 #0: data[0..2]  = "hi"
    字串 #1: data[2..7]  = "world"
    字串 #2: data[7..8]  = "!"
```

**ListArray（嵌套列表）**：用 offsets + child_data

```
    邏輯值：[[1, 2], [3], [4, 5, 6]]

    ArrayData {
        data_type: List(Field::new("item", Int32, true)),
        len: 3,
        offset: 0,
        buffers: [ offsets_buffer ],      // 1 個 buffer（offsets）
        child_data: [ child_array_data ], // 1 個子陣列（存放所有元素）
        nulls: None,
    }

    記憶體佈局：
    ┌─────────────────────────────────────────────────────────┐
    │                  offsets_buffer (i32)                     │
    │  ┌──────┬──────┬──────┬──────┐                           │
    │  │   0  │   2  │   3  │   6  │   <-- 4 個偏移值          │
    │  └──────┴──────┴──────┴──────┘                           │
    └──────┬──────────────────────────────────────────────────┘
           │  offsets 指向 child 的位置
           ▼
    ┌─────────────────────────────────────────────────────────┐
    │         child_data (Int32Array)                           │
    │  ┌──────┬──────┬──────┬──────┬──────┬──────┐            │
    │  │   1  │   2  │   3  │   4  │   5  │   6  │            │
    │  └──────┴──────┴──────┴──────┴──────┴──────┘            │
    │    0      1      2      3      4      5                  │
    └─────────────────────────────────────────────────────────┘

    列表 #0: child[0..2]  = [1, 2]
    列表 #1: child[2..3]  = [3]
    列表 #2: child[3..6]  = [4, 5, 6]
```

**完整的 Buffer 組成速查表**：

```
    ┌─────────────────────┬──────────────────────┬──────────────┐
    │     Array 型別      │      buffers         │  child_data  │
    ├─────────────────────┼──────────────────────┼──────────────┤
    │ Int32Array          │ [values]             │ []           │
    │ Float64Array        │ [values]             │ []           │
    │ BooleanArray        │ [values(bit-packed)] │ []           │
    │ StringArray (Utf8)  │ [offsets, data]      │ []           │
    │ BinaryArray         │ [offsets, data]      │ []           │
    │ ListArray           │ [offsets]            │ [child]      │
    │ StructArray         │ []                   │ [child x N]  │
    │ FixedSizeBinaryArray│ [values]             │ []           │
    │ DictionaryArray     │ [keys]               │ []           │
    │ NullArray           │ []                   │ []           │
    └─────────────────────┴──────────────────────┴──────────────┘
```

---

## 6. 實作 Log 觀察記憶體佈局

讓我們寫一個小程式來實際觀察 Arrow 的記憶體行為。把以下內容存為 `examples/memory_observe.rs`：

```rust
//! 觀察 Arrow 記憶體佈局的範例程式
//!
//! 執行方式：
//!   cargo run --example memory_observe 2>&1 | tee memory_model.log
//!
//! 這個程式會印出各種 Arrow 結構的記憶體位址、大小、對齊情況。

use arrow_buffer::{Buffer, MutableBuffer, ScalarBuffer, BooleanBuffer, NullBuffer, OffsetBuffer};
use arrow_buffer::alloc::ALIGNMENT;

fn main() {
    println!("=== Arrow 記憶體模型觀察 ===\n");

    // ── 1. 觀察 ALIGNMENT 常數 ──
    println!("【1】目前平台的 ALIGNMENT = {} bytes", ALIGNMENT);
    println!("     (這是 Cache Line 對齊大小)\n");

    // ── 2. 觀察 MutableBuffer 的容量管理 ──
    println!("【2】MutableBuffer 容量管理");
    let buf = MutableBuffer::new(1);
    println!("     要求 1 byte，實際容量 = {} bytes", buf.capacity());
    println!("     位址 = {:p}", buf.as_ptr());
    println!("     位址對齊到 ALIGNMENT？ = {}",
             buf.as_ptr() as usize % ALIGNMENT == 0);

    let buf = MutableBuffer::new(100);
    println!("     要求 100 bytes，實際容量 = {} bytes", buf.capacity());

    let buf = MutableBuffer::new(0);
    println!("     要求 0 bytes，實際容量 = {} bytes\n", buf.capacity());

    // ── 3. 觀察 Buffer 的零複製切片 ──
    println!("【3】Buffer 零複製切片");
    let data = vec![1i32, 2, 3, 4, 5, 6, 7, 8];
    let buffer = Buffer::from_vec(data);
    println!("     原始 Buffer：ptr={:p}, len={}, capacity={}",
             buffer.as_ptr(), buffer.len(), buffer.capacity());

    let sliced = buffer.slice(8);  // 跳過 8 bytes = 跳過 2 個 i32
    println!("     slice(8) 後：ptr={:p}, len={}, capacity={}",
             sliced.as_ptr(), sliced.len(), sliced.capacity());

    // 驗證是同一塊記憶體
    let ptr_diff = sliced.as_ptr() as usize - buffer.as_ptr() as usize;
    println!("     指標差 = {} bytes（等於 2 個 i32）", ptr_diff);
    println!("     是零複製？ = {}\n", ptr_diff == 8);

    // ── 4. 觀察 ScalarBuffer 的型別安全 ──
    println!("【4】ScalarBuffer<i32>");
    let scalar_buf = ScalarBuffer::from(vec![10i32, 20, 30, 40]);
    println!("     元素數量 = {} 個 i32", scalar_buf.len());
    println!("     底層 bytes = {} bytes", scalar_buf.inner().len());
    println!("     第一個元素 = {}", scalar_buf[0]);
    println!("     第三個元素 = {}\n", scalar_buf[2]);

    // ── 5. 觀察 BooleanBuffer 的位元打包 ──
    println!("【5】BooleanBuffer 位元打包");
    let bools = vec![true, true, false, false, true, true, true, false];
    let bool_buf = BooleanBuffer::from(bools);
    println!("     8 個布林值，佔 {} byte(s)（不含 metadata）",
             bool_buf.inner().len());
    println!("     第一個值 = {} (應為 true)", bool_buf.value(0));
    println!("     第三個值 = {} (應為 false)", bool_buf.value(2));

    // 觀察 16 個布林值
    let bools16: Vec<bool> = (0..16).map(|i| i % 3 == 0).collect();
    let bool_buf16 = BooleanBuffer::from(bools16);
    println!("     16 個布林值，佔 {} byte(s)\n", bool_buf16.inner().len());

    // ── 6. 觀察 NullBuffer ──
    println!("【6】NullBuffer");
    let nulls = NullBuffer::from(vec![true, false, true, false, false, true]);
    println!("     6 個值，null_count = {}", nulls.null_count());
    println!("     位置 0 是 NULL？ = {}", nulls.is_null(0));
    println!("     位置 1 是 NULL？ = {}\n", nulls.is_null(1));

    // ── 7. 觀察 OffsetBuffer ──
    println!("【7】OffsetBuffer（字串 offsets 範例）");
    let offsets = OffsetBuffer::<i32>::from_lengths([2, 5, 0, 1]);
    println!("     4 個字串的長度：[2, 5, 0, 1]");
    println!("     offset buffer = {:?}", offsets.as_ref());
    println!("     （意思是：data[0..2], data[2..7], data[7..7], data[7..8]）\n");

    // ── 8. 各種型別的 Buffer 大小 ──
    println!("【8】各種 Array 的 Buffer 大小比較");
    println!("     (假設都存 1000 個元素)\n");

    let n = 1000;

    // Int32：每個值 4 bytes
    let int_buf = Buffer::from_vec(vec![0i32; n]);
    println!("     Int32Array:    values={:>6} bytes", int_buf.len());

    // Float64：每個值 8 bytes
    let float_buf = Buffer::from_vec(vec![0.0f64; n]);
    println!("     Float64Array:  values={:>6} bytes", float_buf.len());

    // Boolean：位元打包，1000 bits ≈ 125 bytes
    let bool_buf = BooleanBuffer::from(vec![false; n]);
    println!("     BooleanArray:  values={:>6} bytes", bool_buf.inner().len());

    // Utf8（假設每個字串 10 bytes）
    let offsets_size = (n + 1) * 4;  // i32 offsets
    let data_size = n * 10;           // 字串資料
    println!("     StringArray:   offsets={:>5} + data={:>6} = {:>6} bytes",
             offsets_size, data_size, offsets_size + data_size);

    // 對比：如果每個布林值佔 1 byte（不打包）
    println!("\n     比較：1000 個 bool");
    println!("     Arrow 位元打包 = {} bytes", bool_buf.inner().len());
    println!("     不打包 (1 byte/bool) = {} bytes", n);
    println!("     節省 = {:.1}%\n",
             (1.0 - bool_buf.inner().len() as f64 / n as f64) * 100.0);

    println!("=== 觀察完成 ===");
    println!("（可將輸出重導到 memory_model.log 保存）");
}
```

**執行方式**：

```bash
# 在 arrow-rs 根目錄下
cargo run --example memory_observe 2>&1 | tee memory_model.log
```

**預期輸出片段**（在 Apple M 系列 Mac 上）：

```
=== Arrow 記憶體模型觀察 ===

【1】目前平台的 ALIGNMENT = 64 bytes
     (這是 Cache Line 對齊大小)

【2】MutableBuffer 容量管理
     要求 1 byte，實際容量 = 64 bytes
     位址 = 0x600003a04000
     位址對齊到 ALIGNMENT？ = true
     要求 100 bytes，實際容量 = 128 bytes
     要求 0 bytes，實際容量 = 0 bytes

【3】Buffer 零複製切片
     原始 Buffer：ptr=0x..., len=32, capacity=32
     slice(8) 後：ptr=0x..., len=24, capacity=32
     指標差 = 8 bytes（等於 2 個 i32）
     是零複製？ = true
```

---

## 7. 下一篇預告

到目前為止，我們已經深入理解了 Arrow 的記憶體模型：

- **硬體層面**：CPU 快取、Cache Line、SIMD、Prefetcher
- **分配策略**：ALIGNMENT、Deallocation、Bytes
- **Buffer 體系**：MutableBuffer、Buffer、ScalarBuffer、BooleanBuffer、NullBuffer、OffsetBuffer
- **型別系統**：DataType、Field、Schema
- **底層表示**：ArrayData 如何用 buffers + child_data + nulls 組成各種型別

下一篇（第 3 篇），我們將進入 **Array 的高階 API**：

- 如何從 `ArrayData` 建立具體的 `Int32Array`、`StringArray`
- Array 上的 compute kernels（加減乘除、過濾、排序）
- RecordBatch 如何把多個 Array 組成一張表
- 如何在 Array 之間做零複製型別轉換

這些高階 API 就是建立在本篇所介紹的記憶體模型之上。理解了底層，高階 API 就只是漂亮的封裝而已。
