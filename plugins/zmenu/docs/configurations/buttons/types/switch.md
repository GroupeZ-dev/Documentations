---
title: SWITCH Button
description: Button that displays different items based on conditions
---

# SWITCH Button Type

The `SWITCH` button type shows one of several buttons, chosen by the value of a placeholder. Use it for toggles, states and rank displays.

## Usage

```yaml
items:
  toggle:
    type: SWITCH
    slot: 13
    key: "%zmenu_player_value_notifications%"
    buttons:
      "true":
        slot: 13
        item:
          material: LIME_DYE
          name: "<green><bold>Notifications: ON"
          lore:
            - "<gray>Click to disable"
        actions:
          - type: data
            action: SET
            key: "notifications"
            value: "false"
          - type: refresh-inventory
      "false":
        slot: 13
        item:
          material: GRAY_DYE
          name: "<gray><bold>Notifications: OFF"
          lore:
            - "<gray>Click to enable"
        actions:
          - type: data
            action: SET
            key: "notifications"
            value: "true"
          - type: refresh-inventory
    # Default state, when the value matches no case
    item:
      material: GRAY_DYE
      name: "<gray><bold>Notifications: OFF"
    actions:
      - type: data
        action: SET
        key: "notifications"
        value: "true"
      - type: refresh-inventory
```

## Properties

### key

**Required.** The placeholder whose value chooses the button. It is read for the player who sees the menu.

```yaml
key: "%zmenu_player_value_setting%"
```

---

### buttons

**Required.** The cases: each key is a value, each value is a full button (any [button key](../button), including `type`, `else` and requirements).

A case matches when:
- the value is exactly the key (`"true"`, `"vip"`…), or
- the key starts with `>=`, `<=`, `>` or `<` and the value is a number that compares well (`">=10"` matches `10`, `25`…).

The first case that matches, in the order of the file, is shown.

<CalloutContainer type="warning">

<CalloutTitle>Give each case its slot</CalloutTitle>

<CalloutDescription>
A case is placed with its own `slot`/`slots`, not the slot of the `SWITCH`. Write the slot in every case.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutDescription>
With a single case, that case is always shown, whatever the value.
</CalloutDescription>

</CalloutContainer>

---

### Default State

When no case matches, the `SWITCH` shows itself: its own `item`, `actions` and other keys, at its own slot.

```yaml
items:
  my-switch:
    type: SWITCH
    slot: 13
    key: "%placeholder%"
    buttons:
      "value1":
        slot: 13
        item:
          material: DIAMOND
      "value2":
        slot: 13
        item:
          material: EMERALD
    # Default state
    item:
      material: BARRIER
      name: "<red>Unknown State"
```

## Examples

### Multi-State Button

```yaml
items:
  difficulty:
    type: SWITCH
    slot: 13
    key: "%zmenu_player_value_difficulty%"
    buttons:
      "easy":
        slot: 13
        item:
          material: LIME_WOOL
          name: "<green><bold>Difficulty: EASY"
          lore:
            - "<yellow>▸ Click to change to Normal"
        actions:
          - type: data
            action: SET
            key: "difficulty"
            value: "normal"
          - type: refresh-inventory
      "hard":
        slot: 13
        item:
          material: RED_WOOL
          name: "<red><bold>Difficulty: HARD"
          lore:
            - "<yellow>▸ Click to change to Easy"
        actions:
          - type: data
            action: SET
            key: "difficulty"
            value: "easy"
          - type: refresh-inventory
    # Default state: normal
    item:
      material: YELLOW_WOOL
      name: "<yellow><bold>Difficulty: NORMAL"
      lore:
        - "<yellow>▸ Click to change to Hard"
    actions:
      - type: data
        action: SET
        key: "difficulty"
        value: "hard"
      - type: refresh-inventory
```

### Rank-Based Display

```yaml
items:
  rank-display:
    type: SWITCH
    slot: 4
    key: "%luckperms_primary_group_name%"
    buttons:
      "vip":
        slot: 4
        item:
          material: IRON_INGOT
          name: "<green><bold>VIP"
      "mvp":
        slot: 4
        item:
          material: GOLD_INGOT
          name: "<gold><bold>MVP"
      "admin":
        slot: 4
        item:
          material: DIAMOND
          name: "<aqua><bold>Admin"
    # Default state
    item:
      material: COAL
      name: "<gray><bold>Member"
```

### Numeric Thresholds

```yaml
items:
  level-badge:
    type: SWITCH
    slot: 22
    key: "%player_level%"
    buttons:
      ">=50":
        slot: 22
        item:
          material: NETHERITE_INGOT
          name: "<dark_purple><bold>Master"
      ">=20":
        slot: 22
        item:
          material: DIAMOND
          name: "<aqua><bold>Expert"
      ">=5":
        slot: 22
        item:
          material: IRON_INGOT
          name: "<white><bold>Apprentice"
    item:
      material: DIRT
      name: "<gray><bold>Beginner"
```

Put the largest threshold first: the first matching case wins.

## Important Notes

- The `key` placeholder is read when the menu is built: when it opens, changes page, or on `refresh-inventory`.
- After changing the value, use the `refresh-inventory` action so the right case is shown. A `refresh` action, `refresh-on-click` or `update` on a case only rebuilds that case: they do not choose the case again.

## Common Use Cases

1. **Toggle settings** - On/off switches
2. **State displays** - Quest progress, status
3. **Rank indicators** - Show the player's rank
4. **Level badges** - Numeric thresholds

## Related Features

- [Player Data](../../player-data) - Store the values a switch reads
- [Requirements](../../requirements) - Other ways to show or hide buttons

## Next Steps

- Learn about [Actions](../actions) for handling clicks
- View all [Button Types](./none)
