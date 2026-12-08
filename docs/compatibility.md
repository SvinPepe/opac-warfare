# Compatibility Policy

This project publishes dedicated distribution jars for supported loaders and Minecraft versions:

- `forge/versions/1.20.1/build/libs/opac-warfare-1.20.1-forge.jar`
- `fabric/versions/1.20.1/build/libs/opac-warfare-1.20.1-fabric.jar`
- `neoforge/versions/1.21.1/build/libs/opac-warfare-1.21.1-neoforge.jar`
- `fabric/versions/1.21.1/build/libs/opac-warfare-1.21.1-fabric.jar`
- `neoforge/versions/26.1/build/libs/opac-warfare-26.1-neoforge.jar`
- `fabric/versions/26.3/build/libs/opac-warfare-26.3-fabric.jar`

## Compatibility Matrix

| Minecraft Version | Mod Loader | Loader Version | Java Version | OPaC Compatibility | Status |
| --- | --- | --- | --- | --- | --- |
| **1.20.1** | **Forge** | `47.3.0`+ | Java 17 | `forge-1.20.1-0.21.3`+ | **Supported** |
| **1.20.1** | **Fabric** | `0.16.14`+ | Java 17 | `fabric-1.20.1-0.21.3`+ | **Supported** |
| **1.21.1** | **NeoForge** | `21.1.232`+ | Java 21 | `neoforge-1.21.1-0.27.5`+ | **Supported** |
| **1.21.1** | **Fabric** | `0.16.14`+ | Java 21 | `fabric-1.21.1-0.27.5`+ | **Supported** |
| **26.1** | **NeoForge** | `26.1.2.112`+ | Java 25 | `neoforge-26.3-0.31.6`+ | **Supported** |
| **26.3** | **Fabric** | `0.20.1`+ | Java 25 | `fabric-26.3-0.34.1`+ | **Beta** |

The Fabric 26.3 build also requires Fabric API and Forge Config API Port for Minecraft 26.3.

### Optional Integrations

- **Xaero's Minimap**: Supported on client for temporary fair-play war waypoints.
- **Xaero's World Map**: Supported on client for waypoints and right-click "Start war here" context menu action.
- **OPaC: Better Protection**: Supported companion mod (Create, CBC, explosions, `/claimrules`). Integrates via `WarfareBridge`.
- **OPaC: Combat Log**: Supported companion mod ([GitHub](https://github.com/SvinPepe/opac-combat-log) | [Modrinth](https://modrinth.com/mod/opac-combat-log) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims-combat-log)). Prevents combat logging and blocks fleeing into safe claims/territories during battles.

## Multi-Loader and Multi-Version Architecture

- **Stonecutter (`0.9.8`)**: Preprocesses and maintains sources for `1.20.1`, `1.21.1`, `26.1`, and `26.3`.
- **Architectury Loom (`1.17.493`)**: Builds Forge and Fabric jars with automated remapping and compile-time mod dependency injection.
- **Platform Abstractions**: The `common` module interacts with platform-specific subsystems (permissions, packet networking, mod checks, config directories) through `IPlatformHelper`, `IPermissionHelper`, and `INetworkHelper`.

## Companion Mod Integrations

### Better Protection

Starting in Warfare 2.0, claim protection rules and mechanics (Create contraption assembly, drills, saws, CBC/Clockwork cannon projectile impacts, explosion protection, and `/claimrules`) have been extracted into the companion mod:
👉 **[Open Parties and Claims: Better Protection](https://github.com/SvinPepe/opac-better-protection)**

`opac-warfare` and `opac-better-protection` integrate dynamically through `dev.customclaims.api.war.WarfareBridgeHolder`. Neither mod has a hard runtime dependency on the other:
- If both mods are installed, `opac-better-protection` automatically allows block damage and contraption interaction in contested war chunks while preserving claim protection elsewhere.
- If only `opac-warfare` is installed, warfare runs without custom protection overrides.

### Combat Log

For high-stakes PvP and siege battles without combat logging or escaping into safezones, install:
👉 **[Open Parties and Claims: Combat Log](https://github.com/SvinPepe/opac-combat-log)** ([Modrinth](https://modrinth.com/mod/opac-combat-log) | [CurseForge](https://www.curseforge.com/minecraft/mc-mods/open-parties-and-claims-combat-log))

- **Anti-Safezone Fleeing**: Blocks tagged players from fleeing into safe territories, peaceful claims, or non-PvP zones mid-fight.
- **Combat Tagging**: Tags players engaged in combat during territorial wars and active sieges.
- **Anti-Combat Logging**: Penalizes unauthorized player disconnects in hostile chunks, preventing evasion of siege deaths and war life loss.
