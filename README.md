# This-You-Model

A Minecraft mod focused on implementing custom player models, leveraging glTF model loading and a custom networking library for state synchronization.

## Features

- **Custom Player Models**: Support for loading and applying complex models to players using the glTF format.
- **Animation State Engine**: A robust `PlayerState` system that detects player actions (walking, sneaking, sprinting, swimming, riding, etc.) and maps them to specific animation names.
- **Custom Networking (BadPackets)**: An integrated lightweight networking library for efficient Client-to-Server (C2S) and Server-to-Client (S2C) packet communication.
- **glTF Integration**: Built-in support for glTF 2.0 structures, including accessors, sparse data, and animation channels.

## Usage

### Commands
The mod provides a `/tym` command for administrators (permission level 2) to manage player models in real-time.

| Command | Description |
| :--- | :--- |
| `/tym reload` | Reloads model files from disk and syncs with all players. |
| `/tym player <player> set_model <model>` | Sets a specific custom model for a target player. |
| `/tym set_model <model>` | Sets the custom model for the executing player. |
| `/tym player <player> open_model <true\|false>` | Toggles whether a specific player's custom model is visible. |
| `/tym open_model <true\|false>` | Toggles the visibility of the executing player's custom model. |

## Developer API

### Player State Detection
Developers can register custom animation states by hooking into `PlayerState`:

```java
PlayerState.registerIs("my_custom_state", (player, state) -> {
    return player.isEating(); // Example condition
});
```

### Networking (BadPackets)
The mod includes a `badpackets` library to simplify packet registration:

- **C2S**: Register a receiver via `C2SPacketReceiver.register(resourceLocation, receiver)`.
- **S2C**: Register a receiver via `S2CPacketReceiver.register(resourceLocation, receiver)`.
- **Packet Sending**: Use `PacketSender.c2s()` or `PacketSender.s2c(player)` to dispatch data.

## Technical Implementation

- **Model Loading**: Uses a custom implementation of glTF structures to handle vertex data, animations, and skeletal transformations.
- **Matrix Math**: Includes a `Matrix4fAPI` to interface with Mojang's `Matrix4f` for model rendering.
- **State Logic**: Uses a priority-based system (`getAnimName()`) to determine which animation should be playing based on the current `PlayerState`.
