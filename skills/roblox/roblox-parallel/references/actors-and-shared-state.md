# Actors, execution phases, and shared state

An Actor is a DataModel container used to organize scripts that can participate in Parallel Luau. An Actor does not make every descendant script concurrent: scripts within the same Actor execute sequentially relative to one another. Use multiple Actors for independent work units.

## Execution phases

Scripts normally begin in serial execution. They can enter a parallel phase with a yieldable call to `task.desynchronize()` and return to serial execution with `task.synchronize()`. Signal callbacks can start in parallel with `RBXScriptSignal:ConnectParallel()`.

```luau
local RunService = game:GetService("RunService")

RunService.Heartbeat:ConnectParallel(function(deltaTime)
    -- Thread-safe calculations only.
    task.synchronize()
    -- Apply changes that require serial execution.
end)
```

Check each API member's thread-safety tags. A successful serial call does not imply it is safe in a parallel phase.

## VM and module isolation

Each Actor runs its own Luau VM. A ModuleScript required by separate Actors is loaded and cached independently in each VM. Module-level mutable state is not shared across Actors. Roblox documents that `require()` cannot be called from a desynchronized parallel phase, so preload required modules in serial execution.

## Communication

- `SharedTable` provides table-like shared state for supported cross-Actor access.
- `Actor:SendMessage()` and message-binding callbacks provide asynchronous actor messaging.
- Message values cross VM boundaries by copy; repeatedly sending large tables can be expensive.
- Do not assume ordinary tables, closures, or buffers are shared by reference.

## Thread safety

Roblox API members have safety levels such as Unsafe, Read Parallel, Local Safe, and Safe. Consult the specific member's current API reference. Do not infer safety from the class or method name.

## References

- https://create.roblox.com/docs/scripting/multithreading
- https://create.roblox.com/docs/reference/engine/classes/Actor
- https://create.roblox.com/docs/reference/engine/datatypes/SharedTable
