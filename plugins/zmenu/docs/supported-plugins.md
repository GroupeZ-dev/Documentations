---
title: Supported Plugins
description: List of all plugins officially supported by zMenu
---

# Supported Plugins

zMenu works with many popular plugins. You don't need to configure anything: install the plugin, restart your server, and zMenu enables what it adds. This page lists every supported plugin and what it enables in zMenu 1.2.0.0.

Most custom item plugins add two things:

- a **material prefix**, to use their items as the `material` of a menu item;
- an **[item rule](./configurations/item-rules)**, to match their items (in the `item_drag` button, for example).

## Placeholder Plugins

### PlaceholderAPI

**Download**: [SpigotMC](https://www.spigotmc.org/resources/placeholderapi.6245/)

PlaceholderAPI is highly recommended. It lets you show dynamic values in your inventories, such as player statistics and economy balances.

**Features enabled:**
- `%placeholder%` in item names, lores, titles and messages
- zMenu's own `%zmenu_...%` placeholders (see [Placeholders](./configurations/placeholders))
- Cached placeholder parsing for performance

**Example:**
```yaml
item:
  material: DIAMOND
  name: "<gold>%player_name%'s Menu"
  lore:
    - "<gray>Balance: <green>$%vault_eco_balance%"
    - "<gray>Playtime: <yellow>%statistic_hours_played%h"
```

---

## Economy Plugins

zMenu's economy actions and requirement work with these plugins: **Vault**, **PlayerPoints**, **BeastTokens**, **ElementalTokens**, **ElementalGems**, **zEssentials**, **EcoBits**, **CoinsEngine**, **ExcellentEconomy**, **VotingPlugin**, **RedisEconomy** and **RoyaleEconomy**.

**Features enabled:**
- `deposit` and `withdraw` actions
- `money` requirement

The plugin is chosen with the `currency` key (Vault by default). See [Actions](./configurations/buttons/actions) and [Requirements](./configurations/requirements).

---

## Permission Plugins

### LuckPerms

**Download**: [https://luckperms.net/](https://luckperms.net/)

**Features enabled:**
- `luckperm` requirement: checks the primary group of the player (`group`)
- `permission-set` action: gives or removes a permission (`permission`, `value`, `expiration`, `time-unit`)

**Example:**
```yaml
click-requirement:
  vip-check:
    clicks:
      - ALL
    requirements:
      - type: luckperm
        group: vip
    deny:
      - type: message
        messages:
          - "<red>You need the VIP rank to use this!"
```

---

## Custom Item Plugins

### ItemsAdder

**Download**: [SpigotMC](https://www.spigotmc.org/resources/itemsadder.73355/)

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu supports **ItemsAdder 4** only. ItemsAdder 3 is no longer supported.
</CalloutDescription>

</CalloutContainer>

**Features enabled:**
- Material prefix `itemsadder:`
- `itemsadder` item rule
- Font images (`:name:`) in every text zMenu formats (item names, lores, titles, messages, dialogs...)
- Font images in [dialog canvases](./configurations/dialogues)

```yaml
item:
  material: itemsadder:namespace:item_id
```

---

### Nexo

**Features enabled:**
- Material prefix `nexo:`
- `nexo` item rule
- Glyphs in texts and in [dialog canvases](./configurations/dialogues)

```yaml
item:
  material: nexo:<item_id>
```

---

### CraftEngine

**Features enabled:**
- Material prefix `craftengine:`
- `craftengine` item rule (also `craft_engine`, `ce`)
- Images in [dialog canvases](./configurations/dialogues)

```yaml
item:
  material: craftengine:<namespace>:<item_id>
```

---

### PhoenixPack

**Features enabled:**
- Material prefix `phoenixpack:`
- `phoenixpack` item rule
- Glyphs in every text zMenu formats: `<phoenixpack:glyph_id>`, or `<phoenixpack:glyph_id:index>` for one cell of a glyph

```yaml
item:
  material: phoenixpack:<item_id>
  name: "<phoenixpack:my_glyph> <gold>Shop"
```

Texts are refreshed when PhoenixPack loads or reloads its content. An unknown glyph id shows nothing.

---

### Oraxen

**Download**: [SpigotMC](https://www.spigotmc.org/resources/oraxen.72448/)

**Features enabled:**
- Material prefix `oraxen:`
- `oraxen` item rule
- Font images in texts

```yaml
item:
  material: oraxen:<item_id>
```

---

### HeadDatabase

**Download**: [SpigotMC](https://www.spigotmc.org/resources/head-database.14280/)

**Features enabled:**
- Material prefix `hdb:`
- `hdb` item rule (also `head_database`, `headdatabase`)

```yaml
item:
  material: hdb:12345
```

---

### Slimefun

**Download**: [GitHub](https://github.com/Slimefun/Slimefun4)

**Features enabled:**
- Material prefix `slimefun:`
- `slimefun` item rule (also `sf`, `slime_fun`)

```yaml
item:
  material: slimefun:ITEM_ID
```

---

### MythicMobs

**Download**: [SpigotMC](https://www.spigotmc.org/resources/mythicmobs.5702/)

**Features enabled:**
- Material prefix `mythicmobs:`: the item is built from its MythicMobs configuration, exactly as MythicMobs gives it
- `zMenuPlayerData` mechanic: changes a zMenu [player data](./configurations/player-data) value from a MythicMobs skill

```yaml
item:
  material: mythicmobs:<item_id>
```

---

### MMOItems

**Features enabled:**
- Material prefix `mmoitems:`
- `mmoitems` item rule (also `mmo_items`)

```yaml
item:
  material: mmoitems:<type>:<item_id>
```

---

### Nova

**Features enabled:**
- Material prefix `nova:`
- `nova` item rule

```yaml
item:
  material: nova:<item_or_block_name>
```

---

### eco

**Features enabled:**
- Material prefix `eco:`, read with eco's item lookup system (items of EcoItems, Talismans...)
- `eco` item rule

```yaml
item:
  material: eco:<item_lookup>
```

---

### NextGens

**Features enabled:**
- Material prefix `nextgens_generators:`
- `nextgens` item rule

```yaml
item:
  material: nextgens_generators:<generator_id>
```

---

### zItems

**Download**: [SpigotMC](https://www.spigotmc.org/resources/zitems.118638/)

zItems is made by the same developer as zMenu.

```yaml
item:
  material: zitems:<item_id>
```

---

### ExecutableItems

**Download**: [SpigotMC](https://www.spigotmc.org/resources/executableitems.77578/)

**Features enabled:**
- Material prefix `ei:`
- `ei` item rule (also `executable_items`, `executableitems`)

```yaml
item:
  material: ei:<item_id>
```

---

### ExecutableBlocks

**Download**: [SpigotMC](https://www.spigotmc.org/resources/executableblocks.96914/)

**Features enabled:**
- Material prefix `eb:`
- `eb` item rule (also `executable_blocks`, `executableblocks`)

```yaml
item:
  material: eb:<block_id>
```

---

### BreweryX

**Download**: [SpigotMC](https://www.spigotmc.org/resources/breweryx.114777/)

```yaml
item:
  material: breweryx:<recipe_name>
```

---

### Denizen

**Download**: [SpigotMC](https://www.spigotmc.org/resources/denizen.21039/)

Denizen items are matched with the `denizen` [item rule](./configurations/item-rules), by their script name.

```yaml
rule:
  type: denizen
  items:
    - "my_denizen_item"
```

---

## Head Plugins

### zHead

**Download**: [SpigotMC](https://www.spigotmc.org/resources/zhead.115717/)

```yaml
item:
  material: zhd:<head_id>
```

---

## Cosmetic Plugins

### HMCCosmetics

**Download**: [SpigotMC](https://www.spigotmc.org/resources/hmccosmetics.100107/)

```yaml
item:
  material: hmc_cosmetics:<type>
  # or for a specific player's cosmetic:
  # material: hmc_cosmetics:<type>-<player>
```

---

### MagicCosmetics

```yaml
item:
  material: magic_cosmetics:<cosmetic_id>
```

---

## Job Plugins

### Jobs Reborn

**Download**: [SpigotMC](https://www.spigotmc.org/resources/jobs-reborn.4216/)

**Features enabled:**
- `job` requirement: the player has the job named in `job`

```yaml
click-requirement:
  job-check:
    clicks:
      - ALL
    requirements:
      - type: job
        job: Miner
```

---

## Shop Plugins

### Shopkeepers

**Features enabled:**
- `shopkeeper` action

---

## Bedrock Compatibility

### Floodgate (Geyser)

**Download**: [GeyserMC](https://geysermc.org/)

Geyser lets Bedrock Edition players join your Java server. With **Floodgate** installed, zMenu enables the Bedrock forms: native Bedrock windows instead of chest inventories. Geyser without Floodgate is not enough: zMenu logs a warning and the Bedrock forms stay disabled.

**Features enabled:**
- Native Bedrock forms (simple, modal, custom) in the `bedrock/` folder
- `bedrock` action to open a form
- Inventories replaced by a form for Bedrock players
- `/zm bedrock` commands

```yaml
actions:
  - type: bedrock
    bedrock: "feedback-form"
```

See [Bedrock Forms](./configurations/bedrock).

---

## Packet and Version Plugins

### PacketEvents

**Download**: [Modrinth](https://modrinth.com/plugin/packetevents)

**Features enabled:**
- `packet-events` [title animation](./configurations/inventories/inventory) (animated inventory titles sent by packets)
- `change-title` action (alias `change-title-name`): changes the title of the open menu
- `clear-inventory-type: PACKET_EVENT`: the player's items stay in their inventory while the menu shows an empty one
- Click limiter (`enable-packet-event-click-limiter` in `config.yml`)

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Dialogs do not use PacketEvents: they need Paper 1.21.7+. To hide the player inventory without PacketEvents, use `clear-inventory-type: nms`, which zMenu recommends and which works on every supported server.
</CalloutDescription>

</CalloutContainer>

---

### ViaVersion / ProtocolSupport

When one of them is installed, zMenu reads the version of each player's client. A player whose client is too old for dialogs gets the fallback of the dialog instead.

---

## Built-in Material Loaders

These loaders are part of zMenu and need no other plugin.

### armor

Returns the item the player has equipped in an armor slot.

```yaml
item:
  material: armor:HEAD       # Helmet
  # material: armor:CHEST    # Chestplate
  # material: armor:LEGS     # Leggings
  # material: armor:FEET     # Boots
```

### base64

Reads an item written in Base64 (as `/zm save <name> BASE64` writes it).

```yaml
item:
  material: base64:<base64_encoded_itemstack>
```

---

## Supported Plugin Summary Table

| Plugin | Category | Material Prefix | Feature |
|--------|----------|-----------------|---------|
| PlaceholderAPI | Placeholders | - | Dynamic values |
| Vault and other economies | Economy | - | `deposit`, `withdraw`, `money` |
| LuckPerms | Permissions | - | `luckperm` requirement, `permission-set` action |
| ItemsAdder 4 | Custom Items | `itemsadder:` | Items, item rule, font images, canvas images |
| Nexo | Custom Items | `nexo:` | Items, item rule, glyphs, canvas images |
| CraftEngine | Custom Items | `craftengine:` | Items, item rule, canvas images |
| PhoenixPack | Custom Items | `phoenixpack:` | Items, item rule, glyphs |
| Oraxen | Custom Items | `oraxen:` | Items, item rule, font images |
| HeadDatabase | Heads | `hdb:` | Heads, item rule |
| Slimefun | Custom Items | `slimefun:` | Items, item rule |
| MythicMobs | Custom Items | `mythicmobs:` | Items, `zMenuPlayerData` mechanic |
| MMOItems | Custom Items | `mmoitems:` | Items, item rule |
| Nova | Custom Items | `nova:` | Items, item rule |
| eco | Custom Items | `eco:` | Items, item rule |
| NextGens | Custom Items | `nextgens_generators:` | Generator items, item rule |
| zItems | Custom Items | `zitems:` | Items |
| ExecutableItems | Custom Items | `ei:` | Items, item rule |
| ExecutableBlocks | Custom Items | `eb:` | Items, item rule |
| BreweryX | Custom Items | `breweryx:` | Brewing items |
| Denizen | Item Rules | - | `denizen` item rule |
| zHead | Heads | `zhd:` | Heads |
| HMCCosmetics | Cosmetics | `hmc_cosmetics:` | Cosmetic items |
| MagicCosmetics | Cosmetics | `magic_cosmetics:` | Cosmetic items |
| Jobs Reborn | Jobs | - | `job` requirement |
| Shopkeepers | Shops | - | `shopkeeper` action |
| Floodgate | Bedrock | - | Native Bedrock forms |
| PacketEvents | Packets | - | Title animation, `change-title`, `PACKET_EVENT` clear inventory, click limiter |
| ViaVersion / ProtocolSupport | Versions | - | Client version for dialogs |
| *(built-in)* | Material | `armor:` | Player's equipped item |
| *(built-in)* | Material | `base64:` | Base64-encoded item |

## Using Custom Materials

The material of a custom item is written `prefix:identifier`:

```yaml
# ItemsAdder
item:
  material: itemsadder:my_namespace:ruby

# Oraxen / Nexo
item:
  material: oraxen:emerald_sword
  # material: nexo:emerald_sword

# HeadDatabase
item:
  material: hdb:1234

# Slimefun
item:
  material: slimefun:ELECTRIC_MOTOR

# MythicMobs
item:
  material: mythicmobs:SkeletonKingSword

# MMOItems
item:
  material: mmoitems:SWORD:LEGENDARY_BLADE

# ExecutableItems / ExecutableBlocks
item:
  material: ei:my_custom_item
  # material: eb:my_custom_block

# zItems
item:
  material: zitems:my_item_id

# Player's equipped item (built-in)
item:
  material: armor:HEAD
```

## Plugin Detection

zMenu detects the installed plugins at startup and enables their features. Nothing needs to be configured: install the plugin and restart your server.
