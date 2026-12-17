---
title: ITEM_DRAG Button
description: A slot where the player can put an item
---

# ITEM_DRAG Button Type

The `ITEM_DRAG` button type makes a slot of the menu where the player can put one of their items, for example to repair, sell or upgrade it. Other buttons can read the item with placeholders and change it with actions.

## Usage

```yaml
items:
  drop-here:
    type: ITEM_DRAG
    slot: 22
    item:
      material: ANVIL
      name: "<gray>Put an item here"
    check-item:
      type: MATERIAL
      item:
        material: STONE_PICKAXE
    error-item:
      duration: 30
      item:
        material: BARRIER
        name: "<red>This item is not accepted"
```

## How It Works

- While the slot is empty, it shows the button's `item`.
- The player puts an item in by clicking the slot with it on the cursor. The item is accepted when it passes `check-item` and `rule`. With neither, any item is accepted.
- A refused item stays on the cursor, and the `error-item` is shown in the slot for a moment.
- The player can take their item back by clicking it.
- When the menu closes, the item in the slot is given back to the player. What does not fit in their inventory is dropped at their feet; if the player died, it is dropped where they died.
- A short moment after an item is put in or taken out, every button with [`refresh-on-drag: true`](../button#refresh-on-drag) is rebuilt.

Shift-clicks and double clicks in the player's inventory never move items into the menu: the player must put the item in the slot themselves.

## Properties

### check-item

The item the player puts in must look like this one. Alias: `check_item`.

| Key | Description | Default |
|-----|-------------|---------|
| `item` | The item to compare with (see [Item Configuration](../../items/item)) | — |
| `type` | How to compare: `full`, `material`, `name`, `lore`, `modelId`, `itemModel` | `full` |

An unknown `type` logs a warning and uses `full`.

---

### rule

An [item rule](../../item-rules) the item must match.

```yaml
items:
  diamond-slot:
    type: ITEM_DRAG
    slot: 13
    item:
      material: LIGHT_GRAY_STAINED_GLASS_PANE
      name: "<gray>Put a diamond here"
    rule:
      type: material
      materials:
        - DIAMOND
```

If the rule is invalid, a warning is logged when the menu loads and the slot refuses every item.

---

### error-item

The item shown in the slot when an item is refused. Alias: `error_item`.

| Key | Description | Default |
|-----|-------------|---------|
| `item` | The item to show | — |
| `duration` | How long it stays, in ticks | `20` |
| `use-cache` | Reuse the built item (alias `use_cache`) | `true` |

## Example: Repair Station

```yaml
name: "<dark_gray>Repair"
size: 36

items:
  item-slot:
    type: ITEM_DRAG
    slot: 22
    item:
      material: ANVIL
      name: "<gray>Put a pickaxe here"
    check-item:
      type: MATERIAL
      item:
        material: STONE_PICKAXE
    error-item:
      duration: 30
      item:
        material: BARRIER
        name: "<red>Only stone pickaxes"

  repair:
    slot: 14
    refresh-on-drag: true
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_item_inventory:22_is_player_item%"
          value: true
          action: BOOLEAN
    item:
      material: ANVIL
      name: "<green>Repair your item"
      lore:
        - "<gray>Durability to repair: %zmenu_item_inventory:22_max_dura%"
    actions:
      - type: item_edit
        slot: "inventory:22"
        item:
          durability: 0
    else:
      item:
        material: BARRIER
        name: "<red>Put an item first"
```

The file `inventories/examples/item_drag.yml` created by zMenu shows this example.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Items put in an `ITEM_DRAG` slot are no longer lost or given twice: they are given back when the menu closes on any page, when the server stops, when the player leaves or dies, and a hotbar or off-hand key can no longer put an item in a filled slot without the `check-item` or `rule` check.
</CalloutDescription>

</CalloutContainer>

## Related Pages

- [Item Rules](../../item-rules) - The rules a dropped item can be checked with
- [Button Configuration](../button#refresh-on-drag) - `refresh-on-drag`
- [Requirements](../../requirements) - `check-inventory` and `item-rule` requirements
