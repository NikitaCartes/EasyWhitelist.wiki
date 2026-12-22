---
source: a3dfe2257c408feeba7a8088a455ffdade85224d
---

# EasyWhitelist

Переводит белый список, бан-лист и список операторов с UUID на имена, чтобы эти списки работали на серверах в offline-режиме. Только для сервера.

На Fabric моду требуется [Fabric API](https://modrinth.com/mod/fabric-api).

## Списки по именам

Сервер ищет игрока в `whitelist.json`, `banned-players.json` и `ops.json` по имени игрока, а не по UUID:

- Сравнение имён учитывает регистр. `Steve` и `steve` — два разных игрока
- Если игрок сменил имя, старая запись на него больше не действует
- В каждой записи по-прежнему должны быть `uuid` и `name`. `uuid` должен быть правильного формата, но подходит любое значение
- Блокировки по IP работают как прежде.

Пример записи:

```json
{
  "uuid": "01234567-89ab-def0-1234-56789abcdef0",
  "name": "NikitaCartes"
}
```

## Команды

Каждая команда принимает одно имя и сохраняет его точно так, как введено. Если игрок онлайн, запись получает UUID этого игрока. Иначе запись получает offline-UUID имени.

| Команда                        | Право                                         | Уровень оператора | Описание                                            |
|--------------------------------|-----------------------------------------------|-------------------|-----------------------------------------------------|
| `/easywhitelist add <name>`    | `easywhitelist.commands.easywhitelist.add`    | 3                 | Добавляет имя в белый список.                       |
| `/easywhitelist remove <name>` | `easywhitelist.commands.easywhitelist.remove` | 3                 | Удаляет имя из белого списка.                       |
| `/easyban <name> [<reason>]`   | `easywhitelist.commands.easyban`              | 3                 | Банит имя и кикает игрока, если он онлайн.        |
| `/easypardon <name>`           | `easywhitelist.commands.easypardon`           | 3                 | Удаляет имя из бан-листа.                           |
| `/easyop <name>`               | `easywhitelist.commands.easyop`               | 4                 | Добавляет имя в список операторов.                  |
| `/easydeop <name>`             | `easywhitelist.commands.easydeop`             | 4                 | Удаляет имя из списка операторов.                   |

Команде `/easywhitelist` также нужно право `easywhitelist.commands.easywhitelist.root` (уровень оператора 3).

Ванильные команды `/whitelist`, `/ban`, `/pardon`, `/op` и `/deop` продолжают работать.

## Права

Права работают только на Fabric:

- Fabric 26.4 читает права через Fabric API
- Более старые версии Fabric читают права через `fabric-permissions-api`, если он установлен
- Если мода прав нет, а также на NeoForge и Forge действует уровень оператора из таблицы.

## Настройки

Нет.

## Поддерживаемые версии

- Fabric: 1.20, 1.20.1, 1.20.2, 1.20.3, 1.20.4, 1.20.5, 1.20.6, 1.21, 1.21.1 - 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.2, 26.3, 26.4
- NeoForge: 1.21.1 - 1.21.8, 1.21.9, 1.21.10, 1.21.11, 26.1, 26.2, 26.3, 26.4
- Forge: 1.20.1

## Ссылки

- [GitHub](https://github.com/NikitaCartes/EasyWhitelist)
- [Modrinth](https://modrinth.com/mod/easywhitelist)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/easywhitelist)
- [Discord](https://discord.gg/UY4nhvUzaK)

## Список изменений

Все изменения перечислены на отдельной странице: [Список изменений](Changelog).
