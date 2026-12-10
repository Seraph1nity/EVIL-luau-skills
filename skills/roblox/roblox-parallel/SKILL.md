---
name: roblox-parallel
description: "Use for Roblox Parallel Luau design involving Actors, parallel execution phases, SharedTable, message passing, thread safety, and serial/parallel boundaries."
---

# roblox-parallel

## When to Use

Use for Actor-based execution, independent CPU-heavy workloads, parallel raycast/validation pipelines, procedural generation, SharedTable, actor messaging, and thread-safety questions.

## Decision Rules

- Parallelize independent compute work, not every script.
- Actors are execution-isolation units; scripts under one Actor do not automatically execute concurrently.
- Each Actor runs its own Luau VM with isolated module caches and module-level state.
- Keep serial phases for operations that are not thread-safe.
- Check API thread-safety tags before accessing Instances in parallel.
- Use SharedTable or Actor messages for deliberate cross-Actor communication.
- Hand off remote trust/security to `roblox-networking`.

## Instructions

1. Partition work into logical, reasonably sized units.
2. Load modules before entering a desynchronized parallel phase.
3. Use `task.desynchronize()` / `task.synchronize()` or `ConnectParallel()` deliberately.
4. Keep non-thread-safe Instance mutations in serial execution.
5. Avoid long unyielding workloads that monopolize a parallel phase.
6. Design message payloads to limit copying costs.
7. Measure end-to-end performance; coordination can outweigh savings.
8. Document which Actor owns each piece of state.

## Using References

- `references/actors-and-shared-state.md`: Actor/VM behavior, serial-parallel phases, SharedTable, messages, and thread safety.

## Checklist

- Work is independent enough to parallelize.
- Each Actor has a clear responsibility.
- Required modules are loaded serially.
- Every parallel API access is thread-safe.
- Shared data has an explicit ownership model.
- Profiling shows a real improvement.
