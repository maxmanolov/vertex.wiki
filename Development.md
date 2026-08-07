# Development

## Requirements

- Git
- JDK 8 or a later JDK
- A local clone of the repository

## Build

```text
git clone https://github.com/maxmanolov/vertex.git
cd vertex
./gradlew clean build
```

The build creates `build/libs/vertex-<version>.jar`. The jar is the mod library and the installer.

## Test

```text
./gradlew test
```

Run tests before you submit a change. Add a regression test when a change fixes a defect. Add measured results when a change makes a performance claim.

## Source layout

| Path | Content |
|---|---|
| `src/main/java/vertex/transform` | Bytecode patch implementations |
| `src/main/java/vertex/hooks` | Runtime feature logic |
| `src/main/java/vertex/multicore` | Chunk-build queues and workers |
| `src/main/java/vertex/installer` | Launcher profile installer |
| `src/test` | Unit and regression tests |
| `docs` | Architecture, roadmap, questions, and benchmark details |

## Supported target

Vertex targets the obfuscated vanilla Minecraft 1.7.10 client. A deobfuscated development environment, another Minecraft version, or Forge does not match the target class names. Vertex leaves unmatched classes unchanged.

## Patch rules

- Keep injected bytecode small.
- Put feature logic in plain Java hooks.
- Preserve the original method body when a feature is on.
- Return the original class bytes when a transformer fails.
- Disable a hook safely when runtime setup fails.
- Document each obfuscated mapping.
- Do not request stack-map frame computation for Minecraft 1.7.10 classes.

## Contribution policy

Use only permitted clean-room sources. See [[Architecture]] for the compatibility policy.

Open an issue for a reproducible defect or a design proposal. Include tests, measurements, or manual verification with a pull request.

- [Open issues](https://github.com/maxmanolov/vertex/issues)
- [Open pull requests](https://github.com/maxmanolov/vertex/pulls)
- [Roadmap](https://github.com/maxmanolov/vertex/blob/main/docs/ROADMAP.md)
