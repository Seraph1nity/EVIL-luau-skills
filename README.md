# EVIL-luau-skills

Agent skills for modern Luau and Roblox development.

## Installation

```bash
npx skills add Seraph1nity/EVIL-luau-skills
```

List available skills with `npx skills add Seraph1nity/EVIL-luau-skills --list` or install one with `--skill luau-core`.

## Luau skills

| Skill | Scope |
|---|---|
| `luau-core` | Syntax, control flow, tables, functions, metatables, coroutines, compatibility |
| `luau-types` | Strictness, inference, generics, type packs, refinements, type functions |
| `luau-performance` | Profiling, allocation, compiler behavior, native code generation |

## Roblox skills

| Skill | Scope |
|---|---|
| `roblox-core` | Runtime structure, script placement, services, modules, input, workspace |
| `roblox-api` | Engine classes, datatypes, enums, libraries, binary buffers |
| `roblox-networking` | Remotes, replication, trust boundaries, server authority |
| `roblox-data` | DataStores, MemoryStores, messaging, persistence, caching |
| `roblox-cloud` | Open Cloud, HTTP APIs, webhooks, integrations |
| `roblox-oauth` | OAuth registration, scopes, tokens, authorization |
| `roblox-parallel` | Actors, parallel execution, SharedTable, thread safety |
| `roblox-ui` | Screen/world UI, layout, styling, input, responsive design |
| `roblox-testing` | TestService, test design, regression testing, CI execution |
| `roblox-tooling` | Rojo, Rokit, Wally, Lune, Luau LSP, Selene, StyLua |
| `roblox-physics` | Assemblies, constraints, forces, collisions, spatial queries |
| `roblox-animation` | Animator, AnimationTrack, blending, priorities, replication |
| `roblox-audio` | Sound playback, spatial audio, routing, effects |
| `roblox-navigation` | Pathfinding, agents, waypoints, dynamic obstacles |
| `roblox-localization` | Localization tables, translators, locale-aware content |
| `roblox-monetization` | Passes, developer products, subscriptions, receipt security |

## Documentation principles

- Keep skills focused and hand off clearly across boundaries.
- Distinguish standalone Luau behavior from Roblox-only APIs.
- Mark platform/version-sensitive behavior; do not assume every host has the same APIs.
- Prefer official Luau RFCs, Luau documentation, and Roblox Creator Hub sources.
- Use small, valid examples and explain important failure modes.
- Do not claim performance improvements without measurement.

## Contributing

Prefer focused additions that improve correctness or cover an implemented feature/workflow. Check for existing coverage first, cite authoritative sources, and distinguish implemented features from proposals or beta functionality.

## License

MIT
