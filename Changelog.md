# EasyWhitelist changelog

[EasyWhitelist](Home)

## [1.2.2] - 2026-12-17

### Added

- Forge 1.20.1 support. Forge uses operator levels, not permissions.

## [1.2.1] - 2026-12-11

### Added

- Minecraft 26.4 support.

### Changed

- On Fabric 26.4, permissions are read through Fabric API instead of `fabric-permissions-api`. The permission names did not change.

## [1.2.0] - 2026-11-15

### Added

- NeoForge support for Minecraft 1.21.1 - 26.3.
- Builds of the current version for Fabric 1.20 - 1.21.10.

## [1.1.4] - 2026-03-31

### Added

- Minecraft 26.1 - 26.3 support.

## [1.1.3] - 2025-12-27

### Changed

- The commands use the real UUID of a player who is online.

### Fixed

- `/easyban` now kicks a banned player who is online.

## [1.1.2] - 2025-12-12

### Added

- Minecraft 1.21.11 support.

## [1.1.1] - 2025-10-03

### Added

- Minecraft 1.21.9 and 1.21.10 support.

## [1.1.0] - 2025-06-17

### Added

- Minecraft 1.21.6 - 1.21.8 support.

### Changed

- Without `fabric-permissions-api`, the commands check the operator level.

### Removed

- The mod file no longer includes `fabric-permissions-api` or the Fabric API modules. Install Fabric API separately.

## [1.0.1] - 2022-06-07

### Added

- Minecraft 1.19 - 1.19.4 support, and 1.20 - 1.21.5 support (2023-06-04).

### Removed

- The Fabric API dependency. The mod file includes the Fabric API modules that it uses.

## [1.0.0] - 2021-12-30

### Added

- Permissions for all commands.
- Minecraft 1.18.2 support.

## [0.2.0] - 2021-10-24

### Added

- The commands `/easywhitelist remove`, `/easyban`, `/easypardon`, `/easyop` and `/easydeop`.
- Minecraft 1.18 and 1.18.1 support (2021-11-30).

## [0.1.0] - 2021-10-23

### Added

- First release for Fabric 1.17.1, with name-based lists and the command `/easywhitelist add`.
