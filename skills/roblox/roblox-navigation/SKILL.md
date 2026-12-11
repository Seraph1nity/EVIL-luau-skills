---
name: roblox-navigation
description: "Use for Roblox NPC navigation using PathfindingService, waypoints, navigation modifiers, dynamic obstacles, and movement recovery."
---

# roblox-navigation

## When to Use

Use for NPC movement, path computation, waypoint following, dynamic obstacles, agent parameters, and navigation recovery.

## Decision Rules

- Pathfinding plans a route; it does not guarantee an agent can physically reach every waypoint.
- Separate path computation from movement execution.
- Recompute when the environment/path changes, not every frame.
- Handle partial paths and no-path results explicitly.
- Configure agent dimensions and costs to match the rig/world.
- Use server-side control for authoritative NPCs.

## Instructions

1. Define agent dimensions and movement capabilities.
2. Compute paths from current position to target.
3. Check status before consuming waypoints.
4. Follow waypoints and handle movement failure.
5. Listen for blocked paths and recompute from a useful position.
6. Use PathfindingModifier labels/costs for navigation preferences.
7. Bound retries and handle unreachable targets.
8. Profile path computation frequency.

## Using References

- `references/path-computation-and-recovery.md`: path creation, waypoints, modifiers, and blocked-path recovery.

## Checklist

- Agent settings match the rig.
- Partial/no-path results are handled.
- Blocked paths trigger bounded recovery.
- Recalculation is need-driven, not per-frame.
- Authority matches gameplay requirements.
