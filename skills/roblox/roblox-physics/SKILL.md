---
name: roblox-physics
description: "Use for Roblox physics involving assemblies, constraints, forces, collision groups, raycasts, overlaps, and network ownership."
---

# roblox-physics

## When to Use

Use for physical movement, constraints, assemblies, collision filtering, raycasts, overlap queries, character motion, and physics/network ownership.

## Decision Rules

- Prefer modern constraints for physical relationships over deprecated body movers.
- Distinguish individual Part properties from assembly behavior.
- Use raycasts/overlap queries for spatial tests that do not need physical contact simulation.
- Treat network ownership as a simulation/performance decision, not a security guarantee.
- Server-authoritative gameplay must validate important outcomes independently of client-owned physics.

## Instructions

1. Identify physical simulation, kinematic movement, or spatial-query intent.
2. Group connected parts into assemblies intentionally.
3. Use attachments and constraints with clear coordinate frames and limits.
4. Configure collision groups centrally and test relevant pairs.
5. Use RaycastParams / OverlapParams to filter queries.
6. Handle ownership, streaming, respawns, and missing instances.
7. Validate gameplay-critical movement and hits on the server.
8. Profile physics/query frequency before increasing complexity.

## Using References

- `references/constraints-collisions-and-queries.md`: assemblies, constraints, collision groups, raycasts, overlaps, and ownership.

## Checklist

- Movement model is intentional.
- Constraints have valid attachments and limits.
- Collision filtering is tested.
- Spatial queries filter correctly.
- Network ownership is not treated as trust.
- Critical outcomes are server-validated.
