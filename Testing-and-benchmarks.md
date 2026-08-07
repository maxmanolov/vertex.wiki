# Testing and benchmarks

## Automated tests

Run the full build and test suite:

```text
./gradlew clean build test
```

The tests create synthetic Minecraft classes with ASM. They patch, load, and run those classes in an isolated class loader. The suite checks hook delivery, original-body preservation, configuration gates, and transformer safety.

## Client tests

The project also tests patches against the official Minecraft 1.7.10 client. The test harness can join a local world, create chunk-update load, show the HUD, test the configuration buttons, and capture frames.

Example:

```text
java -Dvertex.test.autoJoin=WORLDNAME -Dvertex.test.churn=8 ...
```

Use these tests only with a separate test game directory.

## Manual checks

Renderer changes require a visual test. Fly through a world, cross water, change blocks at section boundaries, leave the world, and join it again. Check for holes, stale sections, flicker, and lighting seams.

The manual checklist is in [`TESTING.md`](https://github.com/maxmanolov/vertex/blob/main/TESTING.md).

## Published results

The Vertex 0.3.0 release-candidate measurements used the official Minecraft 1.7.10 client, an Apple M3, and Zulu JDK 8.

| Measurement | Result |
|---|---|
| Steady-state frame time, 50th percentile, multi-core off | 16.7 ms |
| Steady-state frame time, 99th percentile, multi-core off | 23.2 ms |
| Stress frame time, 50th percentile, multi-core on | 13.2 to 15.2 ms |
| Stress frame time, 99th percentile, multi-core on | 19.7 to 20.2 ms |
| Worker throughput during world-load stress | 5,000 to 17,700 sections per minute |
| Steady-state used heap | 124 MB |

World save and load operations can cause larger frame-time values. These operations are part of vanilla Minecraft.

## Benchmark decisions

- Fast Render stays excluded. The measured gain is below the project threshold.
- Fast Math stays excluded. The smaller table was slower and less accurate.
- Connected textures stay excluded. They add render work and have no performance benefit in this renderer.

See [`BENCHMARKS.md`](https://github.com/maxmanolov/vertex/blob/main/BENCHMARKS.md) and the [`docs/benchmarks`](https://github.com/maxmanolov/vertex/tree/main/docs/benchmarks) directory for methods, limits, and detailed results.
