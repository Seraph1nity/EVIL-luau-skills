---
name: luau-core
description: "Use for idiomatic pure Luau syntax, functions, tables, control flow, metatables, coroutines, standard library behavior, and Lua compatibility outside Roblox APIs, deep typing, or performance tuning."
---

# luau-core

## When to Use

Use for plain Luau syntax, declarations, scope, functions, closures, tables, iteration, metatables, coroutines, standard-library behavior, and Luau-versus-Lua compatibility.

Do not use this skill when the main task concerns deep type design, runtime optimization, or Roblox engine APIs.

## Decision Rules

- Keep examples host-agnostic unless Roblox behavior is requested.
- Treat Luau as Lua 5.1 plus selected Luau extensions; do not assume later Lua features are present.
- Use `const` for bindings that must not be reassigned and `local` for intentionally mutable bindings.
- Prefer generalized iteration for ordinary table/custom-container traversal; use `pairs` when raw table traversal is specifically required.
- Hand off types to `luau-types`, runtime costs to `luau-performance`, and engine APIs to the relevant `roblox/*` skill.

## Instructions

1. Prefer local scope and intentional mutability.
2. Use Luau-specific constructs where they improve clarity: `if` expressions, conditional bindings, compound assignments, generalized iteration, and backtick interpolation.
3. Remember that `const` protects a binding, not the referenced table.
4. Use `:` when a method receives `self`; use `. ` for plain function access.
5. Use `pcall` / `xpcall` only when a caller has a meaningful recovery path.
6. Treat coroutines as cooperative execution, not automatic parallelism.
7. Call out compatibility limits such as unsupported `goto`, native bitwise operators, and Lua 5.4 to-be-closed variables.
8. Keep Roblox objects and services out of pure-Luau examples.

## Using References

- `references/getting-started-and-syntax.md`: syntax and common language extensions.
- `references/const-bindings.md`: const semantics and table freezing.
- `references/conditional-bindings.md`: `if local`, `if const`, `while local`, and `while const`.
- `references/string-interpolation.md`: backtick strings, escaping, and limitations.
- `references/generalized-iteration.md`: direct table traversal and `__iter`.
- `references/coroutines.md`: coroutine lifecycle, yielding, resuming, and cancellation.
- `references/functions-tables-operators-scope-and-control-structures.md`: core execution model.
- `references/metatables-and-userdata-concepts.md`: metamethods and userdata.
- `references/library-and-grammar-reference.md`: libraries and grammar.
- `references/compatibility-notes.md`: compatibility constraints.

## Checklist

- Examples are valid Luau, not assumed Lua 5.4.
- Scope and mutability are intentional.
- Conditional bindings use truthy initializers.
- Iteration semantics match the data structure.
- Coroutine errors and cancellation are considered.
- No unrelated type, performance, or Roblox guidance is mixed in.
