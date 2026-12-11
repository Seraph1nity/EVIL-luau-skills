# Conditional bindings

Conditional bindings declare one `local` or `const` name directly in an `if`, `elseif`, or `while` condition. The initializer is evaluated once for an if branch and once per iteration for a while loop. The body runs only when the result is truthy; only `nil` and `false` are falsy.

Conditional bindings were fully released for Studio and live experiences on December 2, 2026. Check the target Luau runtime when writing portable code for non-Roblox hosts.

## If and elseif

```luau
if local character = player.Character then
    if local humanoid = character:FindFirstChildOfClass("Humanoid") then
        print(humanoid.Health)
    end
elseif local fallback = findFallbackCharacter() then
    print(fallback.Name)
end
```

The binding is scoped to its branch and becomes available after its initializer. The syntax currently supports one binding and one initializer per condition; do not assume multiple bindings or arbitrary compound conditions.

## If expressions

```luau
local displayName = if local name = getName() then name else "Guest"
```

## While bindings

```luau
while local job = queue:pop() do
    process(job)
end

while const line = reader:nextLine() do
    consume(line)
end
```

Each iteration evaluates the initializer again and creates a binding for that iteration. `continue` proceeds to the next initializer evaluation; `break` exits the loop.

Use `const` when the binding must not be reassigned inside the body. Put additional checks inside the body rather than assuming the binding form accepts an arbitrary conjunction.

## References

- https://rfcs.luau.org/syntax-conditional-bindings.html
- https://devforum.roblox.com/t/full-release-conditional-bindings-if-local-and-while-local/4918297
