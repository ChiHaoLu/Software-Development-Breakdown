---
title: "Python"
---

**Python 的效能瓶頸幾乎都來自同一件事：它是以開發彈性優先的動態型別直譯語言。** 理解 CPython 的物件模型、Bytecode 執行迴圈與 GIL，就能知道哪些優化只是微調、哪些優化能帶來 10 倍甚至 100 倍的差距。

相關主題：

- **OS 並行模型與鎖**：見 [Concurrency](/os/concurrency) 與 [Process & Thread](/os/process)。
- **Non-blocking I/O 與 Event Loop**：見 [I/O Model](/os/io)。
- **跨語言並發模型比較**：見 [Goroutine](/code/language/go/goroutine#不用寫-asyncawait)。

## 為什麼 Python 比較慢？

在 C 或 Rust 裡，一個 `int[1000]` 是一塊連續的 4 KB 記憶體，CPU 可以直接用暫存器與 SIMD 指令做加法；在 CPython 裡，一個 `list` 存的其實是一排指向堆積（heap）上 **`PyObject`** 的指標：

```text
C array (連續記憶體，Cache 友善)：
  [ 1 ][ 2 ][ 3 ][ 4 ]   ← 每個整數 4 bytes

Python list (指標陣列 + 獨立堆積物件，指標跳躍)：
  list ──▶ [ ptr ][ ptr ][ ptr ]
              │      │      │
              ▼      ▼      ▼
          PyObject  PyObject  PyObject   ← 每個 int 至少 28 bytes（refcnt + ob_type + size + value）
```

這帶來四個結構性成本：

1. **Boxing 與記憶體局部性差（Cache Miss）**：每個數字都是獨立物件，遍歷陣列時不斷跳躍讀取記憶體。
2. **動態型別派發（Dynamic Dispatch）**：每次執行 `a + b`，直譯器都要在執行期檢查型別、查找 `__add__` 方法，無法像靜態語言直接編譯成一條機器碼 `ADD`。
3. **Bytecode Eval Loop 開銷**：CPython 先將程式碼編成 bytecode，再由 C 寫的虛擬機迴圈（`ceval.c`）逐條解碼執行。
4. **GIL（Global Interpreter Lock）**：保護 CPython 的 Reference Counting 記憶體管理，導致同一行程內同一時間只有一個 thread 能執行 Python bytecode，限制多核心 CPU 平行運算。

## 優化的黃金順序：先量測，不要猜

在做任何改寫前，先用 Profiler 找出真正花掉 80% 時間的熱點（Hotspot）：

| 工具 | 層級 | 用途 |
| --- | --- | --- |
| `timeit` | 微基準（Microbenchmark） | 比較兩段小程式（例如 `join` vs `+`）的精確耗時 |
| `cProfile` + `pstats` / `snakeviz` | 函式層級（確定性） | 找出哪個函式累計時間（cumtime）或自身時間（tottime）最高 |
| `line_profiler` | 逐行層級 | 精準定位單一熱點函式裡是哪一行最慢 |
| `py-spy` / `Austin` | 取樣式（Sampling Profiler） | 幾乎零侵入、**可直接掛到線上執行中的程序**產出 Flame Graph |
| `tracemalloc` / `memray` | 記憶體配置 | 找出大量暫存物件配置與記憶體洩漏 |

## 實務優化策略（由淺入深）

### 1. 資料結構與演算法（收益最大）

換對資料結構往往比任何語法技巧都快上數個數量級：

| 場景 | 慢的做法 | 快的做法 | 差異原因 |
| --- | --- | --- | --- |
| 成員存在查詢（`x in col`） | `list` / `tuple` | `set` / `dict` | O(n) 線性掃描 → **平均 O(1) Hash Table 查找** |
| 佇列頭尾進出 | `list.pop(0)` / `list.insert(0, x)` | `collections.deque` | `list` 搬移整段陣列 O(n) → `deque` 雙向鏈結區塊 **O(1)** |
| 排序後頻繁區間查詢 | 每次重新掃描 | `bisect`（二分搜尋） | O(n) → **O(log n)** |
| 頻繁重複計算（純函式） | 每次重算 | `functools.lru_cache` / `cache` | C 實作的雜湊快取，直接省去重複遞迴或查詢 |

### 2. 把迴圈推回 C 層（CPython Idioms）

核心原則：**能讓 CPython 底層的 C 迴圈跑完的事，就不要寫成 Python `for` 迴圈。**

- **優先用內建函式與 `itertools`**：`sum()`、`min()`、`max()`、`any()`、`all()`、`map()`、`itertools.chain()` 底層都在 C 層跑迴圈，省去每次迭代的 bytecode 派發。
- **List Comprehension 勝過手動 `.append()`**：

```python
# 較慢：每次迭代都要透過 LOAD_ATTR 查找 result.append
result = []
for x in data:
    result.append(x * 2)

# 較快：編譯成專屬的 LIST_APPEND bytecode，免除屬性查找
result = [x * 2 for x in data]
```

- **字串拼接一律用 `"".join(...)`**：Python `str` 是不可變物件（immutable），在迴圈裡用 `s += chunk` 會反覆配置新記憶體並複製舊字串，退化成 O(n²)；`"".join(chunks)` 會先計算總長度、**只配置一次記憶體**，為 O(n)。
- **Generator Expression 節省記憶體**：處理大檔或串流資料時，用 `(x * 2 for x in data)` 取代 `[x * 2 for x in data]`，逐筆惰性求值（Lazy Evaluation），避免瞬間把整個 list 塞爆 RAM。
- **善用區域變數（`LOAD_FAST` vs `LOAD_GLOBAL`）**：在函式內部存取區域變數是陣列索引存取（`LOAD_FAST`），存取全域變數或模組屬性（如 `math.sqrt`）則是 dict 查表（`LOAD_GLOBAL` + `LOAD_ATTR`）。在百萬次緊密迴圈中，把 `sqrt = math.sqrt` 綁成區域變數能明顯減少查找成本。

### 3. 記憶體布局與物件開銷

- **`__slots__`**：一般 Python class 每個實例都會配一個 `__dict__`（雜湊表）存屬性；大量建立小物件（例如數十萬筆資料點）時，定義 `__slots__ = ("x", "y")` 可把屬性改成固定偏移量槽位，**記憶體可省 40%～60%**，屬性存取也更快。
- **預先配置與 In-Place 操作**：在數值計算（NumPy）中先用 `np.zeros(n)` 預配空間、優先做 in-place 運算（`a += b` 而非 `a = a + b`），減少暫存陣列分配與 GC 壓力。

### 4. 依工作類型選對並發模型

因為有 GIL，並發工具不能亂挑：

| 工作性質 | 瓶頸來源 | 建議模型 | 原因 |
| --- | --- | --- | --- |
| **I/O-bound**（網路爬蟲、HTTP API、DB 查詢） | 等 socket / 磁碟回應 | **`asyncio`**（`httpx` / `aiohttp`）或 **`threading`** | 等待 I/O 時執行緒會釋放 GIL；高連線數（數千條）時 `asyncio` 單執行緒 event loop 省下 thread 切換與記憶體開銷 |
| **CPU-bound**（影像辨識、加解密、數值迴圈） | CPU 算力 | **`multiprocessing`**、**C/Rust 擴充**（釋放 GIL）或 **Free-Threaded Python** | 多執行緒在傳統 CPython 下會互相搶 GIL，反而比單執行緒慢；多行程各自有獨立 GIL，但要注意行程間 pickle 序列化成本 |

## 深入執行期與突破直譯器天花板

當演算法與 Python 慣用法都優化到位，仍有 CPU 瓶頸時，就必須從「執行期與編譯層」突破：

### 1. CPython 近年核心演進（學術與 VM 工程）

可用標準庫 `dis` 直接觀察 Python 函式編譯後的 bytecode：

```python
import dis
dis.dis(lambda a, b: a + b)
```

近年 Faster CPython 計畫帶來三個關鍵里程碑：

- **Specializing Adaptive Interpreter（Python 3.11+, PEP 659）**：直譯器在執行期監控熱點 bytecode，一旦發現某條 `BINARY_OP` 幾乎都收到 `int`，就動態原地替換成特化指令（`BINARY_OP_ADD_INT`），省掉型別分派並保留 fallback 保護（概念源自 Smalltalk / Self / V8 的 Inline Caching）。
- **Free-Threaded Python / No-GIL（Python 3.13+ 實驗性，PEP 703）**：導入 Biased Reference Counting、Immortal Objects 與 per-object 細粒度鎖，逐步移除全域 GIL，讓多執行緒真正用到多核 CPU。
- **Copy-and-Patch JIT（Python 3.13+ 實驗性，PEP 744）**：採用 Haoran Xu & Fredrik Kjolstad（OOPSLA 2021）發表的 **Copy-and-Patch** 技術——預先在編譯 CPython 時用 LLVM 產出微指令機器碼模板（stencil），執行期只需複製模板並填入常數／位址即可完成 JIT 編譯，維持極低的編譯延遲與維護成本。

### 2. 突破 Python 速度上限的四種工具路線

| 路線 | 代表工具 | 原理 | 適用場景 |
| --- | --- | --- | --- |
| **向量化（Vectorization）** | NumPy、Polars、PyArrow | 把資料存成連續原生陣列，整批運算交給底層 C / Rust + **CPU SIMD 指令**並釋放 GIL | 矩陣運算、資料分析、批次數值處理 |
| **JIT 編譯器** | **PyPy**（Tracing JIT）、**Numba**（LLVM JIT） | 執行期將熱點迴圈動態編譯為原生機器碼（`@njit`） | 長時間執行的純 Python 服務（PyPy）；科學計算與數值迴圈（Numba） |
| **AOT 編譯成原生擴充** | **Cython**、**PyO3（Rust）**、**pybind11（C++）** | 將最熱的核心模組加上靜態型別或改寫為 Rust/C++，編譯為 `.so`/`.pyd` 供 Python 呼叫 | 需極致效能與低延遲的關鍵函式庫（如 `pydantic-core`、`ruff`、`polars` 皆採 Python 介面 + Rust 核心） |

## 一句話總結

> 先用 Profiler 找熱點；接著換對資料結構（O(1) hash lookup）、把迴圈推回 C 層（內建函式、comprehension、`join`）；I/O 密集用 `asyncio`，CPU 密集靠向量化、Numba/JIT 或下沉到 C/Rust 擴充。

## Reference

- [Faster Python: Alfred's note](https://hackmd.io/@ChiHaoLu/python-faster)
- [Python Wiki: PerformanceTips](https://wiki.python.org/moin/PythonSpeed/PerformanceTips)
- [PEP 659 – Specializing Adaptive Interpreter](https://peps.python.org/pep-0659/)
- [PEP 703 – Making the Global Interpreter Lock Optional in CPython](https://peps.python.org/pep-0703/)
- [PEP 744 – JIT Compilation](https://peps.python.org/pep-0744/)
- Haoran Xu & Fredrik Kjolstad (2021), *Copy-and-Patch Compilation: A fast compilation algorithm for high-level languages and bytecode*, OOPSLA 2021
- Micha Gorelick & Ian Ozsvald, *High Performance Python* (O'Reilly)
