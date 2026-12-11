# Animator, tracks, and blending

Use an Animator to load and play Animation objects. Retain AnimationTrack references while active so they can be adjusted and stopped.

```luau
local animator = humanoid:WaitForChild("Animator")
local animation = Instance.new("Animation")
animation.AnimationId = "rbxassetid://1234567890"

local track = animator:LoadAnimation(animation)
track:Play()
```

Use a valid asset ID and ensure the experience has permission to use it. Replication behavior depends on rig and Animator creation context; follow current Creator Hub guidance for player characters versus NPCs and test with a server plus another client.

## Priority, weight, and fades

Animation priority determines how tracks compete for joints. Use the smallest priority that expresses the intended layer. Weights and fade durations blend state transitions; stop obsolete tracks so they do not continue competing.

## Markers

```luau
local connection = track:GetMarkerReachedSignal("Footstep"):Connect(function(parameter)
    print("Marker parameter:", parameter)
end)
```

Disconnect marker listeners when the track or character is no longer relevant. Markers are timing/presentation signals, not proof that an action legitimately occurred.

## Cleanup

Stop tracks when states end, avoid duplicate loads, disconnect signal connections, and release references when characters are replaced or destroyed.

## References

- https://create.roblox.com/docs/animation
- https://create.roblox.com/docs/reference/engine/classes/Animator
- https://create.roblox.com/docs/reference/engine/classes/AnimationTrack
