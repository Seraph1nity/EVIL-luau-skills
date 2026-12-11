# keyof and rawkeyof

`keyof` and `rawkeyof` are type functions that derive a type from keys of a table or class-like type. They help keep key unions synchronized with the shape being typed.

```luau
--!strict

local AnimalSounds = {
    Cat = "Meow",
    Dog = "Woof",
    Fox = "Ring-ding-ding",
}

type Animal = keyof<typeof(AnimalSounds)>

local function playAnimal(animal: Animal): string
    return AnimalSounds[animal]
end
```

## Choosing the form

- `keyof<T>` derives keys exposed by the modeled type, including its type-level member behavior.
- `rawkeyof<T>` derives raw keys without the same class/member-oriented treatment.
- Use §keyof§ when modeling normal indexed access and §rawkeyof§ when modeling direct/raw table storage. For a type with §__index§, the two results can differ.
- The result is a static type, not a runtime list of keys or validation of dynamic input.

Use these functions for table-backed enums, dispatch tables, serializer field names, and typed configuration keys. Prefer a handwritten union when it is clearer or intentionally independent from a table's inferred shape.

## References

- https://rfcs.luau.org/keyof-type-operator.html
- https://luau.org/types/type-functions/
