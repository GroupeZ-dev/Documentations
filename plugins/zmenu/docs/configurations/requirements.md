---
title: Requirements
description: Complete guide to the requirements system in zMenu - conditions for buttons and inventories
---

# Requirements

Requirements are conditions checked before a button is shown, before a click runs, or before an inventory opens. They are the core of dynamic, conditional menus in zMenu.

## How Requirements Work

A requirement block holds a list of `requirements` (permission, placeholder value, item in inventory...). Each one is checked in order:
- each requirement runs its own `success` actions when it passes, or its own `deny` actions when it fails;
- when enough requirements pass (all of them by default, see [`minimum-requirement`](#minimum-requirement)), the block runs its `success` actions; otherwise it runs its `deny` actions.

```yaml
click-requirement:
  vip-requirement:
    clicks:
      - ALL
    requirements:
      - type: permission
        permission: "server.vip"
        deny:
          - type: message
            messages:
              - "<red>You need VIP to use this!"
    success:
      - type: message
        messages:
          - "<green>Welcome, VIP!"
```

---

## Where to Use Requirements

### view-requirement (Buttons)

Controls whether a button is **visible**. If the requirements are not met, the button is hidden (or its [`else`](#the-else-system) is shown).

```yaml
items:
  vip-only:
    slot: 0
    view-requirement:
      requirements:
        - type: permission
          permission: "server.vip"
    item:
      material: DIAMOND
      name: "<aqua><bold>VIP Item"
```

### click-requirement (Buttons)

Controls whether a button can be **clicked**. The button stays visible, but the click is refused when the conditions are not met. It holds one or more [named groups](#named-click-requirements).

```yaml
items:
  purchase:
    slot: 0
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: money
            amount: 100
            deny:
              - type: message
                messages:
                  - "<red>You need $100 to purchase this!"
              - type: sound
                sound: ENTITY_VILLAGER_NO
        success:
          - type: withdraw
            amount: 100
          - type: message
            messages:
              - "<green>Purchase successful!"
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Purchase - $100"
```

### open-requirement (Inventories)

Controls whether an **inventory can be opened**. It is written at the root of the inventory file. If it is not met, the inventory does not open and the `deny` actions run.

```yaml
# In your inventory file
name: "<gold>VIP Menu"
size: 54

open-requirement:
  requirements:
    - type: permission
      permission: "server.vip"
      deny:
        - type: message
          messages:
            - "<red>You need VIP to access this menu!"
```

Requirements are also used by [custom commands](./custom-commands) (`executes.requirements`) and by the `requirements` of the [`broadcast` action](./buttons/actions#broadcast).

---

## Requirement Types

The `type` ignores the case, and `-`, `_` and spaces are the same (`item-rule` and `item_rule` are one type).

<CalloutContainer type="warning">

<CalloutTitle>Changed in 1.2.0.0: an invalid requirement always denies</CalloutTitle>

<CalloutDescription>
A requirement that cannot be loaded (an unknown `type`, a missing or wrong value) now **always denies**, with an error in the console naming the file. Before, it was dropped, which let every player through when it was the only one. Check your console after `/zm reload`.
</CalloutDescription>

</CalloutContainer>

Every requirement accepts its own `success` and `deny` action lists (see [Success and Deny Actions](#success-and-deny-actions)).

### permission

Checks that the player has a permission.

```yaml
requirements:
  - type: permission
    permission: "server.admin"
```

| Key | Type | Description |
|-----|------|-------------|
| `permission` | String | The permission node (placeholders allowed) |

<CalloutContainer type="info">

<CalloutDescription>
Any permission from any permission plugin works. This is the simplest and most common requirement.
</CalloutDescription>

</CalloutContainer>

---

### placeholder

Compares the value of a placeholder with another value. This is the most versatile requirement.

```yaml
requirements:
  - type: placeholder
    placeholder: "%player_level%"
    action: SUPERIOR_OR_EQUAL
    value: 10
```

| Key | Type | Description |
|-----|------|-------------|
| `placeholder` | String | The placeholder to read. Alias: `placeHolder` |
| `action` | String | The comparison (table below, any case). Required |
| `value` | Number/String | The value to compare with (placeholders allowed) |
| `target` | String | Read the placeholder for this player (a name, placeholders allowed) instead of the player who clicked |
| `math` | Boolean | Read the values as math expressions (default `false`) |

#### Comparisons

Each comparison can be written with its name or its symbol.

**Numbers:**

| `action` | Symbol | Passes when the placeholder is... |
|----------|--------|-----------------------------------|
| `EQUAL_TO` | `==` | equal to `value` |
| `SUPERIOR` | `>` | greater than `value` |
| `SUPERIOR_OR_EQUAL` | `>=` | greater than or equal to `value` |
| `LOWER` | `<` | lower than `value` |
| `LOWER_OR_EQUAL` | `<=` | lower than or equal to `value` |

**Text:**

| `action` | Symbol | Passes when the placeholder... |
|----------|--------|--------------------------------|
| `EQUALS_STRING` | `s=` | is exactly `value` |
| `DIFFERENT_STRING` | `s!=` | is not `value` |
| `EQUALSIGNORECASE_STRING` | `s==` | is `value`, ignoring the case |
| `CONTAINS_STRING` | `sc` | contains `value` |

**Boolean:**

| `action` | Symbol | Passes when the placeholder... |
|----------|--------|--------------------------------|
| `BOOLEAN` | `b=` | has the same boolean value as `value` |

<CalloutContainer type="warning">

<CalloutDescription>
There is no `DIFFERENT` (or `!=`) comparison for numbers. To check that a value is not something, use `DIFFERENT_STRING` (`s!=`). An unknown `action` makes the requirement invalid, so it always denies.
</CalloutDescription>

</CalloutContainer>

```yaml
requirements:
  - type: placeholder
    placeholder: "%player_world%"
    action: s=
    value: "world_nether"
```

#### Math Expressions

With `math: true`, the values are evaluated as math expressions before they are compared:

```yaml
requirements:
  - type: placeholder
    math: true
    placeholder: "%zmenu_player_value_cookie%"
    value: "%price%+(%price%*%zmenu_player_value_upgrades%*1.15)"
    action: SUPERIOR_OR_EQUAL
```

Useful for dynamic prices, scaling costs or complex conditions.

---

### data

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Checks a value written by the [`data` action](./buttons/actions#data), without a placeholder.
</CalloutDescription>

</CalloutContainer>

```yaml
requirements:
  # The player has at least 100 coins
  - type: data
    key: "coins"
    action: SUPERIOR_OR_EQUAL
    value: 100
  # The player has not claimed the reward yet
  - type: data
    key: "daily_claimed"
    negate: true
```

| Key | Type | Description |
|-----|------|-------------|
| `key` | String | The key of the value (placeholders allowed). Required |
| `value` | Number/String | The value to compare with (placeholders allowed). Without it, the data only has to exist |
| `action` | String | One of the [comparisons](#comparisons) above (default `EQUALS_STRING`). It needs a `value` |
| `scope` | String | `player` (default), `server` or `global`. See [Player Data](./player-data) |
| `target` | String | Read the value of this player (a name or a UUID, placeholders allowed) instead of the player who clicked |
| `negate` | Boolean | Pass when the check fails, and the reverse (default `false`) |

With a `value`, a missing or expired data is compared as its default of `default_values.yml`. Without a default, the check fails. While the data is still being read from the database, the requirement denies, even with `negate: true`.

---

### money

Checks that the player has enough money. Uses [CurrenciesAPI](https://github.com/Traqueur-dev/CurrenciesAPI), which supports Vault, PlayerPoints, BeastTokens, ElementalTokens, ElementalGems, Level, Experience, zEssentials, EcoBits, CoinsEngine, VotingPlugin and more.

```yaml
requirements:
  - type: money
    amount: 1000
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `amount` | Number | - | The minimum balance (placeholders allowed) |
| `currency` | String | `VAULT` | The economy plugin (`VAULT`, `PLAYERPOINTS`, `COINSENGINE`...) |
| `economy` | String | - | The currency name, for plugins with several currencies (zEssentials, CoinsEngine, EcoBits...) |

```yaml
requirements:
  - type: money
    amount: 500
    currency: COINSENGINE
    economy: "gems"
```

<CalloutContainer type="warning">

<CalloutDescription>
This requirement only checks the balance. To take the money, use the [`withdraw` action](./buttons/actions#withdraw) in the `success` block.
</CalloutDescription>

</CalloutContainer>

---

### item

Checks that the player has an item in their inventory.

```yaml
requirements:
  - type: item
    amount: 5
    verification: SIMILAR
    item:
      material: DIAMOND
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `item` | Item | - | The item to look for. Its keys can also be written directly in the requirement |
| `amount` | Number | `1` | How many items are needed: a number or a placeholder. Below 1, one item is needed |
| `verification` | String | `SIMILAR` | How items are matched: `SIMILAR`, `MATERIAL` or `MODELID` (any case) |

| `verification` | Matches |
|----------------|---------|
| `SIMILAR` | Same item (material, name, lore, meta), whatever the amount |
| `MATERIAL` | Same material only |
| `MODELID` | Same custom model data as the `model-id` of the item |

```yaml
requirements:
  - type: item
    amount: "%zmenu_player_value_price%"
    item:
      material: DIAMOND_SWORD
      name: "<gold>Legendary Blade"
```

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Without `amount`, or with a placeholder as `amount`, the `item` requirement let every player through. Now `amount` defaults to `1`, can be a placeholder (like the [`take_item` action](./buttons/actions#take_item)), and at least one item is always needed. `verification` ignores the case.
</CalloutDescription>

</CalloutContainer>

---

### check-inventory

Checks the item in one slot of the menu (or of the player's inventory). Unlike `item`, which scans the whole inventory, it targets one slot. It is mainly used with the `item_drag` button to check what a player put in a slot.

```yaml
requirements:
  - type: check-inventory
    slot: 13
    item:
      material: DIAMOND
    verification: full
    require-player-item: false
    is-player-inventory: false
    success:
      - type: message
        messages:
          - "<green>Correct item!"
    deny:
      - type: message
        messages:
          - "<red>Wrong item!"
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `slot` | Number | - | The slot to check (required) |
| `item` | Item | - | The item to compare with |
| `verification` | String | `full` | How items are compared: `full`, `material`, `modelId`, `name`, `lore`, `itemModel` |
| `require-player-item` | Boolean | `false` | The slot must hold an item of the player, not a menu item |
| `is-player-inventory` | Boolean | `false` | Check a slot of the player's inventory instead of the menu |
| `in-spigot-inventory` | Boolean | `false` | Read the item really in the slot instead of the zMenu button placed there. With `is-player-inventory: true`, it also works without an open menu |

---

### item-rule

Checks the item a player holds or wears against an [item rule](./item-rules).

```yaml
requirements:
  - type: item-rule
    item-source: HAND
    amount: 1
    rule:
      type: material
      materials:
        - DIAMOND
        - EMERALD
    deny:
      - type: message
        messages:
          - "<red>Hold a diamond or an emerald!"
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `rule` | Object | - | The rule to check (see [Item Rules](./item-rules)). Required |
| `item-source` | String | `HAND` | Where to read the item: `HAND`, `OFF_HAND`, `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`, `INVENTORY` |
| `amount` | Number | `1` | How many matching items are needed |

---

### luckperm

Checks that the player is in a LuckPerms group. Requires [LuckPerms](https://luckperms.net/).

```yaml
requirements:
  - type: luckperm
    group: vip
```

| Key | Type | Description |
|-----|------|-------------|
| `group` | String | The LuckPerms group name |

---

### job

Checks that the player has a job. Requires [Jobs Reborn](https://www.spigotmc.org/resources/jobs-reborn.4216/).

```yaml
requirements:
  - type: job
    job: Miner
```

| Key | Type | Description |
|-----|------|-------------|
| `job` | String | The job name (placeholders allowed) |

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
When the job does not exist, the requirement now denies, with an error in the console. Before, it let every player through.
</CalloutDescription>

</CalloutContainer>

---

### regex

Checks that a value matches a regular expression. Often used to check what a player typed.

```yaml
requirements:
  - type: regex
    input: "%input%"
    regex: "^[1-9][0-9]?$|^64$"
```

| Key | Type | Description |
|-----|------|-------------|
| `input` | String | The value to check |
| `regex` | String | The regular expression |

**Example: accept a number between 1 and 64:**

```yaml
items:
  set-amount:
    type: INPUT
    slot: 13
    inputType: NUMBER
    conditions:
      min: 1
      max: 64
    item:
      material: HOPPER
      name: "<gold><bold>Set Amount"
    click-requirement:
      check:
        clicks:
          - ALL
        requirements:
          - type: regex
            input: "%input%"
            regex: "^[1-9][0-9]?$|^64$"
            deny:
              - type: message
                messages:
                  - "<red>Please enter a number between 1 and 64"
        success:
          - type: data
            key: "amount"
            value: "%input%"
          - type: refresh
```

---

### playername

Checks the player's name.

```yaml
requirements:
  - type: playername
    player-name: "Notch"
```

| Key | Type | Description |
|-----|------|-------------|
| `player-name` | String | The name to check (placeholders allowed). Aliases: `playerName`, `playername` |

---

### cuboid

Checks that the player is inside a zone.

```yaml
requirements:
  - type: cuboid
    cuboids:
      - "world,0,60,0,100,120,100"
```

The format is `world,x1,y1,z1,x2,y2,z2`: the world name, then the two opposite corners.

| Key | Type | Description |
|-----|------|-------------|
| `cuboids` | List of Strings | The zones, in the format `world,x1,y1,z1,x2,y2,z2` |

The requirement passes when the player is inside **any** of the zones:

```yaml
requirements:
  - type: cuboid
    cuboids:
      - "world,0,60,0,100,120,100"
      - "world,-50,40,-50,50,100,50"
      - "world_nether,10,30,10,50,80,50"
```

---

### and

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ only</CalloutTitle>

<CalloutDescription>
This requirement is only available with [zMenu+](../zmenu-plus).
</CalloutDescription>

</CalloutContainer>

Groups requirements that must **all** pass. It can be nested with `or` for complex logic.

```yaml
requirements:
  - type: and
    requirements:
      - type: permission
        permission: "server.vip"
      - type: placeholder
        placeholder: "%player_level%"
        action: SUPERIOR_OR_EQUAL
        value: 10
```

| Key | Type | Description |
|-----|------|-------------|
| `requirements` | List | The requirements that must all pass |

---

### or

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ only</CalloutTitle>

<CalloutDescription>
This requirement is only available with [zMenu+](../zmenu-plus).
</CalloutDescription>

</CalloutContainer>

Groups requirements of which only a **minimum** number must pass.

```yaml
requirements:
  - type: or
    minimum: 1
    random: false
    requirements:
      - type: permission
        permission: "server.vip"
      - type: permission
        permission: "server.premium"
```

| Key | Type | Description |
|-----|------|-------------|
| `minimum` | Number | How many requirements must pass |
| `random` | Boolean | Check the requirements in a random order |
| `requirements` | List | The requirements |

---

### Combining and + or

The player must have `zmenu.test` **and** `zmenu.test2`, plus `zmenu.test3` **or** `zmenu.test4`:

```yaml
name: "<dark_gray>Test And/Or"
size: 54
items:
  test:
    slot: 22
    view-requirement:
      requirements:
        - type: and
          requirements:
            - type: permission
              permission: zmenu.test
            - type: permission
              permission: zmenu.test2
        - type: or
          minimum: 1
          requirements:
            - type: permission
              permission: zmenu.test3
            - type: permission
              permission: zmenu.test4
    item:
      material: PAPER
      name: "<green>Test And/Or"
    else:
      item:
        material: PAPER
        name: "<red>Test And/Or"
```

---

## Success and Deny Actions

Both a single requirement and the whole block can have `success` and `deny` actions. Any [action](./buttons/actions) can be used.

| Where | `success` runs when... | `deny` runs when... |
|-------|------------------------|---------------------|
| Inside one requirement | this requirement passes | this requirement fails |
| On the block (next to `requirements`) | enough requirements pass | not enough requirements pass |

```yaml
click-requirement:
  purchase:
    clicks:
      - ALL
    requirements:
      - type: money
        amount: 500
        deny:
          - type: message
            messages:
              - "<red>You need $500!"
          - type: sound
            sound: ENTITY_VILLAGER_NO
    success:
      - type: withdraw
        amount: 500
      - type: console-command
        commands:
          - "give %player% diamond_sword 1"
      - type: message
        messages:
          - "<green>Purchase successful!"
```

When every requirement is needed (the default), zMenu stops checking at the first one that fails, so only its `deny` runs.

---

## Multiple Requirements

By default, **all** requirements must pass. If one fails, its `deny` actions run.

```yaml
click-requirement:
  default:
    clicks:
      - ALL
    requirements:
      - type: permission
        permission: "server.vip"
        deny:
          - type: message
            messages:
              - "<red>You need VIP rank!"
      - type: money
        amount: 1000
        deny:
          - type: message
            messages:
              - "<red>You need $1000!"
      - type: item
        amount: 5
        item:
          material: DIAMOND
        deny:
          - type: message
            messages:
              - "<red>You need 5 diamonds!"
    success:
      - type: message
        messages:
          - "<green>All conditions met!"
```

### minimum-requirement

`minimum-requirement` sets how many requirements of the block must pass. With `minimum-requirement: 1`, one passing requirement is enough:

```yaml
view-requirement:
  minimum-requirement: 1
  requirements:
    - type: permission
      permission: "server.vip"
    - type: permission
      permission: "server.premium"
```

---

## The else System

`else` works with `view-requirement` to show another button when the requirement is not met, instead of hiding it.

### Basic else

```yaml
items:
  vip-button:
    slot: 0
    view-requirement:
      requirements:
        - type: permission
          permission: "vip.access"
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>VIP Content"
    else:
      item:
        material: COAL_BLOCK
        name: "<gray><bold>Locked"
        lore:
          - "<red>Requires VIP rank"
```

### Nested else Chains

Each `else` can have its own `view-requirement`, giving several states:

```yaml
items:
  reward:
    slot: 0

    # State 1: already claimed
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_value_claimed%"
          value: "true"
          action: s=
    item:
      material: MINECART
      name: "<green><bold>Reward Claimed"

    else:
      # State 2: level too low
      view-requirement:
        requirements:
          - type: placeholder
            placeholder: "%player_level%"
            value: 10
            action: LOWER
      item:
        material: BARRIER
        name: "<red><bold>Locked"
        lore:
          - "<gray>Requires level 10"

      else:
        # State 3: ready to claim
        item:
          material: CHEST
          name: "<yellow><bold>Claim Reward"
        actions:
          - type: data
            action: SET
            key: "claimed"
            value: "true"
          - type: console-command
            commands:
              - "give %player% diamond 10"
          - type: refresh
```

zMenu checks each `view-requirement` from top to bottom and shows the first state that matches. The last `else`, without `view-requirement`, is the default.

---

## Named Click Requirements

`click-requirement` holds **named groups**, each for some click types. This gives different conditions to different clicks.

| Key | Aliases | Type | Description |
|-----|---------|------|-------------|
| `clicks` | - | List | The click types of this group |
| `requirements` | `requirement` | List | The requirements |
| `success` | - | List | Actions run when enough requirements pass |
| `deny` | - | List | Actions run when not enough requirements pass |
| `minimum-requirement` | `minimumRequirement` | Integer | How many requirements must pass (default: all) |

**Click types:** `LEFT`, `RIGHT`, `SHIFT_LEFT`, `SHIFT_RIGHT`, `MIDDLE`, `DROP`, `CONTROL_DROP`, `NUMBER_KEY`, `DOUBLE_CLICK`, `SWAP_OFFHAND`... `ALL` (or `ANY`) means the clicks of `all-clicks-type` (in `config.yml`, or in the `settings` section of the menu). Without `clicks`, the group uses `ALL`.

```yaml
click-requirement:
  buy-one:
    clicks:
      - LEFT
    requirements:
      - type: money
        amount: 100
        deny:
          - type: message
            messages:
              - "<red>You need $100!"
    success:
      - type: withdraw
        amount: 100
      - type: console-command
        commands:
          - "give %player% diamond 1"
  buy-stack:
    clicks:
      - RIGHT
    requirements:
      - type: money
        amount: 6400
        deny:
          - type: message
            messages:
              - "<red>You need $6400!"
    success:
      - type: withdraw
        amount: 6400
      - type: console-command
        commands:
          - "give %player% diamond 64"
```

---

## Complete Examples

### Shop Item with Price Check

```yaml
items:
  shop-sword:
    slot: 13
    item:
      material: DIAMOND_SWORD
      name: "<gold><bold>Diamond Sword"
      lore:
        - "<gray>Price: <green>$500"
        - "<gray>Your balance: <yellow>$%vault_eco_balance%"
        - ""
        - "<yellow>▸ Click to purchase"
      glow: true
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: money
            amount: 500
            deny:
              - type: message
                messages:
                  - "<red>You need $500 to buy this!"
              - type: sound
                sound: ENTITY_VILLAGER_NO
        success:
          - type: withdraw
            amount: 500
          - type: console-command
            commands:
              - "give %player% diamond_sword 1"
          - type: message
            messages:
              - "<green>Purchase successful!"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: close
```

### Trade Items for a Reward

```yaml
items:
  trade:
    slot: 13
    item:
      material: EMERALD
      name: "<green>Trade 10 diamonds"
    click-requirement:
      trade:
        requirements:
          - type: item
            amount: 10
            item:
              material: DIAMOND
            deny:
              - type: message
                messages:
                  - "<red>You need 10 diamonds!"
        success:
          - type: take_item
            amount: 10
            item:
              material: DIAMOND
          - type: console-command
            commands:
              - "give %player% emerald 1"
```

### Daily Reward with Cooldown

```yaml
items:
  daily-reward:
    slot: 22
    item:
      material: CHEST
      name: "<yellow><bold>Daily Reward"
    click-requirement:
      claim:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_daily_cooldown%"
            action: s!=
            value: "1"
            deny:
              - type: message
                messages:
                  - "<red>You already claimed today's reward!"
        success:
          - type: data
            action: SET
            key: "daily_cooldown"
            value: 1
            seconds: 86400
          - type: data
            action: ADD
            key: "daily_streak"
            value: 1
          - type: console-command
            commands:
              - "give %player% diamond 5"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
```

### VIP-Gated Menu

```yaml
name: "<gold><bold>VIP Lounge"
size: 54

open-requirement:
  requirements:
    - type: permission
      permission: "server.vip"
      deny:
        - type: message
          messages:
            - "<red>This menu is reserved for VIP members!"
        - type: sound
          sound: ENTITY_VILLAGER_NO

open-actions:
  - type: sound
    sound: BLOCK_CHEST_OPEN

items:
  # ... your VIP-only buttons
```

### Rank-Based Button with else Chain

```yaml
items:
  rank-display:
    slot: 4
    view-requirement:
      requirements:
        - type: luckperm
          group: diamond
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>Diamond Rank"
    else:
      view-requirement:
        requirements:
          - type: luckperm
            group: gold
      item:
        material: GOLD_BLOCK
        name: "<gold><bold>Gold Rank"
      else:
        item:
          material: STONE
          name: "<gray><bold>No Rank"
          lore:
            - "<yellow>Visit our store to get one!"
```

### Player Data Spending System

```yaml
items:
  spend-coins:
    slot: 15
    item:
      material: DIAMOND
      name: "<aqua><bold>Buy Diamond"
      lore:
        - "<gray>Cost: <yellow>50 coins"
        - "<gray>Your coins: <white>%zmenu_player_value_coins%"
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
            value: 50
          - type: console-command
            commands:
              - "give %player% diamond 1"
          - type: refresh
```
