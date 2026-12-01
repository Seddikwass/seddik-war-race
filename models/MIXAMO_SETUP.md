# Mixamo character integration — SEDDIK WAR RACE

The game loader now supports external FBX/GLB character models and separate Mixamo FBX animation clips.

## Expected files

Upload the files from the conversation into this repository using these exact paths:

- `models/characters/Ch06_nonPBR.fbx` — character mesh/skeleton
- `models/animations/Zombie Stand Up.fbx`
- `models/animations/Reaction.fbx`
- `models/animations/Martelo 2.fbx`
- `models/animations/Chapa-Giratoria.fbx`
- `models/animations/Boxing.fbx`
- `models/animations/Body Block.fbx`

The mapping is in `models/manifest.json`. The character is assigned to the existing coach display role.

## Animation API

After the model has loaded, the browser game exposes:

```js
window.__swr.playMixamoAction('coach', 'stand_up');
window.__swr.playMixamoAction('coach', 'reaction');
window.__swr.playMixamoAction('coach', 'martelo_2');
window.__swr.playMixamoAction('coach', 'chapa_giratoria');
window.__swr.playMixamoAction('coach', 'boxing');
window.__swr.playMixamoAction('coach', 'body_block');
```

Animations cross-fade over approximately 0.18 seconds.

## Important optimization

The supplied FBX files are approximately 54–55 MB each. Do not ship all of them unchanged to Android: that would cause very long downloads and high memory use. Before final production, convert/clean them in Blender, remove duplicate mesh data from motion-only FBX clips, bake compatible skeleton animation, and export a single optimized GLB with embedded clips (or compressed animation files). The current manifest is a staging configuration, not confirmation that the binary assets have been hosted or that the character has been tested in-game.

## Current limitation

The code and manifest are committed, but the FBX binaries still need to be added to the repository at the paths above. The uploaded chat attachments are not automatically published to Render.
