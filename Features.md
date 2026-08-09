# Features

Vertex focuses on frame pacing, chunk updates, and optional visual features for the vanilla Minecraft 1.7.10 client. This page tracks the `main` branch.

## Performance features

- **Arena terrain renderer:** Chunk sections share per-region vertex buffers, and each frame draws them in a small number of batched submissions instead of one draw per section. This renderer is the default. At render distance 16 it reduced submission time from 8.26 ms to 0.30 ms per frame in our measurements. The `renderer` option selects `vbo`, `displaylist`, or `legacy` as alternatives; a failure falls back to the vanilla path automatically.
- **Multi-core chunk building:** Worker threads build chunk geometry. This feature is on by default since Vertex 0.3.2.
- **Interactive render priority:** A nearby block edit moves its chunk section ahead of the normal update queue. Vertex processes a maximum of four promoted sections in one frame.
- **Render-pass controls:** You can disable the sky, clouds, weather, void particles, texture animations, and distance fog.
- **Dynamic lights:** Held light sources illuminate nearby blocks for all players.
- **Diagnostics:** Optional counters report activity and frame-time data once per minute.

## Resource-pack features

- Custom grass and foliage color maps
- Custom sky layers
- Stable, numbered entity texture variants
- Natural texture mirror variants
- Better grass side textures

## Gameplay features

- **Fullbright:** Full-brightness rendering that also skips light-triggered chunk rebuilds. A Video Settings button controls it.
- **Freelook:** Hold a key (default Left Alt, rebindable in Controls) to orbit the camera while the character keeps its heading, movement direction, and aim. Release to snap back.
- **Toggle sprint:** Tap the sprint key once to keep sprinting. Every vanilla sprint rule stays in charge.

## Interface features

- Chat background control
- Scoreboard background control
- Buttons for both controls in Chat Settings

## Current limits

- Vertex supports the obfuscated vanilla Minecraft 1.7.10 client only.
- Vertex does not support Forge.
- Dynamic lights support held items. They do not support dropped items or burning entities.
- Natural textures support mirror variants. They do not support 90-degree or 270-degree rotation.
- Better grass is available and is off by default. Better snow is not available.
- Connected-texture rendering is excluded from the current release.
- The custom-sky 3-by-2 face layout still needs a final visual check.

For the complete status matrix, see [`FEATURES.md`](https://github.com/maxmanolov/vertex/blob/main/FEATURES.md). For release limits, see [`KNOWN-LIMITATIONS.md`](https://github.com/maxmanolov/vertex/blob/main/KNOWN-LIMITATIONS.md).
