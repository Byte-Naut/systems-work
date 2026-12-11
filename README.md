# Recent Work

I start with a behavior the maintainer can specify. For example, if one peer cannot report its running queries, should a cluster-wide process list succeed? Once the answer is explicit, a test can distinguish a complete result from a plausible partial one.

I trace the requirement through the components that can change the outcome, then choose the scope of the repair. In Wasmtime, a guard at a fiber handoff sufficed. In DuckDB, expression evaluation and statistics-based rewrites both needed the same NULL semantics. In WasmEdge, preserving constant-stack recursion led to a proposed change to the compiled calling convention. The automated checks below give maintainers a way to revisit those decisions after later changes.

## Requirements and regression checks

| Case | Experiment | Finding and outcome |
| --- | --- | --- |
| DuckDB NULL semantics | Exercise the same `BETWEEN` predicate across input representations and statistics-based rewrites. | The merged fix brought expression evaluation and rewrites into agreement on NULL handling. [Fix and regression](https://github.com/duckdb/duckdb/pull/25394) |
| GreptimeDB query plans | Change session parallelism from two to four. Check the setting, the plan, and the result rows. | The rows still matched, but the setting and plan assertions failed. The merged regression detects loss of the configuration that triggered the original issue. [#9956](https://github.com/GreptimeTeam/greptimedb/pull/9956) |
| GreptimeDB cluster process list | Query a cluster where a peer advertises an address that cannot serve the management RPC. Also exercise a successful remote call. | The original collector returned local rows as a success. The merged fix propagates the peer error and still aggregates rows when all calls succeed. [#9999](https://github.com/GreptimeTeam/greptimedb/pull/9999) · [Case](https://github.com/Byte-Naut/systems-work/blob/main/cases/greptimedb-query-control.md) |
| Wasmtime fiber ownership | Inject a failure during a fiber handoff and trace which owner can clean up after a trap. | A guard now protects the transfer. The stable WAST regression remains after removal of the temporary fault-injection tests. Both changes merged. [Fix](https://github.com/bytecodealliance/wasmtime/pull/14620) · [Follow-up](https://github.com/bytecodealliance/wasmtime/pull/14681) |
| Lean 4 proof dependencies | Replace one compiled proof, check downstream declarations, and inspect their transitive axioms. | A local replacement for Lemma 8.6 passed with zero custom axioms. A separate audit for Lemma 10.5 traced an extra assumption to a specific Riesz-transform bound. The tool and both experiment records are public. [Lean Semantic Factory](https://github.com/Byte-Naut/lean-semantic-factory#readme) |

## A repair under review: WasmEdge multi-value tail calls

A five-reference return value exposed a conflict between LLVM's calling convention and Wasm's tail-call semantics. Relaxing LLVM's `musttail` requirement let the example compile, but deep recursion then exhausted the stack. A useful regression had to check both compilation and stack use.

I changed compiled calls to pass a caller-owned result buffer through same-type tail calls. The case study records 100,000 recursive hops under a 64 KiB stack limit across AOT, JIT, and LazyJIT. During review, I expanded the fixtures to check nine return values. The PR remains open while upstream reviews the calling convention. [Original experiment](https://github.com/Byte-Naut/systems-work/blob/main/cases/wasmedge-multivalue-tailcalls.md) · [Current patch and review](https://github.com/WasmEdge/WasmEdge/pull/5440)

## Further runtime and database work

- **Wasmtime resource lifecycle.** Three further merged PRs cover concurrent guest-resource destruction, synthetic borrows, and ownership-transfer documentation. A related reader-cancellation API question remains open pending a concrete use case. [Ownership and embedding](https://github.com/Byte-Naut/systems-work/blob/main/cases/wasmtime-resource-lifecycle.md) · [Cancellation discussion](https://github.com/bytecodealliance/wasmtime/issues/12090)
- **WasmEdge SIMD lowering.** A merged change addressed a performance cliff in the LLVM representation of a SIMD store. [Case and measurements](https://github.com/Byte-Naut/systems-work/blob/main/cases/wasmedge-v128-store.md)
- **workerd socket lifetime.** I traced a retention cycle through a pending socket close and submitted a fix with direct-socket and RPC regressions. The PR remains open. [Case](https://github.com/Byte-Naut/systems-work/blob/main/cases/workerd-socket-close-gc.md) · [Upstream PR](https://github.com/cloudflare/workerd/pull/7258)
- **TestSprite definition transfer.** I proposed deterministic import and export with optimistic concurrency and atomic output. Upstream closed the PR without merging after narrowing the scope for external CLI contributions. [Design record](https://github.com/Byte-Naut/systems-work/blob/main/cases/testsprite-definition-transfer.md) · [Maintainer's decision](https://github.com/TestSprite/testsprite-cli/pull/417)

## Reproduction and measurement

- **HAMi-core initialization.** A process-level reproduction documents a host-PID discovery race during concurrent initialization. [Reproduction and scope](https://github.com/Byte-Naut/hami-core-init-topology-study)
- **SQLite data in WebAssembly.** In the tested CLI setting, embedding the database in a Wasm module offered no advantage over external SQLite. The benchmark records loading and instantiation costs. [Benchmark](https://github.com/Byte-Naut/wasm-static-data-sqlite-bench)
- **CUDA Q/K RMSNorm.** A B200 run across 16 shapes recorded a SOL Score of 0.577614 and Fast₁ of 16/16. [Kernel and recorded result](https://github.com/Byte-Naut/systems-work/blob/main/cases/sol-execbench-rmsnorm.md)

Upstream statuses checked December 11, 2026. [Profile](https://github.com/Byte-Naut) · [Working together](https://github.com/Byte-Naut/systems-work/blob/main/WORKING_TOGETHER.md) · [Contact](mailto:Byte-Naut@proton.me)
