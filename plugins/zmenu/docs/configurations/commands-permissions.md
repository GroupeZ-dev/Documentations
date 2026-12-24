---
title: Commands & Permissions
description: All zMenu commands and permissions
---

# Commands & Permissions

This page lists every `/zm` command of zMenu and the permission each one needs.

## Main Command

The main command is `/zmenu` (alias: `/zm`). Every sub-command needs `zmenu.use` plus its own permission.

zMenu's commands are Brigadier commands: the client checks and completes every argument while you type. Arguments in `<angle brackets>` are required, arguments in `[square brackets]` are optional.

<CalloutContainer type="info">

<CalloutTitle>Default access</CalloutTitle>

<CalloutDescription>
zMenu gives no permission to players by default: every permission on this page belongs to operators only until you give it with your permission plugin.
</CalloutDescription>

</CalloutContainer>

## Command List

### General Commands

| Command | Permission | Description |
|---|---|---|
| `/zm` | `zmenu.use` | Show the list of commands |
| `/zm version` (aliases `v`, `ver`) | `zmenu.version` | Show the plugin version |
| `/zm list` (alias `l`) | `zmenu.list` | List the loaded inventories |
| `/zm documentation` (alias `doc`) | `zmenu.documentation` | Send the link of this documentation |
| `/zm addons` | `zmenu.addons` | List the official addons |
| `/zm contributors` (alias `contrib`) | `zmenu.contributors` | Show the plugin contributors |
| `/zm editor` | `zmenu.editor` | Send the link of the online inventory editor |
| `/zm create <file-name> <inventory-size> <inventory-name>` | `zmenu.create` | Create an inventory file in `inventories/` (a name with folders, such as `shop/weapons`, creates them) |
| `/zm dumplog` | `zmenu.dumplog` | Upload `logs/latest.log` to mclo.gs and send the link as a clickable message |

### Inventory Commands

| Command | Permission | Description |
|---|---|---|
| `/zm open <inventory-name> [player] [display-message] [args]` (alias `o`) | `zmenu.open` | Open an inventory for yourself or another player, with optional arguments |
| `/zm openMainMenu [player] [display-message]` (alias `omm`) | `zmenu.open.main.menu` | Open the main menu (`main-menu` in `config.yml`) |
| `/zm resetanimation <player> [menu]` | `zmenu.animation.reset` | Let a slot animation that plays once, or has a cooldown, play again for a player (every menu, or one) |

`display-message` is `true` or `false`: whether you get a confirmation message when you open a menu for another player.

**Examples:**
```
/zm open shop
/zm open shop Notch
/zm open shop Notch false
/zm resetanimation Notch shop
```

### Reload Commands

| Command | Permission | Description |
|---|---|---|
| `/zm reload` (alias `rl`) | `zmenu.reload` | Reload everything: `config.yml`, messages, global placeholders, patterns, inventories, commands, custom items |
| `/zm reload config` (alias `cfg`) | `zmenu.reload.config` | Reload `config.yml`, messages, patterns and animations |
| `/zm reload inventory [menu]` (alias `inv`) | `zmenu.reload.inventory` | Reload every inventory, or one |
| `/zm reload command [command]` (alias `cmd`) | `zmenu.reload.command` | Reload every command of `commands/`, or one |

A file that cannot be read on reload is reported in the console and keeps its previous version; the other files are still updated.

**Examples:**
```
/zm reload
/zm reload inventory shop
/zm reload command warp
```

### Settings Commands

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The options of `config.yml` (and the settings of addons) can be read and changed in game or from the console. A change is checked, then written to the file at once; most options apply without `/zm reload`.
</CalloutDescription>

</CalloutContainer>

| Command | Permission | Description |
|---|---|---|
| `/zm settings [settings] [category]` (alias `/zm config`) | `zmenu.settings` | Open the in-game settings editor (Paper 1.21.7+, uses dialogs) |
| `/zm settings get <settings> [setting]` | `zmenu.settings.get` | Show every value, or one setting with its default and its problems |
| `/zm settings set <settings> <setting> <value>` | `zmenu.settings.set` | Change a setting (list entries separated by `\n`) |
| `/zm settings add <settings> <setting> <value>` | `zmenu.settings.set` | Add one entry to a list setting |
| `/zm settings remove <settings> <setting> <value>` | `zmenu.settings.set` | Remove one entry from a list setting |
| `/zm settings reset <settings> <setting>` | `zmenu.settings.set` | Put a setting back to its default |
| `/zm settings reload [settings]` | `zmenu.settings.reload` | Read the settings file again, without reloading the menus |
| `/zm settings menu [menu]` | `zmenu.settings.get` | List the settings a menu can change, the value that applies to it and where it comes from (without a menu: the one you have open) |
| `/zm settings texts export [settings]` | `zmenu.settings.texts` | Write the texts of the settings (labels, descriptions) to `settings-texts.yml`, to translate them |

Settings are named `<plugin>:<schema>` (`zmenu:zmenu` for zMenu's `config.yml`) or by plugin name; a setting is named by its id or its path in the file. Every argument has suggestions.

```
/zm settings get zmenu enable-debug
/zm settings set zmenu enable-debug true
/zm settings reset zmenu enable-debug
```

In the editor, a player only sees the categories they are allowed to:

| Permission | Access |
|---|---|
| `zmenu.settings.zmenu.zmenu` | Every category of zMenu's settings |
| `zmenu.settings.zmenu.zmenu.<category>` | One category |
| `zmenu.settings.zmenu.zmenu.sensitive` | Sensitive settings (also needs `settings.allow-sensitive-in-game: true` in `config.yml`) |

### Item Commands

| Command | Permission | Description |
|---|---|---|
| `/zm giveitem <item-id> [player]` | `zmenu.give.item` | Give a [custom item](./items/custom-items) of the `items/` folder (missing when the `custom-items` feature is turned off) |
| `/zm giveopenitem <inventory-name> [player] [amount] [uses]` (alias `goi`) | `zmenu.give.open.item` | Give the item that opens an inventory, a dialog or a Bedrock form (its `open-with-item`). `dialog/<name>` and `bedrock/<name>` pick one when several have the same name |
| `/zm save <item-name> [type]` | `zmenu.save` | Save the item in your hand to `save_items.yml`; `type` is `BASE64` (default) or `YML` |

### Player Data Commands

| Command | Permission | Description |
|---|---|---|
| `/zm players set <player> <key> <expire-after> <value>` | `zmenu.players.set` | Set a value; `expire-after` in seconds, `0` never expires |
| `/zm players get <player> <key>` | `zmenu.players.get` | Show a value |
| `/zm players add <player> <key> <number>` | `zmenu.players.add` | Add a number to a value |
| `/zm players subtract <player> <key> <number>` (alias `sub`) | `zmenu.players.subtract` | Subtract a number from a value |
| `/zm players remove <player> <key>` (alias `r`) | `zmenu.players.remove` | Remove a key from a player |
| `/zm players removeall <key>` | `zmenu.players.remove.all` | Remove a key from every player |
| `/zm players clear <player>` | `zmenu.players.clear.player` | Remove every key of a player |
| `/zm players clearall` (alias `ca`) | `zmenu.players.clear.all` | Remove every key of every player |
| `/zm players keys <player>` | `zmenu.players.keys` | List the keys of a player |
| `/zm players convert` (alias `c`) | `zmenu.players.convert` | Convert the player data of the old format (run it twice within 30 seconds to confirm) |

`/zm players` (alias `p`) needs `zmenu.players`. The commands work for offline players too: their data is read first, then the command answers.

**Examples:**
```
/zm players set Notch coins 0 100
/zm players add Notch coins 50
/zm players subtract Notch coins 10
/zm players get Notch coins
/zm players keys Notch
/zm players clear Notch
```

### Server and Global Variable Commands

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
A server variable has one value per server (named by `server-id` in `config.yml`), a global variable one value shared by every server using the same database. See [Player Data](./player-data).
</CalloutDescription>

</CalloutContainer>

| Command | Permission | Description |
|---|---|---|
| `/zm variables get <server\|global> <key>` | `zmenu.variables.get` | Show a value |
| `/zm variables set <server\|global> <key> <expire-after> <value>` | `zmenu.variables.set` | Set a value; `expire-after` in seconds, `0` never expires |
| `/zm variables add <server\|global> <key> <number>` | `zmenu.variables.add` | Add a number to a value |
| `/zm variables subtract <server\|global> <key> <number>` | `zmenu.variables.subtract` | Subtract a number from a value |
| `/zm variables remove <server\|global> <key>` | `zmenu.variables.remove` | Remove a key |
| `/zm variables keys <server\|global>` | `zmenu.variables.keys` | List the keys |

`/zm variables` (alias `vars`) needs `zmenu.variables`.

```
/zm variables set global event_running 0 true
/zm variables add server votes 1
```

### Storage Commands

| Command | Permission | Description |
|---|---|---|
| `/zm storage status` | `zmenu.storage.status` | Show the storage in use, the server id, how changes reach the other servers, and what is in memory |
| `/zm storage migrate <target>` | `zmenu.storage.migrate` | Copy every zMenu data to another storage: `SQLITE`, `MYSQL`, `MARIADB`, `POSTGRESQL`, `REDIS` or `MONGODB` |

`/zm storage` needs `zmenu.storage`.

`/zm storage migrate` copies the player, server and global variables, this server's saved inventories, the visited worlds and the played animations. Run it with no player online, twice within 30 seconds to confirm. Then set `storage-type` in `config.yml` to the new storage and restart.

### Saved Inventory Commands

These commands show and give back what zMenu keeps for a player whose inventory a `clear-inventory` menu emptied.

| Command | Permission | Description |
|---|---|---|
| `/zm inventory inspect <player>` | `zmenu.inventory.inspect` | Show the emptied inventory, the items waiting for room, the items that could not be read and the copies kept aside |
| `/zm inventory restore <player> <aside\|quarantine\|pending>` | `zmenu.inventory.restore` | `aside`: give back the copies kept aside as suspected duplicates after a crash (run it twice to confirm); `quarantine`: try the unreadable items again; `pending`: give the items waiting for room |
| `/zm inventory claim` | `zmenu.inventory.claim` | Get your own items waiting for room (they also come back on join and when a menu closes) |

`/zm inventory` needs `zmenu.inventory`.

### Dialog Commands

Dialogs need Paper 1.21.7 or newer. See [Dialogs](./dialogues).

| Command | Permission | Description |
|---|---|---|
| `/zm dialogs open <dialog-name> [player] [display-message]` | `zmenu.open.dialog` | Open a dialog for yourself or another player |
| `/zm dialogs reload` | `zmenu.reload.dialog` | Reload the dialog files |
| `/zm dialogs canvas [player]` | `zmenu.dialog.canvas` | Show the state of the dialog canvases (dialogs, canvases, problems), or of one player |
| `/zm dialogs config <plugin-name> [player]` | `zmenu.open.dialog.config` | Open the settings editor of a plugin. Replaced by `/zm settings`, will be removed |

`/zm dialogs` (aliases `dialog`, `d`) needs `zmenu.dialog`. Aliases: `open` → `o`, `reload` → `rl`.

### Bedrock Commands

Bedrock forms need Floodgate. See [Bedrock Forms](./bedrock).

| Command | Permission | Description |
|---|---|---|
| `/zm bedrock open <bedrock-name> [player] [display-message]` | `zmenu.open.bedrock` | Open a Bedrock form |
| `/zm bedrock reload` | `zmenu.reload.bedrock` | Reload the Bedrock form files |

`/zm bedrock` (alias `b`) needs `zmenu.bedrock`. Aliases: `open` → `o`, `reload` → `rl`.

### Live Sync Commands

These commands connect your server to the [Minecraft Inventory Builder](https://minecraft-inventory-builder.com) website to update your inventories live. `/zm website` (alias `w`) needs `zmenu.website`.

| Command | Permission | Description |
|---|---|---|
| `/zm website login` | `zmenu.login` | Start the device-authorization flow to link the server to the website |
| `/zm website connect` (alias `sync`) | `zmenu.connect` | Open the live sync WebSocket connection |
| `/zm website unlink` (alias `ul`) | `zmenu.unlink` | Detach the server from the website and clear its credentials |
| `/zm website download <link> [force]` (alias `dl`) | `zmenu.download` | Download an inventory from a URL (disabled by default, see below) |

**Live sync workflow:**
```
/zm website login     # Approve the code shown on the website
/zm website connect   # Open the WebSocket link
# Now "Sync to Server" on the web builder reloads the inventory live
/zm website unlink    # Detach the server from the website when you no longer need it
```

<CalloutContainer type="warning">

<CalloutTitle>Download command disabled by default</CalloutTitle>

<CalloutDescription>
`/zm website download` only works when `enable-download-command: true` is set in `config.yml` (default: `false`). While it is disabled, the command is refused with a message telling you to enable it, and the attempt is logged as a warning in the console. Set `force` to `true` to overwrite an inventory file that already exists. A download larger than 8 MiB is refused.
</CalloutDescription>

</CalloutContainer>

### Utility Commands

| Command | Permission | Description |
|---|---|---|
| `/zm testdupe <INVENTORY\|ITEM>` | `zmenu.test.dupe` | Test the anti-dupe system |

### Conversion Commands

Migrating from DeluxeMenus? Convert all your menus into zMenu inventories in one command. See [Migrate from DeluxeMenus](../convert-deluxemenus).

| Command | Permission | Description |
|---|---|---|
| `/zm convert deluxemenus` | `zmenu.convert` | Convert every menu of `plugins/DeluxeMenus/gui_menus/` into a zMenu inventory |
| `/zm convert deluxemenus <menu>` | `zmenu.convert` | Convert one DeluxeMenus menu (file name, with or without `.yml`) |
| `/zm convert dm [menu]` | `zmenu.convert` | Alias of `/zm convert deluxemenus` |

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`/zm inventories` and `/zm description` no longer exist: use `/zm list`. `/zm players clearplayer` is now `/zm players clear`, and `/zm players set` takes an `expire-after` before the value. The `/zm reload` sub-commands have their own permissions (`zmenu.reload.config`, `zmenu.reload.inventory`, `zmenu.reload.command`), and `/zm testdupe` needs `zmenu.test.dupe`.
</CalloutDescription>

</CalloutContainer>

## Other Permissions

| Permission | Description |
|---|---|
| `zmenu.antidupe.bypass` | The `anti-dupe-actions` of `config.yml` do not run for this player (the item is removed anyway). Not given to operators by default |
| `zmenu.prevent-close.bypass` | This player can close the menus with [`prevent-close`](./inventories/inventory#prevent-close). Not given to operators by default |
| `zmenu.paper.warning` | Receive the "zMenu requires Paper" warning on join, on a server that is not Paper |

## Custom Command Permissions

The commands you write in the `commands/` folder have their own permission:

```yaml
commands:
  shop:
    permission: myserver.shop
    aliases:
      - store
      - market
    executes:
      inventory: shop_menu
```

Players need `myserver.shop` to see and use `/shop`. See [Custom Commands](./custom-commands).

## Inventory-Specific Permissions

To require a permission to open an inventory, use an open requirement:

```yaml
# In your inventory file
open-requirement:
  requirements:
    - type: permission
      permission: "myserver.vip.menu"
  deny:
    - type: message
      messages:
        - "<red>You need VIP to open this menu!"
```

See [Requirements](./requirements).

## Admin Permission

To give every zMenu permission to administrators, use the wildcard of your permission plugin:

```
zmenu.*
```

## LuckPerms Examples

Let players use `/zm open`:
```
/lp group default permission set zmenu.use true
/lp group default permission set zmenu.open true
```

Give every zMenu permission to admins:
```
/lp group admin permission set zmenu.* true
```

Give access to a menu:
```
/lp group vip permission set myserver.vip.menu true
```

## Next Steps

- Learn about [Placeholders](./placeholders)
- Create [Custom Commands](./custom-commands)
- Set up [Player Data](./player-data) for persistent storage
