---
title: BACK Button
description: Button that returns to the previous inventory
---

# BACK Button Type

The `BACK` button type returns the player to the inventory they opened before, on the page they left it. zMenu keeps a history of opened inventories for each player.

## Usage

```yaml
items:
  back:
    type: BACK
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>Back"
      lore:
        - "<gray>Return to previous menu"
```

## How It Works

1. Player opens Menu A and goes to page 2
2. Player clicks to open Menu B (history: [Menu A page 2])
3. Player clicks to open Menu C (history: [Menu A page 2, Menu B])
4. Player clicks BACK → Menu B opens
5. Player clicks BACK → Menu A opens on page 2

If the history is empty, clicking a `BACK` button does nothing. Values given to a menu when it was opened (the `data` of the `inventory` action) come back with it.

The history belongs to the player who clicks: two players opening the same menu each go back to their own previous menu.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`BACK` now returns to the page the player left instead of page 1, and reads the history of the player who clicks (it was shared between players).
</CalloutDescription>

</CalloutContainer>

## Properties

`BACK` has no key of its own. It accepts every [button key](../button) (`slot`, `item`, `sound`, `is-permanent`, `view-requirement`…).

## Examples

### Basic Back Button

```yaml
items:
  back:
    type: BACK
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>Back"
    sound: UI_BUTTON_CLICK
```

### Permanent Back Button

```yaml
items:
  back:
    type: BACK
    slot: 45
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>Back"
```

This shows the back button on every page of a paginated inventory.

### Conditional Back Button

Only show the back button when there is a previous inventory:

```yaml
items:
  back:
    type: BACK
    slot: 45
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_previous_inventories%"
          action: SUPERIOR
          value: 0
    item:
      material: ARROW
      name: "<red><bold>Back"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

### Bottom Navigation Bar

```yaml
items:
  back:
    type: BACK
    slot: 48
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>Back"

  info:
    slot: 49
    is-permanent: true
    item:
      material: BOOK
      name: "<yellow><bold>Page %page%/%max-page%"

  home:
    type: HOME
    slot: 50
    is-permanent: true
    item:
      material: NETHER_STAR
      name: "<gold><bold>Home"
```

## Alternative: Using Actions

The `back` action does the same from any button:

```yaml
items:
  back:
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>Back"
    actions:
      - type: back
```

## Best Practices

1. **Place consistently** - Put back buttons in the same slot in all menus
2. **Use clear icons** - Arrows or left-pointing heads
3. **Add sounds** for feedback
4. **Add HOME** for deep menu trees
5. **Use `is-permanent: true`** in paginated menus

## Related Button Types

- [HOME](./home) - Return to the first inventory in history
- [MAINMENU](./mainmenu) - Open the configured main menu
- [INVENTORY](./inventory) - Open a specific inventory

## Next Steps

- Learn about [HOME](./home) buttons
- See [PREVIOUS](./previous) for page navigation
- View all [Button Types](./none)
