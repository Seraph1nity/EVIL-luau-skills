---
name: roblox-testing
description: "Use for Roblox experience testing with TestService, unit/integration/regression tests, test isolation, and continuous integration."
---

# roblox-testing

## When to Use

Use for tests of Luau modules and experiences, TestService registration/execution, regression coverage, and automation workflows.

## Decision Rules

- Separate pure-Luau unit tests from tests requiring DataModel, physics, replication, or live services.
- Use TestService for engine-integrated automated tests in playtests.
- Keep tests deterministic and isolate persistent/shared state.
- Use dependency injection or adapters to decouple pure logic from live services.
- Use Open Cloud Luau Execution when headless place execution is appropriate and enabled.
- A passing unit test does not prove multiplayer security or production performance.

## Instructions

1. Define expected behavior and failure cases first.
2. Test pure transformation/business logic independently of engine services.
3. Add integration tests for engine interaction and client/server boundaries.
4. Clean up Instances, connections, temporary data, and modified state.
5. Use deterministic fixtures; avoid arbitrary wait durations.
6. Test malformed input, retries, permission failures, and boundary values.
7. Run static analysis and formatting separately from playtest tests.
8. Keep secrets and production credentials out of fixtures and logs.

## Using References

- `references/testservice-and-ci.md`: TestService, test layers, CI execution, and regression safety.

## Checklist

- Setup and teardown are deterministic.
- Pure logic and engine integration are tested at appropriate levels.
- Trust boundaries have negative tests.
- Persistent state is isolated or namespaced.
- Failures include enough context to reproduce.
