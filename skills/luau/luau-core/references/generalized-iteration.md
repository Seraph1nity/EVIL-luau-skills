# Generalized iteration

Luau supports direct iteration over tables and custom containers:

```luau
local names = { "Ada", "Lin" }

for index, name in names do
    print(index, name)
end
```

For a table without a custom iterator, consecutive array elements are visited first; remaining keys are visited in an unspecified order. Do not rely on dictionary order.

## Custom iteration with __iter

A table or userdata can define `__iter` in its metatable. Luau calls it once before the loop and uses the returned iterator triple:

```luau
local Node = {}
Node.__index = Node

function Node.new(children)
    return setmetatable({ children = children }, Node)
end

function Node:__iter()
    return next, self.children
end

local root = Node.new({ left = "A", right = "B" })
for key, child in root do
    print(key, child)
end
```

Use `__iter` when a container has a natural public traversal. Document whether mutation during traversal is supported.

- Use direct iteration for ordinary Luau table traversal.
- Use `pairs(table)` when raw table-field traversal must ignore a custom `__iter` protocol.
- Use `ipairs(table)` when stop-at-first-nil sequence traversal is intended.
- Use `next` for explicit low-level iteration or iterator implementation.

## References

- https://luau.org/syntax/#generalized-iteration
- https://rfcs.luau.org/generalized-iteration.html
