---
title: Variables (Player Data)
description: Store values per player, per server or for the whole network, and read them with placeholders
---

# Variables (Player Data)

zMenu can store values for you: coins, toggles, quest progress, cooldowns, an event that is running... Each value has a **key** (its name), a **value** (text or a number) and an optional **expiry**.

Values are saved in zMenu's storage (SQLite by default) and survive restarts.

## Scopes

Every variable belongs to a scope:

| Scope | One value per | Read with |
|-------|---------------|-----------|
| `player` (default) | player | `%zmenu_player_value_<key>%` |
| `server` | server (named by `server-id` in `config.yml`) | `%zmenu_server_value_<key>%` |
| `global` | every server using the same database | `%zmenu_global_value_<key>%` |

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Player data became **variables**. Player values work as before, and two new scopes were added: `server` and `global`. On the first start, zMenu copies your old player data into the new `variables` table (the old table is left untouched).
</CalloutDescription>

</CalloutContainer>

## Placeholders

Replace `<scope>` with `player`, `server` or `global`:

| Placeholder | Returns |
|-------------|---------|
| `%zmenu_<scope>_value_<key>%` | The value |
| `%zmenu_<scope>_key_exist_<key>%` | `true` if the value exists (and has not expired), else `false` |
| `%zmenu_<scope>_is_expired_<key>%` | `true` if the value does not exist or has expired, else `false` |
| `%zmenu_<scope>_expire_<key>%` | The expiry date as a Unix timestamp in milliseconds (`0` = never) |
| `%zmenu_<scope>_expire_format_<key>%` | The time left before expiry, formatted (or the "never" message) |

```yaml
item:
  material: GOLD_NUGGET
  name: "<gold>Coins: %zmenu_player_value_coins%"
  lore:
    - "<gray>Kills: %zmenu_player_value_kills%"
    - "<gray>Event running: %zmenu_global_value_event_started%"
```

These placeholders work inside zMenu without PlaceholderAPI. With PlaceholderAPI installed, other plugins can use them too.

When a key does not exist, `%zmenu_<scope>_value_<key>%` returns the value from `default_values.yml` (see [Default values](#default-values)), or the text `Key '<key>' doesn't exist for this player`.

## The `data` action

```yaml
actions:
  - type: data
    action: SET      # SET, ADD, SUBTRACT, REMOVE or TOGGLE
    key: "coins"
    value: "100"
    scope: player    # player (default), server or global
    seconds: 0       # optional: the value expires after this many seconds (0 = never)
    math: false      # optional: read the value as a math expression
```

| Key | Description | Default |
|-----|-------------|---------|
| `action` | `SET`, `ADD`, `SUBTRACT`, `REMOVE` or `TOGGLE` | `SET` |
| `key` | Name of the variable. Placeholders are allowed | - |
| `value` | The value. Placeholders are allowed | - |
| `scope` | `player`, `server` or `global` | `player` |
| `seconds` | Expiry in seconds, `0` for never. Placeholders are allowed | `0` |
| `math` | Evaluate `value` as a math expression | `false` |

| Action | Description |
|--------|-------------|
| `SET` | Replace the value |
| `ADD` | Add a number to the value (a missing value counts as 0) |
| `SUBTRACT` | Subtract a number from the value |
| `REMOVE` | Delete the variable |
| `TOGGLE` | Turn `true` into `false`, and `false` or a missing value into `true`. `value` is not needed |

<CalloutContainer type="warning">

<CalloutTitle>No MULTIPLY or DIVIDE</CalloutTitle>

<CalloutDescription>
Only `SET`, `ADD`, `SUBTRACT`, `REMOVE` and `TOGGLE` exist. To multiply or divide, use `SET` with `math: true`, for example `value: "%zmenu_player_value_coins%*2"`.
</CalloutDescription>

</CalloutContainer>

### Numbers and decimals

`ADD` and `SUBTRACT` accept decimals (`1.5`), a comma as decimal separator (`1,5`) and spaces around the number. Results are written without useless zeros (`2.50` becomes `2.5`, `3.0` becomes `3`). A number with more than 64 digits before or after the decimal point is stored as text.

If the value is not a number (for example an unresolved placeholder), zMenu logs an error, skips this action and runs the next ones.

When two servers add to the same value at the same time, both additions count.

### Math expressions

With `math: true`, the value is computed before it is used:

```yaml
actions:
  - type: data
    action: SET
    key: "total"
    value: "%zmenu_player_value_base%*1.5+100"
    math: true
```

### Expiry

With `seconds`, the value disappears after that time. Use it for cooldowns:

```yaml
actions:
  - type: data
    action: SET
    key: "daily_claimed"
    value: "true"
    seconds: 86400
```

An expired value is hidden at once and removed from the database later by a periodic purge.

## The `data` requirement

To check a variable in a requirement, use `type: data`. No placeholder is needed:

```yaml
view-requirement:
  requirements:
    - type: data
      key: "coins"
      action: SUPERIOR_OR_EQUAL
      value: 100
```

Without `value`, the variable only has to exist. See the [`data` requirement](./requirements#data) for every key.

## `datas` on a button

A button can change variables on every click with a `datas` section. Here the key is `type` (not `action`); the other keys are the same as the `data` action:

```yaml
items:
  click-counter:
    slot: 13
    item:
      material: STONE_BUTTON
      name: "<yellow>Clicks: %zmenu_player_value_clicks%"
    datas:
      count:
        type: ADD
        key: "clicks"
        value: 1
      last-click:
        type: SET
        key: "last_click"
        value: "%player%"
        scope: server
    actions:
      - type: refresh
```

`datas` run first on a click, before the messages, sound, click requirements and actions.

## Default values

`plugins/zMenu/default_values.yml` gives a value to keys that do not exist yet:

```yaml
values:
  # %zmenu_player_value_playtime_level% returns 0 even if the player has no playtime_level
  playtime_level: 0
  coins: 0
```

Default values are used by the placeholders, the `data` requirement and `TOGGLE`: nothing is written to the database for them.

## Commands

### Player variables

| Command | Permission | Description |
|---------|------------|-------------|
| `/zm players set <player> <key> <expire-after> <value>` | `zmenu.players.set` | Set a value. `expire-after` is in seconds, `0` for never |
| `/zm players add <player> <key> <number>` | `zmenu.players.add` | Add a whole number |
| `/zm players subtract <player> <key> <number>` | `zmenu.players.subtract` | Subtract a whole number |
| `/zm players get <player> <key>` | `zmenu.players.get` | Show a value |
| `/zm players remove <player> <key>` | `zmenu.players.remove` | Delete a value |
| `/zm players keys <player>` | `zmenu.players.keys` | List the keys of a player |
| `/zm players clear <player>` | `zmenu.players.clear.player` | Delete every value of a player |
| `/zm players removeall <key>` | `zmenu.players.remove.all` | Delete a key for every player |
| `/zm players clearall` | `zmenu.players.clear.all` | Delete every player value |
| `/zm players convert` | `zmenu.players.convert` | Import the old `players.json` file |

`/zm players` (alias `/zm p`) needs `zmenu.players`. The commands also work on offline players.

### Server and global variables

```
/zm variables set <server|global> <key> <expire-after> <value>
/zm variables add <server|global> <key> <number>
/zm variables subtract <server|global> <key> <number>
/zm variables get <server|global> <key>
/zm variables remove <server|global> <key>
/zm variables keys <server|global>
```

`/zm variables` (alias `/zm vars`) needs `zmenu.variables`, and each action its own permission: `zmenu.variables.get`, `zmenu.variables.set`, `zmenu.variables.add`, `zmenu.variables.subtract`, `zmenu.variables.remove`, `zmenu.variables.keys`. Here `add` and `subtract` accept decimals.

## Several servers

- **Player** and **global** variables are shared by every server using the same database (MySQL, MariaDB...).
- **Server** variables belong to one server. Give each server its own `server-id` in `config.yml`.
- With `messaging-type` set in `config.yml`, a change made on one server reaches the others. When a player moves to another server, the new server waits for the old one to save the player's changes, so nothing is lost.

See [Storage](./storage) for the storage types, `messaging-type`, `server-id` and the `/zm storage` commands.

## Examples

### Coins

```yaml
items:
  coin-display:
    slot: 4
    item:
      material: GOLD_NUGGET
      name: "<gold><bold>Your Coins"
      lore:
        - "<gray>Balance: <yellow>%zmenu_player_value_coins%"

  add-coins:
    slot: 11
    item:
      material: GOLD_INGOT
      name: "<green><bold>+100 Coins"
    actions:
      - type: data
        action: ADD
        key: "coins"
        value: "100"
      - type: message
        messages:
          - "<green>+100 coins!"
      - type: refresh

  spend-coins:
    slot: 15
    item:
      material: DIAMOND
      name: "<aqua><bold>Buy Diamond"
      lore:
        - "<gray>Cost: <yellow>50 coins"
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_coins%"
            action: SUPERIOR_OR_EQUAL
            value: 50
            deny:
              - type: message
                messages:
                  - "<red>You need 50 coins!"
        success:
          - type: data
            action: SUBTRACT
            key: "coins"
            value: "50"
          - type: console-command
            commands:
              - "give %player% diamond 1"
          - type: refresh
```

Add `coins: 0` to `default_values.yml` so the requirement reads `0` for new players.

### Toggle

```yaml
items:
  toggle-notifications:
    type: SWITCH
    slot: 13
    key: "%zmenu_player_value_notifications%"
    item:
      material: LIME_DYE
      name: "<green><bold>Notifications: ON"
      lore:
        - "<gray>Click to turn off"
    actions:
      - type: data
        action: SET
        key: "notifications"
        value: "false"
      - type: refresh
    buttons:
      "false":
        slot: 13
        item:
          material: GRAY_DYE
          name: "<gray><bold>Notifications: OFF"
          lore:
            - "<gray>Click to turn on"
        actions:
          - type: data
            action: SET
            key: "notifications"
            value: "true"
          - type: refresh
```

The main item is shown when no sub-button matches (here: no value yet, or `true`). See [Switch](./buttons/types/switch).

### Daily reward

The `seconds` expiry makes the cooldown:

```yaml
items:
  daily-reward:
    slot: 22
    item:
      material: CHEST
      name: "<yellow><bold>Daily Reward"
      lore:
        - "<gray>Claim your daily reward!"
        - "<gray>Streak: <white>%zmenu_player_value_daily_streak%"
    click-requirement:
      claim:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_key_exist_daily_claimed%"
            action: EQUALS_STRING
            value: "false"
            deny:
              - type: message
                messages:
                  - "<red>Come back in %zmenu_player_expire_format_daily_claimed%!"
        success:
          - type: data
            action: SET
            key: "daily_claimed"
            value: "true"
            seconds: 86400
          - type: data
            action: ADD
            key: "daily_streak"
            value: "1"
          - type: console-command
            commands:
              - "give %player% diamond 5"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: refresh
```

### Network event (global variable)

```yaml
items:
  event:
    slot: 4
    item:
      material: NETHER_STAR
      name: "<light_purple>Event running: %zmenu_global_key_exist_event_started%"
    actions:
      - type: data
        action: SET
        scope: global
        key: "event_started"
        value: "true"
        seconds: 3600
      - type: refresh
```

Every server sharing the database sees the new value.

## Best practices

1. **Use descriptive keys**: `daily_reward_claimed`, not `drc`.
2. **Set defaults** in `default_values.yml` for numeric keys.
3. **Use `seconds`** for cooldowns instead of comparing timestamps.
4. **Clean up** unused keys with `/zm players removeall <key>`.
5. **Back up your database**, especially before `/zm storage migrate`.

## Next steps

- Create [Switch buttons](./buttons/types/switch) with variables
- Set up [Custom Commands](./custom-commands)
- Configure [Storage](./storage) and [config.yml](./config-yml)
