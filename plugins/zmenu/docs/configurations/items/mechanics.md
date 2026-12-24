---
title: Item Mechanics
description: Give custom items behaviour with mechanics such as itemjoin and on-click
---

# Item Mechanics

[Custom items](./custom-items) defined in the `plugins/zMenu/items/` folder can be given **mechanics**: behaviours attached to the item. zMenu stores the item id on each copy, so the mechanic recognises it later.

zMenu ships two mechanics, both registered by default: [`itemjoin`](#itemjoin) and [`on-click`](#on-click). Addons can add more. An unknown mechanic id logs a "No MechanicFactory found" warning with the list of available mechanics.

<CalloutContainer type="info">

<CalloutDescription>
Mechanics only work while the `custom-items` feature is enabled in `config.yml` (it is by default). See [Custom Items](./custom-items#turning-custom-items-on-or-off).
</CalloutDescription>

</CalloutContainer>

## Item File Structure

```yaml
# plugins/zMenu/items/default-items.yml
<item-id>:
  name: "<green>My Item"
  lore:
    - "<gray>A special item"
  mechanics:
    <mechanic-id>:
      # options depend on the mechanic
```

## itemjoin

The `itemjoin` mechanic controls **when the item is given** and **how it is locked** in the player's inventory.

```yaml
server-guide:
  material: FILLED_MAP
  name: "<yellow>Server Guide"
  lore:
    - "<gray>Everything you need to get started."
  mechanics:
    itemjoin:
      give-first-join: true
      fixed-slot: 8
      prevent-inventory-modification: true
```

### Options

| Option                           | Type             | Default | Description |
|----------------------------------|------------------|---------|-------------|
| `give-first-join`                | Boolean          | `false` | Give the item the **first time** a player ever joins the server. |
| `give-first-world-join`          | String or List   | none    | Give the item the first time a player enters one of these worlds (on join or on a world change). |
| `fixed-slot`                     | Integer          | `-1`    | Inventory slot the item is put in and locked to. `-1` disables it; valid range is `0` to `36`. |
| `prevent-inventory-modification` | Boolean          | `true`  | Lock the item in its `fixed-slot`. |

### Fixed slot

When an item has a `fixed-slot` **and** `prevent-inventory-modification: true`:

- It is given **into that slot**. If another item was there, that item moves to a free slot, or drops on the ground when the inventory is full.
- It stays in its slot whatever menu or container is open: clicking it, moving it with a number key, swapping it to the off-hand, dragging it, dropping it and putting it in an item frame are all cancelled.

Without a `fixed-slot` (or with `prevent-inventory-modification: false`), the item is simply added to the inventory and can be moved freely.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The item that was in the fixed slot is no longer deleted: it moves to another slot, or drops when the inventory is full.
</CalloutDescription>

</CalloutContainer>

### First join of a world

`give-first-world-join` takes one world name or a list. The worlds a player has visited are stored in the database, so the item is never given twice for the same world.

```yaml
nether-kit:
  material: FIRE_CHARGE
  name: "<gold>Nether Survival Kit"
  mechanics:
    itemjoin:
      give-first-world-join:
        - world_nether
```

## on-click

The `on-click` mechanic runs zMenu actions when the player left- or right-clicks with the item in hand.

```yaml
magic-wand:
  name: "<light_purple>Magic Wand"
  material: BLAZE_ROD
  mechanics:
    on-click:
      cooldown: 3
      cancel-event: true
      click-target: both
      click-types:
        - RIGHT
        - SHIFT_RIGHT
      click-requirements:
        wand-permission:
          requirements:
            - type: permission
              permission: "server.wand"
          deny:
            - type: message
              messages:
                - "<red>You can't use this wand."
      actions:
        - type: message
          messages:
            - "<light_purple>Poof!"
        - type: player_command
          commands:
            - "spawn"
```

### Options

| Option               | Type    | Default | Description |
|----------------------|---------|---------|-------------|
| `cooldown`           | Integer | `0`     | Seconds between activations, per player (`0` = no cooldown). |
| `cancel-event`       | Boolean | `false` | Cancel the interaction (e.g. to stop block placement or item use). |
| `click-target`       | String  | `both`  | What the player must click: `air`, `block`, `entity` (a mob, a player, an armor stand...), `both` (air and block) or `any` (everything). `target` works too. |
| `click-types`        | List    | all     | Which clicks trigger it: `LEFT`, `RIGHT`, `SHIFT_LEFT`, `SHIFT_RIGHT` (sneaking gives the `SHIFT_` variants). Empty, `ALL` or `ANY` means every click. `clicks` works too. |
| `hand`               | String  | `main`  | The hand that holds the item: `main`, `off` or `any`. |
| `uses`               | Integer | none    | How many times the item works before it disappears. `%uses%` and `%max-uses%` work in its name and lore. The interaction is then always cancelled. An `open-with-item` with `uses` and the same item shares this count. |
| `last-use-actions`   | List    | none    | [Actions](../buttons/actions) run after the `actions` of the last use. |
| `click-requirements` | Section | none    | [Requirements](../requirements) checked before the actions. |
| `actions`            | List    | none    | [Actions](../buttons/actions) run on click. |

### Click requirements

`click-requirements` uses the same format as the `click-requirement` of a button: each sub-section (its name is free) has `requirements`, and optionally `deny`, `success`, `clicks` and `minimum-requirement`. A sub-section with `clicks` is only checked for those click types.

All sub-sections must pass; if one fails, its `deny` actions run and the `actions` do **not** run. The cooldown does not start then, but `cancel-event` still applies.

A click that another plugin denies, such as in a protected area, does nothing.

A custom item can also open an inventory, with the [`item-id`](../inventories/inventory#use-a-custom-item) of its `open-with-item`.

<CalloutContainer type="info">

<CalloutTitle>Fixed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`on-click` is registered by default, its `actions` no longer run when its `click-requirements` fail, and a click no longer runs it twice (once per hand).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutDescription>
No menu is open when `on-click` runs, so menu placeholders (page, menu values) are not available in its requirements and actions.
</CalloutDescription>

</CalloutContainer>

## Next Steps

- Learn how items are defined and given in [Custom Items](./custom-items)
- Configure the item itself with [Item Configuration](./item)
- Learn about [Actions](../buttons/actions) you can run
- Set up [Requirements](../requirements) for conditional behaviour
