---
title: Config.yml
description: Every option of the main configuration file, with its default value
---

# Config.yml

`plugins/zMenu/config.yml` is the main configuration file of zMenu. It holds the global options: language, storage and multi-server, menus, clicks, security, caches, dialogs and the website link.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The default file is reorganised into 10 sections with longer comments. No key was renamed and no default value changed: an existing `config.yml` keeps working as it is.

zMenu no longer rewrites `config.yml` on `/zm reload` or at shutdown. The file is only written when you change a setting with `/zm settings`, and then only the changed key, so your hand edits and comments are kept. An option missing from the file takes its default value, and `/zm reload` reports an option it cannot read or that is out of range, with its path and the reason. A `config.yml` that cannot be read at all keeps the current settings.
</CalloutDescription>

</CalloutContainer>

You can edit this file by hand and run `/zm reload`, or change the options in game with the [settings editor](./settings) (`/zm settings`). Some options can also be changed for a single menu: see [per-menu settings](./settings#per-menu-settings).

## When a change applies

| Options | Applies |
|---|---|
| Most options | At once with `/zm settings`, or on `/zm reload` |
| `specify-path-menus`, `enable-inventory-paths`, `all-clicks-type` | On `/zm reload` |
| `features`, `enable-player-commands-as-op-action`, storage and multi-server options | After a server restart |

The settings editor shows `[reload]` or `[restart]` next to each setting that does not apply at once.

## Sections

| # | Section | Content |
|---|---------|---------|
| | [`config-version`](#config-version) | Version of the file |
| 1 | [General](#1-general) | Features, language, console messages, update check, default files |
| 2 | [Debug & logs](#2-debug--logs) | Debug modes, performance debug, error log cooldown |
| 3 | [Storage](#3-storage) | Storage type, database, MongoDB, Redis, saving, migration |
| 4 | [Multi-server](#4-multi-server) | Server id, messaging between servers, session handoff |
| 5 | [Menus](#5-menus) | Main menu, menus to load, inventory paths, close actions, animations, hot reload |
| 6 | [Clicks](#6-clicks) | Click types, double click, click cooldown, packet click limiter |
| 7 | [Security & anti-dupe](#7-security--anti-dupe) | Anti-dupe and its actions, ghost GUI protection, player commands, sensitive settings |
| 8 | [Performance & caches](#8-performance--caches) | ItemStack cache, component cache, number style, PlaceholderAPI and OfflinePlayer caches |
| 9 | [Dialogs](#9-dialogs) | Nested dialog lists, dialog canvas resource pack |
| 10 | [Website](#10-website) | Download command, live-sync, API URL |

## config-version

```yaml
config-version: 2
```

Version of the file. zMenu uses it to add its new options to your file after an update. Do not change it.

## 1. General

### features

```yaml
features:
  custom-items: true
```

Turns off the parts of zMenu you do not use. A disabled feature registers nothing: no listener, no command, no default file.

| Feature | Default | What it turns off |
|---|---|---|
| `custom-items` | `true` | The custom items of the `items` folder, their mechanics (`itemjoin`, `on-click`), the item update on join and `/zm giveitem` |

<CalloutContainer type="warning">

<CalloutTitle>Restart required</CalloutTitle>

<CalloutDescription>
Features are read when the server starts. Restart the server after changing them: `/zm reload` only warns you that a feature changed.
</CalloutDescription>

</CalloutContainer>

### language

```yaml
language: en
```

Language of zMenu's messages and of `/zm settings`: `en` or `fr`. It applies at once when changed with `/zm settings`.

The texts are in `plugins/zMenu/lang/<language>/`:

- `messages.yml`: every message of zMenu.
- `settings-texts.yml`: the labels, descriptions, choices and error messages of the [settings editor](./settings#translating-the-editor).

Change the texts in these files. When you update zMenu, its new keys are added to them. Another code (`de`, `es`, `pt_br`...) creates its folder from the English files, ready to translate.

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The `messages.yml` of zMenu 1.1 is moved to `lang/en/messages.yml` at the first start.
</CalloutDescription>

</CalloutContainer>

### Other general options

| Option | Default | Meaning |
|---|---|---|
| `enable-information-message` | `true` | Show information messages in the console, for example when an inventory or a command is loaded. Errors are always shown |
| `skip-update-check` | `false` | Skip the update check at startup |
| `generate-default-file` | `true` | Create the default files (inventories, commands, patterns...) when they don't exist |
| `enable-mini-message-format` | `true` | Enables dialogs support (Paper 1.21.7+). MiniMessage formatting itself is always on |

## 2. Debug & logs

| Option | Default | Meaning |
|---|---|---|
| `enable-debug` | `false` | Show detailed information in the console. Enable it when you report an issue to the support |
| `enable-debug-time` | `false` | Measure the execution time of the plugin |
| `enable-performance-debug` | `false` | Log the time of each step when an inventory opens (button building, item rendering...) |
| `performance-debug.threshold-ms` | `10` | Minimum time, in ms, for an operation to be logged. `0` logs everything |
| `performance-debug.filter.mode` | `DISABLED` | `DISABLED` (show all), `WHITELIST` (only the listed operations), `BLACKLIST` (hide the listed operations) |
| `performance-debug.filter.operations` | `[]` | Operations for the filter. Wildcards work: `buildButton.*` |
| `enable-log-storage-file` | `false` | Print a message in the console when files are saved or loaded |
| `click-error-log-cooldown-seconds` | `30` | When the actions of a button fail, zMenu logs the full error once, then stays quiet about that button for this many seconds. `0` logs every occurrence |

```yaml
enable-performance-debug: true
performance-debug:
  threshold-ms: 5
  filter:
    mode: WHITELIST
    operations:
      - "buildButton.*"
```

## 3. Storage

This section chooses where zMenu keeps its data (player, server and global variables, saved inventories, visited worlds, played animations). Everything about it, multi-server included, is explained on [Storage and multi-server](./storage).

| Option | Default | Meaning |
|---|---|---|
| `storage-type` | `SQLITE` | `SQLITE`, `MYSQL`, `MARIADB`, `POSTGRESQL`, `MONGODB`, `REDIS` or `NONE`. MySQL or MariaDB are recommended |
| `database-configuration.table-prefix` | `zmenu_` | Prefix of every table |
| `database-configuration.host` | `192.168.10.10` | Host of the database |
| `database-configuration.port` | `3306` | Port (MySQL / MariaDB: 3306, PostgreSQL: 5432) |
| `database-configuration.user` | `homestead` | User |
| `database-configuration.password` | `secret` | Password |
| `database-configuration.database` | `zmenu` | Name of the database |
| `database-configuration.debug` | `false` | SQL debug mode |
| `database-configuration.max-lifetime` | `1800` | Maximum lifetime of a pooled MySQL / MariaDB connection, in seconds (at least 30, `0` keeps them) |
| `database-configuration.properties` | `{}` | Extra driver properties for MySQL, MariaDB and PostgreSQL |
| `mongodb.uri` | `mongodb://localhost:27017` | MongoDB connection string |
| `mongodb.database` | `zmenu` | MongoDB database |
| `mongodb.collection-prefix` | `zmenu_` | Start of every collection name |
| `redis.uri` | `redis://localhost:6379/0` | Redis connection (`rediss://` for TLS) |
| `redis.cluster` | `false` | `true` for a Redis Cluster |
| `redis.key-prefix` | `zmenu` | Start of every key zMenu writes |
| `redis.require-aof` | `false` | Refuse to start when Redis does not write its data to disk |
| `batch-task` | `10` | Seconds between two batch saves, at least 1 |
| `flush-storage-on-quit` | `true` | Write the buffered data of a player as soon as they disconnect |
| `seconds-save-player-data` | `600` | Not used |
| `seconds-save-player-inventories` | `600` | Not used |
| `enable-player-open-inventory-logs` | `true` | Save in the database the inventories opened by the players |
| `migration-target` | `""` | Storage type to prepare for `/zm storage migrate` (its driver is downloaded on the next start) |
| `migration-database-configuration` | not set | Connection used by `/zm storage migrate` for the target database |

<CalloutContainer type="info">

<CalloutTitle>Clear inventory</CalloutTitle>

<CalloutDescription>
There is no `config.yml` option for `clear-inventory`: it is set in each menu. Since 1.2.0.0 the emptied inventory is kept in the player's own data, saved with the inventory itself, so it works with every `storage-type`, `NONE` included. See [saved inventories](./storage#saved-inventories).
</CalloutDescription>

</CalloutContainer>

## 4. Multi-server

Only useful when several servers share the same database. See [servers sharing a database](./storage#servers-sharing-a-database).

| Option | Default | Meaning |
|---|---|---|
| `server-id` | `""` | Name of this server, for the `server` scope of variables. Each server must have its own. Empty: a name generated once and kept in `plugins/zMenu/server-id.txt` |
| `messaging-type` | `NONE` | How servers tell each other about changes: `AUTO`, `SQL`, `REDIS` or `NONE` |
| `messaging-poll-interval` | `2` | Seconds between two reads of the database, for `AUTO` and `SQL`. Decimals allowed, minimum 0.25 |
| `session-handoff-timeout` | `3000` | Longest time, in ms, a server waits for the previous server of a player to save their data. `0` reads at once |

## 5. Menus

| Option | Default | Meaning |
|---|---|---|
| `main-menu` | `basic_inventory` | Default menu, opened when no specific one is given. A warning is shown when no menu has this name. Empty (`""`): no main menu |
| `use-swap-item-off-hand-key-to-open-main-menu` | `false` | Open the main menu with the swap offhand key (F) |
| `use-swap-item-off-hand-key-to-open-main-menu-needs-shift` | `false` | Only with shift + the swap offhand key |
| `specify-path-menus` | `[]` | Paths of extra menu files to load at startup |
| `enable-inventory-paths` | `false` | Name the inventories by their path in the `inventories` folder (see below) |
| `enable-open-message` | `true` | Send a message to the player when `/zm open <inventory> <player>` is used |
| `enable-toast` | `true` | Run the `toast` actions of menus. A menu can change it |
| `skip-close-actions-on-inventory-switch` | `inventory`, `inv`, `back` | Action types not run as close actions when a player switches to another zMenu inventory. A menu can change it |
| `max-animation-duration` | `10000` | Longest an opening or closing animation may last, in ms |
| `shared-idle-timer-threshold` | `8` | From how many idle-animation buttons a menu drives them from one shared timer |
| `hot-reload.enable` | `false` | Reload the menus when their files change (requires zMenu+) |
| `hot-reload.delay-milliseconds` | `500` | Time to wait after the last change of a file before reloading it |

### enable-inventory-paths

```yaml
enable-inventory-paths: false
```

When `true`, an inventory is named by its path inside the `inventories` folder, without `.yml`: `inventories/shop.yml` is `shop` and `inventories/admin/shop.yml` is `admin/shop`. This applies to `/zm open`, `/zm giveopenitem`, `/zm reload inventory`, the `inventory` action and button, and commands. Several files with the same name in different folders can then all be loaded.

When it is on, a name without a plugin only names an inventory of zMenu: an inventory of another plugin needs `plugin:name` (`zEssentials:baltop`). Dialogs and Bedrock inventories follow the same rule inside the `dialogs` and `bedrock` folders. Patterns are named by their `name` key, so their folder never matters.

`/zm reload` loads the inventories again when this option changed.

### max-animation-duration

```yaml
max-animation-duration: 10000
```

Longest an opening or closing animation may last, in milliseconds. A longer animation still plays, but is reported in the console and never freezes the menu, so a mistyped interval cannot lock a player out of their menu.

### shared-idle-timer-threshold

```yaml
shared-idle-timer-threshold: 8
```

Below this number of idle-animation buttons, each button gets its own task, which keeps every frame exact to the tick. At or above it, the menu uses one task per viewer for all its buttons, and frames land on the next tick (only noticeable for durations that are not a multiple of 50 ms). Lower it on a busy server with many idle buttons. `0` always shares, a very large value never does.

### hot-reload

```yaml
hot-reload:
  enable: false
  delay-milliseconds: 500
```

Requires [zMenu+](../zmenu-plus). zMenu watches the `inventories` folder and its subfolders: it reloads an inventory when its file changes, loads a new file and unloads a deleted one. Players viewing a reloaded inventory see the new version on the same page. A file with an error is not applied: the previous version stays loaded. Files of `specify-path-menus` are not watched. Turning it on with `/zm settings` starts it at once. See [Hot reload](../hot-reload).

## 6. Clicks

| Option | Default | Meaning |
|---|---|---|
| `enforce-click-types` | `true` | Only run a button for a click type of `all-clicks-type`, or one a click requirement of the button names |
| `all-clicks-type` | `MIDDLE`, `RIGHT`, `LEFT`, `SHIFT_RIGHT`, `SHIFT_LEFT` | Click types supported, and the default list of a requirement that names none |
| `disable-double-click-event` | `true` | Ignore double clicks |
| `enable-cooldown-click` | `true` | Prevent players from clicking too quickly |
| `cooldown-click-milliseconds` | `250` | Time in ms between two clicks in the same menu |
| `enable-packet-event-click-limiter` | `false` | Limit the click packets of players in zMenu inventories (requires PacketEvents) |
| `packet-event-click-limiter-milliseconds` | `150` | Minimum time in ms between two click packets |

Every option of this section can be changed by a single menu in its `settings` section ([per-menu settings](./settings#per-menu-settings)).

<CalloutContainer type="error">

<CalloutTitle>Keep enforce-click-types enabled</CalloutTitle>

<CalloutDescription>
When it is off, unusual click types reach the button while every requirement scoped to a normal click type is skipped: pressing the drop key (Q), ctrl + Q or a number key on a button runs its actions without checking any requirement. Only disable it if it breaks a menu you cannot change.
</CalloutDescription>

</CalloutContainer>

### Click cooldown

Each menu has its own cooldown: a click in one menu does not delay the clicks in another. The cooldown also limits automated click macros. Values below about 150 ms make it possible for a scripted client to buy several times before an asynchronous economy has saved the first purchase.

### Packet click limiter

```yaml
enable-packet-event-click-limiter: false
packet-event-click-limiter-milliseconds: 150
```

Requires the PacketEvents plugin, it does nothing without it. This is the only limit applied before the click reaches the server tick: it stops packet injection clients from bursting clicks. Strongly recommended on public servers. The value of a menu is read when it opens.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The menu key `click-limiter-enabled` is replaced by `settings.enable-packet-event-click-limiter` in the menu file. The old key still works, with a warning in the console.
</CalloutDescription>

</CalloutContainer>

## 7. Security & anti-dupe

| Option | Default | Meaning |
|---|---|---|
| `enable-anti-dupe` | `true` | Mark the items of menus, so a copy taken out of a menu is recognised and removed |
| `anti-dupe-actions` | `[]` | Actions run when a player uses or moves an item that comes from a menu |
| `anti-dupe-actions-cooldown` | `10` | Seconds between two runs of `anti-dupe-actions` for the same player |
| `close-on-move` | `true` | Close the menu when the player moves away from where it was opened |
| `max-move-distance` | `2.0` | Distance in blocks allowed before the menu closes |
| `close-on-damage` | `true` | Close the menu when the player takes or deals damage |
| `enable-player-command-in-chat` | `false` | Send the player commands of buttons through the chat, as if the player typed them |
| `enable-player-commands-as-op-action` | `false` | Allow buttons to run player commands with elevated permissions. Restart required |
| `op-grant-method` | `ATTACHMENT` | `ATTACHMENT` (permission `*`, recommended), `SET_OP` or `BOTH` |
| `settings.allow-sensitive-in-game` | `false` | Let players change the sensitive settings in game (see [sensitive settings](./settings#sensitive-settings)) |

`close-on-move`, `max-move-distance` and `close-on-damage` can be changed by a single menu.

### anti-dupe-actions

```yaml
anti-dupe-actions:
  - type: discord
    webhook: "https://discord.com/api/webhooks/<your discord webhook url>"
    message: "**%player%** used %amount% %item_name% from the menu %menu% (%source%). It has been removed."
  - type: console_command
    commands:
      - "say %player% used an item from a menu"
anti-dupe-actions-cooldown: 10
```

zMenu removes the item first, then runs these actions. Any zMenu action works: `discord`, `console_command`, `message`, `broadcast`... They are not run for a click on a button of the open menu (the click is only cancelled), nor when zMenu cleans up its own items (a menu closing, a crash). Players with `zmenu.antidupe.bypass` are skipped. Operators do not have this permission by default.

Placeholders: `%player%`, `%uuid%`, `%item_name%`, `%material%`, `%amount%`, `%source%` (`interact`, `interact_entity`, `place`, `consume`, `drop`, `pickup`, `swap`, `click`), `%menu%` (when still known), `%world%`, `%x%`, `%y%`, `%z%`, `%count%`.

The actions run at most once every `anti-dupe-actions-cooldown` seconds per player. The removals in between are added up and given to one more run, in `%count%`.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`enable-anti-dupe-discord-notification`, `anti-dupe-discord-webhook-url` and `anti-dupe-message` are no longer in the default file. Write a `discord` action in `anti-dupe-actions` instead. When zMenu updates a 1.1.x `config.yml`, an enabled alert is written as a `discord` action for you, if `anti-dupe-actions` is empty.

The buttons zMenu writes in the player inventory are always marked, whatever `enable-anti-dupe` says.
</CalloutDescription>

</CalloutContainer>

### Ghost GUI protection

A modified client can hide the inventory screen without telling the server, then keep clicking the menu while running, fighting or teleporting. `close-on-move` and `close-on-damage` close the menu in these cases. Set `close-on-move: false` only if your menus must stay open while walking; a single menu can do it:

```yaml
settings:
  close-on-move: false
```

### enable-player-commands-as-op-action

<CalloutContainer type="error">

<CalloutTitle>Security warning</CalloutTitle>

<CalloutDescription>
This lets buttons run commands as if the player were OP. Only enable it if you understand the risks. It needs a server restart, and it is a sensitive setting: players cannot change it in game unless you allow it.
</CalloutDescription>

</CalloutContainer>

`op-grant-method` chooses how the permissions are granted while the command runs: `ATTACHMENT` grants permission `*` temporarily (safer), `SET_OP` sets the player OP temporarily, `BOTH` does both.

## 8. Performance & caches

| Option | Default | Meaning |
|---|---|---|
| `enable-cache-item-stack` | `true` | Cache the built items, to create fewer objects |
| `component-cache.max-size` | `10000` | Maximum number of player head textures (from a texture URL) kept in memory. `0`: no limit |
| `component-cache.expire-minutes` | `10` | Drop a cached text or head texture unused for this many minutes. `0`: never |
| `component-cache.fix-key-collisions` | `true` | Keep item names, lore and plain messages in separate cache entries. `false` restores the old behaviour, where an item name could show in italic |
| `number-style` | `auto` | How number modifiers (`%price.comma%`, `%price.2f%`) read and write separators: `auto`, `english`, `european` |
| `enable-cache-placeholder-api` | `false` | Cache PlaceholderAPI values for a short time |
| `cache-placeholder-api` | `20` | How long a cached PlaceholderAPI value is kept, in milliseconds |
| `cache-offline-player` | `300` | Seconds before the OfflinePlayer cache is cleaned |

### number-style

| Value | Reads | Writes |
|---|---|---|
| `auto` | `1,234` as 1234 and `1,5` as 1.5 | `1,234.50` |
| `english` | `1,234.50` | `1,234.50` |
| `european` | `1.234,50` and `1 234,50` | `1.234,50` |

`number-style` and the `component-cache` limits apply at once, without a reload.

<CalloutContainer type="info">

<CalloutTitle>Removed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`enable-fast-event` is removed: zMenu always fires its events. Delete the key from your file, it is ignored.

`component-cache.max-size` now only limits the cache of player head textures, since texts are compiled once by the new text engine.
</CalloutDescription>

</CalloutContainer>

## 9. Dialogs

Dialogs need Paper 1.21.7+ and `enable-mini-message-format: true`. See [Dialogs](./dialogues).

| Option | Default | Meaning |
|---|---|---|
| `dialog-list-max-depth` | `4` | How many `dialog_list` dialogs can be nested inside each other. Deeper lists are left out |
| `dialog-canvas.resource-pack.target` | `auto` | Who adds zMenu's files to the resource pack: `auto`, `nexo`, `itemsadder`, `craftengine`, `standalone`, `none` |
| `dialog-canvas.resource-pack.auto-rebuild` | `false` | Run the rebuild command of the pack plugin when zMenu's files changed after `/zm reload` |
| `dialog-canvas.resource-pack.standalone.url` | `""` | Where you upload `zmenu-pack.zip`, for `standalone` |
| `dialog-canvas.resource-pack.standalone.required` | `false` | Kick players who decline the pack |
| `dialog-canvas.resource-pack.standalone.prompt` | `<gray>Interface of the server menus` | Text shown when the pack is offered (MiniMessage), empty for none |
| `dialog-canvas.resource-pack.width-marker-alpha` | `16` | Alpha (1 to 25) of the invisible pixel that marks the width of canvas images |
| `dialog-canvas.require-pack` | `auto` | When players see the fallback text of a canvas: `auto`, `true`, `false` |
| `dialog-canvas.click-lifetime-seconds` | `600` | How long the buttons of an opened canvas keep working |
| `dialog-canvas.download-vanilla-assets` | `true` | Download the vanilla font, textures and models from Mojang once per Minecraft version, when a canvas needs them |
| `dialog-canvas.item-icons` | `model` | How canvases draw item icons (`minecraft-item:<id>`): `model` bakes them from the item's model, `texture` uses its flat texture |
| `dialog-canvas.hide-focus-outline` | `false` | Experimental: hide the white outline the client draws around a clicked canvas |

A list sends every dialog it contains, nested lists included, in the packet that opens it: deep nesting makes that packet bigger and can disconnect the player. `dialog-list-max-depth` does not limit how many dialogs a list contains.

### dialog-canvas.resource-pack.target

| Value | Meaning |
|---|---|
| `auto` | The pack plugin installed on the server (Nexo, ItemsAdder or CraftEngine). With several of them, nothing is done until you choose one. Without any, `standalone` when its `url` is set, else `none` |
| `nexo`, `itemsadder`, `craftengine` | That plugin |
| `standalone` | zMenu sends `plugins/zMenu/resource-pack/zmenu-pack.zip` from `standalone.url`. zMenu does not host it: upload it again each time zMenu says the pack changed |
| `none` | You add `zmenu-pack.zip` (or the `output` folder) to your pack yourself |

### dialog-canvas.resource-pack.width-marker-alpha

zMenu adds a pixel in the top right corner of its images, so that the client measures their full width. It is too faint to be drawn.

Change this value only when canvas images lose half of their surface, move or disappear because the text shader of another pack uses the same alpha. Avoid `1`, `2` and `3`, which such shaders use. Run `/zm reload` after a change, then rebuild the pack.

### dialog-canvas.item-icons

| Value | Icon of `minecraft-item:<id>` |
|-------|-------------------------------|
| `model` | Baked from the item's model as the inventory draws it: blocks in 3D, flat items as their texture, chests, heads, banners and the other items the client draws in code from their models. An item with an `item-model` (Nexo, ItemsAdder, CraftEngine…) gets the icon of that model, read from the target pack. Needs `download-vanilla-assets` |
| `texture` | The item's flat texture: `minecraft:item/<id>`, else `minecraft:block/<id>` |

Baked icons are kept in the cache between generations: only the items whose model or texture changed are drawn again. A canvas `item` element can also be drawn by the client as the real item, see [real items](./dialog-canvas#real-items).

### dialog-canvas.require-pack

| Value | Fallback text shown |
|---|---|
| `auto` | With the standalone pack: until the player loaded it. With Nexo, ItemsAdder, CraftEngine or the pack of `server.properties`: only after the player declined it or it failed |
| `true` | Until a resource pack is reported loaded |
| `false` | Never |

### dialog-canvas.hide-focus-outline

<CalloutContainer type="warning">

<CalloutTitle>Experimental</CalloutTitle>

<CalloutDescription>
This adds the GUI shaders of the client to the pack, changed to skip white 1 pixel lines exactly as long as the outline of one of your canvases. It replaces the GUI shaders of any other pack and needs `download-vanilla-assets`. The value `debug` paints instead of hiding: red is hidden, green is another white line, blue is other white.
</CalloutDescription>

</CalloutContainer>

## 10. Website

Options for [minecraft-inventory-builder.com](https://minecraft-inventory-builder.com/).

| Option | Default | Meaning |
|---|---|---|
| `enable-download-command` | `false` | Allow the download command of the plugin |
| `allowed-downloadable-website` | `minecraft-inventory-builder.com` | Websites the download command may download from. An empty list allows none |
| `enable-website-auto-connect` | `true` | Reopen the live-sync link a few seconds after startup, when the server is already linked to an account |
| `api-url` | `https://minecraft-inventory-builder.com/api/v2/` | API URL of the inventory builder. Do not change it |
| `DEV-ONLY-DONT-ENABLE-THIS` | `false` | Development only. Do not enable it |

`enable-download-command` and `allowed-downloadable-website` are sensitive settings: only the console can change them, unless you allow it in game.

## Example configurations

### Small server

```yaml
storage-type: SQLITE
enable-anti-dupe: true
enable-cooldown-click: true
cooldown-click-milliseconds: 250
```

### Network

```yaml
storage-type: MARIADB
database-configuration:
  host: 10.0.0.5
  port: 3306
  user: zmenu
  password: 'change-me'
  database: zmenu
server-id: "survival-1"
messaging-type: REDIS
redis:
  uri: "redis://10.0.0.6:6379/0"
```

### Public server (security first)

```yaml
enforce-click-types: true
enable-cooldown-click: true
cooldown-click-milliseconds: 250
enable-packet-event-click-limiter: true
packet-event-click-limiter-milliseconds: 150
enable-anti-dupe: true
close-on-move: true
close-on-damage: true
enable-player-commands-as-op-action: false
```

## Reloading

```
/zm reload
```

Reloads `config.yml`, the messages and the menus. `/zm settings reload` only reads `config.yml` and `settings-texts.yml` again, without reloading the menus. The `features`, the storage and the options marked `[restart]` need a server restart.

## Troubleshooting

### Database connection failed

zMenu logs `Unable to connect to database !` and disables itself. Check the host, port, user and password, that the database exists, and that the server can reach it. For MySQL 8 without TLS, add `allowPublicKeyRetrieval: "true"` to `database-configuration.properties`. See [Storage and multi-server](./storage).

### Variables not synchronised between servers

Check that every server uses the same database, has its own `server-id`, and that `messaging-type` is not `NONE`.

### An option has no effect

Run `/zm settings get zmenu:zmenu <option>`: it shows the current value, the default and the problem `config.yml` has with it. For a menu, `/zm settings menu <menu>` shows the value that applies to it and where it comes from.

## Next steps

- [Settings editor and per-menu settings](./settings)
- [Storage and multi-server](./storage)
- [Commands and permissions](./commands-permissions)
