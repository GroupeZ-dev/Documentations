---
title: HOME Button
description: Button that returns to the first inventory in history
---

# HOME Button Type

The `HOME` button type returns the player to the very first inventory of their navigation history. This is useful for deep menu trees where players want to go back to the start.

## Usage

```yaml
items:
  home:
    type: HOME
    slot: 49
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
      lore:
        - "<gray>Return to the first menu"
```

## How It Works

Unlike [BACK](./back), which goes one step back, `HOME` goes straight to the first inventory and starts a new history:

1. Player opens Menu A (root)
2. Player navigates: A → B → C → D
3. Player clicks HOME → Menu A opens, on page 1
4. The history is now empty

If the history is empty (the player is on the first menu), clicking `HOME` does nothing. The history belongs to the player who clicks.

## Difference from BACK and MAINMENU

| Button | Behavior |
|--------|----------|
| `BACK` | Goes to the previous inventory, on the page the player left |
| `HOME` | Goes to the first inventory of the history |
| `MAINMENU` | Opens the main menu of `config.yml` (may be another menu) |

## Properties

`HOME` has no key of its own. It accepts every [button key](../button).

## Examples

### Basic Home Button

```yaml
items:
  home:
    type: HOME
    slot: 49
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
    sound: ENTITY_ENDERMAN_TELEPORT
```

### Navigation Bar with Home

```yaml
items:
  back:
    type: BACK
    slot: 45
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>← Back"
    sound: UI_BUTTON_CLICK

  previous:
    type: PREVIOUS
    slot: 47
    item:
      material: ARROW
      name: "<gray>Previous"

  home:
    type: HOME
    slot: 49
    is-permanent: true
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
    sound: UI_BUTTON_CLICK

  next:
    type: NEXT
    slot: 51
    item:
      material: ARROW
      name: "<gray>Next"

  close:
    slot: 53
    is-permanent: true
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"
```

### Conditional Home Button

Only show it when the player is not on the first menu:

```yaml
items:
  home:
    type: HOME
    slot: 49
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_previous_inventories%"
          action: SUPERIOR
          value: 0
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

## When to Use

Use `HOME` buttons when:
- You have deep menu trees (3+ levels)
- Players need a quick way to restart navigation
- Your menus branch into many categories

## Related Button Types

- [BACK](./back) - Go back one step
- [MAINMENU](./mainmenu) - Open the configured main menu
- [INVENTORY](./inventory) - Open a specific inventory

## Next Steps

- Learn about [MAINMENU](./mainmenu) buttons
- See the [JUMP](./jump) button for page navigation
- View all [Button Types](./none)
