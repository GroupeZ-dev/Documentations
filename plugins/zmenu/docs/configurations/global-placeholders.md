---
title: Global Placeholders
description: Define values that can be used across all inventories
---

# Global Placeholders

Global placeholders let you define values in one place and use them in all your menus: server name, IP, links, prices...

## Configuration File

Global placeholders are defined in `plugins/zMenu/global-placeholders.yml`, one value per top-level key:

```yaml
# Version of this file. Do not change it.
config-version: 1

server-name: "My Awesome Server"
server-ip: "play.myserver.com"
discord: "discord.gg/myserver"
website: "https://myserver.com"
```

Keep `config-version` as it is: zMenu uses it to update the file.

## Using Global Placeholders

There are two ways to read a global placeholder.

**In menu files**, write `%<key>%`. The value is written into the file when the menu is loaded, so it works in every key of the menu:

```yaml
items:
  server-info:
    slot: 4
    item:
      material: BOOK
      name: "<gold><bold>%server-name%"
      lore:
        - "<gray>IP: <white>%server-ip%"
        - "<gray>Discord: <blue>%discord%"
```

**Anywhere** (menus, dialogs, messages, other plugins through PlaceholderAPI), use `%zmenu_global_placeholders_<key>%`:

```yaml
lore:
  - "<gray>Website: <aqua>%zmenu_global_placeholders_website%"
```

An unknown key gives the `global-placeholder-not-found` text of the messages file.

## List Values

A value can be a list. Written alone on a lore line as `%<key>%`, it gives one line per element:

```yaml
# global-placeholders.yml
rules:
  - "<gray>- Be respectful to others"
  - "<gray>- No cheating or hacking"
  - "<gray>- Have fun!"
```

```yaml
# In a menu
lore:
  - "<gold>Rules:"
  - "%rules%"
```

## Naming Keys

Only top-level keys are read: do not put a value in a sub-section, and do not use dots in key names. Group related values with a prefix instead:

```yaml
social-discord: "discord.gg/myserver"
social-youtube: "youtube.com/myserver"

rank-vip-price: "9.99"
rank-vip-name: "<green><bold>VIP"
rank-mvp-price: "19.99"
rank-mvp-name: "<aqua><bold>MVP"
```

```yaml
# inventories/ranks.yml
items:
  vip:
    slot: 11
    item:
      material: IRON_BLOCK
      name: "%rank-vip-name%"
      lore:
        - "<gray>Price: <green>$%rank-vip-price%"

  mvp:
    slot: 13
    item:
      material: GOLD_BLOCK
      name: "%rank-mvp-name%"
      lore:
        - "<gray>Price: <green>$%rank-mvp-price%"
```

## Comparison with Local Placeholders

| Feature  | Global Placeholders                                | Local Placeholders        |
|----------|----------------------------------------------------|---------------------------|
| Scope    | All menus                                          | One menu file             |
| File     | `global-placeholders.yml`                          | `local-placeholders` in the menu file |
| Access   | `%key%` in menus, `%zmenu_global_placeholders_key%` anywhere | `%key%`         |
| Use case | Server-wide values                                 | Menu-specific values      |

A local placeholder with the same key as a global one wins in its menu, and does not change the other menus.

```yaml
local-placeholders:
  category: "Weapons"
  discount: "20%"

items:
  header:
    item:
      name: "<gold>%category% Shop"
      lore:
        - "<gray>Sale: %discount% off!"
```

## Reloading

After changing `global-placeholders.yml`, reload zMenu:

```
/zm reload
```

`/zm reload config` does not read `global-placeholders.yml` again.

## Next Steps

- Learn about [Patterns](./patterns) for reusable templates
- See [Player Data](./player-data) for per-player values
- See all [Placeholders](./placeholders)
