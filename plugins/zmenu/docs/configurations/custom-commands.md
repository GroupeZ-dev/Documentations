---
title: Custom Commands
description: Create custom commands to open your inventories
---

# Custom Commands

zMenu lets you create your own commands that open inventories and run actions. Instead of `/zm open shop`, players simply type `/shop`.

Custom commands are real Brigadier commands, like the vanilla ones: the client checks and completes every argument while the player types, and shows the vanilla error for a wrong value.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Command files have a new format. Files of the previous format keep working: zMenu converts them when it loads them, rewrites the file in the new format and keeps the original next to it as `<name>.yml.old`. The console lists what could not be kept exactly. See [Converting old files](#converting-old-files).
</CalloutDescription>

</CalloutContainer>

## Command Files

Commands are defined in `plugins/zMenu/commands/`, in `commands.yml` and in any other `.yml` file of the folder or its sub folders. zMenu generates `commands.yml` and the example `commands/punish/punish.yml`.

```
plugins/zMenu/commands/
├── commands.yml
├── punish/
│   └── punish.yml
└── shop/
    └── shop_commands.yml
```

Each file has a `commands` section:

```yaml
commands:
  shop:
    executes:
      inventory: shop_menu
```

This creates `/shop`, which opens the `shop_menu` inventory.

## Command Options

Every command, and every sub-command, has the same keys. Unknown keys are errors, so a typo such as `permision` is reported in the console.

| Key | Description |
|-----|-------------|
| `name` | The command (default: the section name). Lower case |
| `aliases` | Other names |
| `description` | Shown in `/help` |
| `permission` | Needed to see and run the command |
| `deny-message` | Keeps the command visible to players without the permission and sends them this message |
| `sender` | Who can run it: `any` (default), `player` or `console` |
| `arguments` | Typed arguments, see [Arguments](#arguments) |
| `flags` | `--name` options, see [Flags](#flags) |
| `executes` | What the command does: `inventory`, `actions`, `requirements` |
| `sub-commands` | Commands typed after this one |
| `usage` | The usage message, replacing the generated one |

### permission and deny-message

```yaml
commands:
  shop:
    permission: "server.shop"
    deny-message: "<red>You need to be a member to access the shop!"
    executes:
      inventory: shop
```

A player without the permission of a command that has no `deny-message` gets "Unknown or incomplete command" and does not see the command. With a `deny-message`, the command stays visible and the message is sent, for its sub-commands too.

### sender

| Value | Who can run the command |
|-------|-------------------------|
| `any` | Players and the console (default) |
| `player` | Players only |
| `console` | The console only |

When the console runs a command, the actions run for, and the inventory opens to, the first player given as an argument. Without one, the command fails.

### executes

```yaml
executes:
  inventory: shop_main           # an inventory, or plugin:inventory
  requirements:                  # each runs its success or deny actions
    member:
      requirements:
        - type: permission
          permission: "server.member"
      deny:
        - type: message
          messages:
            - "<gray>Become a member to unlock more items."
  actions:
    - type: sound
      sound: BLOCK_CHEST_OPEN
```

The `requirements` run first (each runs its `success` or `deny` actions, and the command goes on either way), then the `actions`, then the inventory opens. See [Requirements](./requirements) and [Actions](./buttons/actions).

### aliases

```yaml
aliases:
  - store
  - market
```

Command names, aliases and sub-commands are lower case and matched with their case: `/shop BUY` does not run `buy`.

### sub-commands

A sub-command takes the same keys as a command. A command with only `sub-commands` sends their usage.

```yaml
commands:
  shop:
    executes:
      inventory: shop_main
    sub-commands:
      weapons:
        executes:
          inventory: shop_weapons
      armor:
        permission: "server.shop.armor"
        executes:
          inventory: shop_armor
```

This gives `/shop`, `/shop weapons` and `/shop armor`.

## Arguments

Arguments are typed. They are required unless `optional: true`. Put the optional arguments last: an argument can only be typed after the ones before it.

```yaml
arguments:
  - name: target
    type: player
  - name: amount
    type: integer
    min: 1
    max: 64
    optional: true
    default: "1"
  - name: reason
    type: word
    optional: true
    default: other
    suggestions:
      cheat: "Hacked client"
      chat: "Chat abuse"
      other: ""
```

| Key | Description |
|-----|-------------|
| `name` | The name, also the placeholder `%<name>%` |
| `type` | The argument type (default `word`), see below |
| `optional` | `true` to make it optional (arguments are required by default) |
| `default` | The value used when an optional argument is not given |
| `suggestions` | Completions: a list, or `value: tooltip` |
| `executes` | Runs when this is the last argument given; its `inventory` replaces the command's |
| `main-executes` | `false` to skip the command's own `executes` when this is the last argument given (default `true`) |
| `min`, `max`, `values`, `registry`, `center-integers` | Options of some types, see below |

### Argument types

| Type | Value | Options |
|------|-------|---------|
| `word` | One word | |
| `string` | One word, or a quoted text | |
| `greedy` | The rest of the line (last argument only) | |
| `message` | The rest of the line (last argument only) | |
| `integer`, `long` | A whole number | `min`, `max` |
| `double`, `float` | A decimal number | `min`, `max` |
| `bool` | `true` or `false` | |
| `choice` | One of a list | `values` |
| `player` | An online player | |
| `players` | One or several online players (selectors allowed) | |
| `offline-player` | A player who already joined | |
| `bedrock-player` | An online Bedrock player (Geyser/Floodgate), completing only them | |
| `entity`, `entities` | One or several entities (selectors) | |
| `world` | A world | |
| `location` | Three numbers, `~` allowed | `center-integers` |
| `block-position` | A block position | |
| `item` | An item | |
| `resource` | An entry of a game registry | `registry`: `enchantment`, `entity-type`, `effect`, `sound`, `biome`, `item`, `block`, `attribute` |
| `component` | A JSON text component | |
| `time` | A duration (`1d`, `20t`…) | `min` |
| `uuid` | A UUID | |

```yaml
arguments:
  - name: mode
    type: choice
    values: [survival, creative, adventure]
  - name: mob
    type: resource
    registry: entity-type
```

Addons can add argument types: they are listed in their own documentation.

### Arguments as placeholders

Every argument and flag is a placeholder with its name: `%target%`, `%amount%`. The value is also saved as an argument of the player for menus, read with `%zmenu_argument_<name>%` in the inventory the command opens. A value typed by a player is shown exactly as typed: its colour codes, MiniMessage tags and placeholders are never read.

### Arguments with their own actions

```yaml
commands:
  teleport:
    permission: "server.teleport"
    sender: player
    arguments:
      - name: target
        type: player
        main-executes: false
        executes:
          actions:
            - type: player-command
              commands:
                - "tp %target%"
    executes:
      inventory: teleport_menu
```

`/teleport` opens `teleport_menu`; `/teleport Steve` only runs the argument's actions.

## Flags

Flags are optional `--name` options typed after the arguments, in any order. When the last argument is `greedy` or `message`, they are typed before the arguments.

```yaml
flags:
  - name: silent
    aliases: [s]          # -s works too
  - name: days
    type: integer
    min: 1
    default: "7"
```

A flag without `type` is a switch: `%silent%` is `true` when it is typed, `false` otherwise. A flag with a type takes a value, with `default` and `suggestions` like an argument.

```
/punish Steve                    -> %reason% = other, %silent% = false, %days% = 7
/punish Steve cheat --silent     -> %silent% = true
/punish Steve chat -s --days 30  -> %silent% = true, %days% = 30
```

## Complete Example

The bundled `commands/punish/punish.yml`:

```yaml
commands:
  punish:
    permission: "admin.punish"
    aliases:
      - sanction
    sender: player
    arguments:
      - name: target
        type: player
      - name: reason
        type: word
        optional: true
        default: other
        suggestions:
          cheat: "Hacked client"
          chat: "Chat abuse"
          skin: "Inappropriate skin"
          other: ""
    flags:
      - name: silent
        aliases: [s]
      - name: days
        type: integer
        min: 1
        default: "7"
    executes:
      inventory: example_punish
      requirements:
        announce:
          requirements:
            - type: placeholder
              placeholder: "%silent%"
              value: "false"
              action: EQUALS_STRING
          success:
            - type: broadcast
              messages:
                - "&c%target% &7is being punished for &f%reason% &7(%days% days)."
      actions:
        - type: message
          messages:
            - "&7You will put a punishment to the player &f&n%target%&r &7with the reason&8: &f%reason% &7for &f%days% &7days."
```

A server menu set:

```yaml
commands:
  menu:
    aliases: [gui, server]
    executes:
      inventory: main_menu
      actions:
        - type: sound
          sound: BLOCK_CHEST_OPEN
  shop:
    permission: "server.shop"
    aliases: [store, market]
    executes:
      inventory: shop_main
    sub-commands:
      vip:
        permission: "server.vip.shop"
        executes:
          inventory: vip_shop
  warps:
    permission: "server.warps"
    aliases: [warp]
    executes:
      inventory: warps_menu
```

## Converting Old Files

zMenu converts a file of the previous format when it loads it. The table shows what changed, for files written by hand:

| Before | Now |
|---|---|
| `command` | `name` (default: the section name) |
| `console-can-use: true` | `sender: any` (the default) |
| `console-can-use` left out (players only) | `sender: player` |
| `inventory`, `actions`, `actions-requirements` | `executes.inventory`, `executes.actions`, `executes.requirements` |
| argument `is-required: false` | `optional: true` (arguments are required by default) |
| argument `default-value` | `default` |
| argument `auto-completion` | `suggestions` |
| argument `inventory`, `actions` | the argument's `executes.inventory`, `executes.actions` |
| argument `perform-main-action: false` | `main-executes: false` |
| `"name,required,inventory"` arguments | `- name: <name>` sections |
| an optional argument followed by a required one | required |
| type `online-player` | `player` |
| type `player` (any name) | `offline-player` or `word` |
| `int`, `boolean`, `material` | `integer`, `bool`, `item` |
| `entity-type`, `block` | `resource` with `registry: entity-type` / `registry: block` |
| `location` (`x,y,z` in one word) | `location` (three numbers) |
| `string`, no type, or an unknown type | `word`, or `greedy` for the last argument |

```yaml
# Before
commands:
  punish:
    command: punish
    permission: admin.punish
    inventory: example_punish
    arguments:
      - name: target
        type: online-player
      - name: reason
        auto-completion: [cheat, chat]
        actions:
          - type: message
            messages: ["%target% for %reason%"]

# After
commands:
  punish:
    permission: admin.punish
    sender: player
    arguments:
      - name: target
        type: player
      - name: reason
        suggestions: [cheat, chat]
    executes:
      inventory: example_punish
      actions:
        - type: message
          messages: ["%target% for %reason%"]
```

Comments inside a converted command are not kept. In a file of the new format, an old key is an error naming the key that replaces it.

<CalloutContainer type="warning">

<CalloutTitle>Argument messages removed</CalloutTitle>

<CalloutDescription>
A wrong value is refused by the client with the vanilla error, so the old argument messages of `messages.yml` (`COMMAND_ARGUMENT_INTEGER`, `COMMAND_ARGUMENT_PLAYER`…) are gone.
</CalloutDescription>

</CalloutContainer>

## Conflicting Commands

A command named `zm` or `zmenu` is refused. With two zMenu commands of the same name, the last one loaded wins. If another plugin already uses a name, pick a unique name and add the short one as an alias.

## Reloading Commands

```
/zm reload command           # Reload all commands
/zm reload command shop      # Reload one command
```

`/zm reload` also updates the commands for online players: their completions change at once.

## Best Practices

1. **Use intuitive names**: `/shop`, not `/spm`.
2. **Type your arguments** so players get completions and errors as they type.
3. **Set permissions** on sensitive commands.
4. **Keep it organized** with sub folders and sub-commands.

## Next Steps

- Configure the main [config.yml](./config-yml)
- Learn about [Player Data](./player-data)
- Set up [Global Placeholders](./global-placeholders)
