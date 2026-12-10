---
name: roblox-tooling
description: "Use for Roblox source-control and external development workflows involving Rojo, Rokit, Wally, Lune, Luau LSP, Selene, StyLua, Script Sync, and CI."
---

# roblox-tooling

## When to Use

Use for file-based development, external editors, project mapping, package management, toolchain pinning, linting, formatting, language-server setup, builds, and CI.

## Decision Rules

- Choose Studio-native editing, Script Sync, partially managed Rojo, or fully managed Rojo based on source-of-truth needs.
- Treat Rojo, Rokit, Wally, Lune, Selene, and StyLua as community tools; verify versions and compatibility.
- Pin tool versions for reproducibility.
- Do not hand-edit Studio-managed content that sync will overwrite.
- Keep publishing credentials out of source control.

## Instructions

1. Choose whether source files or Studio is authoritative for each artifact.
2. Define Rojo mappings explicitly and keep naming conventions consistent.
3. Pin versions with a toolchain manager such as Rokit where practical.
4. Use Wally for package management and commit intended manifests/lockfiles.
5. Format with StyLua and lint with Selene using project configuration.
6. Use Luau LSP for editor diagnostics and type checking.
7. Make CI repeatable and avoid publishing unreviewed changes.
8. Document generated files, ignored paths, and sync ownership.

## Using References

- `references/file-based-workflows-and-toolchain.md`: Script Sync, Rojo, dependency management, quality gates, and CI.

## Checklist

- One clear source of truth exists for each managed artifact.
- Sync boundaries are explicit.
- Tool versions are pinned.
- Dependencies are auditable.
- Formatting, linting, and type checks run consistently.
- Publishing requires deliberate authorization.
