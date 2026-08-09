# Troubleshooting

## The installer cannot find Minecraft 1.7.10

Start vanilla Minecraft 1.7.10 one time from the official launcher. Confirm that the game directory contains these files:

```text
versions/1.7.10/1.7.10.jar
versions/1.7.10/1.7.10.json
```

Run the installer again. Use `--mcdir` if you use a different game directory.

## The Vertex profile is not visible

Close and open the Minecraft launcher after installation. Confirm that `versions/1.7.10-Vertex` exists in the game directory.

## Vertex has no effect

Confirm that you selected the `1.7.10-Vertex` profile. Vertex supports the vanilla Minecraft 1.7.10 client only. It does not patch Forge, a deobfuscated client, or another Minecraft version.

## A configuration change has no effect

1. Confirm that you edit `vertex.properties` in the active game directory.
2. Use only `true` or `false` for declared keys.
3. Wait approximately one second for a normal option.
4. Restart the game after a change to `multicore` or `renderer`.

Vertex uses the declared default for an invalid value.

## Chunk rendering has a problem

Set this value, and then restart the game:

```properties
renderer=legacy
```

If the problem stops, keep the log and report the result. This information helps isolate the arena renderer path. If the problem continues, also test with this value:

```properties
multicore=false
```

## A resource-pack feature has a problem

Reload the resource pack. Then test with the default pack and with one affected pack. Report both results. Connected-texture rendering is excluded from the current release.

## Collect diagnostics

Set this value:

```properties
diagnostics=true
```

Reproduce the problem for at least one minute. Then attach the relevant game log to the issue. Remove account names, server addresses, and other private data before you attach a log.

## Report a defect

Include this information:

- Vertex version
- Operating system
- Java version
- Minecraft launcher type
- Exact steps to reproduce the problem
- Expected result
- Actual result
- Relevant log section
- Resource-pack name, if applicable
- Result with `renderer=legacy`, if the defect affects chunk rendering
- Result with `multicore=false`, if the defect affects chunk rendering

[Open a Vertex issue](https://github.com/maxmanolov/vertex/issues/new)
