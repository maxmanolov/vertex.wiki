# Installation

## Requirements

- Minecraft Java Edition 1.7.10
- The official Minecraft launcher
- Java 8 or a later Java version
- A Vertex release jar

Vertex does not require Forge.

## Install Vertex

1. Start vanilla Minecraft 1.7.10 one time from the official launcher.
2. Close the game.
3. Download the latest `vertex-<version>.jar` file from the [releases page](https://github.com/maxmanolov/vertex/releases/latest).
4. Open a terminal in the download directory.
5. Run this command:

   ```text
   java -jar vertex-<version>.jar install
   ```

6. Open the Minecraft launcher.
7. Select the `1.7.10-Vertex` profile.
8. Start the game.

Vertex creates `vertex.properties` in the game directory after the first start.

## Use a different game directory

Use `--mcdir` when the game files are not in the default directory:

```text
java -jar vertex-<version>.jar install --mcdir /path/to/.minecraft
```

## Update Vertex

Download the new release jar and run the install command again. The installer updates the `1.7.10-Vertex` profile and installs the new library version.

## Remove Vertex

Delete the `versions/1.7.10-Vertex` directory from the game directory. You can also delete old Vertex files from `libraries/vertex/vertex`.

## Build from source

Use the Gradle wrapper:

```text
./gradlew clean build
```

The jar is in `build/libs`.

See [[Troubleshooting]] if the profile does not start.
