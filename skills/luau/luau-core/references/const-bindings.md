# Const bindings

Luau supports `const` declarations for local bindings. A const binding behaves like `local` but cannot be reassigned after initialization.

```luau
const MAX_HEALTH = 100
const RETRY_DELAY: number = 0.5
const name, version = "EVIL", 2

const function add(a: number, b: number): number
    return a + b
end
```

A const binding must be initialized at its declaration. Type annotations, multi-assignment, function declarations, lexical scope, and shadowing are supported.

## Binding immutability is not value immutability

```luau
const SETTINGS = { volume = 0 }

SETTINGS.volume = 1 -- allowed: the table remains mutable
SETTINGS = {}       -- error: the binding cannot be reassigned
```

Use `table.freeze` when the table itself must reject writes. Freezing is shallow; nested tables must be frozen separately when deep immutability is required.

```luau
const SETTINGS = table.freeze({ volume = 0, muted = false })
```

## Contextual keyword

`const` is contextual, not globally reserved. Existing identifiers named `const` remain valid outside declaration positions.

Do not confuse Luau's `const value = expression` with Lua 5.4's `local value <const> = expression`.

Prefer `const` for stable references, dependencies, configuration bindings, and helper functions. Prefer `local` for counters, accumulators, state, and references that are intentionally reassigned. Do not claim const automatically freezes data or guarantees a runtime speedup.

## References

- https://luau.org/syntax/#const-bindings
- https://rfcs.luau.org/const-keyword.html
- https://create.roblox.com/docs/luau/variables
