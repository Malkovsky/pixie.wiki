# Introduction

This page describes my personal view on how to write effective and reliable code for C++ written to be executed on CPU. Suggestions, recommendations and contributions are welcomed as I'm by far nowhere near to the best HPC software engineers.

# Before you start

> We should forget about small
efficiencies, say about 97% of the time: premature optimization is the root of all evil.
Yet we should not pass up our opportunities in that critical 3%
>
> D. Knuth “Structured Programming with go to Statements” (ACM Computing Surveys, 6(4), 1974).

This is a thought that aged gracefully, it was delivered 50 years ago but is still true despite a lot of things being changed in software development. Not all the code is performance critical and this is actually great. For example, in ML/AI matrix multiplication and attention KV caches account for 99.9% of computations, everything else can be written in Python without any significant degradation. The point is, if you are result oriented then you should be aware that a small amount of code is usually account for the most of runtime, this is usually referred to as "bottleneck". Detecting bottlenecks is the first priority of any HPC development, if you start optimizing before identifying bottlenecks then positive result will probably occur only in some very obvious cases like usage quadratic sorting (not so obvious actually), for the rest of the cases you'll most likely end up optimizing something unimportant.

With that said, there are two common mechanisms to detect bottlenecks:

- *Benchmarks*, i.e. performance measurements of some target cases
- *Profiling*, i.e. in-depth source code analysis via running the code under *profilers* which typically provides per-function/per-line percentage of runtime CPU usage and many other things.

More on these later.

## Fast code is often less reliable

A canonical example is the difference between `At` method and `operator[]` in `std::vector`. The difference between them is that `At(i)` will check for `i < size()` and throw an `std::out_of_range` exception while `operator[]` will not and will result in undefined behaviour (UB) if `i >= size()`. `operator[]` makes less operations but is less reliable than `At` and developer is responsible for `operator[]` to not be called with `i >= size()`. 

In performance critical code we probably want to use `operator[]` and a lot of other staff that might lead to unreliable code, here's few standard things that can be done to increase reliability:

- **Compiling with pessimistic flags**, i.e. `-Wall -Wextra -Werror`
- **High test coverage**, i.e. ideally there should be no source code lines that were not executed during testing but even 100% coverage doesn't guarantee problems won't happen later. The test coverage can be measured by the debug coverage build
- **Testing with sanitizing builds**, standard C++ sanitizers are `address`, `UB`, `thread` which are the debug builds with additional checks, for example address sanitize build would trace the out of bounds of `operator[]` call.

*Note. Many developers believe that this is a must have in any C++ project*

## Build types

Here's standard build variants (CMake style)

- **Debug**: basic diagnostic build, can be run in something like gdb with ability to stop at any specific line on execution and inspect current state of program (variables, memory etc.), usually compiled with disabled optimizations `-O0`. 
- **Release**: default build for production usage, uses `-O3` compile-time optimizations, usually it is ~10 times faster than debug. Due to these optimizations usually the debug is restricted as there is no clear correspondence between lines in source code and binary produced.
- **RelWithDebInfo**: a diagnostic build with -O2 -g flags with slightly less optimized code then a Release build but is more clear when executed in debug mode or analyzed via profilers.
- **AddressSanitize**: compiles/links with `-fsanitize=address -fno-omit-frame-pointer`, this sets the target program to be very sensitive to errors with memory usage. There are other sanitizers like UB or thread but address is most important for our case.
- **Coverage**: builds with `--coverage` to later generate coverage reports, i.e. running tests and checking which source code lines were hit and which ones were not.

Release, RelWithDebInfo are for benchmarking/profiling, AddressSanitize, Coverage are for testing, Debug is, well, for debugging.

# CPU basics

Ok, we now know how to produce relatively reliable code but we still need some more knowledge about hardware before we start optimizing the code.

## CPU processes things sequentially ... or is it?

If you ever ready any articles describing the difference between GPU and CPU the first thing they would tell you is that GPU is designed for mass parallelism while CPU is designed for sequential computations. While it is true, indeed, this is *some* parallelism in CPU which is not so powerful as in GPU but still very important, it comes from the following:

- **Multiple cores**: probably the most obvious one
- **Multiple logical units**: inside a single core there are typically more than one unit that actually performs something: arithmetic units (ALU), floating unit (FPU), branch predictors, some specialized units like crypto and so on
- **SIMD units**: these units are worth separate mention, most of the computations are performed via arithmetics over machine words which are most often 64-bit integers. In some special cases when we want to perform a single operation over several multiple data elements (i.e. *SIMD* for single instruction multiple data) it can be assembled into a single instruction over 128/256/512 registers. One can expect 256 registers to be available on most modern Intels and 512 registers to be state of the art in the near future for a long time.

I'm not quite qualified to describe in details how CPU pipeline works but what I'm sure of is proper usage of the above can easily achieve x10-x100 speedups of the same code, a lot of C++ compile optimization come from reshuffling of the assembly instructions. Still, techniques like loop unrolling or manual programming of SIMDs is viable.

## RAM stands for *random access memory* ... or is it?

The initial idea behind RAM is that CPU has a uniform access to any of it cells but in reality the access is not uniform. It is *uniform enough* but the typical reference numbers for access latency is 70-120 ns. Yet again I'm not qualified to describe in details how memory work and I refer to [What Every Programmer Should Know About Memory](http://codelabs.ru/reading/drepper-wepskam.pdf) for this.

More importantly than a non-uniformity of RAM is the fact that it is much slower than the CPU, for example frequency on Intel processors range is ~1-6GHz, i.e. 0.2-1.0 ns per cycle while RAM access is ~100ns. This difference is the main motivation behind the CPU caches: we need some fast intermediate storage to store data. There's a simple law applied to any memory storage: *the more the storage is the slower it can be accessed*. The CPU/RAM memory hierarchy is as follows:

| Level (closest → farthest) | Typical size | Typical access time (cycles) | Typical access time (ns) | Notes |
|---|---:|---:|---:|---|
| Registers | ~0.5–4 KiB architectural state (ISA-dependent) | ~0–1 | ~0–0.3 | Operands are read as part of execution; effectively “free” vs cache/memory. |
| L1 D-cache | ~32 KiB / core | ~3–5 | ~1.0–1.5 | Fastest data cache; 64B lines typical. |
| L1 I-cache | ~32 KiB / core | ~3–5 (fetch side) | ~1.0–1.5 | Instruction fetch; usually similar scale to L1D. |
| L2 cache | ~512 KiB – 2 MiB / core | ~10–16 | ~3–6 | Often private per core (or per small cluster). |
| L3 / LLC (shared) | ~16–96 MiB (system-wide typical) | ~30–60 | ~10–25 | Shared across cores; varies by slice/mesh hop/chiplet topology. |
| DRAM (local NUMA) | ~8–512+ GiB (system-wide) | ~150–300+ | ~60–120+ | Highly variable: row hits/misses, contention, controller queueing. |
| DRAM (remote NUMA) | same | ~250–500+ | ~100–200+ | Extra interconnect hop(s); can be worse under load. |

When for example you perform a linear scan of an array with some processing over its elements the combination of caching (e.g. extracting/storing the data from the lower caches if accessed recently) and prefetching (preemtively store blocks of data that are likely to be accessed in the near future) is performed. Notably the access pattern of linear scan for an array is easily predicted while linear scan for a list is not, this is actually one of the reason linked list is not recommended anywhere.

## Address alignment

A little bit more details should be made about CPU-CACHE-RAM interaction. The basic unit cache operates on is *cache line* which is 64-byte block on most CPUs, for the reasons I don't completely understand cache works only with the aligned addresses from the RAM, i.e. RAM is virtually divided into blocks of cache line size, when a particular data is requested from the RAM it loads all the corresponding cache lines containing the data. There is a small problem with this approach: suppose that you have an array of some objects and you want to process them in batches using SIMD instructions, lets say that we use 512-bit instructions of AVX-512 and the cache line size is also 512 bit. If the array beginning is aligned with the beginning of a cache line block than a single batch processing would require a single cache line load/store + corresponding processing but if the array is not aligned -- the result is two load/stores. This would not be the problem in linear scan but if the access is isolated -- this might lead to significant performance degradation.

To guarantee address alignment C++17 provides `std::aligned_alloc` allocation function parametrized by the alignment requirement and `alignas(...)` specificator.

## False sharing 

Last but not least, this is the common problem that might occur when using multiple threads over multiple cores. Suppose that we are trying to use several threads to use multiple cores of our CPU. Recall that each core has it's own L1 cache (and L2 typically) and shared L3 cache. There is a particular problem with the local L1 caches when threads write to a shared memory: when one thread writes to a cache line and the other thread reads from the same cache line the write operation should be loaded into the RAM and after that the read operation should reload it from RAM. Note that this is not the result of ``race'', this happens even when the threads work with the isolated regions of memory, here's the minimal example
```cpp
for (int i = 0; i < arr.size(); i += thread_count) {
  for (int t = 0; t < thread_count; ++t) {
    DoWorkInSeperateThread(arr[i + t]);
  }
}
```
Threads work with different elements but the due to alterative access pattern single cache line can easily contain data several threads tries to write to. For example, if `arr` contains 64-bit `int`'s with 64-byte cache line a single line will contains data 8 threads will operate on! A better variant would be
```cpp
for (int t = 0; t < thread_count; ++t) {
  auto block_size = (arr.size() + thread_count - 1) / thread_count;
  for (int i = 0; i < block_size && (i + t * block_size) < arr.size(); ++i) {
    DoWorkInThread(arr[i + t * block_size], threads[t]);
  }
}
```
where some problems will only happen on block_boundaries, ideally one would want to isolate cache lines completely between the blocks.

# Diagnostic tools

Ok, we now ready to optimize our code but first we need to track bottlenecks.

## Benchmarks

Technically, one can organize benchmarks themselves by using `std::chrono::high_resolution_clock` but there's a lot of pitfalls with the benchmarking so it is recommended to use some standard libraries for that, here's the most common ones:

- [Google benchmark(recommended)](https://github.com/google/benchmark)  
- [ankerl::nanobench](https://github.com/martinus/nanobench)
- [Catch2](https://github.com/catchorg/Catch2)

These libraries provides common tools for benchmarking: structured output, proper statistics, warmups etc. Google benchmark for example contain a function `DoNotOptimize` to fix a common mistake in benchmarking where the code is optimized out by the compiler is it doesn't affect the result.

## Profilers

### Windows

The methods described here will work on linux and I really recommend to use WSL/Linux anyway but if you need to do it on windows than **Intel VTune** is the best choice, if you work on Intel CPU go for VTune, unfortunately won't be as good for other processors. AMD has `uProf` but my experience with it was so horrible I recommend to go with any other option available.

Note that you can always install WSL Linux subsystem on windows and do profiling there.

### Linux/WSL

The basic tool is the `perf` utility shipped with `linux-tools-generic`, the basic pipeline is:

- `perf record <command> -o <profile_dump>` which will run the <command> and collect profile data with some little overhead. Check the `--event` option for what exactly do you want: cycles, cache misses, branch mispredictions etc.
- `perf annotate <profile_dump>` which will inspect the profile in command line interface but i suggest to use other tools like `hotspot`.

Note that useful information will only be available if compiled in `RelWithDebInfo` mode, i.e. with `-O2 -g` flags. It is also notable that google benchmarks have internal support for hardware events. To enable it, set `BENCHMARK_ENABLE_LIBPFM=ON` and install `libpfm4-dev`. With this google benchmarks would aggregate requested hardware counters for the benchmarked functions.

Another great linux options is **valgrind**: pretty much the same capabilities and easy to use, one problem: it's terribly slow, it will produce accurate measurements but the runtime will slowdown 10x times.

# Optimization priorities

Ok, we know how to find bottlenecks, we should be ready to optimize our code, here's last chink of what and why's, here's the recommended priority in descending order

## Asymptotic complexity

Will all what I said above It might be surprising why I put *this* topic as the top priority I understand that. I don't have a precise data for that but I believe that the majority of software performance problems in general comes from misuse of standard containers, i.e. arrays, queues, stacks, hashtables, binary search trees etc, and I believe this to be true in any language. In most cases if binary search is applicable than it is either fast than the linear search or the problem will never become bottleneck, the same goes for quadratic and logarithmic sorting algorithms and many other things.

Next, on the other side, if we start digging deeper and considering something sufficiently more complex than algorithms and data structures from STL we'll soon end up in the domain where good asymptotic complexity rarely translates to good practical performance. Unfortunately, in this aspect theory diverged from practice about 30 years ago. Here's the main reasons

- Most of the simple and effective in both practice and theory were developed long time ago
- Asymptotically better means better on infinity, sometimes it literally means infinity, so called [galactic algorithms](https://en.wikipedia.org/wiki/Galactic_algorithm) will never become practical even though best in theory
- Simplified computational models. There are some theoretic work that take into account additional aspects compared to traditional complexity based on Turing machine like for example machine word size, cache-oblivious algorithms or external memory model, a models that are good in both theory and practice are rare
- There are still domains like cryptography where asymptotic complexity matters most

Finally, a little but interesting example: i wrote earlier that quadratic sorting algorithms are better then logarithmic but there's very famous empirical fact that under 16 elements the insertion sort is the fastest and this is used in GCC, MSVC and were used at Clang as well prior to some discoveries from [AlphaDev](https://en.wikipedia.org/wiki/AlphaDev#LLVM_standard_sorting_library). 

Anyway, the main point is, asymptotic complexity very important but a good engineer should know when it matters and when it is not.

## Memory access patterns

The importance of this is a straight implication of the sections about RAM and CPU caches. The best example where this is the most important factor is matrix multiplication, consider *the textbook* implementation
```cpp
for (int i = 0; i < n; ++i) {
  for (int j = 0; j < n; ++j) {
    for (int k = 0; k < n; ++k) {
      c[i][j] += a[i][k] * b[k][j];
    }
  }
}
```
Here we assume that `a, b, c` are `std::vector<std::vector<float>>` or something similar, the implementation would hardly achieve 1% on any CPU due to very bad memory access pattern. Any manual on how to make matrix multiplication faster starts by changing loop order from `ikj` to `ijk` which changes bad column linear scan in the inner loop by a good row scan and leads to a performance improvement of 3-10x times! Achieving near 100% performance would require very precise control over dataflow between cache and registers + SIMD + multithreading + alternative matrix layouts (check for example this recent [video](https://www.youtube.com/watch?v=GHctcSBd6Z4) on the topic). And the important factor is non of this is a asymptotic optimization, moreover to my knowledge no subcubic algorithms for matrix multiplication are any good in practice expect probably some basic Strassen variants for large matrices.

## Branching

The branching problem is universal for any kind of pipeline/parallel execution. If you know in advance what you'll do next there's a possibility for optimization but if at some point you need the current state and decide what to do next depending on the state takes away the opportunity to plan ahead. Unfortunately it is also true for CPU. At some situations it is even more efficient to calculate both branches rather than stop to and check the state, for this reason the following construction
```cpp
c = condition * if_expression + !condition * else_expression;
```
is preferable over
```cpp
if (condition)
  c = if_expression;
else
  c = else_expression;
```
In any way avoid unnecessary branching in performance critical code, C++20 provides attributes `[[likely]]` and `[[unlikely]]` by which developer can hint the compiler which branch is preferable for speculative execution, i.e. the optimization when one branch is executed and upon getting the condition result either proceeds on the correct prediction and discards on incorrect prediction.
