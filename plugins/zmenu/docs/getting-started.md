---
title: Getting Started
description: Introduction to zMenu - The most powerful inventory plugin for Minecraft
---

# Getting Started with zMenu

**zMenu** is a powerful and flexible inventory (GUI) plugin for Paper servers. You write your menus in YAML files and get complete control over every part of them: items, clicks, requirements, pages, commands, dialogs and Bedrock forms.

## What is zMenu?

zMenu lets server administrators create custom GUIs for their server. Whether you need a server selector, a shop or a quest menu, zMenu provides the tools.

## Coming from DeluxeMenus? Switch in one command

You don't have to rewrite your menus. zMenu **converts your DeluxeMenus menus automatically**: items, slots, click commands, requirements and open commands are translated into zMenu inventories in seconds.

```
/zm convert deluxemenus
```

Everything that cannot be converted exactly is listed at the top of each converted file, and your DeluxeMenus files are never modified. [Read the migration guide →](./convert-deluxemenus)

## Edit live with the hot reload

Save a file, the menu is updated in game. **No `/zm reload`, no restart.** With the [hot reload](./hot-reload) (a [zMenu+](./zmenu-plus) feature), zMenu watches your `inventories/` folder and reloads, loads or unloads inventories as soon as their files change. Players with the menu open see the new version at once, on the same page, and a file with an error never replaces the working version.

```yaml
# config.yml
hot-reload:
  enable: true
```

## Key Features

### Migration & Workflow
- **[DeluxeMenus converter](./convert-deluxemenus)**: convert all your DeluxeMenus menus with `/zm convert deluxemenus`
- **[Hot reload](./hot-reload)** (with zMenu+): changes to your inventory files are applied at once, without any command
- **Settings editor**: change the options of `config.yml` in game with `/zm settings`, or from the console
- **Online editor**: design menus visually on [minecraft-inventory-builder.com](https://minecraft-inventory-builder.com)

### Highly Customizable Inventories
- Chests from 9 to 54 slots, and other inventory types (hopper, dispenser...)
- Multi-page menus with pagination buttons
- Titles with placeholders and animated titles
- Fill items for empty slots
- Patterns: reusable layouts shared by several menus

### Powerful Button System
- [Button types](./configurations/buttons/button): inventory, back, home, next and previous page, jump, main menu, switch and more
- Actions for each click type
- View and click requirements
- Player heads with custom textures
- Items refreshed while the menu is open

### Extensive Action System
- Many [action types](./configurations/buttons/actions): messages, sounds, commands, inventories, economy, player data and more
- Run commands as the player, the console, or with OP permissions
- Conditional actions with [requirements](./configurations/requirements)

### Advanced Features
- **[Player data](./configurations/player-data)**: store values per player, per server or for the whole network
- **[Global placeholders](./configurations/global-placeholders)**: values used across all inventories
- **PlaceholderAPI**: full integration
- **MiniMessage**: modern text formatting everywhere (`&` color codes are still read)
- **Languages**: zMenu's messages in English or French
- **Anti-dupe**: built-in protection against item duplication
- **Storage**: SQLite, MySQL, MariaDB, PostgreSQL, Redis or MongoDB, with `/zm storage migrate` to move between them
- **[Dialogs](./configurations/dialogues)** (Paper 1.21.7+) and **[Bedrock forms](./configurations/bedrock)** (Floodgate)

### Developer Friendly
- Documented [API](./development/api-introduction) to add your own buttons, actions, requirements and menus
- Events for inventory interactions

## Why Choose zMenu?

| Feature | zMenu | Other Plugins |
|---------|-------|---------------|
| Import DeluxeMenus menus | One command | Rewrite by hand |
| Hot reload | Automatic, no command (zMenu+) | Manual reload |
| Multi-page Support | Native | Often requires workarounds |
| Pattern System | Yes | No |
| Player Data Storage | Yes | Rarely |
| MiniMessage Support | Yes | Rarely |
| Database Support | SQLite, MySQL, MariaDB, PostgreSQL, Redis, MongoDB | Usually file-based only |
| Dialogs and Bedrock forms | Yes | Rarely |
| Free | Yes | Often paid |

## How It Works

zMenu uses YAML files to define your inventories:

1. **Inventories** are defined in the `inventories/` folder
2. Each inventory contains **buttons** (items that players can interact with)
3. Buttons have **actions** that run when clicked
4. **Requirements** control who can see or click buttons
5. **Patterns** let you reuse button layouts

### Simple Example

```yaml
# inventories/my_menu.yml
name: "<gold>My First Menu"
size: 27

items:
  welcome-button:
    slot: 13
    item:
      material: DIAMOND
      name: "<aqua>Welcome!"
      lore:
        - "<gray>Click me to receive a message"
    actions:
      - type: message
        messages:
          - "<green>Hello, %player%!"
          - "<gray>Thanks for using zMenu!"
```

This creates a 27-slot inventory with a diamond in the center that sends a message when clicked. Open it with `/zm open my_menu`.

## Supported Minecraft Versions

zMenu 1.2.0.0 runs on **Paper 1.21.4 and newer** (Paper 26 included), with Java 21 (Java 25 for Paper 26.1+). It works on:
- Paper
- Paper forks (Purpur...)
- Folia

<CalloutContainer type="warning">

<CalloutTitle>Paper Required</CalloutTitle>

<CalloutDescription>
zMenu is **Paper-only**: use Paper, a Paper fork or Folia. On Spigot the plugin loads only to print a warning explaining that Paper is required: no zMenu feature works there. zMenu 1.2.0.0 needs Paper 1.21.4 or newer.
</CalloutDescription>

</CalloutContainer>

## Next Steps

1. [Install zMenu](./installation) on your server
2. Using DeluxeMenus? [Convert your menus](./convert-deluxemenus) in one command
3. With zMenu+, enable the [hot reload](./hot-reload) to see your changes instantly
4. Learn about the [configuration system](./configurations/informations)
5. [Create your first inventory](./configurations/inventories/create-inventory)
6. Explore [button types](./configurations/buttons/button) and [actions](./configurations/buttons/actions)

## Getting Help

- **Discord**: Join our [Discord server](https://discord.groupez.dev) for support
- **Modrinth**: Download from [Modrinth](https://modrinth.com/plugin/zmenu)
- **GitHub**: Report issues on [GitHub](https://github.com/Maxlego08/zMenu)
- **Dev Builds**: Get development versions in the `#builds` channel on Discord
