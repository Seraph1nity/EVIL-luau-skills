---
name: luau-performance
description: "Use for Luau runtime performance work focused on profiling, allocations, garbage collection, builtin fast paths, compiler behavior, native code generation, and execution costs."
---

# luau-performance

## When to Use

Use for measurable Luau runtime cost: profiling hotspots, benchmarking, reducing allocation/GC pressure, hot table and call patterns, compiler behavior, and native code generation.

Do not use for general syntax, deep type design, or Roblox engine performance unless the task specifically concerns Luau execution itself.

## Decision Rules

- Measure before optimizing; identify the workload and metric first.
- Fix algorithmic complexity before micro-optimizing syntax.
- Optimize hot paths, not code that merely looks expensive.
- Treat native compilation as a measured option, not a default.
- Do not claim `const`, type annotations, or code style automatically make code faster.
- Hand off frame, rendering, physics, replication, and network performance to Roblox-specific skills.

## Instructions

1. Define workload, frequency, input size, and target metric.
2. Profile before rewriting substantial code.
3. Reduce repeated allocations only where measurements justify it.
4. Keep hot table shapes stable; use `table.create` for known array capacity.
5. Keep builtin calls direct where Luau fast paths apply.
6. Avoid environment mutation such as `getfenv` / `setfenv` in sensitive modules unless required.
7. Consider native compilation for compute-heavy functions only after profiling; measure startup, memory, and steady-state effects.
8. Do not pool objects or avoid garbage collection reflexively.

## Using References

- `references/luau-performance-guide.md`: table, call, and iteration fast paths.
- `references/profiling-guide.md`: profiling workflow.
- `references/runtime-and-compiler-optimization-notes.md`: compiler and runtime behavior.
- `references/native-code-generation.md`: `--!native`, `@native`, and measurement.
- `references/garbage-collection-and-allocation.md`: allocation and GC pressure.
- `references/library-performance-sensitive-patterns.md`: library and collection choices.
- `references/sandbox-constraints-relevant-to-runtime-behavior.md`: execution constraints.

## Checklist

- A measurable workload or hotspot exists.
- The change targets an actual bottleneck.
- Benchmark conditions are representative.
- Memory, startup, and steady-state costs are considered.
- No optimization is justified only by intuition.
