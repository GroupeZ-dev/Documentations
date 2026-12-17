---
title: NEXT Button
description: Button that navigates to the next page
---

# NEXT Button Type

The `NEXT` button type goes to the next page of a paginated inventory.

## Usage

```yaml
items:
  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next Page →"
      lore:
        - "<gray>Go to page %zmenu_player_next_page%"
```

## How It Works

- A left click (or shift + left click) opens the next page. Any other click type allowed in the menu (right click…) opens the last page.
- On the last page, the button is hidden. If it has an `else`, the `else` is shown instead.
- `NEXT` buttons are permanent by default: they show on every page without `is-permanent: true`. Write `is-permanent: false` to turn that off.
- Changing page keeps the player's history, so a [BACK](./back) button still works after it.

## How Pages Work

A menu has as many pages as it needs for its buttons:

- a button with `page: 3` (or `slot: "3-13"`) gives the menu at least 3 pages;
- a pagination button (`PAGINATION` from zMenu+, or one added by another plugin) adds the pages its elements need.

```yaml
items:
  first-page-item:
    slot: 13
    item:
      material: DIAMOND

  second-page-item:
    slot: 13
    page: 2
    item:
      material: EMERALD

  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green>Next"
```

## Properties

`NEXT` has no key of its own. It accepts every [button key](../button).

## Examples

### Navigation Pair (Previous & Next)

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"
    sound: UI_BUTTON_CLICK

  page-info:
    slot: 49
    is-permanent: true
    item:
      material: PAPER
      name: "<yellow><bold>Page %page%/%max-page%"

  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next →"
      lore:
        - "<gray>Left click: next page"
        - "<gray>Right click: last page"
    sound: UI_BUTTON_CLICK
```

### Placeholder on the Last Page

```yaml
items:
  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next →"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

On the last page, the gray pane is shown instead of the arrow.

## Placeholders for Pagination

| Placeholder | Description |
|-------------|-------------|
| `%page%` | Current page number |
| `%maxPage%` / `%max-page%` | Number of pages |
| `%zmenu_player_page%` | Current page (PlaceholderAPI) |
| `%zmenu_player_max_page%` | Number of pages (PlaceholderAPI) |
| `%zmenu_player_next_page%` | Next page number |
| `%zmenu_player_previous_page%` | Previous page number (`0` on the first page) |

## Best Practices

1. **Add page info** between the Previous and Next buttons
2. **Use sounds** for feedback when changing pages
3. **Use `else`** to keep the bar full on the last page
4. **Place consistently** in the bottom row (slots 45 and 53)

## Related Button Types

- [PREVIOUS](./previous) - Go to the previous page
- [JUMP](./jump) - Go to a given page
- [PAGINATION_NEXT / PAGINATION_PREVIOUS](./pagination-next-previous) - Page through one list of the menu only

## Next Steps

- Learn about [PREVIOUS](./previous) buttons
- See [JUMP](./jump) for direct page navigation
- View all [Button Types](./none)
