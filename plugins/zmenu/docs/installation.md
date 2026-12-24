---
title: Installing zMenu
description: How to download, install, and configure zMenu on your Minecraft server
---

# Installing zMenu

This guide walks you through installing zMenu on your Minecraft server.

## Requirements

| Requirement | Version |
|-------------|---------|
| Server | **Paper 1.21.4** or newer (Paper 26 included), a Paper fork (Purpur...) or **Folia** |
| Java | **Java 21** (**Java 25** for Paper 26.1 and newer) |

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu 1.2.0.0 needs Paper **1.21.4** or newer. zMenu 1.1.x still runs on Paper 1.20.6 to 1.21.3.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="warning">

<CalloutTitle>Paper is required</CalloutTitle>

<CalloutDescription>
zMenu is a **Paper-only** plugin: it ships a `paper-plugin.yml`, which only Paper reads. Run it on Paper, a Paper fork (Purpur...) or Folia.

On Spigot the plugin loads, but **nothing works**: no menu, no command, no API. It only prints a warning in the console, and sends it on join to players holding `zmenu.paper.warning` (operators by default), telling you to install Paper.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Migrating from DeluxeMenus?</CalloutTitle>

<CalloutDescription>
Keep your menus: once zMenu is installed, run `/zm convert deluxemenus` to convert every DeluxeMenus menu into a zMenu inventory. See [Migrate from DeluxeMenus](./convert-deluxemenus).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>First start needs internet</CalloutTitle>

<CalloutDescription>
When it starts, zMenu downloads a few libraries through Paper's library loader: the MariaDB driver and BoostedYAML, plus the Redis, MongoDB or PostgreSQL driver when `config.yml` uses one. On a restricted network you can point it at a mirror with the `PAPER_DEFAULT_CENTRAL_REPOSITORY` environment variable or the `-Dorg.bukkit.plugin.java.LibraryLoader.centralURL` JVM flag.
</CalloutDescription>

</CalloutContainer>

## Download

You can download zMenu from:

- **Modrinth** (Primary): [https://modrinth.com/plugin/zmenu](https://modrinth.com/plugin/zmenu)
- **SpigotMC**: [https://www.spigotmc.org/resources/zmenu.110402/](https://www.spigotmc.org/resources/zmenu.110402/)

<CalloutContainer type="info">

<CalloutTitle>Development Builds</CalloutTitle>

<CalloutDescription>
Get the latest development versions in the `#builds` channel on [Discord](https://discord.groupez.dev).
</CalloutDescription>

</CalloutContainer>

## Installation Steps

### Step 1: Download the Plugin

Download the latest `zMenu.jar` from one of the sources above.

### Step 2: Install the Plugin

1. Stop your server if it is running
2. Put `zMenu.jar` in your server's `plugins/` folder
3. Start your server

### Step 3: Check the Installation

1. Look at the console: zMenu logs what it loaded (inventories, commands, patterns...) and any error.
2. Run `/zm version` in game or in the console.

### Step 4: The zMenu Folder

At the first start, zMenu creates this folder:

```
plugins/zMenu/
├── config.yml                 # Main configuration
├── global-placeholders.yml    # Values shared by every menu
├── save_items.yml             # Items saved with /zm save (created on first use)
├── lang/
│   ├── en/
│   │   ├── messages.yml       # Messages of zMenu
│   │   └── settings-texts.yml # Texts of the settings editor
│   └── fr/
├── inventories/               # Your menus (subfolders allowed)
│   ├── basic_inventory.yml
│   ├── advanced_inventory.yml
│   ├── pro_inventory.yml
│   ├── animated_title_inventory.yml
│   ├── example_punish.yml
│   └── examples/              # Feature demos
├── commands/                  # Your custom commands
│   ├── commands.yml
│   └── punish/punish.yml
├── patterns/                  # Reusable layouts
├── actions_patterns/          # Reusable action lists
├── animations/                # Slot animations (used with zMenu+)
├── items/                     # Custom items (when the custom-items feature is on)
├── dialogs/                   # Dialogs (Paper 1.21.7+)
└── bedrock/                   # Bedrock forms (with Floodgate)
```

`dialogs/` is created only on Paper 1.21.7 or newer, `bedrock/` only when Floodgate is installed. The example files are written only when `generate-default-file` is `true` in `config.yml`, and a file you deleted is written again at the next start while it stays `true`.

## Languages

zMenu's messages exist in English and French. Choose the language in `config.yml`, or with `/zm settings`, where it applies at once:

```yaml
language: en   # or fr
```

The texts are read from `plugins/zMenu/lang/<language>/`: edit `messages.yml` there to change a message. A new version of zMenu adds its new keys to these files. Another code (`de`, `pt_br`...) starts as a copy of the English files, ready to translate.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The `messages.yml` of zMenu 1.1 is moved to `lang/en/messages.yml` at the first start.
</CalloutDescription>

</CalloutContainer>

## Optional Dependencies

zMenu works alone, and uses many plugins when they are installed. See [Supported Plugins](./supported-plugins) for the full list.

| Plugin | Purpose |
|--------|---------|
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Show dynamic values in items and messages |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Economy actions and requirements |
| [LuckPerms](https://luckperms.net/) | Group requirements and actions |
| [packetevents](https://modrinth.com/plugin/packetevents) | Animated titles, `change-title` action, `clear-inventory-type: PACKET_EVENT`, click limiter |
| [Floodgate](https://geysermc.org/) | Native Bedrock forms |
| [zMenu+](./zmenu-plus) | Hot reload, slot animations and more |

## Configuration Files

### config.yml

The main configuration file holds zMenu's options, grouped into sections. A few of them:

```yaml
# Language of the messages: en or fr
language: en

# Show detailed information in the console
enable-debug: false

# Storage: SQLITE (first start and tests), MYSQL or MARIADB (recommended),
# POSTGRESQL, MONGODB, REDIS or NONE
storage-type: SQLITE

# Built-item cache
enable-cache-item-stack: true

# Anti-dupe protection
enable-anti-dupe: true

# Click cooldown
enable-cooldown-click: true
cooldown-click-milliseconds: 250

# Inventory opened by /zm openMainMenu and the main menu button
main-menu: "basic_inventory"
```

You can also change these options in game with `/zm settings` (Paper 1.21.7+) or from the console with `/zm settings set`. See [config.yml](./configurations/config-yml) for every option and [Commands & Permissions](./configurations/commands-permissions#settings-commands) for the settings commands.

## Troubleshooting

### Plugin Not Loading

If zMenu doesn't appear in `/plugins`:

1. Check the console for errors at startup
2. Check that the server is Paper 1.21.4 or newer, with the right Java version
3. Download the jar again if it may be corrupted

### Configuration Errors

If you see YAML errors:

1. Use a YAML validator like [YAML Lint](http://www.yamllint.com/)
2. Check the indentation (spaces, not tabs)
3. Quote values with special characters

A menu file with an error is reported and not loaded; on `/zm reload`, it keeps its previous version.

A menu that uses a button, action or requirement type nobody registered (a typo, or a missing plugin) is not loaded either. Once the server has started, and after `/zm reload`, the console shows an error with the names it waits for.

### Placeholders Not Working

If PlaceholderAPI placeholders don't work:

1. Make sure PlaceholderAPI is installed
2. Install the expansion: `/papi ecloud download <expansion>`
3. Reload PlaceholderAPI: `/papi reload`

## Updating zMenu

1. Download the latest version
2. Stop your server
3. Replace the old `zMenu.jar` with the new one
4. Start your server

New options and messages are added to `config.yml` and the `lang/` files when zMenu starts; your values are kept.

<CalloutContainer type="warning">

<CalloutTitle>Backup First</CalloutTitle>

<CalloutDescription>
Always back up your `plugins/zMenu/` folder before updating. When you update from 1.1.x to 1.2.0.0, the command files of `commands/` are converted to the new format and the originals are kept next to them as `<name>.yml.old`. See [Custom Commands](./configurations/custom-commands).
</CalloutDescription>

</CalloutContainer>

## Next Steps

1. [Understand the configuration system](./configurations/informations)
2. [Create your first inventory](./configurations/inventories/create-inventory)
3. [Use commands and permissions](./configurations/commands-permissions)
