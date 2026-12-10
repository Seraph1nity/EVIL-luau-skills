# Buffers and binary data

Roblox `buffer` values are fixed-size mutable byte sequences used for custom serialization, binary protocols, and compact numeric data.

```luau
local bytes = buffer.create(8)
buffer.writeu32(bytes, 0, 12345)
buffer.writef32(bytes, 4, 3.5)
local id = buffer.readu32(bytes, 0)
local amount = buffer.readf32(bytes, 4)
```

Offsets are byte offsets. Integer and floating-point read/write methods use little-endian encoding. Out-of-range access throws, so validate the buffer size and offsets before parsing untrusted input.

## Design rules

- Define a schema with explicit offsets, widths, and versioning.
- Check length before each read; reject truncated or unsupported data cleanly.
- Select the correct signed/unsigned width and define string encoding/length.
- Do not assume buffer identity is preserved when passed through Roblox APIs; buffers may be copied.
- Do not share one buffer object between Actor scripts; use supported communication patterns.
- Distinguish custom buffer serialization from Roblox model/place serialization.
- Test round trips, boundary values, malformed headers, and corrupt payloads.

## References

- https://create.roblox.com/docs/reference/engine/libraries/buffer
- https://create.roblox.com/docs/scripting/multithreading
