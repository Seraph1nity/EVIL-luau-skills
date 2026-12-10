# Table property access modifiers

Luau table types can distinguish what a consumer may read from what they may write. This lets an API expose a broad readable type and a narrower writable type.

## Read-only and write-only fields

```luau
type ReadOnlyName = {
    read name: string,
}

type WriteOnlyName = {
    write name: string,
}

type Animal = { kind: string }
type Dog = { kind: "dog", bark: () -> () }

type AnimalSlot = {
    read value: Animal,
    write value: Dog,
}
```

A field can have one read type and one write type. Modifiers describe static access capabilities; they do not freeze a runtime table or install runtime guards.

## Indexers

```luau
type ReadOnlyMap<K, V> = {
    read [K]: V,
}

type WriteOnlyMap<K, V> = {
    write [K]: V,
}
```

Use modifiers at API boundaries when implementation intent requires distinct read and write types. Avoid mixed indexers unless the contract genuinely needs them.

`read` and `write` are contextual in this type syntax and can still be ordinary property names elsewhere.

## References

- https://rfcs.luau.org/syntax-property-access-modifiers.html
- https://rfcs.luau.org/semantics-read-only-table-properties.html
- https://rfcs.luau.org/semantics-write-only-table-properties.html
