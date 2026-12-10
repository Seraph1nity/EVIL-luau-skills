# Constraints, collisions, and spatial queries

## Assemblies and constraints

A physical assembly is a group of connected parts that behaves as a rigid body for simulation. Attachments define coordinate frames for constraints.

Choose constraints according to the physical relationship: WeldConstraint for fixed connections, HingeConstraint for rotation around an axis, BallSocketConstraint for pivot-like motion, AlignPosition/AlignOrientation for force-based alignment, and Rope/Rod constraints for distance relationships.

Set limits, responsiveness, force/torque limits, and collision behavior deliberately. Avoid contradictory constraints on the same degrees of freedom.

## Collision groups

Use PhysicsService collision groups to define which categories can collide. Configure the collision matrix centrally and test every relevant pair. Do not rely on client-only configuration for authoritative gameplay.

## Raycasts

```luau
local Workspace = game:GetService("Workspace")

local params = RaycastParams.new()
params.FilterType = Enum.RaycastFilterType.Exclude
params.FilterDescendantsInstances = { character }

local result = Workspace:Raycast(origin, direction, params)
if result then
    print(result.Instance, result.Position, result.Normal)
end
```

The direction vector's magnitude represents ray length. Handle nil results and choose filters intentionally.

## Overlap queries

Use GetPartBoundsInBox / GetPartBoundsInRadius with OverlapParams for region checks. These use bounding-box style queries and are not always equivalent to precise mesh collision tests.

## Network ownership

Client ownership can improve responsiveness for player-controlled assemblies, but client-simulated positions and hits are not trustworthy proof. Validate important outcomes on the server.

## References

- https://create.roblox.com/docs/physics/assemblies
- https://create.roblox.com/docs/physics/constraints
- https://create.roblox.com/docs/workspace/raycasting
- https://create.roblox.com/docs/physics/collision-groups
- https://create.roblox.com/docs/physics/network-ownership
