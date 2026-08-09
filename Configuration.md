# Configuration

Vertex creates `vertex.properties` in the game directory. Most changes apply in the game within approximately one second. This page tracks the `main` branch.

Use `true` to enable a feature. Use `false` to disable a feature or a render pass. The `multicore` and `renderer` options require a restart.

## Options

| Key | Default | Function |
|---|---:|---|
| `sky` | `true` | Render the sky, stars, sun, and moon. |
| `clouds` | `true` | Render clouds. |
| `weather` | `true` | Render rain and snow, and create rain splash particles. |
| `voidParticles` | `true` | Create void fog depth particles. |
| `textureAnimations` | `true` | Animate water, lava, fire, and portal textures. |
| `fog` | `true` | Render distance fog. Lava, water, and blindness fog stay active. |
| `interactiveRenderPriority` | `true` | Rebuild a nearby edited section before normal queued sections. |
| `dynamicLights` | `true` | Add light from held light sources. |
| `customColors` | `true` | Use resource-pack grass and foliage color maps. |
| `betterGrass` | `false` | Use the grass top texture on connected grass sides. |
| `naturalTextures` | `true` | Use mirror variants from `natural.properties`. |
| `randomEntities` | `true` | Use numbered resource-pack textures for mobs. |
| `customSky` | `true` | Render custom resource-pack sky layers. |
| `connectedTextures` | `true` | Enable connected-texture rules. The current release excludes connected-texture rendering. |
| `multicore` | `true` | Build chunk geometry on worker threads. Restart the game after a change. |
| `renderer` | `arena` | Select the terrain renderer: `arena` (shared per-region buffers with batched submission), `vbo` (per-section vertex buffers), `displaylist` (managed pipeline with vanilla visuals), or `legacy` (the vanilla path). Restart the game after a change. |
| `fullbright` | `false` | Render at full brightness and skip light-triggered chunk rebuilds. A Video Settings button also controls this. |
| `freelook` | `true` | Hold the Freelook key to orbit the camera without turning the character. Bind the key in the Controls screen. The default key is Left Alt. |
| `toggleSprint` | `false` | Tap the sprint key to toggle continuous sprinting instead of holding it. |
| `chatBackground` | `true` | Draw the background behind chat lines. |
| `scoreboardBackground` | `true` | Draw the scoreboard sidebar background. |
| `diagnostics` | `false` | Write an activity summary to the log once per minute. |

## Example

```properties
clouds=false
weather=false
voidParticles=false
betterGrass=true
diagnostics=true
```

## In-game controls

Open **Multiplayer Settings**, and then open **Chat Settings**. Use the Vertex buttons to change the chat background and the scoreboard background.

Open **Video Settings** to use the Fullbright button.

Open **Controls** to rebind the Freelook key. The entry appears under Miscellaneous.

## Invalid values

Vertex uses the declared default when a value is missing or invalid. An unknown key does not enable a feature. Vertex keeps unknown keys when it rewrites the file.

## Command-line overrides

Use `-Dvertex.multicore=false` to disable multi-core chunk building for one start. Use `-Dvertex.multicore=true` to enable it for one start.

Use `-Dvertex.renderer=legacy` (or `vbo`, `displaylist`, `arena`) to select the terrain renderer for one start. A command-line override takes priority over the configuration file.
