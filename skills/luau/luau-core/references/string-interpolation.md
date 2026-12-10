# String interpolation

Luau supports backtick-delimited interpolated strings. Expressions inside braces are evaluated and converted to text.

```luau
local playerName = "Ada"
local score = 42
local message = `{playerName} has {score} points`
print(message)
```

Interpolation accepts expressions, including function calls:

```luau
local items = { "sword", "shield" }
print(`Inventory: {table.concat(items, ", ")}`)
```

## Escaping

Backslash escapes backticks, braces, and backslashes inside interpolated strings. Use `\{` to include a literal opening brace; `{{` is not an escape sequence. Text chunks and embedded expressions follow the documented newline rules.

## Limitations

- An interpolated string cannot be used as a bare function-call argument without parentheses; use an intermediate local when that makes the syntax clearer.
- Interpolation is an expression feature, not a type-annotation syntax.
- Do not assume a general formatting mini-language. Use `string.format` or explicit formatting helpers for precision and padding.
- Do not assume backticks have identical semantics in Lua or other languages.

## References

- https://luau.org/syntax/#string-interpolation
- https://rfcs.luau.org/syntax-string-interpolation.html
