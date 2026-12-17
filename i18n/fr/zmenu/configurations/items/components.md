---
title: Components
description: Référence complète des composants d'item de zMenu 1.2.0.0 (Paper 1.21.4+)
---

# Composants d'Item

Les items sont faits de composants de données. zMenu les lit dans la section `components` d'un item et les applique avec l'API des composants de données de Paper.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu 1.2.0.0 nécessite Paper 1.21.4 ou plus récent : chaque composant de cette page fonctionne sur tous les serveurs pris en charge, sauf si un badge indique une version plus récente. Un composant qui demande une version plus récente que celle de votre serveur n'y est pas enregistré. L'ancien code pour les serveurs antérieurs à 1.21.4 (les composants écrits avec l'ancien item meta) est supprimé.

Les clés des composants s'écrivent en kebab-case (`death-effects`, `fade-colors`, `hide-tooltip`…). Les anciennes clés snake_case de quelques composants (`death_effects`, `fade_colors`, `has_trail`, `has_twinkle`, `show_particles`, `show_icon`, `hide_tooltip`, `hidden_components`, les clés de `kinetic-weapon`, `blocks-attacks` et `tool`) sont encore lues, avec un avertissement dans la console qui donne la nouvelle clé : mettez vos fichiers à jour.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Placeholders dans les composants</CalloutTitle>

<CalloutDescription>
Les valeurs des champs de composant peuvent contenir des placeholders. Toute valeur qui contient un `%` est résolue pour chaque joueur à la construction de l'item, avec les valeurs du menu, les placeholders `%zmenu_…%` et PlaceholderAPI. Cela fonctionne pour les couleurs, les enums, les nombres et les textes, par exemple `dyed-color: "%my_color_placeholder%"`. Un item qui a une telle valeur n'est jamais gardé par le cache d'items (`enable-cache-item-stack`).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Formats de couleur</CalloutTitle>

<CalloutDescription>
Chaque champ de couleur (`dyed-color`, `map-color`, `firework-explosion` `colors`/`fade-colors`, `custom-model-data` `colors`, `potion-contents` `custom-color`, couleurs de collier, ...) accepte tous ces formats:

- Chaîne hex — `"#FFAA00"` (RRGGBB) ou `"#80FFAA00"` (AARRGGBB)
- Entier — `16755200` (RGB ou ARGB, décimal)
- Chaîne avec virgules — `"255,128,0"` ou `"255,128,0,128"` (RGB[A], avec ou sans espaces, valeurs limitées à 0–255)
- Liste de flottants — `[1.0, 0.5, 0.0]` (RGB[A], 0.0–1.0)
- Liste d'entiers — `[255, 128, 0]` (RGB[A], 0–255)
</CalloutDescription>

</CalloutContainer>

## Structure de base

```yaml
item:
  material: DIAMOND_SWORD
  components:
    custom-name: "<gold><bold>Epee Legendaire"
    lore:
      - "<gray>Une arme puissante"
    enchantments:
      sharpness: 5
```

---

## attack-range <span class="badge badge--danger">1.21.11+</span>

Définit la portée d'attaque d'un item en blocs.

**Minecraft Wiki:** [attack_range](https://minecraft.wiki/w/Data_component_format#attack_range)

| Clé | Type | Défaut | Plage | Description |
|-----|------|--------|-------|-------------|
| `min-reach` | Float | `0` | 0-64 | Distance de portée minimale en mode survie |
| `max-reach` | Float | `3` | 0-64 | Distance de portée maximale en mode survie |
| `min-creative-reach` | Float | `0` | 0-64 | Distance de portée minimale en mode créatif |
| `max-creative-reach` | Float | `5` | 0-64 | Distance de portée maximale en mode créatif |
| `hitbox-margin` | Float | `0.3` | 0-1 | Marge supplémentaire pour la détection de hitbox |
| `mob-factor` | Float | `1` | 0-2 | Multiplicateur applique aux hitbox des mobs |

```yaml
components:
  attack-range:
    min-reach: 0
    max-reach: 5
    min-creative-reach: 0
    max-creative-reach: 6
    hitbox-margin: 0.3
    mob-factor: 1.0
```

---

## attack-animation <span class="badge badge--danger">26.3+</span>

Configure l'animation jouée lors d'une attaque avec l'item. Depuis Minecraft 26.3, ce composant remplace [`swing-animation`](#swing-animation).

**Minecraft Wiki:** [attack_animation](https://minecraft.wiki/w/Data_component_format#attack_animation)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `duration` | Integer | `6` | Durée de l'animation en ticks |
| `type` | String | `WHACK` | Type d'animation |

```yaml
components:
  attack-animation:
    duration: 6
    type: STAB
```

**Types d'animation:** `NONE`, `WHACK`, `STAB`

<CalloutContainer type="info">

<CalloutDescription>
Sur un serveur 26.3+, l'ancien nom `swing-animation` est toujours lu comme `attack-animation`, avec un avertissement dans la console vous demandant de le renommer.
</CalloutDescription>

</CalloutContainer>

---

## attribute-modifiers

Ajoute des modificateurs d'attributs à l'item.

**Minecraft Wiki:** [attribute_modifiers](https://minecraft.wiki/w/Data_component_format#attribute_modifiers)

| Clé | Type | Requis | Description |
|-----|------|--------|-------------|
| `type` | String | Oui | Type d'attribut (ex: `generic.attack_damage`) |
| `amount` | Double | Oui | Valeur du modificateur |
| `operation` | String | Oui | Type d'operation: `add_value`, `add_multiplied_base`, `add_multiplied_total` |
| `slot` | String | Non | Emplacement d'équipement: `any`, `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet` |
| `id` | String | Non | Identifiant unique du modificateur |

```yaml
components:
  attribute-modifiers:
    - type: generic.attack_damage
      amount: 10
      operation: add_value
      slot: mainhand
      id: "my_plugin:attack_bonus"
    - type: generic.movement_speed
      amount: 0.1
      operation: add_multiplied_base
      slot: feet
```

**Types d'attributs disponibles:**
- `generic.armor` - Points d'armure
- `generic.armor_toughness` - Solidité d'armure
- `generic.attack_damage` - Dégâts d'attaque
- `generic.attack_knockback` - Recul d'attaque
- `generic.attack_speed` - Vitesse d'attaque
- `generic.flying_speed` - Vitesse de vol
- `generic.follow_range` - Distance de suivi
- `generic.knockback_resistance` - Résistance au recul
- `generic.luck` - Chance
- `generic.max_absorption` - Absorption maximale
- `generic.max_health` - Santé maximale
- `generic.movement_speed` - Vitesse de déplacement
- `generic.scale` - Échelle de l'entité
- `generic.step_height` - Hauteur de pas

---

## banner-patterns

Définit les motifs sur un item de bannière.

**Minecraft Wiki:** [banner_patterns](https://minecraft.wiki/w/Data_component_format#banner_patterns)

```yaml
components:
  banner-patterns:
    - pattern: stripe_top
      color: red
    - pattern: cross
      color: blue
```

---

## base-color

Définit la couleur de base pour les boucliers et bannières.

**Minecraft Wiki:** [base_color](https://minecraft.wiki/w/Data_component_format#base_color)

```yaml
components:
  base-color: RED
```

**Couleurs disponibles:** `WHITE`, `ORANGE`, `MAGENTA`, `LIGHT_BLUE`, `YELLOW`, `LIME`, `PINK`, `GRAY`, `LIGHT_GRAY`, `CYAN`, `PURPLE`, `BLUE`, `BROWN`, `GREEN`, `RED`, `BLACK`

---

## block-state

Définit les propriétés d'etat de bloc pour les items de bloc lorsqu'ils sont placés.

**Minecraft Wiki:** [block_state](https://minecraft.wiki/w/Data_component_format#block_state)

```yaml
components:
  block-state:
    facing: north
    powered: true
    waterlogged: false
```

---

## blocks-attacks <span class="badge badge--danger">1.21.5+</span>

Configure le comportement de blocage comme un bouclier pour les items.

**Minecraft Wiki:** [blocks_attacks](https://minecraft.wiki/w/Data_component_format#blocks_attacks)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `block-delay-seconds` | Float | `0` | Délai avant que le blocage devienne actif |
| `disable-cooldown-scale` | Float | `1` | Échelle du temps de recharge quand le bouclier est désactivé |
| `block-sound` | String | - | Son joue lors du blocage |
| `disable-sound` | String | - | Son joue quand le bouclier est désactivé |
| `item-damage.threshold` | Float | `0` | Seuil de dégâts avant que l'item prenne des dégâts |
| `item-damage.base` | Float | `0` | Dégâts de base de l'item |
| `item-damage.factor` | Float | `1.5` | Facteur multiplicateur de dégâts |
| `damage-reductions` | List | `[]` | Liste des règles de réduction de dégâts |

**Propriétés de réduction de dégâts:**
| Clé | Type | Description |
|-----|------|-------------|
| `type` | String/List | Type(s) de dégâts à réduire |
| `base` | Float | Réduction de dégâts de base |
| `factor` | Float | Facteur de réduction de dégâts |
| `horizontal-blocking-angle` | Float | Angle de blocage en degrés (défaut: 90) |

```yaml
components:
  blocks-attacks:
    block-delay-seconds: 0.25
    disable-cooldown-scale: 1.0
    block-sound: item.shield.block
    disable-sound: item.shield.break
    item-damage:
      threshold: 3.0
      base: 0
      factor: 1.5
    damage-reductions:
      - type: player_attack
        base: 5.0
        factor: 0.5
        horizontal-blocking-angle: 90
```

---

## break-sound <span class="badge badge--danger">1.21.5+</span>

Définit le son joue lorsque l'item se casse.

**Minecraft Wiki:** [break_sound](https://minecraft.wiki/w/Data_component_format#break_sound)

```yaml
components:
  break-sound: "entity.item.break"
```

---

## bundle-contents

Stocke des items dans un sac.

**Minecraft Wiki:** [bundle_contents](https://minecraft.wiki/w/Data_component_format#bundle_contents)

```yaml
components:
  bundle-contents:
    - material: DIAMOND
      amount: 10
    - material: EMERALD
      amount: 5
    - material: GOLD_INGOT
      amount: 20
```

---

## can-break

Restreint les blocs que l'item est autorisé à casser en mode Aventure.

**Minecraft Wiki:** [can_break](https://minecraft.wiki/w/Data_component_format#can_break)

| Clé | Type | Description |
|-----|------|-------------|
| `blocks` | List | Types de blocs (ou tags) que l'item peut casser (ex: `minecraft:stone`) |

```yaml
components:
  can-break:
    blocks:
      - minecraft:stone
      - minecraft:dirt
```

---

## can-place-on

Restreint les blocs sur lesquels l'item est autorisé à être placé en mode Aventure.

**Minecraft Wiki:** [can_place_on](https://minecraft.wiki/w/Data_component_format#can_place_on)

| Clé | Type | Description |
|-----|------|-------------|
| `blocks` | List | Types de blocs (ou tags) sur lesquels l'item peut être place (ex: `minecraft:grass_block`) |

```yaml
components:
  can-place-on:
    blocks:
      - minecraft:grass_block
      - minecraft:stone
```

---

## charged-projectiles

Stocke des projectiles dans les arbalètes.

**Minecraft Wiki:** [charged_projectiles](https://minecraft.wiki/w/Data_component_format#charged_projectiles)

```yaml
components:
  charged-projectiles:
    - material: ARROW
      amount: 1
    - material: SPECTRAL_ARROW
      amount: 1
```

---

## consumable

Configure comment un item est consomme.

**Minecraft Wiki:** [consumable](https://minecraft.wiki/w/Data_component_format#consumable)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `consume-seconds` | Float | `1.6` | Temps pour consommer l'item en secondes |
| `animation` | String | `EAT` | Type d'animation |
| `consume-sound` | String | `entity.generic.eat` | Son joue lors de la consommation |
| `has-consume-particles` | Boolean | `true` | Afficher les particules lors de la consommation |
| `on-consume-effects` | List | aucun | Effets à appliquer lors de la consommation ; obligatoire : absent ou vide, le composant est ignoré |

```yaml
components:
  consumable:
    consume-seconds: 1.6
    animation: EAT
    consume-sound: entity.generic.eat
    has-consume-particles: true
    on-consume-effects:
      - type: APPLY_EFFECTS
        probability: 1.0
        potion-effects:
          - id: speed
            duration: 600
            amplified: true   # level II (the only levels are I and II)
            show-particles: true
            show-icon: true
      - type: PLAY_SOUND
        sound: entity.player.burp
      - type: TELEPORT_RANDOMLY
        diameter: 16.0
      - type: CLEAR_ALL_EFFECTS
      - type: REMOVE_EFFECTS
        effects:
          - poison
          - wither
```

**Types d'animation:** `EAT`, `DRINK`, `BLOCK`, `BOW`, `SPEAR`, `CROSSBOW`, `SPYGLASS`, `TOOT_HORN`, `BRUSH`, `BUNDLE`

**Types d'effets:**
- `APPLY_EFFECTS` - Appliquer des effets de potion avec probabilité
- `PLAY_SOUND` - Jouer un son
- `TELEPORT_RANDOMLY` - Téléporter aléatoirement dans un diamètre
- `CLEAR_ALL_EFFECTS` - Supprimer tous les effets de potion
- `REMOVE_EFFECTS` - Supprimer des effets spécifiques

---

## container

Stocke des items à l'intérieur de l'item (comme les boîtes de shulker).

**Minecraft Wiki:** [container](https://minecraft.wiki/w/Data_component_format#container)

| Clé | Type | Description |
|-----|------|-------------|
| `slot` | Integer | Index de l'emplacement (0-26 pour les boîtes de shulker) |
| `material` | String | Matériau de l'item |
| `amount` | Integer | Quantité de l'item |

```yaml
components:
  container:
    - slot: 0
      material: DIAMOND
      amount: 64
    - slot: 1
      material: EMERALD
      amount: 32
```

---

## container-loot

Définit la table de butin pour les items conteneurs.

**Minecraft Wiki:** [container_loot](https://minecraft.wiki/w/Data_component_format#container_loot)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `loot-table` | String | - | Nom de la table de butin (ex: `DESERT_PYRAMID`) |
| `seed` | Long | `0` | Graine aléatoire pour la génération du butin |

```yaml
components:
  container-loot:
    loot-table: DESERT_PYRAMID
    seed: 12345
```

**Tables de butin disponibles:** `ABANDONED_MINESHAFT`, `BASTION_BRIDGE`, `BURIED_TREASURE`, `DESERT_PYRAMID`, `END_CITY_TREASURE`, `JUNGLE_TEMPLE`, `NETHER_BRIDGE`, `PILLAGER_OUTPOST`, `SHIPWRECK_TREASURE`, `SIMPLE_DUNGEON`, `STRONGHOLD_CORRIDOR`, `VILLAGE_ARMORER`, `WOODLAND_MANSION`, et plus.

---

## custom-data

Stocke des données persistantes personnalisées (NBT) sur l'item.

**Minecraft Wiki:** [custom_data](https://minecraft.wiki/w/Data_component_format#custom_data)

Supporte plusieurs types de données avec détection automatique du type:
- String
- Boolean
- Integer
- Long
- Double
- Float
- Byte
- Short
- Tableaux byte[], int[], long[]

```yaml
components:
  custom-data:
    "my_plugin:item_id": "legendary_sword"
    "my_plugin:level": 10
    "my_plugin:enchanted": true
    "my_plugin:damage_bonus": 5.5
```

---

## custom-model-data

Données de modèle personnalisé pour l'intégration des packs de ressources.

**Minecraft Wiki:** [custom_model_data](https://minecraft.wiki/w/Data_component_format#custom_model_data)

| Clé | Type | Description |
|-----|------|-------------|
| `floats` | List&lt;Float&gt; | Valeurs flottantes pour les prédicats |
| `flags` | List&lt;Boolean&gt; | Drapeaux booléens pour les prédicats |
| `strings` | List&lt;String&gt; | Valeurs de chaîne pour les prédicats |
| `colors` | List&lt;Color&gt; | Valeurs de couleur (format hex) |

```yaml
components:
  custom-model-data:
    floats:
      - 1.0
      - 2.5
    flags:
      - true
      - false
    strings:
      - "variant_a"
    colors:
      - "#FF5555"
      - "#55FF55"
```

---

## damage

Définit la valeur de dégâts actuelle de l'item.

**Minecraft Wiki:** [damage](https://minecraft.wiki/w/Data_component_format#damage)

```yaml
components:
  damage: 100
```

---

## damage-resistant

Rend l'item résistant à des types de dégâts spécifiques.

**Minecraft Wiki:** [damage_resistant](https://minecraft.wiki/w/Data_component_format#damage_resistant)

| Clé | Type | Description |
|-----|------|-------------|
| `types` | String | Tag de type de dégâts à résister |

```yaml
components:
  damage-resistant:
    types: "minecraft:is_fire"
```

**Tags de types de dégâts disponibles:** `is_fire`, `is_explosion`, `is_projectile`, `is_fall`, `bypasses_armor`, `bypasses_shield`, `is_drowning`, `is_freezing`

---

## damage-type <span class="badge badge--danger">1.21.11+</span>

Définit le type de dégâts infligés par l'item lorsqu'il est utilise comme arme.

**Minecraft Wiki:** [damage_type](https://minecraft.wiki/w/Data_component_format#damage_type)

```yaml
components:
  damage-type: "minecraft:player_attack"
```

**Types de dégâts courants:** `player_attack`, `mob_attack`, `arrow`, `fireball`, `magic`, `wither`, `dragon_breath`, `freeze`, `sonic_boom`

---

## dyed-color

Définit la couleur de teinture pour les armures en cuir et autres items teignables.

**Minecraft Wiki:** [dyed_color](https://minecraft.wiki/w/Data_component_format#dyed_color)

```yaml
components:
  dyed-color: "#FF5555"
```

---

## dye <span class="badge badge--danger">26.1+</span>

Définit la couleur de teinture de l'item (le composant `minecraft:dye` de Minecraft 26.1).

```yaml
components:
  dye: PURPLE
```

**Couleurs disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html).

---

## enchantable

Définit la valeur d'enchantabilité de l'item.

**Minecraft Wiki:** [enchantable](https://minecraft.wiki/w/Data_component_format#enchantable)

```yaml
components:
  enchantable: 15
```

---

## enchantment-glint-override

Force ou supprimé l'effet de lueur d'enchantement.

**Minecraft Wiki:** [enchantment_glint_override](https://minecraft.wiki/w/Data_component_format#enchantment_glint_override)

```yaml
components:
  enchantment-glint-override: true   # Forcer la lueur
```

```yaml
components:
  enchantment-glint-override: false  # Supprimer la lueur
```

---

## enchantments

Ajoute des enchantements à l'item.

**Minecraft Wiki:** [enchantments](https://minecraft.wiki/w/Data_component_format#enchantments)

```yaml
components:
  enchantments:
    sharpness: 5
    unbreaking: 3
    fire_aspect: 2
    mending: 1
```

---

## custom-name

Définit le nom personnalisé de l'item.

**Minecraft Wiki:** [custom_name](https://minecraft.wiki/w/Data_component_format#custom_name)

```yaml
components:
  custom-name: "<gold><bold>Legendary Sword"
```

---

## intangible-projectile

Rend intangibles les projectiles tirés avec cet item (ils traversent les blocs).

**Minecraft Wiki:** [intangible_projectile](https://minecraft.wiki/w/Data_component_format#intangible_projectile)

```yaml
components:
  intangible-projectile: true
```

---

## map-decorations

Ajoute des décorations aux cartes remplies.

**Minecraft Wiki:** [map_decorations](https://minecraft.wiki/w/Data_component_format#map_decorations)

| Clé        | Type    | Description                                                                                                                   |
|------------|---------|-------------------------------------------------------------------------------------------------------------------------------|
| `type`     | String  | Type de décoration (par exemple `red_marker`) [liste complète](https://jd.papermc.io/paper/1.21.11/org/bukkit/map/MapCursor.Type.html) |
| `x`        | Integer | Coordonnée X sur la carte                                                                                                       |
| `z`        | Integer | Coordonnée Z sur la carte                                                                                                       |
| `rotation` | Integer | Rotation                                                                                                                      |

```yaml
components:
  map-decorations:
    - type: red_marker
      x: 100
      z: -50
      rotation: 0
    - type: blue_marker
      x: -30
      z: 75
      rotation: 4
```

---

## note-block-sound

Définit le son joué par un bloc musical posé à partir de cet item.

**Minecraft Wiki:** [note_block_sound](https://minecraft.wiki/w/Data_component_format#note_block_sound)

```yaml
components:
  note-block-sound: "minecraft:block.note_block.bell"
```

---

## pot-decorations

Ajoute des décorations aux pots décorés.
Chaque décoration est l'identifiant d'un tesson de poterie ou d'une brique.

**Minecraft Wiki:** [pot_decorations](https://minecraft.wiki/w/Data_component_format#pot_decorations)

```yaml
components:
  pot-decorations:
    - "skull_pottery_sherd"
    - "heart_pottery_sherd"
    - "blade_pottery_sherd"
    - "brick"
```

---

## equippable

Configure les propriétés d'équipement pour n'importe quel item.

**Minecraft Wiki:** [equippable](https://minecraft.wiki/w/Data_component_format#equippable)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `slot` | String | - | Emplacement d'équipement: `HEAD`, `CHEST`, `LEGS`, `FEET`, `MAINHAND`, `OFFHAND`, `BODY` |
| `equip-sound` | String | - | Son lors de l'équipement |
| `asset-id` | String | - | Emplacement de ressource pour le modèle d'équipement |
| `dispensable` | Boolean | `true` | Peut être équipé par les distributeurs |
| `swappable` | Boolean | `true` | Peut être échange avec d'autres équipements |
| `damage-on-hurt` | Boolean | `true` | Subit des dégâts quand l'entité est blessée |
| `equip-on-interact` | Boolean | `false` | S'equipe au clic droit |
| `camera-overlay` | String | - | Emplacement de ressource pour l'overlay de camera |
| `can-be-sheared` | Boolean | `false` | Peut être cisaille de l'entité |
| `shearing-sound` | String | - | Son lors du cisaillement |
| `allowed-entities` | List | - | Entités qui peuvent porter cet item |

```yaml
components:
  equippable:
    slot: HEAD
    equip-sound: item.armor.equip_leather
    asset-id: "minecraft:leather"
    dispensable: true
    swappable: true
    damage-on-hurt: true
    equip-on-interact: false
    can-be-sheared: false
    allowed-entities:
      - minecraft:player
      - minecraft:armor_stand
```

---

## firework-explosion

Configure un effet d'explosion unique d'etoile de feu d'artifice.

**Minecraft Wiki:** [firework_explosion](https://minecraft.wiki/w/Data_component_format#firework_explosion)

| Clé | Type | Description |
|-----|------|-------------|
| `shape` | String | Forme: `BALL`, `LARGE_BALL`, `BURST`, `CREEPER`, `STAR` |
| `colors` | Color | Couleur primaire (format hex) |
| `fade-colors` | Color | Couleur d'estompage (format hex) |
| `has-trail` | Boolean | A un effet de traînée |
| `has-twinkle` | Boolean | A un effet de scintillement |

```yaml
components:
  firework-explosion:
    shape: STAR
    colors: "#FF0000"
    fade-colors: "#FFFF00"
    has-trail: true
    has-twinkle: true
```

---

## fireworks

Configure les fusées de feu d'artifice.

**Minecraft Wiki:** [fireworks](https://minecraft.wiki/w/Data_component_format#fireworks)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `flight-duration` | Integer | `1` | Durée de vol (1-3) |
| `explosions` | List | `[]` | Liste des effets d'explosion |

**Propriétés d'explosion:**
| Clé | Type | Description |
|-----|------|-------------|
| `shape` | String | Forme: `BALL`, `LARGE_BALL`, `BURST`, `CREEPER`, `STAR` |
| `colors` | List | Couleurs primaires (format hex) |
| `fade-colors` | List | Couleurs d'estompage (format hex) |
| `has-trail` | Boolean | A un effet de traînée |
| `has-twinkle` | Boolean | A un effet de scintillement |

```yaml
components:
  fireworks:
    flight-duration: 2
    explosions:
      - shape: LARGE_BALL
        colors:
          - "#FF0000"
          - "#00FF00"
        fade-colors:
          - "#FFFF00"
        has-trail: true
        has-twinkle: true
```

---

## food

Rend n'importe quel item comestible.

**Minecraft Wiki:** [food](https://minecraft.wiki/w/Data_component_format#food)

| Clé | Type | Défaut | Requis | Description |
|-----|------|--------|--------|-------------|
| `nutrition` | Integer | - | Oui | Points de nourriture restaurés (barres de faim) |
| `saturation` | Float | - | Oui | Modificateur de saturation |
| `can-always-eat` | Boolean | `false` | Non | Peut manger même sans avoir faim |

```yaml
components:
  food:
    nutrition: 6
    saturation: 0.8
    can-always-eat: true
```

---

## glider

Fait fonctionner l'item comme une élytres lorsqu'il est équipé dans l'emplacement de poitrine.

**Minecraft Wiki:** [glider](https://minecraft.wiki/w/Data_component_format#glider)

```yaml
components:
  glider: true
```

---

## instrument

Configure les propriétés d'instrument de corne de chèvre.

**Minecraft Wiki:** [instrument](https://minecraft.wiki/w/Data_component_format#instrument)

**Simple (par nom d'instrument):**
```yaml
components:
  instrument: "minecraft:ponder_goat_horn"
```

**Configuration avancée:**

| Clé | Type | Description |
|-----|------|-------------|
| `sound-event` | String | Son à jouer |
| `use-duration` | Float | Durée d'utilisation en secondes |
| `range` | Float | Portée d'écoute en blocs |
| `description` | String | Description de l'instrument |

```yaml
components:
  instrument:
    sound-event: "minecraft:ponder_goat_horn"
    use-duration: 7.0
    range: 256.0
    description: "Une corne de chèvre mysterieuse"
```

**Instruments disponibles:** `ponder_goat_horn`, `sing_goat_horn`, `seek_goat_horn`, `feel_goat_horn`, `admire_goat_horn`, `call_goat_horn`, `yearn_goat_horn`, `dream_goat_horn`

---

## interact-animation <span class="badge badge--danger">26.3+</span>

Configure l'animation jouée lors de l'utilisation (clic droit) de l'item. Il accepte les mêmes clés que [`attack-animation`](#attack-animation).

**Minecraft Wiki:** [interact_animation](https://minecraft.wiki/w/Data_component_format#interact_animation)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `duration` | Integer | `6` | Durée de l'animation en ticks |
| `type` | String | `WHACK` | Type d'animation |

```yaml
components:
  interact-animation:
    duration: 10
    type: WHACK
```

**Types d'animation:** `NONE`, `WHACK`, `STAB`

---

## item-model

Définit directement le modèle de l'item.

**Minecraft Wiki:** [item_model](https://minecraft.wiki/w/Data_component_format#item_model)

```yaml
components:
  item-model: "minecraft:custom/my_model"
```

---

## item-name

Définit le nom de base de l'item. Contrairement à `custom-name`, il n'est pas affiché en italique et n'est pas changé par une enclume.

**Minecraft Wiki:** [item_name](https://minecraft.wiki/w/Data_component_format#item_name)

```yaml
components:
  item-name: "<gold>Item Special"
```

---

## jukebox-playable

Rend l'item jouable dans un jukebox.

**Minecraft Wiki:** [jukebox_playable](https://minecraft.wiki/w/Data_component_format#jukebox_playable)

```yaml
components:
  jukebox-playable: "minecraft:music_disc.cat"
```

---

## kinetic-weapon <span class="badge badge--danger">1.21.11+</span>

Configure le comportement d'arme de type lance pour le combat monte.

**Minecraft Wiki:** [kinetic_weapon](https://minecraft.wiki/w/Data_component_format#kinetic_weapon)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `delay-ticks` | Integer | `0` | Délai avant l'attaque en ticks |
| `forward-movement` | Float | `0` | Mouvement vers l'avant lors de l'impact |
| `damage-multiplier` | Float | `1` | Multiplicateur de dégâts |
| `sound` | String | - | Son lors de la charge |
| `hit-sound` | String | - | Son lors de l'impact |
| `damage-conditions` | Object | - | Conditions pour infliger des dégâts |
| `dismount-conditions` | Object | - | Conditions pour démonter la cible |
| `knockback-conditions` | Object | - | Conditions pour le recul |

**Propriétés de condition:**
| Clé | Type | Description |
|-----|------|-------------|
| `max-duration-ticks` | Integer | Durée maximale pour la condition |
| `min-speed` | Float | Vitesse minimale du joueur |
| `min-relative-speed` | Float | Vitesse minimale relative à la cible |

```yaml
components:
  kinetic-weapon:
    delay-ticks: 0
    forward-movement: 0.5
    damage-multiplier: 2.0
    sound: "entity.player.attack.sweep"
    hit-sound: "entity.player.attack.strong"
    damage-conditions:
      max-duration-ticks: 100
      min-speed: 0.5
      min-relative-speed: 0.3
    dismount-conditions:
      max-duration-ticks: 50
      min-speed: 0.8
      min-relative-speed: 0.5
```

---

## lodestone-tracker

Configure le suivi de magnétite pour la boussole.

**Minecraft Wiki:** [lodestone_tracker](https://minecraft.wiki/w/Data_component_format#lodestone_tracker)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `tracked` | Boolean | `true` | Si la magnétite est suivie |
| `target.pos` | List&lt;Integer&gt; | - | Coordonnées cibles [x, y, z] |
| `target.dimension` | String | - | Nom du monde |

```yaml
components:
  lodestone-tracker:
    tracked: true
    target:
      pos: [100, 64, -200]
      dimension: world
```

---

## lore

Définit les lignes de description de l'item.

**Minecraft Wiki:** [lore](https://minecraft.wiki/w/Data_component_format#lore)

```yaml
components:
  lore:
    - "<gray>Ligne 1"
    - "<gray>Ligne 2"
    - ""
    - "<yellow>Cliquez pour utiliser !"
```

Ou en une seule ligne:

```yaml
components:
  lore: "<gray>Une description simple"
```

---

## map-color

Définit la couleur du marqueur de carte pour les cartes remplies.

**Minecraft Wiki:** [map_color](https://minecraft.wiki/w/Data_component_format#map_color)

```yaml
components:
  map-color: "#FF5555"
```

---

## map-id

Définit l'ID de carte pour les cartes remplies.

**Minecraft Wiki:** [map_id](https://minecraft.wiki/w/Data_component_format#map_id)

```yaml
components:
  map-id: 1234
```

---

## max-damage

Définit la durabilité maximale de l'item.

**Minecraft Wiki:** [max_damage](https://minecraft.wiki/w/Data_component_format#max_damage)

```yaml
components:
  max-damage: 2000
```

---

## max-stack-size

Remplace la taille de pile maximale (1-99).

**Minecraft Wiki:** [max_stack_size](https://minecraft.wiki/w/Data_component_format#max_stack_size)

```yaml
components:
  max-stack-size: 16
```

---

## minimum-attack-charge <span class="badge badge--danger">1.21.11+</span>

Définit la charge d'attaque minimale requise pour infliger des dégâts.

**Minecraft Wiki:** [minimum_attack_charge](https://minecraft.wiki/w/Data_component_format#minimum_attack_charge)

```yaml
components:
  minimum-attack-charge: 0.5
```

---

## mob-visibility <span class="badge badge--danger">26.3+</span>

Modifié la visibilité du porteur de l'item pour les types d'entités indiqués.

**Minecraft Wiki:** [mob_visibility](https://minecraft.wiki/w/Data_component_format#mob_visibility)

| Clé | Type | Description |
|-----|------|-------------|
| `targeting-entity-types` | Liste ou String | Types d'entités concernes : une liste de types d'entités, ou un tag de type d'entité commencant par `#` |
| `visibility` | Float | Multiplicateur de visibilité, de `0` à `10` |

```yaml
components:
  mob-visibility:
    targeting-entity-types:
      - minecraft:zombie
      - minecraft:skeleton
    visibility: 0.5
```

```yaml
components:
  mob-visibility:
    targeting-entity-types: "#minecraft:skeletons"
    visibility: 2
```

Les deux clés sont obligatoires : s'il en manque une, le composant est ignore avec un avertissement. Une `visibility` hors de l'intervalle `0`-`10` est ramenée dans cet intervalle.

---

## ominous-bottle-amplifier

Définit l'amplificateur de Mauvais Présage pour les bouteilles inquiétantes.

**Minecraft Wiki:** [ominous_bottle_amplifier](https://minecraft.wiki/w/Data_component_format#ominous_bottle_amplifier)

```yaml
components:
  ominous-bottle-amplifier: 4
```

---

## piercing-weapon <span class="badge badge--danger">1.21.11+</span>

Configure le comportement d'arme de type trident.

**Minecraft Wiki:** [piercing_weapon](https://minecraft.wiki/w/Data_component_format#piercing_weapon)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `deals-knockback` | Boolean | `true` | Si les coups infligent un recul |
| `dismounts` | Boolean | `false` | Si les coups démontent les cavaliers |
| `sound` | String | - | Son lors du lancer |
| `hit-sound` | String | - | Son lors de l'impact |

```yaml
components:
  piercing-weapon:
    deals-knockback: true
    dismounts: true
    sound: "item.trident.throw"
    hit-sound: "item.trident.hit"
```

---

## potion-contents

Configure les effets de potion et l'apparence.

**Minecraft Wiki:** [potion_contents](https://minecraft.wiki/w/Data_component_format#potion_contents)

| Clé | Type | Description |
|-----|------|-------------|
| `potion` | String | Type de potion de base (ex: `speed`, `healing`) |
| `custom-color` | String | Couleur de potion personnalisée (format hex) |
| `custom-name` | String | Nom de potion personnalisé |
| `custom-effects` | List | Liste des effets de potion personnalisés |

**Propriétés des effets personnalisés:**
| Clé | Type | Description |
|-----|------|-------------|
| `type` | String | Type d'effet (ex: `speed`, `jump_boost`) |
| `amplifier` | Integer | Niveau d'effet (0 = niveau 1) |
| `duration` | Integer | Durée en ticks (20 ticks = 1 seconde) |
| `ambient` | Boolean | Particules ambiantes (comme la balise) |
| `show-particles` | Boolean | Afficher les particules d'effet |
| `show-icon` | Boolean | Afficher l'icone d'effet |

```yaml
components:
  potion-contents:
    potion: speed
    custom-color: "#FF0000"
    custom-name: "<red>Potion de Super Vitesse"
    custom-effects:
      - type: speed
        amplifier: 1
        duration: 600
        ambient: false
        show-particles: true
        show-icon: true
      - type: jump_boost
        amplifier: 2
        duration: 600
```

---

## potion-duration-scale <span class="badge badge--danger">1.21.5+</span>

Multiplie la durée des effets de potion.

**Minecraft Wiki:** [potion_duration_scale](https://minecraft.wiki/w/Data_component_format#potion_duration_scale)

```yaml
components:
  potion-duration-scale: 1.5
```

---

## profile

Configure l'apparence des têtes de joueur.

**Minecraft Wiki:** [profile](https://minecraft.wiki/w/Data_component_format#profile)

**Simple (par nom de joueur ou UUID):**
```yaml
components:
  profile: "Notch"
```

```yaml
components:
  profile: "069a79f4-44e9-4726-a5be-fca90e38aaf5"
```

**Par URL de texture:**
```yaml
components:
  profile: "http://textures.minecraft.net/texture/abc123..."
```

**Configuration avancée:**
```yaml
components:
  profile:
    id: "069a79f4-44e9-4726-a5be-fca90e38aaf5"
    name: "Notch"
    texture: "http://textures.minecraft.net/texture/..."
    model: classic  # ou "slim"
    cape: "http://textures.minecraft.net/texture/..."
```

---

## rarity

Définit la rareté de l'item, ce qui affecte la couleur du nom.

**Minecraft Wiki:** [rarity](https://minecraft.wiki/w/Data_component_format#rarity)

```yaml
components:
  rarity: EPIC
```

**Valeurs disponibles:**
- `COMMON` - Nom blanc
- `UNCOMMON` - Nom jaune
- `RARE` - Nom cyan
- `EPIC` - Nom violet clair

---

## recipes

Débloque des recettes lorsque l'item est obtenu (livre de connaissances).

**Minecraft Wiki:** [recipes](https://minecraft.wiki/w/Data_component_format#recipes)

```yaml
components:
  recipes:
    - "minecraft:diamond_sword"
    - "minecraft:diamond_pickaxe"
    - "minecraft:enchanting_table"
```

---

## repair-cost

Définit le coût de réparation sur l'enclume.

**Minecraft Wiki:** [repair_cost](https://minecraft.wiki/w/Data_component_format#repair_cost)

```yaml
components:
  repair-cost: 5
```

---

## sign-text-front / sign-text-back <span class="badge badge--danger">26.3+</span>

Définit le texte écrit sur la face avant ou arrière d'un item panneau.

**Minecraft Wiki:** [sign_text](https://minecraft.wiki/w/Data_component_format)

| Clé | Type | Description |
|-----|------|-------------|
| `messages` | Liste | Jusqu'a 4 lignes de texte (format MiniMessage) |
| `color` | String | Couleur de teinture du texte (`BLACK`, `RED`, `LIGHT_BLUE`...) |
| `has-glowing-text` | Boolean | Rend le texte lumineux |

```yaml
item:
  material: OAK_SIGN
  components:
    sign-text-front:
      messages:
        - "<gold>Bienvenue"
        - "<gray>dans la"
        - "<green>Boutique"
      color: BLACK
      has-glowing-text: true
    sign-text-back:
      messages:
        - "<red>Face arriere"
```

Les lignes manquantes sont complétées par des lignes vides, et les lignes au-dela de la quatrième sont ignorées avec un avertissement.

<CalloutContainer type="warning">

<CalloutDescription>
Ces composants nécessitent `enable-mini-message-format: true` dans `config.yml`. Sinon, ils sont ignorés avec un avertissement.
</CalloutDescription>

</CalloutContainer>

---

## stored-enchantments

Enchantements stockes dans les livres enchantés.

**Minecraft Wiki:** [stored_enchantments](https://minecraft.wiki/w/Data_component_format#stored_enchantments)

```yaml
components:
  stored-enchantments:
    mending: 1
    unbreaking: 3
```

---

## suspicious-stew-effects

Définit les effets de potion pour le ragoût suspect.

**Minecraft Wiki:** [suspicious_stew_effects](https://minecraft.wiki/w/Data_component_format#suspicious_stew_effects)

```yaml
components:
  suspicious-stew-effects:
    - type: blindness
      amplifier: 0
      duration: 100
    - type: saturation
      amplifier: 0
      duration: 200
```

---

## sulfur-cube-content <span class="badge badge--danger">26.2+</span>

Définit l'item contenu dans un seau de cube de soufre. Utilisez ici la syntaxe d'item de zMenu.

```yaml
components:
  sulfur-cube-content:
    material: SULFUR
    name: "<yellow>Sulfur"
```

---

## swing-animation <span class="badge badge--danger">1.21.11+</span>

Configure l'animation de balancement lors de l'utilisation de l'item.

**Minecraft Wiki:** [swing_animation](https://minecraft.wiki/w/Data_component_format#swing_animation)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `duration` | Integer | `6` | Durée de l'animation en ticks |
| `type` | String | `WHACK` | Type d'animation |

```yaml
components:
  swing-animation:
    duration: 6
    type: WHACK
```

**Types d'animation:** `NONE`, `WHACK`, `STAB`

<CalloutContainer type="info">

<CalloutDescription>
Minecraft 26.3 a renommé ce composant en [`attack-animation`](#attack-animation). Sur un serveur 26.3+, `swing-animation` fonctionne toujours mais affiche un avertissement vous demandant de le renommer.
</CalloutDescription>

</CalloutContainer>

---

## tool

Transforme n'importe quel item en outil avec des capacités de minage.

**Minecraft Wiki:** [tool](https://minecraft.wiki/w/Data_component_format#tool)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `default-mining-speed` | Float | `1.0` | Vitesse par défaut pour les blocs non spécifiés |
| `damage-per-block` | Integer | `1` | Durabilité perdue par bloc mine |
| `can-destroy-blocks-in-creative` | Boolean | `true` | Peut casser des blocs en mode créatif |
| `rules` | List | `[]` | Règles de minage spécifiques aux blocs |

**Propriétés des règles:**
| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `blocks` | List/String | - | Bloc(s) ou tag de bloc |
| `speed` | Float | `1.0` | Vitesse de minage pour ces blocs |
| `correct-for-drops` | Boolean | `false` | Si les blocs lâchent des items lorsqu'ils sont mines |

```yaml
components:
  tool:
    default-mining-speed: 1.0
    damage-per-block: 1
    can-destroy-blocks-in-creative: true
    rules:
      - blocks:
          - minecraft:stone
          - minecraft:granite
          - minecraft:diorite
        speed: 8.0
        correct-for-drops: true
      - blocks: "#minecraft:mineable/pickaxe"
        speed: 4.0
        correct-for-drops: true
```

---

## tooltip-display <span class="badge badge--danger">1.21.5+</span>

Contrôle la visibilité de l'infobulle.

**Minecraft Wiki:** [tooltip_display](https://minecraft.wiki/w/Data_component_format#tooltip_display)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `hide-tooltip` | Boolean | `false` | Masquer l'infobulle entière |
| `hidden-components` | Liste | `[]` | Composants dont les lignes d'infobulle sont masquées (par exemple `minecraft:attribute_modifiers`, `minecraft:enchantments`) |

```yaml
components:
  tooltip-display:
    hide-tooltip: false
    hidden-components:
      - minecraft:attribute_modifiers
      - minecraft:enchantments
```

---

## tooltip-style

Définit un style d'infobulle personnalisé depuis les packs de ressources.

**Minecraft Wiki:** [tooltip_style](https://minecraft.wiki/w/Data_component_format#tooltip_style)

```yaml
components:
  tooltip-style: "minecraft:custom_tooltip"
```

---

## trim

Applique des motifs de garniture d'armure.

**Minecraft Wiki:** [trim](https://minecraft.wiki/w/Data_component_format#trim)

| Clé | Type | Requis | Description |
|-----|------|--------|-------------|
| `material` | String | Oui | Matériau de garniture |
| `pattern` | String | Oui | Motif de garniture |

```yaml
components:
  trim:
    material: gold
    pattern: sentry
```

**Matériaux:** `amethyst`, `copper`, `diamond`, `emerald`, `gold`, `iron`, `lapis`, `netherite`, `quartz`, `redstone`

**Motifs:** `coast`, `dune`, `eye`, `host`, `raiser`, `rib`, `sentry`, `shaper`, `silence`, `snout`, `spire`, `tide`, `vex`, `ward`, `wayfinder`, `wild`

---

## unbreakable

Rend l'item incassable.

**Minecraft Wiki:** [unbreakable](https://minecraft.wiki/w/Data_component_format#unbreakable)

```yaml
components:
  unbreakable: true
```

---

## use-cooldown

Ajoute un temps de recharge après l'utilisation de l'item.

**Minecraft Wiki:** [use_cooldown](https://minecraft.wiki/w/Data_component_format#use_cooldown)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `seconds` | Float | `0` | Durée du temps de recharge en secondes |
| `cooldown-group` | String | - | Identifiant du groupe de temps de recharge (les items du même groupe partagent le temps de recharge) |

```yaml
components:
  use-cooldown:
    seconds: 1.0
    cooldown-group: "my_plugin:special_items"
```

---

## use-effects <span class="badge badge--danger">1.21.11+</span>

Configure les effets lors de l'utilisation de l'item (comme la longue-vue).

**Minecraft Wiki:** [use_effects](https://minecraft.wiki/w/Data_component_format#use_effects)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `can-sprint` | Boolean | `false` | Peut sprinter pendant l'utilisation |
| `speed-multiplier` | Float | `0.2` | Multiplicateur de vitesse de déplacement pendant l'utilisation |
| `interact-vibrations` | Boolean | `true` | Émet des vibrations de sculk lors de l'interaction |

```yaml
components:
  use-effects:
    can-sprint: false
    speed-multiplier: 0.2
    interact-vibrations: true
```

---

## use-remainder

Item restant après utilisation (comme les bols de ragoût).

**Minecraft Wiki:** [use_remainder](https://minecraft.wiki/w/Data_component_format#use_remainder)

```yaml
components:
  use-remainder:
    material: BOWL
    amount: 1
```

---

## death-protection

Configure la protection contre la mort (comme un totem d'immortalité).

**Minecraft Wiki:** [death_protection](https://minecraft.wiki/w/Data_component_format#death_protection)

| Clé             | Type | Description                                      |
|-----------------|------|--------------------------------------------------|
| `death-effects` | Liste | Effets appliqués quand la mort est évitée |

```yaml
components:
  death-protection:
    death-effects:
      - type: APPLY_EFFECTS
        probability: 1.0
        effects:
          - id: regeneration
            amplified: true
            duration: 900
          - id: fire_resistance
            duration: 800
          - id: absorption
            amplified: true
            duration: 100
      - type: PLAY_SOUND
        sound: item.totem.use
      - type: TELEPORT_RANDOMLY
        diameter: 16.0
      - type: CLEAR_ALL_EFFECTS
      - type: REMOVE_EFFECTS
        effects:
          - poison
          - wither
```

**Types d'effet :**
- `APPLY_EFFECTS` : applique des effets de potion avec une probabilité
- `PLAY_SOUND` : joue un son
- `TELEPORT_RANDOMLY` : téléporte au hasard dans un diamètre
- `CLEAR_ALL_EFFECTS` : retire tous les effets de potion
- `REMOVE_EFFECTS` : retire certains effets

---

## repairable

Configure la réparation de l'item.

**Minecraft Wiki:** [repairable](https://minecraft.wiki/w/Data_component_format#repairable)

```yaml
components:
  repairable:
    items:
      - minecraft:diamond
      - minecraft:netherite_ingot
```

---

## villager-food <span class="badge badge--danger">26.3+</span>

Fait considérer l'item comme de la nourriture par les villageois, avec la valeur nutritive indiquée.

**Minecraft Wiki:** [villager_food](https://minecraft.wiki/w/Data_component_format#villager_food)

| Clé | Type | Description |
|-----|------|-------------|
| `nutrition` | Integer | Valeur nutritive de l'item pour les villageois |

```yaml
components:
  villager-food:
    nutrition: 4
```

---

## weapon <span class="badge badge--danger">1.21.5+</span>

Configure les propriétés de dégâts de l'arme.

**Minecraft Wiki:** [weapon](https://minecraft.wiki/w/Data_component_format#weapon)

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `item-damage-per-attack` | Integer | `1` | Durabilité perdue par attaque |
| `disable-blocking-for-seconds` | Float | `0` | Durée pour désactiver le blocage au bouclier |

```yaml
components:
  weapon:
    item-damage-per-attack: 1
    disable-blocking-for-seconds: 5.0
```

---

## provides-banner-patterns <span class="badge badge--danger">1.21.5+</span>

Définit les motifs de bannière fournis par l'item.

**Minecraft Wiki:** [provides_banner_patterns](https://minecraft.wiki/w/Data_component_format#provides_banner_patterns)

```yaml
components:
  provides-banner-patterns: "minecraft:flower_banner_pattern"
```

---

## provides-trim-material <span class="badge badge--danger">1.21.5+</span>

Définit le matériau d'ornement fourni par l'item.

**Minecraft Wiki:** [provides_trim_material](https://minecraft.wiki/w/Data_component_format#provides_trim_material)

```yaml
components:
  provides-trim-material: "minecraft:gold"
```

---

## provides-pottery-pattern <span class="badge badge--danger">26.3+</span>

Définit le motif de pot décoré fourni par l'item.

**Minecraft Wiki:** [provides_pottery_pattern](https://minecraft.wiki/w/Data_component_format#provides_pottery_pattern)

```yaml
components:
  provides-pottery-pattern: "minecraft:angler"
```

---

## waxed <span class="badge badge--danger">26.3+</span>

Marque l'item comme cire. `false` retire le composant de l'item.

**Minecraft Wiki:** [waxed](https://minecraft.wiki/w/Data_component_format#waxed)

```yaml
components:
  waxed: true
```

---

## writable-book-content

Contenu pour le livre et plume (livre inscriptible).

**Minecraft Wiki:** [writable_book_content](https://minecraft.wiki/w/Data_component_format#writable_book_content)

| Clé | Type | Description |
|-----|------|-------------|
| `pages` | List | Liste des pages avec contenu texte brut |

```yaml
components:
  writable-book-content:
    pages:
      - title: "Mon Journal"
        raw: "Jour 1 : J'ai commence mon aventure..."
      - raw: "Jour 2 : J'ai trouve un village..."
      - raw: "Jour 3 : J'ai decouvert une forteresse !"
```

---

## written-book-content

Contenu pour les livres signes.

**Minecraft Wiki:** [written_book_content](https://minecraft.wiki/w/Data_component_format#written_book_content)

| Clé | Type | Description |
|-----|------|-------------|
| `title` | String | Titre du livre |
| `author` | String | Nom de l'auteur |
| `generation` | String | Génération du livre: `ORIGINAL`, `COPY_OF_ORIGINAL`, `COPY_OF_COPY`, `TATTERED` |
| `pages` | List | Liste des pages avec contenu texte brut |

```yaml
components:
  written-book-content:
    title: "La Legende de Herobrine"
    author: "Notch"
    generation: ORIGINAL
    pages:
      - raw: "Chapitre 1\n\nC'etait une nuit sombre et orageuse..."
      - raw: "Chapitre 2\n\nLa silhouette mysterieuse apparut..."
      - raw: "Fin"
```

---

## axolotl/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante de l'axolotl.

```yaml
components:
  axolotl/variant: "lucy"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Axolotl.Variant.html)

---

## cat/collar <span class="badge badge--danger">1.21.5+</span>

Définit la couleur du collier du chat.

```yaml
components:
  cat/collar: "red"
```

---

## cat/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du chat.

```yaml
components:
  cat/variant: "siamese"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Cat.Type.html)

---

## cat/sound-variant <span class="badge badge--danger">26.1+</span>

Définit la variante sonore du chat, avec une clé du registre `cat_sound_variant`.

```yaml
components:
  cat/sound-variant: "minecraft:royal"
```

---

## chicken/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du poulet.

```yaml
components:
  chicken/variant: "COLD"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Chicken.Variant.html)

---

## chicken/sound-variant <span class="badge badge--danger">26.1+</span>

Définit la variante sonore du poulet, avec une clé du registre `chicken_sound_variant`.

```yaml
components:
  chicken/sound-variant: "minecraft:picky"
```

---

## cow/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante de la vache.

```yaml
components:
  cow/variant: "COLD"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Cow.Variant.html)

---

## cow/sound-variant <span class="badge badge--danger">26.1+</span>

Définit la variante sonore de la vache, avec une clé du registre `cow_sound_variant`.

```yaml
components:
  cow/sound-variant: "minecraft:moody"
```

---

## cushion/color <span class="badge badge--danger">26.3+</span>

Configure la couleur du coussin.

```yaml
components:
  cushion/color: "RED"
```

**Couleurs disponibles:** voir [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## fox/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du renard.

```yaml
components:
  fox/variant: "RED"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Fox.Type.html)

---

## frog/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante de la grenouille.

```yaml
components:
  frog/variant: "TEMPERATE"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Frog.Variant.html)

---

## horse/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du cheval.

```yaml
components:
  horse/variant: "BLACK"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Horse.Color.html)

---

## llama/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du lama.

```yaml
components:
  llama/variant: "CREAMY"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Llama.Color.html)

---

## mooshroom/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante de la meuh-champi.

```yamlcomponents:
  mooshroom/variant: "BROWN"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/MushroomCow.Variant.html)

---

## painting/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du tableau.

```yaml
components:
  painting/variant: "WITHER"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/Art.html)

---

## parrot/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du perroquet.

```yaml
components:
  parrot/variant: "BLUE"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Parrot.Variant.html)

---

## pig/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du cochon.

```yaml
components:
  pig/variant: "COLD"
``` 

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Pig.Variant.html)

---

## pig/sound-variant <span class="badge badge--danger">26.1+</span>

Définit la variante sonore du cochon, avec une clé du registre `pig_sound_variant`.

```yaml
components:
  pig/sound-variant: "minecraft:mini"
```

---

## rabbit/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du lapin.

```yaml
components:
  rabbit/variant: "BLACK"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Rabbit.Type.html)

---

## salmon/size <span class="badge badge--danger">1.21.5+</span>

Définit la taille du saumon.

```yaml
components:
  salmon/size: "SMALL"
```

**Tailles disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Salmon.Variant.html)

---


## sheep/color <span class="badge badge--danger">1.21.5+</span>

Définit la couleur du mouton.

```yaml
components:
  sheep/color: "BLACK"
```

**Couleurs disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## shulker/color <span class="badge badge--danger">1.21.5+</span>

Définit la couleur du shulker.

```yaml
components:
  shulker/color: "PURPLE"
```

**Couleurs disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

---

## tropical-fish/base-color <span class="badge badge--danger">1.21.5+</span>

Définit la couleur de base du poisson tropical.

```yaml
components:
  tropical-fish/base-color: "ORANGE"
```

**Couleurs disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## tropical-fish/pattern-color <span class="badge badge--danger">1.21.5+</span>

Définit la couleur du motif du poisson tropical.

```yaml
components:
  tropical-fish/pattern-color: "BLUE"
```

**Couleurs disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## tropical-fish/pattern <span class="badge badge--danger">1.21.5+</span>

Configure le motif du poisson tropical.

```yaml
components:
  tropical-fish/pattern: "SUNSTREAK"
```

**Motifs disponibles:** voir [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/TropicalFish.Pattern.html)

---

## villager/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du villageois.

```yaml
components:
  villager/variant: "PLAINS"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Villager.Type.html)

---

## wolf/variant <span class="badge badge--danger">1.21.5+</span>

Définit la variante du loup.

```yaml
components:
  wolf/variant: "RED"
```

**Variantes disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Wolf.Variant.html)

---

## wolf/collar <span class="badge badge--danger">1.21.5+</span>

Définit la couleur du collier du loup.

```yaml
components:
  wolf/collar: "BLUE"
```

**Couleurs disponibles :** [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## wolf/sound-variant <span class="badge badge--danger">1.21.5+</span>

Configure la variante de son du loup.

```yaml
components:
  wolf/sound-variant: "classic"
```

**Variantes de son disponibles:** voir [ici](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Wolf.SoundVariant.html).

---

## zombie-nautilus/variant <span class="badge badge--danger">1.21.11+</span>

Définit la variante du nautile zombie, avec une clé du registre `zombie_nautilus_variant`.

```yaml
components:
  zombie-nautilus/variant: "minecraft:warm"
```

---

## Exemple complet

Voici un exemple complet d'une épée légendaire personnalisée utilisant les composants:

```yaml
item:
  material: DIAMOND_SWORD
  components:
    item-name: "<gold><bold>✦ Excalibur ✦"
    lore:
      - "<gray>L'epee legendaire des rois"
      - ""
      - "<gray>Degats: <red>+15"
      - "<gray>Vitesse d'attaque: <green>+1.6"
      - ""
      - "<dark_purple><italic>Forgee dans le feu du dragon"
      - ""
      - "<yellow>Clic droit pour capacite speciale !"
    rarity: EPIC
    enchantments:
      sharpness: 10
      fire_aspect: 2
      unbreaking: 5
      mending: 1
    enchantment-glint-override: true
    attribute-modifiers:
      - type: generic.attack_damage
        amount: 15
        operation: add_value
        slot: mainhand
      - type: generic.attack_speed
        amount: 1.6
        operation: add_value
        slot: mainhand
    unbreakable: true
    max-damage: 5000
    attack-range:
      max-reach: 4
      max-creative-reach: 6
```

---

## Compatibilité des versions

Chaque composant sans badge fonctionne sur Paper 1.21.4, la plus ancienne version prise en charge par zMenu 1.2.0.0.

| Composants | Version minimale |
|---|---|
| Tous les autres composants | 1.21.4 |
| `blocks-attacks`, `break-sound`, `potion-duration-scale`, `tooltip-display`, `weapon`, `provides-banner-patterns`, `provides-trim-material`, toutes les variantes d'entité (`axolotl/variant`, `cat/collar`, `wolf/sound-variant`…) | 1.21.5 |
| `attack-range`, `damage-type`, `kinetic-weapon`, `minimum-attack-charge`, `piercing-weapon`, `swing-animation`, `use-effects`, `zombie-nautilus/variant` | 1.21.11 |
| `dye`, `cat/sound-variant`, `chicken/sound-variant`, `cow/sound-variant`, `pig/sound-variant` | 26.1 |
| `sulfur-cube-content` | 26.2 |
| `attack-animation`, `interact-animation`, `mob-visibility`, `provides-pottery-pattern`, `sign-text-front`, `sign-text-back`, `villager-food`, `waxed`, `cushion/color` | 26.3 |

## Prochaines étapes

- Apprenez à utiliser les composants dans [Configuration d'item](./item)
- Ajoutez des items aux [Boutons](../buttons/button)
- Créez des [Patterns](../patterns) pour des modèles réutilisables
