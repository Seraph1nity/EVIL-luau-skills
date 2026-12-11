---
name: roblox-animation
description: "Use for Roblox character and object animation using Animator, AnimationTrack, priorities, blending, markers, and replication."
---

# roblox-animation

## When to Use

Use for Animator setup, playing and coordinating animations, AnimationTrack lifecycle, priorities/blending, markers, and replication behavior.

## Decision Rules

- Use Animator as the runtime animation controller.
- Distinguish player-character replication from NPC/non-player animation behavior.
- Retain and reuse tracks deliberately rather than repeatedly loading in hot loops.
- Use markers for synchronized presentation events, not authoritative gameplay decisions.
- Treat asset permissions and ownership as part of loading/debugging.

## Instructions

1. Ensure the correct Animator exists in the intended rig/controller.
2. Load animations through the appropriate Animator and retain track references.
3. Select priority based on the action layer and avoid unintended conflicts.
4. Use weights and fades to blend states.
5. Stop tracks and disconnect marker events when the owner is removed.
6. Keep hit validation and gameplay state authoritative on the server.
7. Test replication with multiple clients.

## Using References

- `references/animator-tracks-and-blending.md`: Animator setup, loading, priorities, blending, markers, and replication.

## Checklist

- Correct Animator/rig is used.
- Tracks are reused and stopped intentionally.
- Priorities and blending are coherent.
- Asset permissions are correct.
- Marker events do not replace server validation.
- Multi-client replication is tested.
