# Architecture

Vertex uses LaunchWrapper to patch selected Minecraft classes when they load. It does not change the Minecraft jar on disk.

## Load path

```text
1.7.10-Vertex launcher profile
  -> net.minecraft.launchwrapper.Launch
  -> vertex.VertexTweaker
  -> vertex.transform.VertexTransformer
  -> per-class bytecode patches
  -> vertex.hooks runtime logic
```

`VertexTransformer` selects patches by the obfuscated Minecraft 1.7.10 class name. The runtime hooks contain the feature logic. The hooks do not contain OpenGL rendering code unless a feature requires a narrow rendering operation.

## Main components

| Component | Function |
|---|---|
| `vertex.VertexTweaker` | Register the transformer and start the vanilla client. |
| `vertex.transform.VertexTransformer` | Select and apply each class patch. |
| `vertex.transform.WorldRendererPatch` | Add chunk-section state and interface bridges. |
| `vertex.transform.RenderGlobalPatch` | Add block-update and renderer-update hooks. |
| `vertex.transform.SkipMethodPatch` | Add configuration checks to render passes. |
| `vertex.hooks.*` | Provide runtime feature logic and failure control. |
| `vertex.Mappings` | Define Minecraft 1.7.10 obfuscated names. |
| `vertex.installer.VertexInstaller` | Create the launcher profile and install the library jar. |

## Class-loader boundary

LaunchWrapper loads Vertex classes and Minecraft classes with different class loaders. Hooks resolve Minecraft members from live objects. They do not load an obfuscated class by name. Shared interfaces under `vertex.api` provide a controlled bridge across the boundary.

## Failure control

- The transformer returns the original class bytes if a patch fails.
- A runtime hook disables itself after its first failure.
- A failed configuration read restores declared defaults.
- Each failure writes one log message.

This policy keeps the game session active when a feature cannot start.

## Multi-core pipeline

Worker threads tessellate chunk geometry with per-build tessellators. The client thread compiles completed geometry into OpenGL display lists. Position stamps reject stale results after a renderer moves. A generation value rejects work from an old world or renderer grid.

## Compatibility policy

Vertex contains original code. Development uses vanilla Minecraft 1.7.10 behavior, MCP mappings, LaunchWrapper documentation, public format documentation, profiling, and original design work. Do not use decompiled code from closed-source mods or code that derives from that material.

For more detail, see [`docs/ARCHITECTURE.md`](https://github.com/maxmanolov/vertex/blob/main/docs/ARCHITECTURE.md).
