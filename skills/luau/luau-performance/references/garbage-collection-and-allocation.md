# Garbage collection and allocation

Luau manages memory automatically. Most code should allocate tables and other values normally rather than introducing manual pools preemptively.

Allocation patterns can matter in frequently executed code because creating many short-lived objects increases memory traffic and may increase garbage-collection work.

## Practical guidance

- Profile memory and runtime before changing allocation behavior.
- Avoid rebuilding the same temporary table on every frame when it can safely be reused.
- Do not retain large tables, closures, connections, or instances longer than useful.
- Clear references when ownership ends; reachable values cannot be collected.
- Use `table.create(capacity)` for arrays when a useful capacity is known.
- Keep pools only when profiling shows a benefit and reset/ownership complexity is justified.
- Clear stale keys and references before reusing a table.
- Prefer simple code over pools that create hidden aliasing or lifecycle bugs.

## Scratch-table example

```luau
local scratch = {}

local function collectPositive(values)
    table.clear(scratch)
    for _, value in values do
        if value > 0 then
            scratch[#scratch + 1] = value
        end
    end
    return table.clone(scratch)
end
```

The clone is necessary when callers need an independent result. Returning the shared scratch table would expose mutable state reused by later calls.

## Common mistakes

- Assuming every allocation is expensive enough to optimize.
- Returning shared scratch data when callers expect ownership.
- Reusing tables without clearing old references.
- Maintaining object pools without measurement.

## References

- https://luau.org/performance/
- https://create.roblox.com/docs/performance-optimization/improve
