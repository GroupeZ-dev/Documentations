---
title: NONE Button
description: The default button type with no special behavior
---

# NONE Button Type

The `NONE` type is the default button type. It shows an item and runs its actions when clicked, with no built-in behaviour. `NONE_SLOT` and `PERFORM_COMMAND` are other names for the same type.

## Usage

```yaml
items:
  my-button:
    type: NONE  # Optional - NONE is the default
    slot: 13
    item:
      material: DIAMOND
      name: "<aqua><bold>My Button"
    actions:
      - type: message
        messages:
          - "<green>You clicked the button!"
```

Since `NONE` is the default, you can leave out `type`:

```yaml
items:
  my-button:
    slot: 13
    item:
      material: DIAMOND
      name: "<aqua><bold>My Button"
```

## When to Use

Use `NONE` buttons to:
- Show information
- Run commands
- Send messages or clickable links
- Play sounds
- Run any [action](../actions)

## Examples

### Information Display

```yaml
items:
  info:
    slot: 4
    update: true
    item:
      material: BOOK
      name: "<gold><bold>Server Information"
      lore:
        - "<gray>Welcome to our server!"
        - ""
        - "<gray>Players online: <green>%server_online%"
        - "<gray>Your rank: <yellow>%luckperms_primary_group_name%"
```

### Command Executor

```yaml
items:
  spawn:
    slot: 11
    item:
      material: RED_BED
      name: "<red><bold>Spawn"
      lore:
        - "<gray>Teleport to spawn"
    actions:
      - type: close
      - type: player-command
        commands:
          - "spawn"
```

### Link Button

```yaml
items:
  website:
    slot: 15
    messages:
      - "<gray>Our website: <click:open_url:'https://myserver.com'><green><underlined>myserver.com</click>"
    item:
      material: PAPER
      name: "<green><bold>Website"
      lore:
        - "<gray>Click to get the link"
```

See also [`open-link`](../button#open-link).

### Interactive Button with Feedback

```yaml
items:
  reward:
    slot: 22
    item:
      material: CHEST
      name: "<yellow><bold>Daily Reward"
      lore:
        - "<gray>Click to claim your daily reward!"
    click-requirement:
      claim:
        requirements:
          - type: placeholder
            placeholder: "%dailyreward_claimed%"
            action: EQUALS_STRING
            value: "false"
            deny:
              - type: message
                messages:
                  - "<red>You already claimed today's reward!"
        success:
          - type: console-command
            commands:
              - "dailyreward claim %player%"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: message
            messages:
              - "<green>Reward claimed!"
```

## Properties

Every key of the [Button Configuration](../button) page works with `NONE` buttons: `slot`/`slots`, `page`, `item`, `actions`, `click-requirement`, `view-requirement`, `else`, `sound`, `messages`, `close-inventory`, `update`, `refresh-on-click`, `update-on-click`, `is-permanent`…

## Next Steps

- Learn about [INVENTORY](./inventory) buttons to open other menus
- Explore [BACK](./back) buttons for navigation
- See all available [Actions](../actions)
