# WasmEdge: multi-value return ABI for compiled tail calls

**Contribution:** an internal calling-convention change and regression coverage in [PR #5440](https://github.com/WasmEdge/WasmEdge/pull/5440), addressing [issue #5420](https://github.com/WasmEdge/WasmEdge/issues/5420).

WasmEdge [merged the fix](https://github.com/WasmEdge/WasmEdge/commit/db2c2a76aeb1ac56dafd68cc0166fb11b326b859) on December 16, 2026, and released it on December 18 in [WasmEdge 0.19.0](https://github.com/WasmEdge/WasmEdge/releases/tag/0.19.0#0190-2026-12-18).

## Problem

WasmEdge compiled functions with multiple results as direct LLVM structs. Same-type tail calls used `musttail`, but a sufficiently large result struct can be lowered by LLVM to an implicit `sret` parameter. On x86-64, the five-`anyref` reproducer then caused the backend to abort because it could not eliminate the `musttail` call.

Relaxing `musttail` to `tail` makes compilation succeed, but loses constant-stack execution: deep indirect or reference tail recursion eventually traps with `CallStackExhausted`. The fix therefore has to satisfy both backend ABI legality and WebAssembly tail-call behavior.

## How the fix works

Compiled functions with two or more results return `void` and receive a trailing caller-owned `ValVariant*` result buffer.

- Ordinary calls allocate temporary result storage in the caller's entry block and load values after the call. Direct calls check for a pending exception before reading the buffer.
- Same-type `musttail` calls forward the incoming buffer directly, so the tail callee writes into the outer caller's storage without growing the native stack.
- Direct, indirect, reference, import-thunk, and type-wrapper paths use the same convention. Heteromorphic tail calls retain their existing `tail` lowering.
- [AOT binary version 4](https://github.com/WasmEdge/WasmEdge/blob/0.19.0/include/aot/version.h) lets the loader reject version 3 binaries that use the earlier calling convention.

This extends the earlier SIMD-lowering work from instruction representation to the compiled-function ABI: the common concern is choosing an LLVM representation that preserves Wasm semantics after target lowering.

## Regression coverage in 0.19.0

The [MultiValueTailCall regression](https://github.com/WasmEdge/WasmEdge/blob/0.19.0/test/llvm/LLVMRegressionTest.cpp#L1491) exercises `return_call`, `return_call_indirect`, and `return_call_ref`. It checks nine results after 100,000 recursive calls using fixtures for `i64`, `f64`, `v128`, and `funcref`. It also covers ordinary calls, cross-module calls to compiled and interpreted functions, and traps.

## Validation during PR review

The [PR test record](https://github.com/WasmEdge/WasmEdge/pull/5440) reports that the original five-`anyref` reproducer compiled successfully. Separate runs completed 100,000 recursive calls under a 64 KiB stack limit in AOT, JIT, and LazyJIT modes. The loader rejected a version 3 AOT artifact as expected. The LLVM core suite passed 144 of 144 tests, and the LazyJIT suite passed 23 of 23.

## Capability record

The change demonstrates work across WebAssembly tail-call semantics, LLVM ABI lowering, native stack behavior, AOT compatibility versioning, cross-module execution, and regression design across compiled execution modes.

Related: [SIMD memory representation and the store-to-load performance cliff](wasmedge-v128-store.md).

[Back to the index](../README.md)
