---
title: INVENTORY Button
description: Button that opens another inventory
---

# INVENTORY Button Type

The `INVENTORY` button type opens another inventory when clicked. The inventory the player leaves is added to their history, so a [BACK](./back) button in the new inventory brings them back to it, on the page they left.

## Usage

```yaml
items:
  open-shop:
    type: INVENTORY
    slot: 13
    inventory: "shop"
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Shop"
      lore:
        - "<gray>Click to open the shop"
```

## Properties

### inventory

**Required.** The name of the inventory to open: its file name without `.yml` in the `inventories/` folder.

```yaml
items:
  open-menu:
    type: INVENTORY
    slot: 0
    inventory: "my_other_menu"
```

When `enable-inventory-paths` is on in `config.yml`, an inventory in a sub-folder is named by its path: `inventories/admin/shop.yml` is `admin/shop`.

If the inventory does not exist, the player's menu closes and they get the "inventory not found" message.

---

### plugin

Open an inventory registered by another plugin.

```yaml
items:
  open-external:
    type: INVENTORY
    slot: 0
    inventory: "external_menu"
    plugin: "OtherPlugin"
```

---

### arguments

Set command arguments for the player before the inventory opens. Each entry is `name:value`; the target inventory reads it with `%zmenu_argument_<name>%`. Placeholders are read in the value.

```yaml
items:
  open_with_args:
    type: INVENTORY
    slot: 0
    inventory: "category_menu"
    arguments:
      - "category:swords"
      - "owner:%player%"
```

In `category_menu`, `%zmenu_argument_category%` gives `swords`.

---

### to-page

Open the inventory at a given page (default: `1`). Alias: `toPage`.

```yaml
items:
  open_page_3:
    type: INVENTORY
    slot: 0
    inventory: "paginated_menu"
    to-page: 3
```

## Examples

### Basic Menu Navigation

```yaml
items:
  shop:
    type: INVENTORY
    slot: 11
    inventory: "shop"
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Shop"
      lore:
        - "<gray>Buy and sell items"
        - ""
        - "<yellow>▸ Click to open"

  warps:
    type: INVENTORY
    slot: 13
    inventory: "warps"
    item:
      material: ENDER_PEARL
      name: "<dark_purple><bold>Warps"
      lore:
        - "<gray>Teleport around the world"
        - ""
        - "<yellow>▸ Click to open"

  settings:
    type: INVENTORY
    slot: 15
    inventory: "settings"
    item:
      material: COMPARATOR
      name: "<red><bold>Settings"
      lore:
        - "<gray>Configure your preferences"
        - ""
        - "<yellow>▸ Click to open"
```

### With Requirements

```yaml
items:
  vip-shop:
    type: INVENTORY
    slot: 22
    inventory: "vip_shop"
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>VIP Shop"
      lore:
        - "<gray>Exclusive VIP items"
    view-requirement:
      requirements:
        - type: permission
          permission: "server.vip"
    else:
      item:
        material: COAL_BLOCK
        name: "<dark_gray><bold>VIP Shop"
        lore:
          - "<red>Requires VIP rank"
```

### Opening at a Given Page

```yaml
items:
  page_1:
    type: INVENTORY
    slot: 10
    inventory: "items_catalog"
    item:
      material: PAPER
      name: "<gray>Page 1"

  page_2:
    type: INVENTORY
    slot: 11
    inventory: "items_catalog"
    to-page: 2
    item:
      material: PAPER
      name: "<gray>Page 2"
```

## Alternative: Using Actions

The [`inventory` action](../actions) does the same from any button, and can also pass values to the opened menu with `data`:

```yaml
items:
  open-shop:
    slot: 13
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Shop"
    actions:
      - type: inventory
        inventory: "shop"
```

## Navigation History

Each player has their own history. Opening an inventory with an `INVENTORY` button (or the `inventory` action) adds the current inventory and its page to it. [BACK](./back) goes one step back, [HOME](./home) goes to the first inventory. Changing pages with `NEXT`, `PREVIOUS` or `JUMP` keeps the history.

## Best Practices

1. **Use clear names** for inventory files
2. **Add feedback** with sounds when opening menus
3. **Use requirements** to restrict access, and `else` to show locked menus
4. **Organize in folders** for large menu structures

## Next Steps

- Learn about [BACK](./back) buttons for navigation
- Create multi-page inventories with [NEXT](./next)
- See all [Button Properties](../button)
