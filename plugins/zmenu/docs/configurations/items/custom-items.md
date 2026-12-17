---
title: Custom Items
description: Define standalone custom items in the items folder and give them to players
---

# Custom Items

Beside the items you display inside menus, zMenu can manage **standalone custom items**: real items that live in a player's inventory. They are defined in the `items/` folder, given out with a command (or from a menu button), and can carry [mechanics](./mechanics) such as being given on the first join.

Because they are stored with a hidden id, zMenu can also **recognise them later** and **keep them up to date**: edit an item's name or lore, reload, and every copy already in players' inventories is rebuilt.

## Turning custom items on or off

Custom items are a **feature** of `config.yml`, enabled by default:

```yaml
features:
  custom-items: true
```

With `custom-items: false`, zMenu registers nothing for them: the `items/` folder is not loaded, the mechanics (`itemjoin`, `on-click`) do nothing, items are not updated on join or reload, and `/zm giveitem` is not registered.

<CalloutContainer type="warning">

<CalloutTitle>Restart required</CalloutTitle>

<CalloutDescription>
Features are read when the server starts. Restart the server after changing them: `/zm reload` only warns that a feature changed. See [config.yml](../config-yml).
</CalloutDescription>

</CalloutContainer>

## The `items/` folder

Custom items are loaded from:

```
plugins/zMenu/items/
```

It is created on first start with a `default-items.yml` example inside.

- You can create **as many `.yml` files** as you want (e.g. `weapons.yml`, `tools.yml`, `events.yml`) to organise your items.
- **Subfolders are supported**: every `.yml` file found anywhere under `items/` is loaded.
- Each item is identified by an **item id**: the top-level YAML key. Ids must be unique across all files.

## Defining an item

Every top-level key is an item id, and its content uses the **same format as menu items** (see [Item Configuration](./item)): materials from hooked plugins, [components](./components), enchantments, placeholders, and everything else the item loader supports.

```yaml
# plugins/zMenu/items/weapons.yml

legendary-sword:
  material: DIAMOND_SWORD
  name: "<aqua><bold>Legendary Sword"
  lore:
    - "<gray>A blade of pure power."
  enchantments:
    - SHARPNESS,5
  flags:
    - HIDE_ENCHANTS
  glow: true
```

The default file that ships with the plugin shows the minimal structure:

```yaml
# plugins/zMenu/items/default-items.yml
#<item-id>:
#  name: ... # Same format use for items in menu
#  mechanics:
#    <mechanic-id>:
#      ... # Depending on the mechanic

first-item:
  name: "&aFirst Item"
  lore:
    - "&7This is the first item"
    - "&7in the default items file."
```

### Item options

Custom items accept two extra options placed directly under the item id.

| Option              | Type    | Default | Description |
|---------------------|---------|---------|-------------|
| `save-owner-in-pdc` | Boolean | `true`  | Store the receiver as the item's **owner**. Placeholders in the name and lore are then always rendered for that owner (see [Owner and placeholders](#owner-and-placeholders)). |
| `skip-item-update`  | Boolean | `false` | When `true`, copies already in inventories are **never rebuilt** on join or reload. Use it for items players may customise and keep as they are. |

```yaml
legendary-sword:
  material: DIAMOND_SWORD
  name: "<aqua><bold>Legendary Sword"
  save-owner-in-pdc: true
  skip-item-update: false
```

## Giving items

### `/zm giveitem`

```
/zm giveitem <item-id> [player]
```

- `<item-id>`: the id defined in your `items/` files (tab-completed).
- `[player]`: optional online target; defaults to yourself when run in-game.

| | |
|-|-|
| **Permission** | `zmenu.give.item` |
| **Give to yourself** | `/zm giveitem legendary-sword` |
| **Give to someone else** | `/zm giveitem legendary-sword Notch` |

### From a menu button

There is no dedicated "give custom item" action: run `zm giveitem` with a `console_command` [action](../buttons/actions).

```yaml
buttons:
  claim-reward:
    material: CHEST
    name: "<green>Claim your sword"
    slot: 13
    actions:
      - type: console_command
        commands:
          - "zm giveitem legendary-sword %player%"
```

The command runs from the console, so the clicking player does not need the `zmenu.give.item` permission.

## Keeping items up to date

Custom items are stamped with a hidden id. zMenu checks the copies in a player's inventory **when the player joins** and **when you run `/zm reload`** (for every online player):

- **The item id is loaded**: the copy is rebuilt from the current configuration (keeping its amount), so changes to the name, lore, enchantments, etc. reach existing copies, unless `skip-item-update: true`.
- **The item id is not loaded** (deleted, or its file has an error): the copy is left as it is and keeps its id, so it is updated again once the item is back.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
A copy whose id is not loaded is no longer turned into a plain item: an error in `items/*.yml` no longer strips the id from every copy. Fix the file and reload.
</CalloutDescription>

</CalloutContainer>

### Owner and placeholders

Placeholders inside the name and lore depend on `save-owner-in-pdc`:

- **`save-owner-in-pdc: true`** (default): the item is bound to the player it was given to. Placeholders render for that **owner**, and the copy is only updated while the owner is online.
- **`save-owner-in-pdc: false`**: the item is generic. Placeholders render for the player whose inventory holds it.

## Mechanics

An item can have **mechanics**: behaviours added under a `mechanics:` section. zMenu ships `itemjoin` (give on join, lock to a slot) and `on-click` (run actions when the item is used):

```yaml
starter-map:
  material: FILLED_MAP
  name: "<yellow>Server Guide"
  mechanics:
    itemjoin:
      give-first-join: true
      fixed-slot: 8
      prevent-inventory-modification: true
```

See [Item Mechanics](./mechanics) for every mechanic and its options.

## Next Steps

- Configure the item itself with [Item Configuration](./item)
- Give items behaviour with [Item Mechanics](./mechanics)
- Add [Actions](../buttons/actions) to a button to give items on click
