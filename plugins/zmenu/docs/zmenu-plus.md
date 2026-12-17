---
title: zMenu+
description: The premium addon for zMenu with advanced features
---

# zMenu+

**zMenu+** is the premium addon for zMenu. It adds advanced features on top of the free plugin.

## What is zMenu+?

zMenu+ is a separate plugin that runs next to zMenu. Your existing menus keep working as they are: zMenu+ only adds new options, buttons and actions.

<CalloutContainer type="info">

<CalloutTitle>Support Free Development</CalloutTitle>

<CalloutDescription>
By purchasing zMenu+, you help keep zMenu **free for everyone**. Your support funds the development of the free version that thousands of servers rely on.
</CalloutDescription>

</CalloutContainer>

## Features

### Hot reload

Save a menu file, the menu is updated in game, without `/zm reload`. The option lives in zMenu's `config.yml` (`hot-reload.enable`), but it only starts when zMenu+ is on the server. See [Hot Reload](./hot-reload).

### Slot animations

Menus reveal their items one after the other when they open and take them away when they close, and buttons can cycle their items while the menu stays open. In zMenu+, menus use:

- `open-animation` and `close-animation` on an inventory,
- `animation` and `idle-animation` on a button,
- the `animation` action, which plays an animation on the open menu,
- the files of zMenu's `animations/` folder (`fancy_open`, `glint`, `heartbeat`, `pulse`, `sparkle`, `wave_in`).

zMenu runs the animations, and `/zm resetanimation` lets an animation that plays once play again. Without zMenu+, the `animations/` files are not read and the animation keys of your menus have no effect.

### Buttons

- `pagination` and `dynamic_pagination`: [pagination](./configurations/buttons/types/pagination) and [dynamic pagination](./configurations/buttons/types/dynamic-pagination) buttons
- `input`: [input](./configurations/buttons/types/input) button, to ask the player to type a value

### Inventory options

- `player-inventory`: buttons placed in the player's own inventory
- `conditional-name`: change the title of an inventory based on conditions

### Actions and requirements

- `random_player_command` and `random_console_command` actions
- `and` and `or` requirements, to build complex conditions

### Premium Support

Priority support for zMenu+ customers.

## Purchase

You can purchase zMenu+ from:

- **Minecraft Inventory Builder**: [https://minecraft-inventory-builder.com/resources/zmenu-addon](https://minecraft-inventory-builder.com/resources/zmenu-addon)
- **SpigotMC**: [https://www.spigotmc.org/resources/zmenu-premium-zmenu-addon.115533/](https://www.spigotmc.org/resources/zmenu-premium-zmenu-addon.115533/)

## Installation

1. Purchase and download zMenu+
2. Make sure zMenu is installed on your server
3. Put the zMenu+ jar in your `plugins/` folder
4. Restart your server

<CalloutContainer type="info">

<CalloutTitle>Requires zMenu</CalloutTitle>

<CalloutDescription>
zMenu+ is an addon and needs zMenu to work. Update zMenu+ when you update zMenu, so that both versions match.
</CalloutDescription>

</CalloutContainer>

## Support

For support with zMenu+:

- **Discord**: [https://discord.groupez.dev](https://discord.groupez.dev)
- Create a ticket in the Discord server for priority support

## Free vs zMenu+ Comparison

| Feature | zMenu (Free) | zMenu+ |
|---------|--------------|--------|
| Menus, buttons, actions, requirements | Yes | Yes |
| Patterns, player data, dialogs, Bedrock forms | Yes | Yes |
| Hot reload | No | Yes |
| Slot animations in menus | No | Yes |
| Pagination, dynamic pagination and input buttons | No | Yes |
| Player inventory buttons, conditional titles | No | Yes |
| `and` / `or` requirements, random commands | No | Yes |
| Support | Community | Priority |
| Price | Free | Paid |

## Frequently Asked Questions

### Is zMenu+ required to use zMenu?

No, zMenu is fully functional as a free plugin. zMenu+ is optional and adds extra features.

### Can I try zMenu+ before buying?

Join the Discord server to see examples and ask questions about what zMenu+ offers.

### Is there a refund policy?

Please check the Minecraft Inventory Builder website for their refund policy.

### Will my inventories work with zMenu+?

Yes. zMenu+ is compatible with your existing zMenu configurations: it only adds new features.
