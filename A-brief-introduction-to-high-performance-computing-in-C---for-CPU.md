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

# Diagnostic tools

Ok, we now ready to optimize our code but first we need to track bottlenecks.

## Benchmarks

Technically, one can organize benchmarks themselves by using `std::chrono::high_resolution_clock` but there's a lot of pitfalls with the benchmarking so it is recommended to use some standard libraries for that, here's the most common ones:

- [Google benchmark(recommended)](https://github.com/google/benchmark)  
- [ankerl::nanobench](https://github.com/martinus/nanobench)
- [Catch2](https://github.com/catchorg/Catch2)

These libraries provides common tools for benchmarking: structured output, proper statistics, warmups etc. Google benchmark for example contain a function `DoNotOptimize` to fix a common mistake in benchmarking where the code is optimized out by the compiler is it doesn't affect the result.

## Profilers

### Linux/WSL

The basic tool is the `perf` utility


 