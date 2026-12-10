# Sound, spatial audio, and audio graphs

A Sound provides straightforward playback for music and effects. Its parent and configuration influence whether it behaves as global or spatial audio. Use SoundService for global behavior and suitable world objects/attachments for emitters positioned in 3D.

## Spatial tuning

Set rolloff behavior and distances intentionally. Test from multiple listener positions, including inside and beyond the rolloff range. For one-shot effects, stop/destroy temporary emitters or use a bounded pool only when measurement supports it.

## Modern audio graph

The modern audio API provides graph-style objects for playback, emission, listening, routing, and effects. Common components include AudioPlayer, AudioEmitter, AudioListener, Wire, and effect objects.

- Use AudioPlayer as a source when the newer graph is appropriate.
- Place AudioEmitter at the intended world location.
- Use AudioListener to define where sound is heard.
- Connect compatible nodes with Wire and route through effects deliberately.
- Keep graph topology simple and destroy associated nodes/wires with the owner.

The supported node set and properties evolve; consult the live API reference before relying on a specific member.

## References

- https://create.roblox.com/docs/sound
- https://create.roblox.com/docs/audio
- https://create.roblox.com/docs/reference/engine/classes/SoundService
- https://create.roblox.com/docs/reference/engine/classes/AudioPlayer
- https://create.roblox.com/docs/reference/engine/classes/AudioEmitter
- https://create.roblox.com/docs/reference/engine/classes/AudioListener
