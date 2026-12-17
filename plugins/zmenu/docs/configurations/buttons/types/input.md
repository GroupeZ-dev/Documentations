---
title: INPUT Button
description: Capture player text input through chat
---

# INPUT Button Type

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ Required</CalloutTitle>

<CalloutDescription>
This button type requires [zMenu+](../../../zmenu-plus) to work.
</CalloutDescription>

</CalloutContainer>

The `INPUT` button type asks the player to type a value in the chat. After a click, the next chat message of the player is not sent to the chat: it is checked, then the `success-actions` or the `error-actions` run with the value in `%input%`.

The button does not close the menu by itself: add `close-inventory: true` so the player can type.

## Usage

```yaml
items:
  input-button:
    type: INPUT
    slot: 13
    close-inventory: true
    inputType: TEXT
    conditions:
      regex: "^[a-zA-Z0-9]*$"
    messages:
      - "<yellow>Type your text in the chat."
    success-actions:
      - type: message
        messages:
          - "<green>Valid input: %input%"
    error-actions:
      - type: message
        messages:
          - "<red>Invalid input! Only letters and numbers are allowed."
    item:
      material: NAME_TAG
      name: "<green><bold>Enter Text"
```

## Configuration

| Property | Description | Default |
|----------|-------------|---------|
| `inputType` | `TEXT`, `NUMBER` or `ONLINE_PLAYER` | `TEXT` |
| `conditions.regex` | `TEXT`: the text must match this regular expression | — |
| `conditions.min` | `NUMBER`: the lowest accepted number | `0` |
| `conditions.max` | `NUMBER`: the highest accepted number. When `max` is not above `min`, any number is accepted | `0` |
| `success-actions` | Actions run with a valid value. Alias: `success_actions` | — |
| `error-actions` | Actions run with an invalid value. Alias: `error_actions` | — |

- `TEXT`: any text, checked against `regex` when set.
- `NUMBER`: a number (`,` or `.` for decimals), checked against `min` and `max`.
- `ONLINE_PLAYER`: the name of a player who is online.

`min`, `max` and `regex` can hold placeholders.

## Examples

### Nickname Changer

```yaml
size: 27
name: "<dark_gray>Change Nickname"

items:
  change-nick:
    type: INPUT
    slot: 13
    close-inventory: true
    inputType: TEXT
    conditions:
      regex: "^[a-zA-Z0-9_]{3,16}$"
    messages:
      - "<yellow>Type your new nickname in the chat."
    success-actions:
      - type: console-command
        commands:
          - "nick %player% %input%"
      - type: message
        messages:
          - "<green>Your nickname has been changed to <yellow>%input%"
    error-actions:
      - type: message
        messages:
          - "<red>Invalid nickname! Use 3 to 16 letters, numbers or _."
    item:
      material: NAME_TAG
      name: "<green><bold>Change Nickname"
```

### Amount Input

```yaml
items:
  set-amount:
    type: INPUT
    slot: 13
    close-inventory: true
    inputType: NUMBER
    conditions:
      min: 1
      max: 64
    success-actions:
      - type: data
        action: SET
        key: "amount"
        value: "%input%"
      - type: message
        messages:
          - "<green>Amount set to %input%"
    error-actions:
      - type: message
        messages:
          - "<red>Please enter a number between 1 and 64"
    item:
      material: HOPPER
      name: "<gold><bold>Set Amount"
      lore:
        - "<gray>Current: <yellow>%zmenu_player_value_amount%"
```

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%input%` | The value the player typed, in `success-actions` and `error-actions` |
| `%zmenu_input%` | The last valid value the player typed (until they leave the server) |

## Next Steps

- Learn about [Actions](../actions) to handle the value
- See [NONE](./none) for standard buttons
