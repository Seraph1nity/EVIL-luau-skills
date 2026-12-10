# Type packs and variadic functions

A type pack represents zero or more types as a sequence. Use packs when a function accepts or returns a variable number of values and the relationship between those values must be preserved.

## Generic variadic arguments and returns

```luau
--!strict

local function callAndReturn<A..., R...>(
    callback: (A...) -> R...,
    ...: A...
): R...
    return callback(...)
end
```

The argument pack `A...` and return pack `R...` preserve the callback contract instead of reducing all values to `any`.

## Type aliases

```luau
type Callback<Args..., Returns...> = (Args...) -> Returns...
type StringToNumber = Callback<string, number>
```

Type packs can be forwarded through generic aliases and functions. They are sequences, not ordinary single types.

## Guidance

- Use for wrappers, decorators, event utilities, and tuple-like helpers.
- Preserve input/output relationships whenever possible.
- Avoid `any...` unless intentionally opting out of checking.
- Validate advanced pack syntax with the Luau analyzer version used by the project.

## References

- https://rfcs.luau.org/syntax-type-alias-type-packs.html
- https://luau.org/types/generics/
