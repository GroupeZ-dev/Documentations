---
title: Placeholders
description: All available placeholders in zMenu
---

# Placeholders

zMenu has its own placeholders and supports PlaceholderAPI for dynamic content in your menus, dialogs, commands and messages.

There are two kinds of zMenu placeholders:

- **Menu values**, written `%key%`: `%player%`, `%page%`, the arguments of a custom command, the values of an opening (`%open_<key>%`), dialog inputs, local and global placeholders. They only exist where zMenu gives them (inside a menu, a dialog, an action...).
- **`%zmenu_…%` placeholders**: they work everywhere in zMenu, and in other plugins through PlaceholderAPI.

<CalloutContainer type="info">

<CalloutTitle>No PlaceholderAPI needed inside zMenu</CalloutTitle>

<CalloutDescription>
zMenu reads its own `%zmenu_…%` placeholders directly, with or without PlaceholderAPI installed. PlaceholderAPI is only needed for the placeholders of other plugins (`%vault_eco_balance%`...), and to use `%zmenu_…%` placeholders outside zMenu (scoreboards, holograms...).
</CalloutDescription>

</CalloutContainer>

## Menu Values

### Player

| Placeholder | Description   | Example Output |
|-------------|---------------|----------------|
| `%player%`  | Player's name | `Notch`        |

### Pages

| Placeholder  | Description                 | Example Output |
|--------------|-----------------------------|----------------|
| `%page%`     | Current page number         | `1`            |
| `%maxPage%`  | Maximum page number         | `5`            |
| `%max-page%` | Maximum page number (alias) | `5`            |

### Values of an Opening

The `inventory` and `dialog` actions can give values to the menu they open with `data`. The menu reads them with `%open_<key>%` in its title, items and actions (in a dialog: its canvas, bodies, inputs and buttons):

```yaml
actions:
  - type: inventory
    inventory: home_edit
    data:
      home: "%home_name%"
      target: "%player_name%"
```

```yaml
# inventories/home_edit.yml
name: "Home %open_home%"
```

These values belong to that opening only: they stay through pages and refreshes, and `back` and `home` give a menu back the values it was opened with. Unlike command arguments, they are not kept for the player's other menus. From outside the menu (a scoreboard, another plugin), read them for the menu the player sees with `%zmenu_open_<key>%`.

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Opening values (`data` and `%open_<key>%`) are new in 1.2.0.0.
</CalloutDescription>

</CalloutContainer>

### What Players Type Is Shown as Written

Text typed by a player is shown exactly as typed: its colour codes, MiniMessage tags and placeholders are never read. This applies to:

- the arguments of custom commands (`%<argument>%` and `%zmenu_argument_<argument>%`),
- opening values (`%open_<key>%`),
- the anvil's `%old_text%`, `%new_text%` and `%char%`,
- dialog inputs (unless the input has `enable-placeholders`), canvas widget values (`%value%`, `%previous%`, `%zmenu_canvas_<dialog>:<key>%`),
- Bedrock text inputs.

A player can therefore not colour a menu, add a click event to it, or make it resolve a placeholder. In commands run by actions, the `%` of a typed value is hidden from PlaceholderAPI too.

## zMenu Placeholders

### Pagination

| Placeholder                    | Description                            | Example Output |
|--------------------------------|----------------------------------------|----------------|
| `%zmenu_player_page%`          | Current page of the open menu          | `1`            |
| `%zmenu_player_next_page%`     | Next page number                       | `2`            |
| `%zmenu_player_previous_page%` | Previous page number (never below `0`) | `0`            |
| `%zmenu_player_max_page%`      | Maximum page of the open menu          | `5`            |

Pagination buttons with a `context-id` keep their own page for each player, read with:

| Placeholder                                     | Description                                    |
|-------------------------------------------------|------------------------------------------------|
| `%zmenu_pagination_page_<context>%`             | Current page, starting at `0`                  |
| `%zmenu_pagination_page_one_indexed_<context>%` | Current page, starting at `1`                  |
| `%zmenu_pagination_next_page_<context>%`        | Next page (starting at `1`)                    |
| `%zmenu_pagination_previous_page_<context>%`    | Previous page (never below `0`)                |
| `%zmenu_pagination_max_page_<context>%`         | Last page (starting at `1`); write `<context>:<default>` to give a minimum |

### Inventory History

| Placeholder                           | Description                               | Example Output |
|---------------------------------------|-------------------------------------------|----------------|
| `%zmenu_player_previous_inventories%` | Number of previous inventories in history | `3`            |

### Math

| Placeholder                           | Description                 | Example                                     |
|---------------------------------------|-----------------------------|---------------------------------------------|
| `%zmenu_math_<expression>%`           | Calculate a math expression | `%zmenu_math_5+5%` → `10`                   |
| `%zmenu_formatted_math_<expression>%` | Formatted math result       | `%zmenu_formatted_math_1000+500%` → `1,500` |

Supported: `+`, `-`, `*`, `/` and parentheses. Write another placeholder inside the expression with `{}` instead of `%`:

```yaml
lore:
  - "<gray>Result: %zmenu_math_10*5%"
  - "<gray>Balance x2: %zmenu_formatted_math_{vault_eco_balance}*2%"
```

### Variables

Variables are set with the `data` action (see [Player Data](./player-data)). Each scope has the same five placeholders:

| Placeholder | Description |
|-------------|-------------|
| `%zmenu_player_value_<key>%` | Value of a player variable (its default value when it is not set) |
| `%zmenu_player_key_exist_<key>%` | `true` when the variable is set |
| `%zmenu_player_is_expired_<key>%` | `true` when the variable is not set (or has expired) |
| `%zmenu_player_expire_<key>%` | Expiry time (Unix time in milliseconds, `0` when it never expires) |
| `%zmenu_player_expire_format_<key>%` | Time left before the variable expires |

Replace `player_` with `server_` for the variables of this server, or with `global_` for the variables shared by every server: `%zmenu_server_value_<key>%`, `%zmenu_global_value_<key>%`, `%zmenu_global_key_exist_<key>%`...

```yaml
lore:
  - "<gray>Coins: <gold>%zmenu_player_value_coins%"
  - "<gray>Event: %zmenu_global_value_event_name%"
```

### Command Arguments

| Placeholder              | Description                 |
|--------------------------|-----------------------------|
| `%zmenu_argument_<key>%` | Value of a command argument |

When a [custom command](./custom-commands) opens a menu, the menu reads its arguments with `%<argument>%` or `%zmenu_argument_<argument>%`. When a player runs `/punish Notch`, `%zmenu_argument_player%` gives `Notch`, shown exactly as typed:

```yaml
items:
  player-info:
    item:
      material: PLAYER_HEAD
      player-head: "%zmenu_argument_player%"
      name: "<red>Punish %zmenu_argument_player%"
```

### Global Placeholders

| Placeholder                         | Description                   |
|-------------------------------------|-------------------------------|
| `%zmenu_global_placeholders_<key>%` | Value of a global placeholder |

In menu files, a global placeholder can also be written `%<key>%`: it is replaced when the menu is loaded. See [Global Placeholders](./global-placeholders).

### Time

| Placeholder                               | Description                         | Example Output |
|-------------------------------------------|-------------------------------------|----------------|
| `%zmenu_time_unix_timestamp%`             | Current Unix timestamp (in seconds) | `1704067200`   |
| `%zmenu_time_next_day_unix_timestamp%`    | Start of tomorrow (in seconds)      | `1704153600`   |
| `%zmenu_time_today_start_unix_timestamp%` | Start of today (in seconds)         | `1704067200`   |

### Item Inspection

Inspect any item in the menu or the player's inventory.

**Syntax:** `%zmenu_item_<source>:<slot>_<property>%`

| Source | Description |
|--------|-------------|
| `inventory` | A slot in the open menu |
| `player` | A slot in the player's inventory (0–35) |
| `armor` | An armor slot (`helmet`, `chestplate`, `leggings`, `boots`) |

| Property | Description |
|----------|-------------|
| `is_player_item` | `true` if the item was placed there by the player |
| `is_zmenu_item` | `true` if the item belongs to the zMenu interface |
| `material` | Material name (e.g. `DIAMOND`) |
| `amount` | Stack size |
| `dura` | Current durability |
| `max_dura` | Maximum durability |
| `name` | Display name, as it is on the item |
| `lore` | Lore, as it is on the item |
| `custommodeldata` | Custom model data value |
| `enchantments` | Comma-separated list of enchantments |
| `flags` | Comma-separated item flags |
| `unbreakable` | `true` if unbreakable |
| `potion_type` | Potion type name |
| `potion_extended` | `true` if extended |
| `potion_upgraded` | `true` if upgraded |
| `custom_potion_effects` | Custom potion effect list |
| `banner_patterns` | Banner pattern list |
| `firework_power` | Firework power |
| `firework_effects` | Firework effect list |
| `skull_owner` | Player head owner name |
| `leather_color` | Leather armour dye colour |
| `book_title` | Book title |
| `book_author` | Book author |
| `book_pages` | Book page count |
| `stored_enchantments` | Enchantments stored in a book |
| `armor_trim` | Armour trim material/pattern |

```yaml
lore:
  - "<gray>Slot 13: %zmenu_item_inventory:13_material%"
  - "<gray>Helmet: %zmenu_item_armor:helmet_material%"

click-requirement:
  check:
    clicks:
      - ALL
    requirements:
      - type: placeholder
        placeholder: "%zmenu_item_inventory:13_material%"
        action: EQUALS_STRING
        value: "DIAMOND"
        deny:
          - type: message
            messages:
              - "<red>Place a diamond in the slot!"
```

### Player Inventory

Useful when the player inventory is hidden with `clear-inventory: true`, for example to check the free space before giving items in a shop.

| Placeholder                            | Description                                    | Example Output |
|----------------------------------------|------------------------------------------------|----------------|
| `%zmenu_player_empty_slots%`           | Number of free slots in the player's inventory | `12`           |
| `%zmenu_player_item_count_<MATERIAL>%` | Total amount of a material in the inventory    | `64`           |

```yaml
click-requirement:
  requirement:
    clicks:
      - ALL
    requirements:
      - type: placeholder
        placeholder: "%zmenu_player_empty_slots%"
        action: SUPERIOR_OR_EQUAL
        value: 1
        deny:
          - type: message
            messages:
              - "<red>Your inventory is full!"
```

### Player Position

New in 1.2.0.0. Coordinates are those of the block the player stands in, rounded down.

| Placeholder               | Description                      | Example Output |
|---------------------------|----------------------------------|----------------|
| `%zmenu_player_x%`        | X coordinate                     | `-120`         |
| `%zmenu_player_y%`        | Y coordinate                     | `64`           |
| `%zmenu_player_z%`        | Z coordinate                     | `35`           |
| `%zmenu_player_chunk_x%`  | X coordinate of the player's chunk | `-8`         |
| `%zmenu_player_chunk_z%`  | Z coordinate of the player's chunk | `2`          |
| `%zmenu_player_world%`    | Name of the player's world       | `world`        |

An offline player gives `0`, and an empty text for the world.

### Statistics

| Placeholder                      | Description                 | Example Output |
|----------------------------------|-----------------------------|----------------|
| `%zmenu_statistic_hours_played%` | Hours played (rounded down) | `42`           |
| `%zmenu_statistic_time_played%`  | Formatted playtime          | `1d 18h 30m`   |

### Dialog Canvas

| Placeholder                     | Description |
|---------------------------------|-------------|
| `%zmenu_canvas_<dialog>:<key>%` | Value of a canvas widget of a dialog, for the player (shown as written) |

### Without a Player

PlaceholderAPI sometimes asks for placeholders without a player (console, scoreboards, holograms). zMenu placeholders then give a neutral value (`0`, `1` or an empty text) instead of an error; `%zmenu_argument_<key>%` stays as written.

## PlaceholderAPI

When PlaceholderAPI is installed, any of its placeholders works in titles, item names and lore, item components, messages, requirements and actions. Install expansions with `/papi ecloud download <name>`.

| Expansion | Placeholders                                           |
|-----------|--------------------------------------------------------|
| Player    | `%player_name%`, `%player_health%`, `%player_level%`   |
| Vault     | `%vault_eco_balance%`, `%vault_eco_balance_formatted%` |
| Statistic | `%statistic_deaths%`, `%statistic_player_kills%`       |
| Server    | `%server_online%`, `%server_max_players%`              |
| LuckPerms | `%luckperms_prefix%`, `%luckperms_primary_group_name%` |

```yaml
items:
  profile:
    slot: 4
    item:
      material: PLAYER_HEAD
      player-head: "%player_name%"
      name: "<gold>%player_name%'s Profile"
      lore:
        - "<gray>Health: <red>%player_health%"
        - "<gray>Level: <green>%player_level%"
        - "<gray>Balance: <gold>$%vault_eco_balance_formatted%"
```

A zMenu value can be written inside a PlaceholderAPI placeholder: zMenu writes its values first, then PlaceholderAPI reads the completed placeholder, as in `%math_0_%amount%+1%`.

## Local Placeholders

Define values for one menu file, read as `%key%`:

```yaml
local-placeholders:
  price: "100"
  item-name: "Special Sword"

items:
  shop-item:
    item:
      name: "<gold>%item-name%"
      lore:
        - "<gray>Price: <green>$%price%"
```

## Placeholder Modifiers

zMenu's menu values (command arguments, `%page%`, `%player%`, Bedrock form inputs, dialog inputs...) can be transformed in the placeholder itself, by adding one or more modifiers after a dot:

```yaml
- "<gray>Category: <white>%category.capitalize%"     # weapons -> Weapons
- "<gray>Page <white>%page.pad:2%"                   # 3 -> 03
- "<gray>Name: <white>%name.trim.max:16%"            # modifiers can be chained
- "<gray>Amount: <white>%amount.default:1%"          # 1 when the argument is empty
- "console-command: give %player% diamond %amount.int.safe%"
```

| Modifier | Example | Result |
|----------|---------|--------|
| `upper` / `lower` | `%name.upper%` | Upper / lower case |
| `capitalize` | `%name.capitalize%` | First letter upper case, the rest lower case |
| `trim` | `%name.trim%` | Removes surrounding spaces |
| `length` | `%name.length%` | Number of characters |
| `empty` | `%name.empty%` | `true` when blank |
| `isnumber` | `%amount.isnumber%` | `true` when the value is a number |
| `safe` | `%name.safe%` | Removes `;`, `&`, `§` and line breaks (safe to put in a command) |
| `default:<value>` | `%amount.default:1%` | `<value>` when blank |
| `max:<n>` | `%name.max:16%` | Cut to `<n>` characters |
| `pad:<n>` | `%page.pad:3%` | Left-padded with zeros to `<n>` characters |
| `int`, `round`, `floor`, `ceil` | `%price.round%` | Whole number |
| `abs` | `%value.abs%` | Absolute value |
| `negative`, `even` | `%value.even%` | `true` / `false` |
| `0f`, `1f`, `2f`, `3f` | `%price.2f%` | Number with 0 to 3 decimals |
| `comma` | `%price.comma%` | Thousands separator (`1,234,567`) |
| `add_one`, `remove_one` | `%page.add_one%` | Value + 1 / - 1 |
| `add:<n>`, `sub:<n>` | `%page.add:10%` | Value + n / - n |

An unknown modifier, a missing argument or a numeric modifier applied to a non-numeric value gives an empty result. The old prefixes (`%upper_key%`, `%lower_key%`, `%capitalize_key%`, `%add_one_key%`, `%remove_one_key%`) still work. How number modifiers read and write separators is set by `number-style` in `config.yml` (`auto`, `english` or `european`).

<CalloutContainer type="info">

<CalloutDescription>
Modifiers apply to zMenu's menu values, not to PlaceholderAPI placeholders. For PlaceholderAPI, use the formatting options of the expansion.
</CalloutDescription>

</CalloutContainer>

## PlaceholderAPI Cache

To call PlaceholderAPI less often, you can cache its values in `config.yml`:

```yaml
enable-cache-placeholder-api: false

# How long a value is kept, in milliseconds (1000 = 1 second)
cache-placeholder-api: 20
```

<CalloutContainer type="warning">

<CalloutDescription>
With the cache, PlaceholderAPI values do not update instantly. Only enable it if you have performance issues.
</CalloutDescription>

</CalloutContainer>

## Debugging Placeholders

If a PlaceholderAPI placeholder does not work:

1. Check that PlaceholderAPI is installed: `/papi info`
2. Test the placeholder: `/papi parse me %placeholder_name%`
3. Check the expansion is installed: `/papi list`
4. Install it: `/papi ecloud download <expansion>`, then `/papi reload`

A `%zmenu_…%` placeholder that fails is left as written and its error is logged once in the console.

## Quick Reference

| Category  | Placeholder                                                | Description              |
|-----------|------------------------------------------------------------|--------------------------|
| Player    | `%player%`                                                 | Player name              |
| Page      | `%page%`, `%maxPage%`                                      | Current / max page       |
| Opening   | `%open_<key>%`, `%zmenu_open_<key>%`                       | Opening value            |
| Math      | `%zmenu_math_<expr>%`                                      | Calculate expression     |
| Variable  | `%zmenu_player_value_<key>%`                               | Player variable          |
| Variable  | `%zmenu_server_value_<key>%`, `%zmenu_global_value_<key>%` | Server / global variable |
| Argument  | `%zmenu_argument_<key>%`                                   | Command argument         |
| Global    | `%zmenu_global_placeholders_<key>%`                        | Global value             |
| Time      | `%zmenu_time_unix_timestamp%`                              | Unix time                |
| Item      | `%zmenu_item_<source>:<slot>_<property>%`                  | Item property            |
| Inventory | `%zmenu_player_empty_slots%`                               | Free slots               |
| Inventory | `%zmenu_player_item_count_<MAT>%`                          | Item count               |
| Position  | `%zmenu_player_x%`, `_y%`, `_z%`, `_world%`                | Block and world          |
| Position  | `%zmenu_player_chunk_x%`, `_chunk_z%`                      | Chunk                    |
| Stats     | `%zmenu_statistic_hours_played%`                           | Hours played             |

## Next Steps

- Learn about [Global Placeholders](./global-placeholders)
- Set up [Player Data](./player-data) for variables
- Create dynamic [Requirements](./buttons/button#requirements)
