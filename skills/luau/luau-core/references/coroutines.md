# Coroutines

Coroutines provide cooperative execution: a coroutine runs until it returns, errors, or yields. They are useful for generators and APIs that explicitly expose resumable computation.

## Lifecycle

```luau
local thread = coroutine.create(function()
    local input = coroutine.yield("ready")
    return input * 2
end)

local ok, state = coroutine.resume(thread)
assert(ok and state == "ready")

local resumed, result = coroutine.resume(thread, 21)
assert(resumed and result == 42)

print(coroutine.status(thread)) -- "dead"
```

Common functions include `create`, `resume`, `yield`, `status`, `wrap`, `running`, and `close`. Check the active Luau library reference for exact return values and host support.

## Error handling

`coroutine.resume` returns a success boolean before the yielded/returned values. Inspect it:

```luau
local thread = coroutine.create(function()
    error("failed")
end)

local ok, err = coroutine.resume(thread)
if not ok then
    warn(err)
end
```

## Coroutines are not parallel threads

A coroutine does not execute simultaneously with another coroutine merely because it is a coroutine. It runs when resumed and yields control cooperatively. In Roblox, `task.spawn`, `task.defer`, `task.wait`, Actors, and Parallel Luau have host-specific scheduling semantics; do not treat them as interchangeable with the standard coroutine library.

Define who owns resumption and cancellation. Avoid yielding across APIs that do not permit it.

## References

- https://luau.org/library/#coroutine-library
- https://rfcs.luau.org/function-coroutine-close.html
