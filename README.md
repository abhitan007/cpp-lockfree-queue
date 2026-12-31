# Low-Latency Lock-Free SPSC Queue

**Exploring high-performance concurrent FIFO data structures using modern C++, atomic synchronization, memory ordering, and cache-aware optimizations.**

## Overview

This project explores the design and optimization of a bounded Single-Producer Single-Consumer (SPSC) FIFO queue in modern C++.

Starting from a basic circular buffer, successive implementations introduce atomic synchronization, acquire-release memory ordering, cursor caching, cache-line alignment, and optimized element access.

The focus is on understanding how concurrency primitives, CPU cache architecture, and low-level implementation choices influence the performance of latency-sensitive systems.

## Implementation Evolution

The project explores multiple implementations, each introducing a different optimization or design approach.

### Fifo1 — Basic Circular FIFO
**File:** `Fifo1.hpp`

- Implements a bounded circular buffer using preallocated storage and producer-consumer cursors.
- Supports basic `push()` and `pop()` operations with FIFO ordering.
- Uses placement new and explicit object destruction for element lifetime management.

**Limitation:** Ordinary non-atomic cursors make this implementation unsuitable for concurrent access.

### Fifo2 — Atomic Synchronization
**File:** `Fifo2.hpp`

- Introduces `std::atomic` cursors to eliminate unsynchronized concurrent accesses.
- Explores atomic cursor operations and lock-free guarantees.
- Highlights why merely replacing ordinary variables with atomics does not automatically produce a correct concurrent queue.

### Fifo3 — Memory Ordering
**File:** `Fifo3.hpp`

- Establishes a structured SPSC synchronization protocol using atomic cursors.
- Introduces `memory_order_relaxed`, `memory_order_acquire`, and `memory_order_release`.
- Uses acquire-release synchronization to safely publish constructed elements and communicate released buffer slots between threads.

**Key concept:** C++ memory model and happens-before relationships.

### Fifo3a — Bounded Cursors
**File:** `Fifo3a.hpp`

- Explores bounded cursor values instead of monotonically increasing logical cursors.
- Uses an additional sentinel slot to distinguish full and empty queue states.
- Retains explicit acquire-release synchronization.

**Key concept:** Alternative ring-buffer representations and cursor overflow considerations.

### Fifo4 — Cursor Caching and Cache-Line Alignment
**File:** `Fifo4.hpp`

- Caches the remote producer/consumer cursor to reduce unnecessary cross-thread atomic loads.
- Uses `alignas(64)` to separate frequently modified cursor state onto different cache lines.
- Reduces false sharing and unnecessary cache-coherence traffic.

**Key concept:** CPU cache coherence, false sharing, and cache-aware concurrency.

### Fifo4a — Bitwise Indexing
**File:** `Fifo4a.hpp`

- Builds upon Fifo4's cursor caching and cache-line alignment.
- Requires power-of-two queue capacity.
- Replaces modulo-based circular indexing with bitwise AND (`cursor & mask_`).

**Key concept:** Power-of-two ring buffers and efficient index calculation.

### Fifo4b — Bounded Cursors with Caching
**File:** `Fifo4b.hpp`

- Combines Fifo3a's bounded-cursor representation with Fifo4's cursor caching.
- Retains sentinel-based full/empty detection and cache-line alignment.

**Key concept:** Combining alternative cursor representations with cache-aware optimizations.

### Fifo5 — RAII-Based Element Access
**File:** `Fifo5.hpp`

- Introduces RAII-based `pusher_t` and `popper_t` proxy objects for direct access to queue elements.
- Publishes and releases elements through proxy destruction.
- Introduces `ValueSizeTraits` to customize payload-copy sizes for suitable trivial types.

**Key concept:** RAII, object lifetime, direct buffer access, and reducing unnecessary memory copies.

### Fifo5a — Combining Optimizations
**File:** `Fifo5a.hpp`

- Combines Fifo5's RAII-based access with Fifo4a's power-of-two indexing.
- Retains cursor caching, cache-line alignment, and customizable payload copying.

### Fifo5b — Exploring std::atomic_ref
**File:** `Fifo5b.hpp`

- Explores `std::atomic_ref` for atomic operations on existing cursor objects instead of storing cursors directly as `std::atomic`.
- Retains the optimized queue design while investigating alternative synchronization-state representation.

**Key concept:** Atomic references and modern C++ concurrency.

## Performance Evaluation

The implementations can be evaluated against:

| Implementation | Purpose |
|---|---|
| Mutex-based queue | Conventional synchronization baseline |
| Custom SPSC queue | Primary implementation |
| Boost.Lockfree SPSC | Established lock-free comparison |
| rigtorp::SPSCQueue | Optimized SPSC comparison |

**Metrics of interest:**
- Throughput (operations/second).
- Average, P50, P99 and P99.9 latency.
- CPU cycles per operation.
- Cache misses and hardware performance counters.

Linux `perf` can be used for hardware-level profiling.

## Correctness and Testing

- FIFO ordering and full/empty boundary conditions.
- Long-running producer-consumer stress tests.
- Sequence-number validation.
- ThreadSanitizer and AddressSanitizer.
- UndefinedBehaviorSanitizer.