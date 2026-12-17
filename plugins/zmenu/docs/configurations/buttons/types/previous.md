---
title: PREVIOUS Button
description: Button that navigates to the previous page
---

# PREVIOUS Button Type

The `PREVIOUS` button type goes to the previous page of a paginated inventory.

## Usage

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous Page"
      lore:
        - "<gray>Go to page %zmenu_player_previous_page%"
```

## How It Works

- A left click (or shift + left click) opens the previous page. Any other click type allowed in the menu (right click…) opens the first page.
- On the first page, the button is hidden. If it has an `else`, the `else` is shown instead.
- `PREVIOUS` buttons are permanent by default: they show on every page without `is-permanent: true`. Write `is-permanent: false` to turn that off.
- Changing page keeps the player's history.

See [NEXT](./next#how-pages-work) for how a menu gets its pages.

## Properties

`PREVIOUS` has no key of its own. It accepts every [button key](../button).

## Examples

### Basic Previous Button

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"
      lore:
        - "<gray>Left click: previous page"
        - "<gray>Right click: first page"
    sound: UI_BUTTON_CLICK
```

### Placeholder on the First Page

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

### Full Navigation Bar

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"

  back:
    type: BACK
    slot: 48
    is-permanent: true
    item:
      material: DARK_OAK_DOOR
      name: "<gray><bold>Back"

  page-info:
    slot: 49
    is-permanent: true
    item:
      material: BOOK
      name: "<yellow><bold>Page %page%/%max-page%"

  close:
    slot: 50
    is-permanent: true
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"

  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next →"
```

## Related Button Types

- [NEXT](./next) - Go to the next page
- [JUMP](./jump) - Go to a given page
- [PAGINATION_NEXT / PAGINATION_PREVIOUS](./pagination-next-previous) - Page through one list of the menu only

## Next Steps

- See [JUMP](./jump) for direct page navigation
- View all [Button Types](./none)
