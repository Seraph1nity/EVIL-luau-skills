---
name: roblox-audio
description: "Use for Roblox audio systems involving Sound, SoundService, spatial audio, audio graphs, routing, and effects."
---

# roblox-audio

## When to Use

Use for sound effects, music, 3D/spatial audio, routing, effects, modern audio objects, and audio lifecycle/performance.

## Decision Rules

- Use Sound for straightforward playback; use the modern audio object graph when advanced routing/spatialization is needed.
- Distinguish 2D UI audio from world-positioned emitters.
- Confirm asset permissions and availability.
- Avoid duplicate sounds on repeated events; define ownership and cleanup.

## Instructions

1. Decide whether audio is global, listener-relative, or emitted from a world object.
2. Configure objects according to the intended spatial model.
3. Use SoundService and routing/effect objects deliberately.
4. Manage load, play, stop, cleanup, and replacement.
5. Avoid creating duplicate audio graphs for repeated events.
6. Test attenuation, rolloff, listener position, and device output.
7. Treat client playback as presentation, not proof of game state.

## Using References

- `references/sound-spatial-audio-and-graphs.md`: Sound, emitters/listeners, routing, effects, and cleanup.

## Checklist

- Audio is positioned and routed intentionally.
- Asset permissions are valid.
- Repeated playback does not leak duplicate instances.
- Spatial attenuation is tested in-world.
- Cleanup follows emitter/listener lifecycle.
