# EasyWhitelist

<!-- site-link -->
This wiki is also on the [wiki site](https://nikitacartes.github.io/NikitaCartesWiki/EasyWhitelist/) with a Russian translation.
<!-- /site-link -->

Changes the whitelist, the ban list and the operator list from UUID-based to name-based, so that these lists work on offline-mode servers. Server-side only.

On Fabric, the mod requires [Fabric API](https://modrinth.com/mod/fabric-api).

## Name-based lists

The server finds a player in `whitelist.json`, `banned-players.json` and `ops.json` by the player name, not by the UUID:

- The name comparison is case-sensitive. `Steve` and `steve` are two different players
- A player who changes their name does not match the old entry any more
- Each entry must still contain a `uuid` and a `name`. The `uuid` must have the correct format, but any value is accepted
- IP bans do not change.

Example entry:

```json
{
  "uuid": "01234567-89ab-def0-1234-56789abcdef0",
  "name": "NikitaCartes"
}
```

## Commands

Each command takes one name and stores the name exactly as typed. When the player is online, the entry gets the UUID of that player. Otherwise the entry gets the offline-mode UUID of the name.

| Command                        | Permission                                    | Operator level | Description                                       |
|--------------------------------|-----------------------------------------------|----------------|---------------------------------------------------|
| `/easywhitelist add <name>`    | `easywhitelist.commands.easywhitelist.add`    | 3              | Adds the name to the whitelist.                   |
| `/easywhitelist remove <name>` | `easywhitelist.commands.easywhitelist.remove` | 3              | Removes the name from the whitelist.              |
| `/easyban <name> [<reason>]`   | `easywhitelist.commands.easyban`              | 3              | Bans the name and kicks the player when online.   |
| `/easypardon <name>`           | `easywhitelist.commands.easypardon`           | 3              | Removes the name from the ban list.               |
| `/easyop <name>`               | `easywhitelist.commands.easyop`               | 4              | Adds the name to the operator list.               |
| `/easydeop <name>`             | `easywhitelist.commands.easydeop`             | 4              | Removes the name from the operator list.          |

The `/easywhitelist` command also needs `easywhitelist.commands.easywhitelist.root` (operator level 3).

The vanilla commands `/whitelist`, `/ban`, `/pardon`, `/op` and `/deop` still work.

## Permissions

Permissions work on Fabric only:

- Fabric 26.4 reads permissions through Fabric API
- Older Fabric versions read permissions through `fabric-permissions-api` when it is installed
- Without a permission mod, and on NeoForge and Forge, the operator level from the table applies.

## Settings

None.

## Supported versions

- Fabric: 1.20, 1.20.1, 1.20.2, 1.20.3, 1.20.4, 1.20.5, 1.20.6, 1.21, 1.21.1 - 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.2, 26.3, 26.4
- NeoForge: 1.21.1 - 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.2, 26.3, 26.4
- Forge: 1.20.1

## Links

- [GitHub](https://github.com/NikitaCartes/EasyWhitelist)
- [Modrinth](https://modrinth.com/mod/easywhitelist)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/easywhitelist)
- [Discord](https://discord.gg/UY4nhvUzaK)

## Changelog

The changelog is on a separate page: [Changelog](Changelog).
