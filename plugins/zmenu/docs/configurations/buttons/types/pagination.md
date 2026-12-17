---
title: PAGINATION Button
description: Display paginated content in your menus
---

# PAGINATION Button Type

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ Required</CalloutTitle>

<CalloutDescription>
This button type requires [zMenu+](../../../zmenu-plus) to work.
</CalloutDescription>

</CalloutContainer>

The `PAGINATION` button type shows a list of elements across the pages of the menu. Each element is drawn with the button's `item`, using the element's values as placeholders. When there are more elements than slots, the menu gets more pages: use [NEXT](./next) and [PREVIOUS](./previous) to move between them.

## Usage

```yaml
items:
  paginated-items:
    type: PAGINATION
    slots:
      - 10-16
      - 19-25
      - 28-34
    elements:
      - display_name: "Diamond"
      - display_name: "Emerald"
    item:
      material: STONE
      name: "<gray>%display_name%"
```

## Configuration

| Property | Description | Required |
|----------|-------------|----------|
| `type` | Must be `PAGINATION` | Yes |
| `slots` | Slots where the elements appear | Yes |
| `elements` | List of elements; each key of an element is a placeholder | Yes |
| `item` | Item drawn for each element | Yes |

Each element can also have a `view-requirement`: an element whose requirement fails is skipped, and does not count in the number of pages.

<CalloutContainer type="info">

<CalloutDescription>
If a value of an element is a list (for example for lore), its lines are joined with line breaks. A lore line holding such a placeholder becomes several lines.
</CalloutDescription>

</CalloutContainer>

A `PAGINATION` button is permanent: it shows on every page.

## Example

```yaml
size: 54
name: "<dark_gray>Paginated Menu"

items:
  content:
    type: PAGINATION
    slots:
      - 10-16
      - 19-25
      - 28-34
    elements:
      - display_name: "Diamond"
        lore_value: "Valuable"
      - display_name: "Emerald"
        lore_value: "Traded"
      - display_name: "Netherite"
        lore_value: "Rare"
        view-requirement:
          requirements:
            - type: permission
              permission: "shop.netherite"
    item:
      material: PAPER
      name: "<yellow><bold>%display_name%"
      lore:
        - "<gray>This item is %lore_value%"
        - "<dark_gray>#%current%"

  previous:
    type: PREVIOUS
    slot: 48
    item:
      material: ARROW
      name: "<red><bold>Previous Page"

  next:
    type: NEXT
    slot: 50
    item:
      material: ARROW
      name: "<green><bold>Next Page"
```

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%index%` | Position of the element in the list, from 0 |
| `%current%` | Position of the element in the list, from 1 |
| `%<key>%` | Each key of the element |
| `%page%` | Current page number |
| `%max-page%` | Number of pages |

## Next Steps

- Learn about [DYNAMIC_PAGINATION](./dynamic-pagination) for a range of numbers
- See [NEXT](./next) and [PREVIOUS](./previous) for navigation buttons
