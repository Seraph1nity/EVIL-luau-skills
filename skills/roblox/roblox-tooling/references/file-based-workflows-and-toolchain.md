# File-based workflows and toolchain

Roblox projects can use Studio-native editing, Script Sync, partially managed Rojo, or fully managed Rojo. Choose a source-of-truth model before adding automation.

## Script Sync and Rojo

Script Sync mirrors scripts between Studio and a local directory. File suffixes distinguish Script, LocalScript, ModuleScript, and RunContext values; verify current naming rules in Creator Hub.

Rojo synchronizes files from disk into Studio and can build place/model files from project mappings.

- **Partially managed**: code is source-controlled while world assets and places remain Studio-managed.
- **Fully managed**: the repository manages the complete project and CI builds the place/model output.

Do not manually edit a generated or Rojo-managed script in Studio if the next sync overwrites it.

## Common tools

- **Rokit**: toolchain manager for pinning tool versions.
- **Wally**: community Luau package manager.
- **Lune**: standalone Luau runtime for scripts and automation; it does not provide Roblox engine APIs.
- **Luau Language Server**: editor diagnostics, autocomplete, and type checking.
- **StyLua**: code formatter.
- **Selene**: linter/static checks.

These are community tools, not Roblox first-party products. Verify release, compatibility, and package sources before installing.

## Suggested quality pipeline

1. Format with StyLua.
2. Lint with Selene.
3. Run Luau analysis/type checks.
4. Run pure-Luau tests in Lune only when code is host-independent.
5. Build/sync with Rojo.
6. Run engine-dependent tests in Studio or an appropriate hosted environment.
7. Publish from a protected release job after review.

## Dependency hygiene

Pin versions with a manifest such as `rokit.toml`, review package source, retain lockfiles where supported, avoid committing generated caches/secrets, and document local forks or patches.

## References

- https://create.roblox.com/docs/projects/file-based-workflows
- https://create.roblox.com/docs/projects/rojo
- https://create.roblox.com/docs/scripting/sync
- https://create.roblox.com/docs/projects/external-tools
