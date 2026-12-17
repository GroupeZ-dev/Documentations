---
title: JUMP Button
description: Button that jumps to a specific page
---

# JUMP Button Type

The `JUMP` button type opens a given page of the current inventory.

## Usage

```yaml
items:
  go_to_page_5:
    type: JUMP
    slot: 49
    to-page: 5
    item:
      material: PAPER
      name: "<yellow><bold>Go to Page 5"
```

## How It Works

- A click opens the page `to-page`, once, and keeps the player's history (a [BACK](./back) button still works after it).
- On its own page, the button is hidden. If it has an `else`, the `else` is shown instead: use it to highlight the current page.
- Unlike `NEXT` and `PREVIOUS`, a `JUMP` button is not permanent by default. Add `is-permanent: true` to show it on every page.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`JUMP` opened the next page and then its own page (two openings for one click) and dropped the history. It now opens its page once and keeps the history, like `NEXT` and `PREVIOUS`.
</CalloutDescription>

</CalloutContainer>

## Properties

### to-page

**Required.** The page number to open. Alias: `toPage`.

```yaml
items:
  jump:
    type: JUMP
    slot: 0
    to-page: 3
```

## Examples

### Page Index with Current Page

```yaml
items:
  page_1:
    type: JUMP
    slot: 45
    to-page: 1
    is-permanent: true
    item:
      material: PAPER
      amount: 1
      name: "<gray>Page 1"
    else:
      item:
        material: ENCHANTED_BOOK
        amount: 1
        name: "<yellow><bold>Page 1 <gray>(Current)"

  page_2:
    type: JUMP
    slot: 46
    to-page: 2
    is-permanent: true
    item:
      material: PAPER
      amount: 2
      name: "<gray>Page 2"
    else:
      item:
        material: ENCHANTED_BOOK
        amount: 2
        name: "<yellow><bold>Page 2 <gray>(Current)"
```

### Category Navigation

Jump to the sections of a large inventory:

```yaml
items:
  weapons:
    type: JUMP
    slot: 0
    to-page: 1
    is-permanent: true
    item:
      material: DIAMOND_SWORD
      name: "<aqua><bold>Weapons"

  armor:
    type: JUMP
    slot: 1
    to-page: 3
    is-permanent: true
    item:
      material: DIAMOND_CHESTPLATE
      name: "<blue><bold>Armor"

  tools:
    type: JUMP
    slot: 2
    to-page: 5
    is-permanent: true
    item:
      material: DIAMOND_PICKAXE
      name: "<green><bold>Tools"
```

### Hide Pages That Do Not Exist

```yaml
items:
  page_3:
    type: JUMP
    slot: 47
    to-page: 3
    is-permanent: true
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_max_page%"
          action: SUPERIOR_OR_EQUAL
          value: 3
    item:
      material: PAPER
      amount: 3
      name: "<gray>Page 3"
```

## Limitations

- The page number is fixed in the configuration.

## Related Button Types

- [NEXT](./next) - Go to the next page
- [PREVIOUS](./previous) - Go to the previous page
- [INVENTORY](./inventory) - Open another inventory (`to-page` too)

## Next Steps

- See [NEXT](./next) and [PREVIOUS](./previous) for page-by-page navigation
- View all [Button Types](./none)
