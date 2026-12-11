# Native code generation

Luau can request native code generation in runtimes that enable and support it. The documented controls are the script directive `--!native` and the function attribute `@native`.

```luau
--!native

local function transform(values)
    local total = 0
    for _, value in values do
        total += math.sqrt(value)
    end
    return total
end
```

A function-level request can be narrower:

```luau
@native
local function distanceSquared(x: number, y: number): number
    return x * x + y * y
end
```

## Scope and constraints

- `@native` applies to the annotated function; it does not recursively mark nested functions.
- Availability and behavior depend on the embedding/runtime environment.
- Native compilation does not guarantee every function or workload becomes faster.
- It is most relevant to compute-heavy functions, not code dominated by engine calls, waits, I/O, or allocation.
- Measure startup, memory, and steady-state throughput before and after enabling it.

## Workflow

1. Profile and isolate a compute-heavy function.
2. Benchmark representative input under the target runtime.
3. Compare native and non-native behavior under equivalent conditions.
4. Retain the directive only when the measured improvement justifies the tradeoff.

## References

- https://luau.org/attributes/#native
- https://luau.org/performance/
