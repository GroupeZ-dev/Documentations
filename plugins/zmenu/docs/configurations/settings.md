---
title: Settings editor and per-menu settings
description: Change zMenu's settings in game or from the console, translate the editor, and change some settings for a single menu
---

# Settings editor and per-menu settings

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The settings editor replaces the old configuration dialog. Menus, patterns, dialogs and Bedrock forms can now change some settings of `config.yml` for themselves, in a `settings` section.
</CalloutDescription>

</CalloutContainer>

zMenu's settings are the options of [`config.yml`](./config-yml). You can change them in three ways:

- by hand in `config.yml`, then `/zm reload`;
- in game, with the settings editor (`/zm settings`);
- from the chat or the console, with `/zm settings get|set|add|remove|reset`.

Addons that register their own settings appear in the same editor and commands. For developers, see [Settings API](../development/api-settings).

## The settings editor

```
/zm settings [settings] [category]
```

Alias: `/zm config`. `/zm dialog config zMenu` opens it too. Permission: `zmenu.settings`.

The editor is a dialog, so it needs Paper 1.21.7+ and a client that supports dialogs. Without dialogs, zMenu tells you to edit the file instead.

- Without argument, it opens zMenu's settings. `[settings]` names other settings: `<plugin>:<schema>` (zMenu's are `zmenu:zmenu`), or a plugin name when the plugin registered only one. Tab completion lists them.
- `[category]` opens a category directly: `features`, `general`, `debug`, `storage`, `menus`, `clicks`, `security`, `performance`, `dialogs`, `website`.

How it works:

- The home page lists the categories. Each category has its pages (8 settings a page).
- Each setting shows its description, `[reload]` or `[restart]` when the change does not apply at once, and the problem `config.yml` has with it, if any.
- Booleans are toggles, choices are buttons, bounded numbers are sliders, lists take one entry per line, other values are text checked as you type. An invalid value comes back with its reason and what you typed.
- Your changes stay pending while you move between pages (and if you close the editor, until you leave the server). They are applied together from a review page that shows each `old → new`.
- Only the changed keys are written to the file, at once. When a change needs a reload, a "Reload now" button is offered.

Opening the editor for another player uses that player's permissions.

## Commands

All of them work in game and in the console. Values are checked like in the editor, and written to the file at once.

| Command | Permission | What it does |
|---|---|---|
| `/zm settings [settings] [category]` | `zmenu.settings` | Opens the editor |
| `/zm settings get <settings> [setting]` | `zmenu.settings.get` | Shows every value, or one setting with its default and its problems |
| `/zm settings set <settings> <setting> <value>` | `zmenu.settings.set` | Changes a setting. For a list, separate the entries with `\n` |
| `/zm settings add <settings> <setting> <entry>` | `zmenu.settings.set` | Adds an entry to a list setting |
| `/zm settings remove <settings> <setting> <entry>` | `zmenu.settings.set` | Removes an entry from a list setting |
| `/zm settings reset <settings> <setting>` | `zmenu.settings.set` | Puts a setting back to its default value |
| `/zm settings reload [settings]` | `zmenu.settings.reload` | Reads the settings file (zMenu's by default) and `settings-texts.yml` again, without reloading the menus |
| `/zm settings menu [menu]` | `zmenu.settings.get` | Shows the settings a menu can change, the value that applies to it and where it comes from |
| `/zm settings texts export [settings]` | `zmenu.settings.texts` | Writes every text of the settings into `settings-texts.yml`, for translators |

A setting is named by its id or its path (`cooldown-click-milliseconds`, `hot-reload.enable`). Examples:

```
/zm settings set zmenu:zmenu cooldown-click-milliseconds 300
/zm settings add zmenu:zmenu all-clicks-type DROP
/zm settings set zmenu:zmenu skip-close-actions-on-inventory-switch inventory\nback
/zm settings reset zmenu:zmenu close-on-move
/zm settings get zmenu:zmenu enable-toast
```

## Permissions

The command permissions above let a player use the commands. To see and change the settings themselves, a player also needs the permission of the settings:

| Permission | Gives |
|---|---|
| `zmenu.settings.zmenu.zmenu` | Every category of zMenu's settings |
| `zmenu.settings.zmenu.zmenu.<category>` | One category, for example `zmenu.settings.zmenu.zmenu.clicks` |
| `zmenu.settings.zmenu.zmenu.sensitive` | The sensitive settings, only when `settings.allow-sensitive-in-game` is `true` |

The settings of an addon follow the same rule: `zmenu.settings.<plugin>.<schema>`. The console always has every permission.

### Sensitive settings

Some settings are dangerous in the wrong hands. They are shown locked in the editor:

- `enable-player-commands-as-op-action`
- `op-grant-method`
- `enable-download-command`
- `allowed-downloadable-website`
- `settings.allow-sensitive-in-game`

The console can always change them. Players can only change them when `config.yml` has:

```yaml
settings:
  allow-sensitive-in-game: false
```

set to `true`, and they have `zmenu.settings.zmenu.zmenu.sensitive`.

## Translating the editor

The texts of the editor follow [`language`](./config-yml#language) in `config.yml` (`en` or `fr`):

- The messages of the editor and of `/zm settings` are in `plugins/zMenu/lang/<language>/messages.yml` (`settings-editor-*`, `settings-command-*`).
- The titles, the labels and descriptions of categories and settings, the choices and the problem messages are in `plugins/zMenu/lang/<language>/settings-texts.yml`, one section per settings (`zmenu:zmenu`) and a `problems` section.

```yaml
zmenu:zmenu:
  title: <gold>zMenu settings
  categories:
    clicks:
      label: <gold>Clicks
```

A missing key keeps the English text. An unknown key (a typo in an id) is reported in the console. `/zm settings texts export [settings]` writes every current text into the file, keeping what is already translated: use it to translate the settings of an addon. `/zm reload` and `/zm settings reload` read the file again.

## Per-menu settings

A menu can change some settings of `config.yml` for itself, in a `settings` section of its file, with the same paths as `config.yml`. A setting the menu does not change keeps the value of `config.yml` (and `/zm reload` still changes it).

```yaml
size: 54
title: "<gold>Shop"
settings:
  close-on-move: false
  cooldown-click-milliseconds: 500
  enable-packet-event-click-limiter: true
items:
  # ...
```

The settings a menu can change:

| Setting | Default in `config.yml` |
|---|---|
| `close-on-move` | `true` |
| `max-move-distance` | `2.0` |
| `close-on-damage` | `true` |
| `enable-cooldown-click` | `true` |
| `cooldown-click-milliseconds` | `250` |
| `disable-double-click-event` | `true` |
| `enforce-click-types` | `true` |
| `skip-close-actions-on-inventory-switch` | `inventory`, `inv`, `back` |
| `enable-toast` | `true` |
| `enable-packet-event-click-limiter` | `false` |
| `packet-event-click-limiter-milliseconds` | `150` |
| `all-clicks-type` | `MIDDLE`, `RIGHT`, `LEFT`, `SHIFT_RIGHT`, `SHIFT_LEFT` |

A wrong value, or a key that is not one of these settings, stops the menu from loading, with an error in the console.

- **Click cooldown**: each menu already has its own cooldown (a click in one menu never delays another). With `cooldown-click-milliseconds`, a menu sets its own duration, for example a longer one for a shop.
- **Click types**: `all-clicks-type` of the menu is also the list `ALL` means in the click requirements of its buttons.
- **Packet click limiter**: a menu can turn it off, or turn it on when `config.yml` has it off. Its value is read when the menu opens.

### click-limiter-enabled is replaced

<CalloutContainer type="warning">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The menu key `click-limiter-enabled: false` is replaced by `settings.enable-packet-event-click-limiter: false`. The old key still works, with a warning in the console.
</CalloutDescription>

</CalloutContainer>

Before:

```yaml
click-limiter-enabled: false
```

After:

```yaml
settings:
  enable-packet-event-click-limiter: false
```

### Settings of a pattern

A [pattern](./patterns) can have the same `settings` section. A menu takes the settings of its patterns, in the order of its `patterns` list, then its own `settings` on top:

```yaml
# patterns/no-move.yml
name: no-move
size: 54
settings:
  close-on-move: false
```

```yaml
# inventories/warps.yml
size: 54
patterns:
  - no-move
settings:
  cooldown-click-milliseconds: 500
```

`warps` uses `close-on-move: false` from the pattern and its own `cooldown-click-milliseconds`.

### Dialogs and Bedrock forms

[Dialogs](./dialogues) and [Bedrock forms](./bedrock) have a `settings` section too, which only takes `enable-toast`:

```yaml
settings:
  enable-toast: false
```

### Settings of addons

An addon can declare settings a menu may change. They go under the name of the addon's plugin in lower case:

```yaml
settings:
  close-on-move: false
  myaddon:
    max-claims: 3
```

A menu using an addon's section waits for that addon to register its settings before it loads.

### See what applies to a menu

```
/zm settings menu [menu]
```

Lists every setting the menu can change, with the value that applies to it and where it comes from: `[menu]` for its own `settings` section, `[pattern <name>]` for one of its patterns, otherwise the file of the plugin (`zMenu/config.yml`). Without a menu, it shows the menu you have open. Permission: `zmenu.settings.get`.
