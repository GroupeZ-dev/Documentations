---
title: Informations
description: Essential information about configuring zMenu
---

# Configuration Informations

This page explains how zMenu's configuration works and the basics you need before writing your first menus.

## Understanding YAML

zMenu uses YAML for all its configuration files. If you're new to YAML, here is what you need to know.

### Basic YAML Rules

1. **Indentation matters**: use spaces, never tabs
2. **Consistent spacing**: use 2 spaces per level
3. **Case sensitive**: `Material` is different from `material`
4. **Colons need spaces**: `key: value`, not `key:value`

### Example Structure

```yaml
# This is a comment
name: "My Inventory"              # String value
size: 54                          # Number value

items:                            # Start of a section
  my-button:                      # Button name (key)
    slot: 0                       # Property of my-button
    item:                         # Nested section
      material: DIAMOND
      name: "<aqua>Diamond"
```

### Useful Tools

- **YAML Validator**: [YAML Lint](http://www.yamllint.com/) checks your YAML syntax
- **VS Code Extension**: YAML by Red Hat, for syntax highlighting and validation
- **Notepad++**: lightweight editor with YAML support

## Configuration Philosophy

zMenu splits its configuration into several folders.

### File Organization

```
plugins/zMenu/
├── config.yml                 # Global settings
├── global-placeholders.yml    # Shared values
├── lang/                      # Messages, one folder per language (en, fr)
├── commands/                  # Custom commands
│   └── commands.yml
├── inventories/               # Your menus
│   ├── menu1.yml
│   └── subfolder/
│       └── menu2.yml
├── patterns/                  # Reusable layouts
├── actions_patterns/          # Reusable action lists
├── items/                     # Custom items
├── animations/                # Slot animations (zMenu+)
├── dialogs/                   # Dialogs (Paper 1.21.7+)
└── bedrock/                   # Bedrock forms (Floodgate)
```

See [Installing zMenu](../installation#step-4-the-zmenu-folder) for what each folder holds.

### Key Principles

1. **One inventory per file**: each YAML file in `inventories/` defines one inventory, named after its file (`shop.yml` is `shop`)
2. **Subfolders supported**: organize your inventories in subfolders. With `enable-inventory-paths: true` in `config.yml`, an inventory of a subfolder is named by its path (`admin/shop`), so two files with the same name can live in different folders
3. **Reusability**: use patterns and items to avoid repetition
4. **Reloading**: use `/zm reload` to apply your changes without a restart. With [zMenu+](../zmenu-plus), the [hot reload](../hot-reload) applies your inventory changes as soon as you save the file

## Colors and Text Format

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu always formats text with MiniMessage: the legacy formatter is removed, and `enable-mini-message-format` in `config.yml` now only turns dialogs on or off. `&` color codes are still read, so existing menus keep their colors.
</CalloutDescription>

</CalloutContainer>

### MiniMessage (recommended)

Every text of zMenu (item names and lores, titles, messages, actions, dialogs...) is read as [MiniMessage](https://docs.advntr.dev/minimessage/format.html):

```yaml
name: "<gradient:red:blue>Gradient Text</gradient>"
lore:
  - "<rainbow>Rainbow text!</rainbow>"
  - "<bold><gold>Bold gold text</gold></bold>"
  - "<click:run_command:/spawn>Click to spawn</click>"
  - "<#FF5555>Hex color"
```

### Legacy Color Codes

The `&` codes still work, alone or mixed with MiniMessage tags:

| Code | Color | Code | Color |
|------|-------|------|-------|
| `&0` | Black | `&8` | Dark Gray |
| `&1` | Dark Blue | `&9` | Blue |
| `&2` | Dark Green | `&a` | Green |
| `&3` | Dark Aqua | `&b` | Aqua |
| `&4` | Dark Red | `&c` | Red |
| `&5` | Dark Purple | `&d` | Light Purple |
| `&6` | Gold | `&e` | Yellow |
| `&7` | Gray | `&f` | White |

| Code | Effect |
|------|--------|
| `&l` | Bold |
| `&o` | Italic |
| `&n` | Underline |
| `&m` | Strikethrough |
| `&k` | Obfuscated |
| `&r` | Reset |

Hex colors are written `&#rrggbb`:

```yaml
name: "&#FF5555This is red &#55FF55and this is green"
```

<CalloutContainer type="info">

<CalloutTitle>Values are shown as written</CalloutTitle>

<CalloutDescription>
A value placed in a text (a player name, what a player typed...) is shown as written: a `<red>` or `&c` inside it does not color the message.
</CalloutDescription>

</CalloutContainer>

## Placeholders

zMenu supports placeholders in your configurations.

### PlaceholderAPI

Any PlaceholderAPI placeholder works in zMenu:

```yaml
name: "<gold>%player_name%'s Profile"
lore:
  - "<gray>Balance: <green>$%vault_eco_balance%"
  - "<gray>Level: <yellow>%player_level%"
```

### zMenu Built-in Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%player%` | Player name |
| `%page%` | Current page number |
| `%maxPage%` or `%max-page%` | Total pages |
| `%zmenu_player_page%` | Current page |
| `%zmenu_player_max_page%` | Maximum page |

See the [Placeholders page](./placeholders) for the complete list.

## Reloading Configurations

After making changes, reload your configurations:

```
/zm reload                    # Reload everything
/zm reload config             # Reload config.yml, messages, patterns and animations
/zm reload inventory [name]   # Reload every inventory, or one
/zm reload command [name]     # Reload every command, or one
```

A file with an error is reported in the console and keeps its previous version, so a mistake never breaks a menu that works.

<CalloutContainer type="info">

<CalloutDescription>
Use `/zm reload inventory <name>` when testing changes to one inventory: it is faster than reloading everything. Most options of `config.yml` can also be changed with `/zm settings`, where they apply at once.
</CalloutDescription>

</CalloutContainer>

## Common Mistakes

### 1. Incorrect Indentation

```yaml
# Wrong
items:
my-button:
  slot: 0

# Correct
items:
  my-button:
    slot: 0
```

### 2. Missing Quotes for Special Characters

```yaml
# Wrong - will cause a parsing error
name: &6My Menu

# Correct
name: "&6My Menu"
```

### 3. Tab Characters

YAML doesn't allow tabs. Always use spaces:

```yaml
# Wrong (tabs)
items:
→ my-button:
→ → slot: 0

# Correct (spaces)
items:
  my-button:
    slot: 0
```

### 4. Duplicate Keys

```yaml
# Wrong - the second 'slot' overwrites the first
my-button:
  slot: 0
  slot: 1

# Correct
my-button:
  slot: 0
another-button:
  slot: 1
```

## File Encoding

Always save your files in **UTF-8** to support:
- Special characters
- Non-English text
- Symbols in names and lores

Most modern text editors use UTF-8 by default; check your editor's settings if special characters look wrong.

## Next Steps

1. Learn about [Commands & Permissions](./commands-permissions)
2. Explore the available [Placeholders](./placeholders)
3. [Create your first inventory](./inventories/create-inventory)
