# TestService, test design, and CI

TestService registers and runs automated Luau tests inside a Roblox playtest. It provides suite/test registration, registry inspection, reset, and asynchronous test execution APIs. Check the current API reference for exact options and result fields.

```luau
local TestService = game:GetService("TestService")

TestService:RegisterSuite("Math")
TestService:RegisterTest("adds numbers", function()
    assert(1 + 1 == 2, "addition failed")
end, {})

local result = TestService:RunTestsAsync()
```

## Test layers

- **Unit**: pure functions and modules with controlled inputs.
- **Integration**: interactions with Instances, services, physics, or replication.
- **Contract**: module interfaces and remote payload validation.
- **Regression**: a previously failing case that must remain fixed.
- **Playtest**: realistic client/server behavior in Studio.

Avoid arbitrary waits; synchronize on observable conditions. Use unique test data keys and clean up after each run. Ensure tests can run multiple times in one play session.

## Suggested CI stages

1. Format source (for example StyLua).
2. Run static analysis and linting.
3. Run pure-Luau tests in a compatible runtime such as Lune when code is host-independent.
4. Build/validate the place using the project workflow.
5. Run engine-dependent tests in Studio or an enabled hosted environment.
6. Publish only from protected, reviewed release workflows.

## Open Cloud Luau Execution

Roblox Luau Execution can run scripts headlessly in a place through Open Cloud for tests and automation. It is a hosted engine environment, not the same as Lune or a Studio playtest. Verify current task duration, concurrency, access, and quota limits before designing CI around it.

## Safety

Use dedicated test places and non-production data keys. Store API keys in CI secrets, scope them narrowly, and never run unreviewed pull-request code with production credentials.

## References

- https://create.roblox.com/docs/reference/engine/classes/TestService
- https://create.roblox.com/docs/cloud/reference/features/luau-execution
- https://create.roblox.com/docs/projects/file-based-workflows
