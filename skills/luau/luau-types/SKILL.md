---
name: luau-types
description: "Use for Luau type-system work focused on strictness, annotations, inference, generics, type packs, refinements, table property access, and type functions."
---

# luau-types

## When to Use

Use for type-checking modes, inference-aware annotations, generic aliases/functions, type packs, unions/intersections, refinements, table shapes and property access, module contracts, type functions, and Roblox types when the question is static typing.

## Decision Rules

- Preserve useful inference instead of adding redundant annotations.
- Prefer `unknown` over `any` at untrusted boundaries, then validate and refine.
- Use generics when input/output type relationships matter.
- Use type packs when forwarding or transforming multiple arguments or returns.
- Use read/write modifiers to express static API capabilities, not runtime immutability.
- Use type functions only when ordinary aliases and generics are insufficient.
- Hand off pure syntax to `luau-core` and runtime cost to `luau-performance`.

## Instructions

1. Identify the type-checking mode before suggesting annotations.
2. Preserve precise inference; annotate public contracts where consumers need stability.
3. Model records, arrays, and dictionary indexers intentionally.
4. Use exported aliases for stable module-facing types.
5. Preserve variadic relationships with type packs rather than collapsing them to `any`.
6. Derive table key unions with `keyof` / `rawkeyof` where appropriate.
7. Distinguish readable and writable property types at API boundaries.
8. Use refinements and tagged unions to make runtime state explicit.
9. Keep type functions deterministic, analysis-time only, and narrowly scoped.
10. Never present a type annotation as runtime validation.

## Using References

- `references/type-system-overview.md`: strictness, inference, and structural typing.
- `references/basic-types-and-table-typing.md`: primitives, special types, functions, and table states.
- `references/generics.md`: generic aliases/functions.
- `references/type-packs-and-variadics.md`: variadic argument and return packs.
- `references/keyof-and-rawkeyof.md`: derived table/class key types.
- `references/table-property-modifiers.md`: read/write types for fields and indexers.
- `references/unions-and-intersections.md`: union and intersection models.
- `references/refinements.md`: control-flow narrowing.
- `references/object-oriented-typing.md`: metatable-backed types and `self`.
- `references/type-functions.md`: analysis-time type functions.
- `references/roblox-types-in-luau.md`: engine types and refinements.

## Checklist

- Types model actual runtime values and capabilities.
- Generic relationships are preserved.
- Variadic packs are not casually replaced with `any`.
- Table read/write permissions are deliberate.
- Type functions are justified.
- No runtime validation or performance benefit is implied by static typing.
