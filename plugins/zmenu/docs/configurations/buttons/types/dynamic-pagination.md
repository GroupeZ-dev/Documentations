---
title: DYNAMIC_PAGINATION Button
description: Display a paginated range of numbers
---

# DYNAMIC_PAGINATION Button Type

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ Required</CalloutTitle>

<CalloutDescription>
This button type requires [zMenu+](../../../zmenu-plus) to work.
</CalloutDescription>

</CalloutContainer>

The `DYNAMIC_PAGINATION` button type draws its item once for each number from `start` to `end` (excluded), across the pages of the menu. `start` and `end` can be placeholders, so the number of entries can change from one player to another: a list of homes, of levels, of rewards…

## Usage

```yaml
items:
  levels:
    type: DYNAMIC_PAGINATION
    slots:
      - 10-16
      - 19-25
    start: 1
    end: "%zmenu_player_value_max_level%"
    item:
      material: EXPERIENCE_BOTTLE
      name: "<green>Level %value%"
```

## Configuration

| Property | Description | Required |
|----------|-------------|----------|
| `type` | Must be `DYNAMIC_PAGINATION` | Yes |
| `slots` | Slots where the entries appear | Yes |
| `start` | First number (a number or a placeholder) | Yes |
| `end` | Number after the last one (a number or a placeholder) | Yes |
| `item` | Item drawn for each entry | Yes |

A value that is not a number counts as `0`. A `DYNAMIC_PAGINATION` button is permanent: it shows on every page.

## Example

### Reward Track

```yaml
size: 54
name: "<dark_gray>Rewards"

items:
  rewards:
    type: DYNAMIC_PAGINATION
    slots:
      - 10-16
      - 19-25
      - 28-34
    start: 1
    end: 101
    item:
      material: CHEST
      name: "<gold><bold>Reward #%value%"
      lore:
        - "<gray>Entry %current% of the list"
    actions:
      - type: player-command
        commands:
          - "rewards claim %value%"

  previous:
    type: PREVIOUS
    slot: 48
    item:
      material: ARROW
      name: "<red><bold>Previous"

  next:
    type: NEXT
    slot: 50
    item:
      material: ARROW
      name: "<green><bold>Next"

  info:
    slot: 49
    is-permanent: true
    item:
      material: PAPER
      name: "<gray>Page %page%/%max-page%"
```

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%value%` | The number of the entry |
| `%index%` | Position of the entry, from 0 |
| `%current%` | Position of the entry, from 1 |
| `%page%` | Current page number |
| `%max-page%` | Number of pages |

## Next Steps

- Learn about [PAGINATION](./pagination) for a fixed list of elements
- See [INPUT](./input) for player input handling
