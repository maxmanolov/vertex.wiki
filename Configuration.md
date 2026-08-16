# Configuration

Vertex creates `vertex.properties` in the game directory. Most changes apply in the game within approximately one second. This page tracks the `main` branch.

Use `true` to enable a feature. Use `false` to disable a feature or a render pass. The `multicore`, `renderer`, `fastMath`, and `antialiasing` options require a restart.

Almost every option also has a button on the six-page Video Settings menu (Video, Details, Animations, Quality, Performance, Other). The menu and the file write the same configuration.

## Render passes and details

| Key | Default | Function |
|---|---:|---|
| `sky` | `true` | Render the sky pass. |
| `sunMoon` | `true` | Draw the sun and the moon. |
| `stars` | `true` | Draw the night stars. |
| `clouds` | `true` | Render clouds. |
| `cloudHeight` | `0` | Lift clouds above their normal height: `0`, `25`, `50`, `75`, or `100` percent. |
| `weather` | `true` | Render rain and snow. |
| `fog` | `true` | Render distance fog. Lava, water, and blindness fog stay active. |
| `fogStart` | `default` | Start the fog band at a fraction of its end: `default`, `0.2`, `0.4`, `0.6`, or `0.8`. |
| `depthFog` | `true` | Darken the fog color near bedrock depths. |
| `voidParticles` | `true` | Create void fog depth particles. |

## Animations and particles

| Key | Default | Function |
|---|---:|---|
| `textureAnimations` | `true` | Master switch for every texture animation. |
| `terrainAnimated` | `true` | Animate terrain textures. |
| `itemsAnimated` | `true` | Animate the compass needle and the clock dial. |
| `animWater` | `true` | Animate the water textures. |
| `animLava` | `true` | Animate the lava textures. |
| `animFire` | `true` | Animate the fire textures. |
| `animPortal` | `true` | Animate the nether portal texture. |
| `particleExplosions` | `true` | Create explosion particles. |
| `particleSmoke` | `true` | Create smoke particles. |
| `particlePortal` | `true` | Create portal ambience particles. |
| `particleFlame` | `true` | Create torch and spawner flame particles. |
| `particleWater` | `true` | Create water splash and bubble particles. |
| `particleDripping` | `true` | Create dripping water and lava particles. |
| `particlePotion` | `true` | Create potion and spell particles. |
| `particleRainSplash` | `true` | Create rain splash particles. Also requires `weather`. |

Damage, critical-hit, block-breaking, and item-pickup particles always appear.

## Graphics details

| Key | Default | Function |
|---|---:|---|
| `trees` | `default` | Leaf rendering: `default` follows Graphics, `fast` forces opaque, `fancy` forces transparent. |
| `droppedItems` | `default` | Dropped items: `default` follows Graphics, `fast` forces flat, `fancy` forces 3D. |
| `grass` | `default` | Grass sides: `default` follows Graphics, `fast` forces plain, `fancy` forces the biome-tinted overlay. |
| `aoLevel` | `100` | Smooth lighting corner darkening: `0`, `50`, or `100` percent. |
| `dynamicFov` | `true` | Widen the field of view during sprinting and speed effects. |
| `mipmapType` | `nearest` | Terrain texture minification: `nearest` or `linear`. |
| `antialiasing` | `0` | Multisampled rendering: `0`, `2`, `4`, or `8` samples. Restart the game after a change. |
| `swampColors` | `true` | Use the swamp's special grass and foliage tint. |
| `smoothBiomes` | `true` | Blend grass, foliage, and water colors across biome borders. Off uses one lookup per block. |
| `clearWater` | `false` | Scale the water texture alpha to 40% so water is noticeably see-through. Applies live. |
| `fullscreenMode` | `default` | Fullscreen resolution: `default` follows the desktop, or a `WxH` from the available modes. Applies on the next fullscreen switch. |

## Resource-pack features

| Key | Default | Function |
|---|---:|---|
| `customColors` | `true` | Use resource-pack grass and foliage color maps. |
| `betterGrass` | `false` | Use the grass top texture on connected grass sides. |
| `betterSnow` | `false` | Draw a snow layer under fences, walls, and plants next to snow. |
| `naturalTextures` | `true` | Use mirror variants from `natural.properties`. |
| `randomEntities` | `true` | Use numbered resource-pack textures for mobs. |
| `customSky` | `true` | Render custom resource-pack sky layers. |
| `connectedTextures` | `true` | Apply connected-texture rules from `mcpatcher/ctm`. |
| `customFonts` | `true` | Load HD fonts from packs' `mcpatcher/font` path when present (both vanilla fonts; glyph widths derive from the pack image). |

## Performance and pipeline

| Key | Default | Function |
|---|---:|---|
| `multicore` | `true` | Build chunk geometry on worker threads. Restart the game after a change. |
| `renderer` | `arena` | Select the terrain renderer: `arena` (shared per-region buffers with batched submission), `vbo` (per-section vertex buffers), `displaylist` (managed pipeline with vanilla visuals), or `legacy` (the vanilla path). Restart the game after a change. |
| `chunkUpdates` | `4` | Apply this many finished chunk builds per frame: `1` to `5`. |
| `dynamicUpdates` | `false` | Triple the chunk update budget while the player stands still. |
| `smoothFps` | `false` | Drain the GPU driver queue every frame to even out frame times. |
| `fastMath` | `false` | Use a small cache-resident trigonometry table. Restart the game after a change. |
| `interactiveRenderPriority` | `true` | Rebuild a nearby edited section before normal queued sections. |

## Interface and world extras

| Key | Default | Function |
|---|---:|---|
| `fullbright` | `false` | Render at full brightness and skip light-triggered chunk rebuilds. |
| `dynamicLights` | `true` | Add light from held light sources. |
| `freelook` | `true` | Hold the Freelook key to orbit the camera without turning the character. Bind the key in the Controls screen. The default key is Left Alt. |
| `toggleSprint` | `false` | Tap the sprint key to toggle continuous sprinting instead of holding it. |
| `showFps` | `false` | Draw an FPS counter in the top-left corner. |
| `lagometer` | `false` | Draw a frame-time graph under the FPS counter. |
| `debugProfiler` | `true` | Collect and show the F3+Shift profiler chart. |
| `autosave` | `45` | Save the world every `45`, `180`, or `1800` seconds in singleplayer. |
| `timeOverride` | `default` | Show the sky at `day` or `night` regardless of world time. Gameplay time does not change. |
| `chatBackground` | `true` | Draw the background behind chat lines. |
| `scoreboardBackground` | `true` | Draw the scoreboard sidebar background. |
| `diagnostics` | `false` | Write an activity summary to the log once per minute. |

## Example

```properties
clouds=false
weather=false
voidParticles=false
betterGrass=true
showFps=true
diagnostics=true
```

## In-game controls

Open **Video Settings** for the six-page menu. Every option above except `freelook`, `toggleSprint`, `chatBackground`, `scoreboardBackground`, `interactiveRenderPriority`, and `diagnostics` has a button there. Buttons that appear dark have no function in Minecraft 1.7.10 or are tracked as future work.

Open **Multiplayer Settings**, and then open **Chat Settings**. Use the Vertex buttons to change the chat background and the scoreboard background.

Open **Controls** to rebind the Freelook key. The entry appears under Miscellaneous.

## Invalid values

Vertex uses the declared default when a value is missing or invalid. An unknown key does not enable a feature. Vertex keeps unknown keys when it rewrites the file.

## Command-line overrides

Use `-Dvertex.multicore=false` to disable multi-core chunk building for one start. Use `-Dvertex.multicore=true` to enable it for one start.

Use `-Dvertex.renderer=legacy` (or `vbo`, `displaylist`, `arena`) to select the terrain renderer for one start. A command-line override takes priority over the configuration file.
