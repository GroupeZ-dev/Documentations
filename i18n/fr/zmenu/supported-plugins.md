---
title: Plugins supportés
description: Liste de tous les plugins officiellement supportés par zMenu
---

# Plugins supportés

zMenu fonctionne avec de nombreux plugins populaires. Rien à configurer : installez le plugin, redémarrez le serveur, et zMenu active ce qu'il apporte. Cette page liste chaque plugin supporté et ce qu'il active dans zMenu 1.2.0.0.

La plupart des plugins d'items personnalisés ajoutent deux choses :

- un **préfixe de matériau**, pour utiliser leurs items comme `material` d'un item de menu ;
- une **[règle d'item](./configurations/item-rules)**, pour reconnaître leurs items (dans le bouton `item_drag`, par exemple).

## Plugins de placeholders

### PlaceholderAPI

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/placeholderapi.6245/)

PlaceholderAPI est fortement recommandé. Il permet d'afficher des valeurs dynamiques dans vos inventaires, comme les statistiques des joueurs ou leur solde.

**Fonctionnalités activées :**
- `%placeholder%` dans les noms d'items, les lores, les titres et les messages
- Les placeholders `%zmenu_...%` de zMenu (voir [Placeholders](./configurations/placeholders))
- Mise en cache des placeholders pour les performances

**Exemple :**
```yaml
item:
  material: DIAMOND
  name: "<gold>%player_name%'s Menu"
  lore:
    - "<gray>Balance: <green>$%vault_eco_balance%"
    - "<gray>Playtime: <yellow>%statistic_hours_played%h"
```

---

## Plugins d'économie

Les actions et la condition d'économie de zMenu fonctionnent avec ces plugins : **Vault**, **PlayerPoints**, **BeastTokens**, **ElementalTokens**, **ElementalGems**, **zEssentials**, **EcoBits**, **CoinsEngine**, **ExcellentEconomy**, **VotingPlugin**, **RedisEconomy** et **RoyaleEconomy**.

**Fonctionnalités activées :**
- Actions `deposit` et `withdraw`
- Condition `money`

Le plugin se choisit avec la clé `currency` (Vault par défaut). Voir [Actions](./configurations/buttons/actions) et [Conditions](./configurations/requirements).

---

## Plugins de permissions

### LuckPerms

**Téléchargement** : [https://luckperms.net/](https://luckperms.net/)

**Fonctionnalités activées :**
- Condition `luckperm` : vérifie le groupe principal du joueur (`group`)
- Action `permission-set` : donne ou retire une permission (`permission`, `value`, `expiration`, `time-unit`)

**Exemple :**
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

## Plugins d'items personnalisés

### ItemsAdder

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/itemsadder.73355/)

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu supporte uniquement **ItemsAdder 4**. ItemsAdder 3 n'est plus supporté.
</CalloutDescription>

</CalloutContainer>

**Fonctionnalités activées :**
- Préfixe de matériau `itemsadder:`
- Règle d'item `itemsadder`
- Images de police (`:name:`) dans tous les textes formatés par zMenu (noms d'items, lores, titres, messages, dialogues...)
- Images de police dans les [canvas de dialogues](./configurations/dialogues)

```yaml
item:
  material: itemsadder:namespace:item_id
```

---

### Nexo

**Fonctionnalités activées :**
- Préfixe de matériau `nexo:`
- Règle d'item `nexo`
- Glyphes dans les textes et dans les [canvas de dialogues](./configurations/dialogues)

```yaml
item:
  material: nexo:<item_id>
```

---

### CraftEngine

**Fonctionnalités activées :**
- Préfixe de matériau `craftengine:`
- Règle d'item `craftengine` (aussi `craft_engine`, `ce`)
- Images dans les [canvas de dialogues](./configurations/dialogues)

```yaml
item:
  material: craftengine:<namespace>:<item_id>
```

---

### PhoenixPack

**Fonctionnalités activées :**
- Préfixe de matériau `phoenixpack:`
- Règle d'item `phoenixpack`
- Glyphes dans tous les textes formatés par zMenu : `<phoenixpack:glyph_id>`, ou `<phoenixpack:glyph_id:index>` pour une seule case du glyphe

```yaml
item:
  material: phoenixpack:<item_id>
  name: "<phoenixpack:my_glyph> <gold>Shop"
```

Les textes sont rafraîchis quand PhoenixPack charge ou recharge son contenu. Un identifiant de glyphe inconnu n'affiche rien.

---

### Oraxen

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/oraxen.72448/)

**Fonctionnalités activées :**
- Préfixe de matériau `oraxen:`
- Règle d'item `oraxen`
- Images de police dans les textes

```yaml
item:
  material: oraxen:<item_id>
```

---

### HeadDatabase

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/head-database.14280/)

**Fonctionnalités activées :**
- Préfixe de matériau `hdb:`
- Règle d'item `hdb` (aussi `head_database`, `headdatabase`)

```yaml
item:
  material: hdb:12345
```

---

### Slimefun

**Téléchargement** : [GitHub](https://github.com/Slimefun/Slimefun4)

**Fonctionnalités activées :**
- Préfixe de matériau `slimefun:`
- Règle d'item `slimefun` (aussi `sf`, `slime_fun`)

```yaml
item:
  material: slimefun:ITEM_ID
```

---

### MythicMobs

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/mythicmobs.5702/)

**Fonctionnalités activées :**
- Préfixe de matériau `mythicmobs:` : l'item est construit depuis sa configuration MythicMobs, exactement comme MythicMobs le donne
- Mécanique `zMenuPlayerData` : modifie une valeur des [données joueur](./configurations/player-data) de zMenu depuis une compétence MythicMobs

```yaml
item:
  material: mythicmobs:<item_id>
```

---

### MMOItems

**Fonctionnalités activées :**
- Préfixe de matériau `mmoitems:`
- Règle d'item `mmoitems` (aussi `mmo_items`)

```yaml
item:
  material: mmoitems:<type>:<item_id>
```

---

### Nova

**Fonctionnalités activées :**
- Préfixe de matériau `nova:`
- Règle d'item `nova`

```yaml
item:
  material: nova:<item_or_block_name>
```

---

### eco

**Fonctionnalités activées :**
- Préfixe de matériau `eco:`, lu avec le système de recherche d'items d'eco (items d'EcoItems, Talismans...)
- Règle d'item `eco`

```yaml
item:
  material: eco:<item_lookup>
```

---

### NextGens

**Fonctionnalités activées :**
- Préfixe de matériau `nextgens_generators:`
- Règle d'item `nextgens`

```yaml
item:
  material: nextgens_generators:<generator_id>
```

---

### zItems

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/zitems.118638/)

zItems est fait par le même développeur que zMenu.

```yaml
item:
  material: zitems:<item_id>
```

---

### ExecutableItems

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/executableitems.77578/)

**Fonctionnalités activées :**
- Préfixe de matériau `ei:`
- Règle d'item `ei` (aussi `executable_items`, `executableitems`)

```yaml
item:
  material: ei:<item_id>
```

---

### ExecutableBlocks

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/executableblocks.96914/)

**Fonctionnalités activées :**
- Préfixe de matériau `eb:`
- Règle d'item `eb` (aussi `executable_blocks`, `executableblocks`)

```yaml
item:
  material: eb:<block_id>
```

---

### BreweryX

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/breweryx.114777/)

```yaml
item:
  material: breweryx:<recipe_name>
```

---

### Denizen

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/denizen.21039/)

Les items Denizen se reconnaissent avec la [règle d'item](./configurations/item-rules) `denizen`, par leur nom de script.

```yaml
rule:
  type: denizen
  items:
    - "my_denizen_item"
```

---

## Plugins de têtes

### zHead

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/zhead.115717/)

```yaml
item:
  material: zhd:<head_id>
```

---

## Plugins de cosmétiques

### HMCCosmetics

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/hmccosmetics.100107/)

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

## Plugins de métiers

### Jobs Reborn

**Téléchargement** : [SpigotMC](https://www.spigotmc.org/resources/jobs-reborn.4216/)

**Fonctionnalités activées :**
- Condition `job` : le joueur a le métier indiqué dans `job`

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

## Plugins de boutiques

### Shopkeepers

**Fonctionnalités activées :**
- Action `shopkeeper`

---

## Compatibilité Bedrock

### Floodgate (Geyser)

**Téléchargement** : [GeyserMC](https://geysermc.org/)

Geyser permet aux joueurs Bedrock de rejoindre votre serveur Java. Avec **Floodgate** installé, zMenu active les formulaires Bedrock : des fenêtres Bedrock natives à la place des inventaires en coffre. Geyser sans Floodgate ne suffit pas : zMenu affiche un avertissement et les formulaires Bedrock restent désactivés.

**Fonctionnalités activées :**
- Formulaires Bedrock natifs (simple, modal, personnalisé) dans le dossier `bedrock/`
- Action `bedrock` pour ouvrir un formulaire
- Inventaires remplacés par un formulaire pour les joueurs Bedrock
- Commandes `/zm bedrock`

```yaml
actions:
  - type: bedrock
    bedrock: "feedback-form"
```

Voir [Formulaires Bedrock](./configurations/bedrock).

---

## Plugins de paquets et de versions

### PacketEvents

**Téléchargement** : [Modrinth](https://modrinth.com/plugin/packetevents)

**Fonctionnalités activées :**
- [Animation de titre](./configurations/inventories/inventory) `packet-events` (titres d'inventaires animés envoyés par paquets)
- Action `change-title` (alias `change-title-name`) : change le titre du menu ouvert
- `clear-inventory-type: PACKET_EVENT` : les items du joueur restent dans son inventaire pendant que le menu en affiche un vide
- Limiteur de clics (`enable-packet-event-click-limiter` dans `config.yml`)

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les dialogues n'utilisent pas PacketEvents : ils demandent Paper 1.21.7+. Pour cacher l'inventaire du joueur sans PacketEvents, utilisez `clear-inventory-type: nms`, recommandé par zMenu et qui fonctionne sur tous les serveurs supportés.
</CalloutDescription>

</CalloutContainer>

---

### ViaVersion / ProtocolSupport

Quand l'un d'eux est installé, zMenu lit la version du client de chaque joueur. Un joueur dont le client est trop ancien pour les dialogues reçoit le remplacement prévu par le dialogue.

---

## Chargeurs de matériaux intégrés

Ces chargeurs font partie de zMenu et ne demandent aucun autre plugin.

### armor

Renvoie l'item que le joueur porte dans un emplacement d'armure.

```yaml
item:
  material: armor:HEAD       # Helmet
  # material: armor:CHEST    # Chestplate
  # material: armor:LEGS     # Leggings
  # material: armor:FEET     # Boots
```

### base64

Lit un item écrit en Base64 (comme l'écrit `/zm save <name> BASE64`).

```yaml
item:
  material: base64:<base64_encoded_itemstack>
```

---

## Tableau récapitulatif

| Plugin | Catégorie | Préfixe de matériau | Fonctionnalité |
|--------|----------|-----------------|---------|
| PlaceholderAPI | Placeholders | - | Valeurs dynamiques |
| Vault et autres économies | Économie | - | `deposit`, `withdraw`, `money` |
| LuckPerms | Permissions | - | Condition `luckperm`, action `permission-set` |
| ItemsAdder 4 | Items personnalisés | `itemsadder:` | Items, règle d'item, images de police, images de canvas |
| Nexo | Items personnalisés | `nexo:` | Items, règle d'item, glyphes, images de canvas |
| CraftEngine | Items personnalisés | `craftengine:` | Items, règle d'item, images de canvas |
| PhoenixPack | Items personnalisés | `phoenixpack:` | Items, règle d'item, glyphes |
| Oraxen | Items personnalisés | `oraxen:` | Items, règle d'item, images de police |
| HeadDatabase | Têtes | `hdb:` | Têtes, règle d'item |
| Slimefun | Items personnalisés | `slimefun:` | Items, règle d'item |
| MythicMobs | Items personnalisés | `mythicmobs:` | Items, mécanique `zMenuPlayerData` |
| MMOItems | Items personnalisés | `mmoitems:` | Items, règle d'item |
| Nova | Items personnalisés | `nova:` | Items, règle d'item |
| eco | Items personnalisés | `eco:` | Items, règle d'item |
| NextGens | Items personnalisés | `nextgens_generators:` | Items de générateurs, règle d'item |
| zItems | Items personnalisés | `zitems:` | Items |
| ExecutableItems | Items personnalisés | `ei:` | Items, règle d'item |
| ExecutableBlocks | Items personnalisés | `eb:` | Items, règle d'item |
| BreweryX | Items personnalisés | `breweryx:` | Items de brassage |
| Denizen | Règles d'items | - | Règle d'item `denizen` |
| zHead | Têtes | `zhd:` | Têtes |
| HMCCosmetics | Cosmétiques | `hmc_cosmetics:` | Items cosmétiques |
| MagicCosmetics | Cosmétiques | `magic_cosmetics:` | Items cosmétiques |
| Jobs Reborn | Métiers | - | Condition `job` |
| Shopkeepers | Boutiques | - | Action `shopkeeper` |
| Floodgate | Bedrock | - | Formulaires Bedrock natifs |
| PacketEvents | Paquets | - | Animation de titre, `change-title`, vidage `PACKET_EVENT`, limiteur de clics |
| ViaVersion / ProtocolSupport | Versions | - | Version du client pour les dialogues |
| *(intégré)* | Matériau | `armor:` | Item porté par le joueur |
| *(intégré)* | Matériau | `base64:` | Item encodé en Base64 |

## Utiliser des matériaux personnalisés

Le matériau d'un item personnalisé s'écrit `préfixe:identifiant` :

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

## Détection des plugins

zMenu détecte les plugins installés au démarrage et active leurs fonctionnalités. Rien à configurer : installez le plugin et redémarrez le serveur.
