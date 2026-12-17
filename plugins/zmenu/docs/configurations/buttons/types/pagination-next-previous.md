---
title: PAGINATION_NEXT / PAGINATION_PREVIOUS Buttons
description: Buttons that page through one list of a menu without changing the menu page
---

# PAGINATION_NEXT and PAGINATION_PREVIOUS Button Types

Some paginated buttons keep their own page instead of using the pages of the menu: several lists can be shown in the same menu, each with its own page. Each such list has a **context id**. `PAGINATION_NEXT` and `PAGINATION_PREVIOUS` move one of these lists to its next or previous page, and leave the menu on its current page.

These lists come from plugins that add paginated buttons with the zMenu API (see [Paginated Buttons](../../../development/api-paginate-button) for developers). For the pages of the menu itself, use [NEXT](./next) and [PREVIOUS](./previous).

## Usage

```yaml
items:
  list-previous:
    type: PAGINATION_PREVIOUS
    slot: 45
    context-id: "my_list"
    item:
      material: ARROW
      name: "<red>Previous"

  list-next:
    type: PAGINATION_NEXT
    slot: 53
    context-id: "my_list"
    item:
      material: ARROW
      name: "<green>Next (%zmenu_pagination_page_one_indexed_my_list%/%zmenu_pagination_max_page_my_list%)"
```

## Properties

### context-id

**Required.** The context id of the list to move, as set by the paginated button of the menu. Without it, the button is not loaded and an error is logged.

---

### only-refresh-button

When `true`, only the list is drawn again after a page change. When `false` (default), the whole menu is opened again on the same page.

```yaml
items:
  list-next:
    type: PAGINATION_NEXT
    slot: 53
    context-id: "my_list"
    only-refresh-button: true
    item:
      material: ARROW
      name: "<green>Next"
```

## How It Works

- The page of each list is kept per player and per context id while the menu is open.
- `PAGINATION_NEXT` does nothing on the last page of the list, `PAGINATION_PREVIOUS` does nothing on its first page.
- Both buttons are permanent: they show on every page of the menu.
- If the menu has no paginated button with this context id, a click does nothing.
- The `reset-pagination` action can bring a list back to its first page (see [Actions](../actions)).

## Placeholders

Replace `<id>` with the context id:

| Placeholder | Description |
|-------------|-------------|
| `%zmenu_pagination_page_<id>%` | Current page of the list, from 0 |
| `%zmenu_pagination_page_one_indexed_<id>%` | Current page of the list, from 1 |
| `%zmenu_pagination_next_page_<id>%` | Next page of the list, counted from 1 |
| `%zmenu_pagination_previous_page_<id>%` | Previous page of the list, counted from 0 |
| `%zmenu_pagination_max_page_<id>%` | Number of pages of the list |

## Related Button Types

- [NEXT](./next) and [PREVIOUS](./previous) - Change the page of the menu
- [PAGINATION](./pagination) - A list that uses the pages of the menu (zMenu+)
