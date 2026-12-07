# Ordex

**Ordex** is a strict, generational arena allocator for Rust designed for systems programming.

It provides a safe, deterministic architecture to manage lifecycles and handle simultaneous mutable access to multiple disparate elements—bypassing runtime borrow-checking overhead like `Rc<RefCell<T>>` while strictly enforcing Rust's aliasing rules and guaranteeing strictly ascending memory traversal order.

## Core Philosophy

When building non-linear architectures or cross-cutting domain logic (e.g., AST manipulation, deterministic DAG execution, network multicast routing, or ECS), you frequently require simultaneous mutable access to multiple disparate nodes. Standard Rust collections reject this because the compiler cannot prove index disjointness at compile time.

Ordex solves this through two distinct mechanical approaches, split explicitly by their hardware thresholds:

1. **Targeted Alignment (`align!`):** Extracts up to 16 distinct mutable references simultaneously. Verification is performed via fixed-size stack arrays. Capped at `N = 16`, the `O(N^2)` unrolled stack checks are optimized by LLVM auto-vectorization (SIMD) and CPU out-of-order execution, running in constant CPU cycles with zero heap allocations.
2. **Deterministic Dynamic Routing (`ordex`):** Provides safe, batch mutable access and **strictly ascending memory order** for dynamically generated target lists beyond `N = 16`:
   * **L1/L2 Cache-Bound Domain (`N <= 20,000`):** Delegates directly to [`arsort`](https://crates.io/crates/arsort) (`v0.2.1`), a standalone, zero-heap arithmetic routing engine backed by a `const`-initialized thread-local workspace, followed by a single linear sweep to reject duplicate indices.
   * **Macro-Scale Domain (`N > 20,000`):** Executes cache-aware disjoint scatter partitioning into cache-sized buckets with iterative repartitioning under skewed distributions, sorting each bucket via fallible `try_arsort` before linear alias verification.
3. **Strict ABA Prevention:** Uses generational indices (`NonZeroU32` by default) to physically block access from stale pointers (dangling indices).

## The Aliasing Trilemma (Why Ordex?)

In systems programming with Rust (e.g., graphs, ECS, network routing, or execution topologies), simultaneous mutable access to multiple disparate nodes typically forces a compromise between **Safety**, **Performance**, and **Ergonomics**.

Existing approaches resolve this by sacrificing at least one:

* **The Runtime Overhead (`Rc<RefCell<T>>`)**: Maintains safety and ergonomics but incurs reference counter updates and dynamic borrow flag checks per access, polluting CPU cache lines.
* **Manual Unsafe in Application Code (Raw Pointers)**: Achieves maximum performance but bypasses compiler-guaranteed memory safety, placing full responsibility for ABA problems and aliasing violations on the developer.
* **Traditional Arenas (`slotmap`, `generational-arena`)**: Highly optimized for single-element access or full iteration, but lacking zero-allocation, safe APIs for simultaneous mutable access to 3 or more arbitrary elements in deterministic ascending order.

**Ordex resolves this trilemma through static stack validation and zero-heap arithmetic routing.**

1. **Static Validation (`align!`)**: For small, fixed target sets (capped at `N = 16`), safety validation uses unrolled stack arrays, allowing LLVM to resolve checks in parallel without heap allocation.
2. **Dynamic Validation (`ordex`)**: For dynamic target lists, `VerifiedIndices` establishes a strictly ascending, alias-free index schedule via `arsort` (with zero heap allocation for `N <= 20,000` and reusable workspace buffers via `clear_and_verify`), enabling single-bound-check generation validation and cache-friendly sequential arena traversal.

## Performance Overview

Measured on x86_64 (`cargo bench`, `opt-level = 3`, `lto = true`) against 1,000,000-element and 10,000,000-element arenas:

### 1. Static Alignment (`align!` for `N = 16`)
* **L1 Cache Hit (`ordex_align_16`):** `33.51 ns` total (`~2.09 ns` per element).
* **1M-Element Arena Random (`align_16_extreme_random`):** `221.61 ns` total (`~13.85 ns` per element).
* **10M-Element Arena Random (`align16_random_extreme`):** `312.63 ns` total (`~19.54 ns` per element).
* **Behavior:** The unrolled `O(N^2)` alias checks overlap with memory loads via CPU out-of-order execution, leaving latency bounded by physical DRAM/TLB fetches.

### 2. Dynamic Batching (`VerifiedIndices::new` + `ordex` Traversal on 10M Arena)

| Target Count (`N`) | Total Latency | Per-Element Cost | Execution Path |
| :--- | :--- | :--- | :--- |
| **`N = 16`** (Pre-verified `ordex_dynamic_16`) | **17.50 ns** | **1.09 ns** | Single max-bound check + generation sweep + `OrdexIter` |
| **`N = 1,000`** | **18.45 µs** | **18.45 ns** | Zero-heap `arsort` + linear alias check + ascending arena scan |
| **`N = 2,000`** | **37.31 µs** | **18.65 ns** | Zero-heap `arsort` + linear alias check + ascending arena scan |
| **`N = 5,000`** | **90.95 µs** | **18.19 ns** | Zero-heap `arsort` + linear alias check + ascending arena scan |
| **`N = 10,000`** | **169.54 µs** | **16.95 ns** | Zero-heap `arsort` + linear alias check + ascending arena scan |
| **`N = 20,000`** | **343.35 µs** | **17.17 ns** | Zero-heap `arsort` + linear alias check + ascending arena scan |

* **Behavior:** Because `VerifiedIndices` outputs indices in **strictly ascending order**, `OrdexArena::ordex` performs a single upper-bound check upfront and scans arena slots monotonically—improving TLB locality and DRAM row-buffer hit rates as batch density increases.

### 3. Generational Free-List Operations
* **Shallow Cycle (`remove` -> `insert`):** `4.23 ns`
* **Deep Chain (1M freed slots):** `3.32 ns`

## Real-World Application: Wasm Boids Simulation

To demonstrate Ordex's capability in a highly dynamic environment, a continuous Lotka-Volterra (Boids) simulation was implemented to run in the browser via WebAssembly:

* **Workload:** 3,500+ active entities (predators and prey) continuously spawning, moving, and being removed.
* **Interactions:** Dynamic spatial hashing where nodes resolve simultaneous mutable state changes with 5+ neighbors per frame.
* **Performance:** Maintains a stable 100 FPS (capped by display Vsync) on a single Wasm thread.
* **Memory Profile:** Reuses internal buffers (`clear_and_verify`) to eliminate per-frame heap allocations during the main loop.

▶️ **Live Demo (Play in Browser):** [Non-Linear Network Boids Simulation (Lotka-Volterra Model / Rust + Wasm)](https://rhetro.pages.dev/rust/ordex/boids/)

## Comparison

| Feature | `Rc<RefCell<T>>` | Standard Arenas | **Ordex (`v0.3.1`)** |
| :--- | :--- | :--- | :--- |
| **Simultaneous Mutable Access** | Impossible (Runtime Panic) | Limited (usually 1–2 via `get2_mut`) | **Up to 16 (Static) or `N` (Dynamic)** |
| **Traversal Order Guarantee** | Unordered | Unordered | **Strictly Ascending Memory Order** |
| **Runtime Checking** | Ref counts & borrow flags | Bounds & generation checks | **Unrolled Stack Checks (`align!`) / Zero-Heap `arsort` (`ordex`)** |
| **Memory Efficiency** | High overhead (Pointers + flags) | Compact | **Compact (8-byte NPO `Index`)** |
| **Algorithmic Complexity** | Dynamic Flag Checks per access | Bounds Check per access | **`O(N^2)` Unrolled Static (`N <= 16`) / `O(N)` Arithmetic Routing Dynamic** |

## Quick Start

Add Ordex to your `Cargo.toml`:

```toml
[dependencies]
ordex = "0.3.1"
```

### Basic Usage: Targeted Alignment (`align!`)

```rust
use ordex::prelude::*;

#[derive(Debug)]
struct Node {
    value: i32,
}

fn main() {
    let mut arena = OrdexArena::new();

    let idx_a = arena.insert(Node { value: 10 });
    let idx_b = arena.insert(Node { value: 20 });
    let idx_c = arena.insert(Node { value: 30 });

    // Static Alignment: Safely mutate distinct elements simultaneously
    align!(arena, idx_a, idx_b, |a, b| {
        a.value += 5;
        b.value *= 2;
    });

    assert_eq!(arena.get(idx_a).unwrap().value, 15);
    assert_eq!(arena.get(idx_b).unwrap().value, 40);

    // Generation Tracking & Memory Reuse
    arena.remove(idx_a);
    let _idx_new = arena.insert(Node { value: 99 });

    // Accessing old indices safely panics (ABA prevention)
    // align!(arena, idx_a, idx_c, |a, c| { ... }); // PANICS!
    let _ = idx_c;
}
```

### Dynamic Batch Processing (Zero Allocation & Strictly Ascending Order)

```rust
use ordex::prelude::*;

fn main() {
    let mut arena = OrdexArena::<i32>::new();
    let i0 = arena.insert(100);
    let i1 = arena.insert(200);
    let i2 = arena.insert(300);

    // Unordered dynamic targets are sorted into strictly ascending memory order
    let targets = vec![i2, i0];
    let mut verified = VerifiedIndices::new(targets);

    arena.ordex(&verified, |mut iter| {
        while let Some(value) = iter.next() {
            *value += 50;
        }
    });

    assert_eq!(*arena.get(i0).unwrap(), 150);
    assert_eq!(*arena.get(i2).unwrap(), 350);

    // Reuse internal workspace for zero-allocation game/ECS/DAG loops
    let new_targets = vec![i1, i2];
    verified.clear_and_verify(&new_targets);

    arena.ordex(&verified, |mut iter| {
        while let Some(value) = iter.next() {
            *value *= 2;
        }
    });

    assert_eq!(*arena.get(i1).unwrap(), 400);
    assert_eq!(*arena.get(i2).unwrap(), 700);
}
```

## API Boundaries & Safety Guarantees

* **Use `align!` / `ordex`** when domain logic guarantees target existence. Missing, freed, stale-generation, or aliased targets trigger an immediate panic (fail-fast).
* **Use `get` / `get_mut`** when target existence is uncertain. It safely returns an `Option`.
* **Panic Safety:** `VerifiedIndices::clear_and_verify` employs an RAII drop guard (`ClearOnPanic`) so that even if an aliasing panic is caught via `std::panic::catch_unwind`, no unverified or duplicate indices remain exposed.
* **Miri Verified:** All unsafe primitives (`align!`, `ordex`, `OrdexIter`, `MaybeUninit` macro-partitioning, skewed-bucket repartitioning, and `large-indices`) are verified under `cargo +nightly miri test` under both Stacked Borrows and Tree Borrows.

## Architectural Limits & Feature Flags

To maintain a compact 8-byte footprint for `Index` (`Option<Index>` is also 8 bytes via Null Pointer Optimization) and optimize CPU L1/L2 cache usage, Ordex uses `u32` for indices and `NonZeroU32` for generations by default:

1. **Maximum Capacity (`u32::MAX`):** `OrdexArena` holds up to 4,294,967,295 active elements simultaneously.
2. **Generation Wrap-Around:** If a single physical slot is freed and reused `2^{32}` times, its generation counter wraps back to `1`.

For long-running infrastructure requiring 64-bit indices and generations (16-byte `Index`), enable the `large-indices` feature:

```toml
[dependencies]
ordex = { version = "0.3.1", features = ["large-indices"] }
```

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
