# Path computation and recovery

PathfindingService computes a path between positions using agent parameters. A successful computation produces waypoints; it does not move the character automatically.

```luau
local PathfindingService = game:GetService("PathfindingService")
local path = PathfindingService:CreatePath({
    AgentRadius = 2,
    AgentHeight = 5,
    AgentCanJump = true,
})

path:ComputeAsync(root.Position, destination)
if path.Status == Enum.PathStatus.Success then
    for _, waypoint in path:GetWaypoints() do
        if waypoint.Action == Enum.PathWaypointAction.Jump then
            humanoid.Jump = true
        end
        humanoid:MoveTo(waypoint.Position)
        local reached = humanoid.MoveToFinished:Wait()
        if not reached then
            break
        end
    end
end
```

Production code must handle failure status, movement failure, character removal, and target changes. Do not block indefinitely on a waypoint.

## Agent settings and modifiers

Match radius, height, jump/climb capability, and spacing to the rig. Use PathfindingModifier labels and path costs for preferences such as avoiding hazards or favoring roads. Ensure labels/cost keys match.

## Dynamic obstacles

Listen for the Path's blocked signal and determine whether the blocked waypoint is still ahead. Recompute from the agent's current position when the active route is no longer useful. Debounce and bound retries.

## References

- https://create.roblox.com/docs/characters/pathfinding
- https://create.roblox.com/docs/reference/engine/classes/PathfindingService
- https://create.roblox.com/docs/reference/engine/classes/Path
- https://create.roblox.com/docs/reference/engine/classes/PathfindingModifier
