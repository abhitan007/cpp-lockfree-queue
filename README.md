# Low-Latency Lock-Free SPSC Queue

**A C++20 implementation and performance study of a cache-aware, lock-free Single-Producer Single-Consumer (SPSC) ring buffer.**

Exploring modern C++ concurrency, atomic synchronization, memory ordering, cache coherence, false sharing, and hardware-aware performance optimization.

## Overview

This project explores the design and optimization of a bounded, lock-free Single-Producer Single-Consumer (SPSC) queue in modern C++.

The objective is to understand how low-level implementation choices, CPU cache behavior, synchronization primitives, and memory ordering influence the latency and throughput of concurrent data structures.

Unlike conventional mutex-based queues, the SPSC queue uses atomic operations to coordinate communication between two concurrent threads without relying on traditional locking mechanisms.

The project also focuses on systematic performance evaluation, comparing different queue implementations and studying the effects of hardware-level optimizations.

## Architecture

The queue follows a producer-consumer architecture:

```text
       Producer Thread
              |
              |  push()
              v
    +---------------------+
    |                     |
    |   SPSC Ring Buffer  |
    |                     |
    +---------------------+
              |
              |  pop()
              v
       Consumer Thread
```

- **Producer:** Inserts elements into the bounded circular buffer.
- **Consumer:** Retrieves elements while preserving FIFO ordering.
- **Queue:** Coordinates concurrent access using atomic synchronization.

The implementation assumes exactly one producer and one consumer. Supporting multiple producers or consumers requires a different synchronization design.

## Key Engineering Concepts

### 1. Circular Buffer Design

Implementing a bounded FIFO queue using a preallocated circular buffer.

- Efficient insertion and removal.
- Constant-time queue operations.
- Avoiding dynamic memory allocation in the hot path.
- Handling full and empty queue conditions.

### 2. Lock-Free Synchronization

Using C++ atomic primitives to coordinate producer and consumer threads without conventional mutex locking.

- Atomic read/write cursors.
- Safe publication of newly inserted elements.
- Correct synchronization between concurrent threads.
- Understanding lock-free versus wait-free progress guarantees.

### 3. Memory Ordering

Exploring the C++ memory model and the role of atomic memory ordering in concurrent programming.

Key concepts:

- `memory_order_relaxed`
- `memory_order_acquire`
- `memory_order_release`
- Happens-before relationships.
- Visibility and ordering of memory operations.

A major focus is understanding why acquire-release synchronization is required when publishing and consuming queue elements.

### 4. Cache-Aware Optimization

Investigating how CPU cache architecture influences concurrent data structure performance.

- Cache-line alignment using `alignas`.
- False sharing between producer and consumer cursors.
- Cache coherence and inter-core communication.
- Reducing unnecessary cache-line invalidations.
- Evaluating the effects of cursor caching.

### 5. Performance Engineering

Evaluating different implementations through controlled benchmarking and profiling.

Metrics of interest:

- Operations per second.
- Average operation latency.
- P50, P99 and P99.9 latency.
- CPU cycles per operation.
- Cache misses and hardware performance counters.

## Benchmarking

The implementation is intended to be evaluated against multiple queue designs:

| Implementation | Purpose |
|---|---|
| Mutex-based queue | Conventional synchronization baseline |
| Custom SPSC queue | Primary implementation |
| `boost::lockfree::spsc_queue` | Established lock-free implementation |
| `rigtorp::SPSCQueue` | Alternative optimized SPSC implementation |

The benchmarking framework will evaluate the impact of queue capacity, payload size, thread placement, and synchronization strategy.

### Benchmarking Methodology

To obtain meaningful performance measurements:

- Use optimized Release builds.
- Perform warm-up iterations before measurements.
- Pin producer and consumer threads to CPU cores where appropriate.
- Separate correctness testing from performance measurement.
- Repeat benchmark runs and report statistical summaries.
- Record CPU model, compiler, operating system, and build flags.

Linux `perf` can be used to investigate hardware-level performance characteristics.

Example profiling command:

```bash
perf stat -e cycles,instructions,cache-misses,branches,branch-misses \
    ./build/benchmark
```

## Correctness and Reliability

Performance optimizations must preserve correctness under concurrent execution.

The testing strategy includes:

- Unit tests for insertion and removal.
- FIFO ordering validation.
- Empty and full queue boundary conditions.
- Long-running producer-consumer stress tests.
- Sequence-number validation to detect lost, duplicated, or reordered elements.
- ThreadSanitizer-based concurrency testing.
- AddressSanitizer and UndefinedBehaviorSanitizer testing.

## Build and Run

### Requirements

- C++20-compatible compiler (GCC or Clang).
- CMake.
- Linux environment recommended.
- GoogleTest for unit testing, if enabled.
- Boost and rigtorp queue implementations for optional benchmarking comparisons.

### Build

```bash
git clone <repository-url>
cd <repository-name>

cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
```

### Run Tests

```bash
ctest --test-dir build --output-on-failure
```

### Run Benchmarks

```bash
./build/benchmark
```

*The commands above describe the intended CMake workflow and should be aligned with the final executable and test targets.*

## Project Structure

```text
.
├── include/
│   └── spsc_queue.hpp
├── src/
│   ├── main.cpp
│   └── benchmark.cpp
├── tests/
│   └── spsc_queue_test.cpp
├── benchmarks/
│   └── benchmark_comparison.cpp
├── CMakeLists.txt
└── README.md
```

## Applications

SPSC queues are useful building blocks in applications where data is transferred between dedicated producer and consumer threads.

Potential applications include:

- Low-latency market data processing.
- Concurrent event-processing pipelines.
- Inter-thread communication in trading systems.
- High-throughput message processing.
- Real-time data acquisition systems.

For example, a market-data handler can publish incoming events to a queue while a dedicated consumer thread updates an order book.