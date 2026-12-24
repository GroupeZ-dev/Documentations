---
title: MAINMENU Button
description: Button that opens the configured main menu
---

# MAINMENU Button Type

The `MAINMENU` button type opens the inventory set as the main menu in `config.yml`.

<CalloutContainer type="warning">

<CalloutTitle>Type name</CalloutTitle>

<CalloutDescription>
Write `type: MAINMENU` (or `mainmenu`), in one word. `MAIN_MENU` is not a button type and the button fails to load.
</CalloutDescription>

</CalloutContainer>

## Configuration

First, set the main menu in `config.yml` (default: `basic_inventory`). You can also change it in game with `/zm settings`.

```yaml
# config.yml
main-menu: "main"  # Name of the main menu inventory
```

If your server has no main menu, set `main-menu: ""`. The button then closes the menu and tells the player there is no main menu (message `inventory-open-error-no-main-menu`), and the swap-hand key swaps the items as usual.

## Usage

```yaml
items:
  main-menu:
    type: MAINMENU
    slot: 49
    item:
      material: NETHER_STAR
      name: "<gold><bold>Main Menu"
      lore:
        - "<gray>Return to the main menu"
```

## Difference from HOME

| Button | Behavior |
|--------|----------|
| `HOME` | Returns to the first inventory the player opened |
| `MAINMENU` | Always opens the inventory set in `config.yml` |

**Example scenario:**
- Player opens the Shop menu directly with `/zm open shop`
- Player navigates: Shop → Swords → Diamond Sword Details
- `HOME` returns to Shop (first opened)
- `MAINMENU` opens the configured main menu (e.g. `main`)

## Properties

`MAINMENU` has no key of its own. It accepts every [button key](../button).

## Examples

### Basic Main Menu Button

```yaml
items:
  main-menu:
    type: MAINMENU
    slot: 49
    item:
      material: NETHER_STAR
      name: "<gold><bold>Main Menu"
    sound: UI_BUTTON_CLICK
```

### In a Navigation Bar

```yaml
items:
  back:
    type: BACK
    slot: 45
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>Back"

  main-menu:
    type: MAINMENU
    slot: 49
    is-permanent: true
    item:
      material: NETHER_STAR
      name: "<gold><bold>Main Menu"

  close:
    slot: 53
    is-permanent: true
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"
```

To share such a bar between menus, put it in an inventory pattern (see [Patterns](../../patterns)).

## When to Use

Use `MAINMENU` buttons when:
- You have a central hub menu players should reach from anywhere
- Players may open sub-menus directly with commands
- You want the same navigation in every menu

## Related Button Types

- [HOME](./home) - Return to the first opened inventory
- [BACK](./back) - Go back one step
- [INVENTORY](./inventory) - Open a specific inventory

## Next Steps

- Learn about the [SWITCH](./switch) button type
- Create [Patterns](../../patterns) for reusable navigation
- View all [Button Types](./none)
