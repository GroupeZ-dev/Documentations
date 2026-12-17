---
title: Components
description: Complete reference for item components in zMenu 1.2.0.0 (Paper 1.21.4+)
---

# Item Components

Items are made of data components. zMenu reads them from the `components` section of an item and applies them with Paper's data component API.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu 1.2.0.0 needs Paper 1.21.4 or newer, so every component on this page works on every supported server unless a badge shows a newer version. A component that needs a newer version than your server is not registered on it. The old code for servers before 1.21.4 (components written with the old item meta) is removed.

Component keys are written in kebab-case (`death-effects`, `fade-colors`, `hide-tooltip`…). The old snake_case keys of a few components (`death_effects`, `fade_colors`, `has_trail`, `has_twinkle`, `show_particles`, `show_icon`, `hide_tooltip`, `hidden_components`, the `kinetic-weapon`, `blocks-attacks` and `tool` keys) are still read, with a warning in the console that names the new key: update your files.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Placeholders in components</CalloutTitle>

<CalloutDescription>
Component field values may contain placeholders. Any value that contains a `%` is resolved for each viewer when the item is built, with the menu values, the `%zmenu_…%` placeholders and PlaceholderAPI. This works for colors, enums, numbers and strings, for example `dyed-color: "%my_color_placeholder%"`. An item with such a value is never kept by the item cache (`enable-cache-item-stack`).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Color formats</CalloutTitle>

<CalloutDescription>
Every color field (`dyed-color`, `map-color`, `firework-explosion` `colors`/`fade-colors`, `custom-model-data` `colors`, `potion-contents` `custom-color`, collar colors, ...) accepts all of these formats:

- Hex string — `"#FFAA00"` (RRGGBB) or `"#80FFAA00"` (AARRGGBB)
- Integer — `16755200` (RGB or ARGB, decimal)
- Comma string — `"255,128,0"` or `"255,128,0,128"` (RGB[A], with or without spaces, values clamped 0–255)
- List of floats — `[1.0, 0.5, 0.0]` (RGB[A], 0.0–1.0)
- List of ints — `[255, 128, 0]` (RGB[A], 0–255)
</CalloutDescription>

</CalloutContainer>

## Basic Structure

```yaml
item:
  material: DIAMOND_SWORD
  components:
    custom-name: "<gold><bold>Legendary Sword"
    lore:
      - "<gray>A powerful weapon"
    enchantments:
      sharpness: 5
```

---

## attack-range <span class="badge badge--danger">1.21.11+</span>

Defines the attack range of an item in blocks.

**Minecraft Wiki:** [attack_range](https://minecraft.wiki/w/Data_component_format#attack_range)

| Key                  | Type  | Default | Range | Description                             |
|----------------------|-------|---------|-------|-----------------------------------------|
| `min-reach`          | Float | `0`     | 0-64  | Minimum reach distance in survival mode |
| `max-reach`          | Float | `3`     | 0-64  | Maximum reach distance in survival mode |
| `min-creative-reach` | Float | `0`     | 0-64  | Minimum reach distance in creative mode |
| `max-creative-reach` | Float | `5`     | 0-64  | Maximum reach distance in creative mode |
| `hitbox-margin`      | Float | `0.3`   | 0-1   | Additional margin for hitbox detection  |
| `mob-factor`         | Float | `1`     | 0-2   | Multiplier applied to mob hitboxes      |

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

Configures the animation played when attacking with the item. Since Minecraft 26.3, this component replaces [`swing-animation`](#swing-animation).

**Minecraft Wiki:** [attack_animation](https://minecraft.wiki/w/Data_component_format#attack_animation)

| Key        | Type    | Default | Description                 |
|------------|---------|---------|-----------------------------|
| `duration` | Integer | `6`     | Animation duration in ticks |
| `type`     | String  | `WHACK` | Animation type              |

```yaml
components:
  attack-animation:
    duration: 6
    type: STAB
```

**Animation Types:** `NONE`, `WHACK`, `STAB`

<CalloutContainer type="info">

<CalloutDescription>
On a 26.3+ server, the old `swing-animation` name is still read as `attack-animation`, with a warning in the console asking you to rename it.
</CalloutDescription>

</CalloutContainer>

---

## attribute-modifiers

Adds attribute modifiers to the item.

**Minecraft Wiki:** [attribute_modifiers](https://minecraft.wiki/w/Data_component_format#attribute_modifiers)

| Key         | Type   | Required | Description                                                                   |
|-------------|--------|----------|-------------------------------------------------------------------------------|
| `type`      | String | Yes      | Attribute type (e.g., `generic.attack_damage`)                                |
| `amount`    | Double | Yes      | Value of the modifier                                                         |
| `operation` | String | Yes      | Operation type: `ADD_NUMBER`, `ADD_SCALAR`, `MULTIPLY_SCALAR_1`               |
| `slot`      | String | No       | Equipment slot: `any`, `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet` |
| `key`       | String | No       | Unique identifier for the modifier                                            |

```yaml
components:
  attribute-modifiers:
    - type: generic.attack_damage
      amount: 10
      operation: add_value
      slot: mainhand
      key: "my_plugin:attack_bonus"
    - type: generic.movement_speed
      amount: 0.1
      operation: add_multiplied_base
      slot: feet
```

**Available Attributes:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/attribute/Attribute.html), support custom attributes if registered in the registry.

---

## banner-patterns

Defines patterns on a banner item.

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

Sets the base color for shields and banners.

**Minecraft Wiki:** [base_color](https://minecraft.wiki/w/Data_component_format#base_color)

```yaml
components:
  base-color: RED
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html).

---

## block-state

Sets block state properties for block items when placed.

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

Configures shield-like blocking behavior for items.

**Minecraft Wiki:** [blocks_attacks](https://minecraft.wiki/w/Data_component_format#blocks_attacks)

| Key                      | Type   | Default | Description                               |
|--------------------------|--------|---------|-------------------------------------------|
| `block-delay-seconds`    | Float  | `0`     | Delay before blocking becomes active      |
| `disable-cooldown-scale` | Float  | `1`     | Cooldown scale when shield is disabled    |
| `block-sound`            | String | -       | Sound played when blocking                |
| `disable-sound`         | String | -       | Sound played when shield is disabled      |
| `item-damage.threshold`  | Float  | `0`     | Damage threshold before item takes damage |
| `item-damage.base`       | Float  | `0`     | Base item damage                          |
| `item-damage.factor`     | Float  | `1.5`   | Damage multiplier factor                  |
| `damage-reductions`      | List   | `[]`    | List of damage reduction rules            |

**Damage Reduction Properties:**
| Key | Type | Description |
|-----|------|-------------|
| `type` | String/List | Damage type(s) to reduce |
| `base` | Float | Base damage reduction |
| `factor` | Float | Damage reduction factor |
| `horizontal-blocking-angle` | Float | Blocking angle in degrees (default: 90) |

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

Sets the sound played when the item breaks.

**Minecraft Wiki:** [break_sound](https://minecraft.wiki/w/Data_component_format#break_sound)

```yaml
components:
  break-sound: "entity.item.break"
```

---

## bundle-contents

Stores items inside a bundle.
Use zMenu item syntax inside each entry.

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

Restricts which blocks the item is allowed to break in Adventure mode.

**Minecraft Wiki:** [can_break](https://minecraft.wiki/w/Data_component_format#can_break)

| Key      | Type | Description                                              |
|----------|------|----------------------------------------------------------|
| `blocks` | List | Block types (or tags) the item may break (e.g. `minecraft:stone`) |

```yaml
components:
  can-break:
    blocks:
      - minecraft:stone
      - minecraft:dirt
```

---

## can-place-on

Restricts which blocks the item is allowed to be placed on in Adventure mode.

**Minecraft Wiki:** [can_place_on](https://minecraft.wiki/w/Data_component_format#can_place_on)

| Key      | Type | Description                                                |
|----------|------|------------------------------------------------------------|
| `blocks` | List | Block types (or tags) the item may be placed on (e.g. `minecraft:grass_block`) |

```yaml
components:
  can-place-on:
    blocks:
      - minecraft:grass_block
      - minecraft:stone
```

---

## charged-projectiles

Stores projectiles in crossbows.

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

Configures how an item is consumed.

**Minecraft Wiki:** [consumable](https://minecraft.wiki/w/Data_component_format#consumable)

| Key                     | Type    | Default              | Description                              |
|-------------------------|---------|----------------------|------------------------------------------|
| `consume-seconds`       | Float   | `1.6`                | Time to consume the item in seconds      |
| `animation`             | String  | `EAT`                | Animation type                           |
| `consume-sound`         | String  | `entity.generic.eat` | Sound played when consuming              |
| `has-consume-particles` | Boolean | `true`               | Whether to show particles when consuming |
| `on-consume-effects`    | List    | none                 | Effects to apply when consumed; required: without it, or with an empty list, the component is ignored |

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

**Animation Types:** `EAT`, `DRINK`, `BLOCK`, `BOW`, `SPEAR`, `CROSSBOW`, `SPYGLASS`, `TOOT_HORN`, `BRUSH`, `BUNDLE`

**Effect Types:**
- `APPLY_EFFECTS` - Apply potion effects with probability
- `PLAY_SOUND` - Play a sound
- `TELEPORT_RANDOMLY` - Teleport randomly within diameter
- `CLEAR_ALL_EFFECTS` - Clear all potion effects
- `REMOVE_EFFECTS` - Remove specific effects

---

## container

Stores items inside the item (like shulker boxes).

**Minecraft Wiki:** [container](https://minecraft.wiki/w/Data_component_format#container)

| Key        | Type    | Description                         |
|------------|---------|-------------------------------------|
| `slot`     | Integer | Slot index (0-26 for shulker boxes) |

Use zMenu item syntax inside each entry.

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

Sets the loot table for container items.

**Minecraft Wiki:** [container_loot](https://minecraft.wiki/w/Data_component_format#container_loot)

| Key          | Type   | Default | Description                              |
|--------------|--------|---------|------------------------------------------|
| `loot-table` | String | -       | Loot table name (e.g., `DESERT_PYRAMID`) |
| `seed`       | Long   | `0`     | Random seed for loot generation          |

```yaml
components:
  container-loot:
    loot-table: DESERT_PYRAMID
    seed: 12345
```

**Available Loot Tables:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/loot/LootTables.html).

---

## custom-data

Stores custom persistent data (NBT) on the item.

**Minecraft Wiki:** [custom_data](https://minecraft.wiki/w/Data_component_format#custom_data)

Supports multiple data types with automatic type detection:
- String
- Boolean
- Integer
- Long
- Double
- Float
- Byte
- Short
- byte[], int[], long[] arrays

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

Custom model data for resource pack integration.

**Minecraft Wiki:** [custom_model_data](https://minecraft.wiki/w/Data_component_format#custom_model_data)

| Key       | Type          | Description                                                                                                                                                                         |
|-----------|---------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `floats`  | List\<Float\>   | Float values for predicates                                                                                                                                                         |
| `flags`   | List\<Boolean\> | Boolean flags for predicates                                                                                                                                                        |
| `strings` | List\<String\>  | String values for predicates                                                                                                                                                        |
| `colors`  | List\<Color\>   | Color values. Each entry can be a hex string (e.g., `"#FFAA00"` or `"#80FFAA00"`), an integer (RGB or ARGB), a list of floats (RGB\[A\], 0.0–1.0), or a list of ints (RGB\[A\], 0–255). |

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
      - "#FFAA00"         # Hex string (RRGGBB)
      - "#80FFAA00"       # Hex string (AARRGGBB)
      - 16755200          # Integer RGB (decimal)
      - [1.0, 0.5, 0.0]   # List of floats (RGB, 0.0–1.0)
      - [1.0, 0.5, 0.0, 0.5] # List of floats (RGBA, 0.0–1.0)
      - [255, 128, 0]     # List of ints (RGB, 0–255)
      - [128, 255, 128, 0]# List of ints (RGBA, 0–255)
```

---

## damage

Sets the current damage value of the item.

**Minecraft Wiki:** [damage](https://minecraft.wiki/w/Data_component_format#damage)

```yaml
components:
  damage: 100
```

---

## damage-resistant

Makes the item resistant to specific damage types.

**Minecraft Wiki:** [damage_resistant](https://minecraft.wiki/w/Data_component_format#damage_resistant)

| Key | Type | Description |
|-----|------|-------------|
| `types` | String | Damage type tag to resist |

```yaml
components:
  damage-resistant:
    types: "minecraft:is_fire"
```

**Available Damage Type Tags:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/tag/DamageTypeTags.html).

---

## damage-type <span class="badge badge--danger">1.21.11+</span>

Sets the damage type dealt by the item when used as a weapon.

**Minecraft Wiki:** [damage_type](https://minecraft.wiki/w/Data_component_format#damage_type)

```yaml
components:
  damage-type: 
    types: "minecraft:player_attack"
```

**Common Damage Types:** `player_attack`, `mob_attack`, `arrow`, `fireball`, `magic`, `wither`, `dragon_breath`, `freeze`, `sonic_boom`

---

## dyed-color

Sets the dye color for leather armor and other dyeable items.

**Minecraft Wiki:** [dyed_color](https://minecraft.wiki/w/Data_component_format#dyed_color)

| Type          | Description                                     |
|---------------|-------------------------------------------------|
| String        | Hex string (e.g., `"#FFAA00"` or `"#80FFAA00"`) |
| Integer       | Integer RGB or ARGB (decimal)                   |
| List\<Float\>   | List of floats (RGB\[A\], 0.0–1.0)                |
| List\<Integer\> | List of ints (RGB\[A\], 0–255)                    |

```yaml
components:
  # Only use one of the following formats for dyed-color:
  dyed-color: "#FFAA00"         # Hex string (RRGGBB)
  # dyed-color: "#80FFAA00"       # Hex string (AARRGGBB)
  # dyed-color: 16755200          # Integer RGB (decimal)
  # dyed-color: [1.0, 0.5, 0.0]   # List of floats (RGB, 0.0–1.0)
  # dyed-color: [1.0, 0.5, 0.0, 0.5] # List of floats (RGBA, 0.0–1.0)
  # dyed-color: [255, 128, 0]     # List of ints (RGB, 0–255)
  # dyed-color: [128, 255, 128, 0]# List of ints (RGBA, 0–255)
```

---

## dye <span class="badge badge--danger">26.1+</span>

Sets the dye colour of the item (the `minecraft:dye` component of Minecraft 26.1).

```yaml
components:
  dye: PURPLE
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html).

---

## enchantable

Sets the enchantability value for the item.

**Minecraft Wiki:** [enchantable](https://minecraft.wiki/w/Data_component_format#enchantable)

```yaml
components:
  enchantable: 
    value: 15
```

---

## enchantment-glint-override

Force or remove the enchantment glint effect.

**Minecraft Wiki:** [enchantment_glint_override](https://minecraft.wiki/w/Data_component_format#enchantment_glint_override)

```yaml
components:
  enchantment-glint-override: true   # Force glint
```

```yaml
components:
  enchantment-glint-override: false  # Remove glint
```

---

## enchantments

Adds enchantments to the item. Supports custom enchantments if they were registered inside the registry.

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

Sets the custom name of the item.

**Minecraft Wiki:** [custom_name](https://minecraft.wiki/w/Data_component_format#custom_name)

```yaml
components:
  custom-name: "<gold><bold>Legendary Sword"
```

---

## intangible-projectile

Makes projectiles fired from this item intangible (pass through blocks).

**Minecraft Wiki:** [intangible_projectile](https://minecraft.wiki/w/Data_component_format#intangible_projectile)

```yaml
components:
  intangible-projectile: true
```

---

## map-decorations

Adds map decorations to filled maps.

**Minecraft Wiki:** [map_decorations](https://minecraft.wiki/w/Data_component_format#map_decorations)

| Key        | Type    | Description                                                                                                                   |
|------------|---------|-------------------------------------------------------------------------------------------------------------------------------|
| `type`     | String  | Decoration type (e.g., `red_marker`) [full list](https://jd.papermc.io/paper/1.21.11/org/bukkit/map/MapCursor.Type.html) |
| `x`        | Integer | X coordinate on the map                                                                                                       |
| `z`        | Integer | Z coordinate on the map                                                                                                       |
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

Sets the sound played when a note block item is placed.

**Minecraft Wiki:** [note_block_sound](https://minecraft.wiki/w/Data_component_format#note_block_sound)

```yaml
components:
  note-block-sound: "minecraft:block.note_block.bell"
```

---

## pot-decorations

Adds decorations to decorated pots.
Requires the item to be a pottery shard or brick. Each decoration is represented by a string ID corresponding to a specific pattern or design.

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

Configures equipment properties for any item.

**Minecraft Wiki:** [equippable](https://minecraft.wiki/w/Data_component_format#equippable)

| Key                 | Type    | Default | Description                                                                    |
|---------------------|---------|---------|--------------------------------------------------------------------------------|
| `slot`              | String  | -       | Equipment slot: `HEAD`, `CHEST`, `LEGS`, `FEET`, `MAINHAND`, `OFFHAND`, `BODY` |
| `equip-sound`       | String  | -       | Sound when equipping                                                           |
| `asset-id`          | String  | -       | Resource location for the equipment model                                      |
| `dispensable`       | Boolean | `true`  | Can be equipped by dispensers                                                  |
| `swappable`         | Boolean | `true`  | Can be swapped with other equipment                                            |
| `damage-on-hurt`    | Boolean | `true`  | Takes damage when the entity is hurt                                           |
| `equip-on-interact` | Boolean | `false` | Equip on right-click interaction                                               |
| `camera-overlay`    | String  | -       | Resource location for camera overlay                                           |
| `can-be-sheared`    | Boolean | `false` | Can be sheared off the entity                                                  |
| `shearing-sound`    | String  | -       | Sound when shearing                                                            |
| `allowed-entities`  | List    | -       | Entities that can wear this item                                               |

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

Configures a single firework star explosion effect.

**Minecraft Wiki:** [firework_explosion](https://minecraft.wiki/w/Data_component_format#firework_explosion)

| Key           | Type       | Description                                                                                                                                                                             |
|---------------|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `shape`       | String     | Shape: `BALL`, `LARGE_BALL`, `BURST`, `CREEPER`, `STAR`                                                                                                                                 |
| `colors`      | Color/List | Primary color(s). Each entry can be a hex string (e.g., `"#FFAA00"` or `"#80FFAA00"`), an integer (RGB or ARGB), a list of floats (RGB[A], 0.0–1.0), or a list of ints (RGB[A], 0–255). |
| `fade-colors` | Color/List | Fade color(s). Same formats as `colors`.                                                                                                                                                |
| `has-trail`   | Boolean    | Has trail effect                                                                                                                                                                        |
| `has-twinkle` | Boolean    | Has twinkle/flicker effect                                                                                                                                                              |

**Accepted Color Formats for `colors` and `fade-colors`:**

| Type          | Description                                     |
|---------------|-------------------------------------------------|
| String        | Hex string (e.g., `"#FFAA00"` or `"#80FFAA00"`) |
| Integer       | Integer RGB or ARGB (decimal)                   |
| List\<Float\>   | List of floats (RGB\[A\], 0.0–1.0)                |
| List\<Integer\> | List of ints (RGB\[A\], 0–255)                    |

```yaml
components:
  firework-explosion:
    shape: STAR
    # Only use one of the following formats for colors:
    colors: "#FFAA00"         # Hex string (RRGGBB)
    # colors: "#80FFAA00"       # Hex string (AARRGGBB)
    # colors: 16755200          # Integer RGB (decimal)
    # colors: [1.0, 0.5, 0.0]   # List of floats (RGB, 0.0–1.0)
    # colors: [1.0, 0.5, 0.0, 0.5] # List of floats (RGBA, 0.0–1.0)
    # colors: [255, 128, 0]     # List of ints (RGB, 0–255)
    # colors: [128, 255, 128, 0]# List of ints (RGBA, 0–255)
    # Only use one of the following formats for fade-colors:
    fade-colors: "#FFFF00"         # Hex string (RRGGBB)
    # fade-colors: "#80FFFF00"       # Hex string (AARRGGBB)
    # fade-colors: 16776960          # Integer RGB (decimal)
    # fade-colors: [1.0, 1.0, 0.0]   # List of floats (RGB, 0.0–1.0)
    # fade-colors: [1.0, 1.0, 0.0, 0.5] # List of floats (RGBA, 0.0–1.0)
    # fade-colors: [255, 255, 0]     # List of ints (RGB, 0–255)
    # fade-colors: [128, 255, 255, 0]# List of ints (RGBA, 0–255)
    has-trail: true
    has-twinkle: true
```

---

## fireworks

Configures firework rockets.

**Minecraft Wiki:** [fireworks](https://minecraft.wiki/w/Data_component_format#fireworks)

| Key               | Type    | Default | Description               |
|-------------------|---------|---------|---------------------------|
| `flight-duration` | Integer | `1`     | Flight duration (1-3)     |
| `explosions`      | List    | `[]`    | List of explosion effects |

Each entry in `explosions` follows the same properties as [`firework-explosion`](#firework-explosion).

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

Makes any item edible.

**Minecraft Wiki:** [food](https://minecraft.wiki/w/Data_component_format#food)

| Key              | Type    | Default | Required | Description                        |
|------------------|---------|---------|----------|------------------------------------|
| `nutrition`      | Integer | -       | Yes      | Food points restored (hunger bars) |
| `saturation`     | Float   | -       | Yes      | Saturation modifier                |
| `can-always-eat` | Boolean | `false` | No       | Can eat even when not hungry       |

```yaml
components:
  food:
    nutrition: 6
    saturation: 0.8
    can-always-eat: true
```

---

## glider

Makes the item function as an elytra when equipped in the chest slot.

**Minecraft Wiki:** [glider](https://minecraft.wiki/w/Data_component_format#glider)

```yaml
components:
  glider: true
```

---

## instrument

Configures goat horn instrument properties.

**Minecraft Wiki:** [instrument](https://minecraft.wiki/w/Data_component_format#instrument)

**Simple (by instrument name):**
```yaml
components:
  instrument: "minecraft:ponder_goat_horn"
```

**Advanced configuration:**

| Key            | Type   | Description                |
|----------------|--------|----------------------------|
| `sound-event`  | String | Sound to play              |
| `use-duration` | Float  | Duration of use in seconds |
| `range`        | Float  | Hearing range in blocks    |
| `description`  | String | Instrument description     |

```yaml
components:
  instrument:
    sound-event: "minecraft:ponder_goat_horn"
    use-duration: 7.0
    range: 256.0
    description: "A mysterious goat horn"
```

**Available Instruments:** `ponder_goat_horn`, `sing_goat_horn`, `seek_goat_horn`, `feel_goat_horn`, `admire_goat_horn`, `call_goat_horn`, `yearn_goat_horn`, `dream_goat_horn`

---

## interact-animation <span class="badge badge--danger">26.3+</span>

Configures the animation played when using (right-clicking) the item. It takes the same keys as [`attack-animation`](#attack-animation).

**Minecraft Wiki:** [interact_animation](https://minecraft.wiki/w/Data_component_format#interact_animation)

| Key        | Type    | Default | Description                 |
|------------|---------|---------|-----------------------------|
| `duration` | Integer | `6`     | Animation duration in ticks |
| `type`     | String  | `WHACK` | Animation type              |

```yaml
components:
  interact-animation:
    duration: 10
    type: WHACK
```

**Animation Types:** `NONE`, `WHACK`, `STAB`

---

## item-model

Sets the item model directly.

**Minecraft Wiki:** [item_model](https://minecraft.wiki/w/Data_component_format#item_model)

```yaml
components:
  item-model: "minecraft:custom/my_model"
```

---

## item-name

Sets the base name of the item. Unlike `custom-name`, it is not shown in italic and is not changed by an anvil.

**Minecraft Wiki:** [item_name](https://minecraft.wiki/w/Data_component_format#item_name)

```yaml
components:
  item-name: "<gold>Special Item"
```

---

## jukebox-playable

Makes the item playable in a jukebox.

**Minecraft Wiki:** [jukebox_playable](https://minecraft.wiki/w/Data_component_format#jukebox_playable)

```yaml
components:
  jukebox-playable: "minecraft:music_disc.cat"
```

---

## kinetic-weapon <span class="badge badge--danger">1.21.11+</span>

Configures lance-like weapon behavior for mounted combat.

**Minecraft Wiki:** [kinetic_weapon](https://minecraft.wiki/w/Data_component_format#kinetic_weapon)

| Key                    | Type    | Default | Description                       |
|------------------------|---------|---------|-----------------------------------|
| `delay-ticks`          | Integer | `0`     | Delay before attack in ticks      |
| `forward-movement`     | Float   | `0`     | Forward movement on hit           |
| `damage-multiplier`    | Float   | `1`     | Damage multiplier                 |
| `sound`                | String  | -       | Sound when charging               |
| `hit-sound`            | String  | -       | Sound when hitting                |
| `damage-conditions`    | Object  | -       | Conditions for dealing damage     |
| `dismount-conditions`  | Object  | -       | Conditions for dismounting target |
| `knockback-conditions` | Object  | -       | Conditions for knockback          |

**Condition Properties:**
| Key | Type | Description |
|-----|------|-------------|
| `max-duration-ticks` | Integer | Maximum duration for condition |
| `min-speed` | Float | Minimum player speed |
| `min-relative-speed` | Float | Minimum speed relative to target |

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

Configures compass lodestone tracking.

**Minecraft Wiki:** [lodestone_tracker](https://minecraft.wiki/w/Data_component_format#lodestone_tracker)

| Key                | Type                | Default | Description                      |
|--------------------|---------------------|---------|----------------------------------|
| `tracked`          | Boolean             | `true`  | Whether the lodestone is tracked |
| `target.pos`       | List&lt;Integer&gt; | -       | Target coordinates [x, y, z]     |
| `target.dimension` | String              | -       | World name                       |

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

Sets the item's description lines.

**Minecraft Wiki:** [lore](https://minecraft.wiki/w/Data_component_format#lore)

```yaml
components:
  lore:
    - "<gray>Line 1"
    - "<gray>Line 2"
    - ""
    - "<yellow>Click to use!"
```

Or as a single line:

```yaml
components:
  lore: "<gray>A simple description"
```

---

## map-color

Sets the map marker color for filled maps.

**Minecraft Wiki:** [map_color](https://minecraft.wiki/w/Data_component_format#map_color)

> [!NOTE]
> The `map-color` field uses the same color parsing method as [`firework-explosion`](#firework-explosion) `colors` and `fade-colors`. All supported formats (hex string, integer, float/int arrays/lists) are accepted.

```yaml
components:
  map-color: "#FF5555"
  # map-color: 16737717
  # map-color: [1.0, 0.33, 0.33]
  # map-color: [255, 85, 85]
```

---

## map-id

Sets the map ID for filled maps.

**Minecraft Wiki:** [map_id](https://minecraft.wiki/w/Data_component_format#map_id)

```yaml
components:
  map-id: 1234
```

---

## max-damage

Sets the maximum durability of the item.

**Minecraft Wiki:** [max_damage](https://minecraft.wiki/w/Data_component_format#max_damage)

```yaml
components:
  max-damage: 2000
```

---

## max-stack-size

Override the maximum stack size (1-99).

**Minecraft Wiki:** [max_stack_size](https://minecraft.wiki/w/Data_component_format#max_stack_size)

```yaml
components:
  max-stack-size: 16
```

---

## minimum-attack-charge <span class="badge badge--danger">1.21.11+</span>

Sets the minimum attack charge required to deal damage.

**Minecraft Wiki:** [minimum_attack_charge](https://minecraft.wiki/w/Data_component_format#minimum_attack_charge)

```yaml
components:
  minimum-attack-charge: 0.5
```

---

## mob-visibility <span class="badge badge--danger">26.3+</span>

Changes how visible the holder of the item is to the listed entity types.

**Minecraft Wiki:** [mob_visibility](https://minecraft.wiki/w/Data_component_format#mob_visibility)

| Key                      | Type           | Description                                                                             |
|--------------------------|----------------|-----------------------------------------------------------------------------------------|
| `targeting-entity-types` | List or String | Entity types affected: a list of entity types, or an entity type tag starting with `#` |
| `visibility`             | Float          | Visibility multiplier, from `0` to `10`                                                 |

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

Both keys are required: if one is missing, the component is ignored with a warning. A `visibility` outside `0`-`10` is clamped to that range.

---

## ominous-bottle-amplifier

Sets the Bad Omen amplifier for ominous bottles.

**Minecraft Wiki:** [ominous_bottle_amplifier](https://minecraft.wiki/w/Data_component_format#ominous_bottle_amplifier)

```yaml
components:
  ominous-bottle-amplifier: 4
```

---

## piercing-weapon <span class="badge badge--danger">1.21.11+</span>

Configures trident-like weapon behavior.

**Minecraft Wiki:** [piercing_weapon](https://minecraft.wiki/w/Data_component_format#piercing_weapon)

| Key               | Type    | Default | Description                  |
|-------------------|---------|---------|------------------------------|
| `deals-knockback` | Boolean | `true`  | Whether hits deal knockback  |
| `dismounts`       | Boolean | `false` | Whether hits dismount riders |
| `sound`           | String  | -       | Sound when thrown            |
| `hit-sound`       | String  | -       | Sound when hitting           |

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

Configures potion effects and appearance.

**Minecraft Wiki:** [potion_contents](https://minecraft.wiki/w/Data_component_format#potion_contents)

| Key | Type | Description |
|-----|------|-------------|
| `potion` | String | Base potion type (e.g., `speed`, `healing`) |
| `custom-color` | String/Number/List | Custom potion color. **Uses the same color parsing method as [`firework-explosion`](#firework-explosion) `colors` and `fade-colors`.** |
| `custom-name` | String | Custom potion name |
| `custom-effects` | List | List of custom potion effects |

> [!NOTE]
> The `custom-color` field accepts all formats supported by [`firework-explosion`](#firework-explosion) `colors`: hex string, integer, list of floats, or list of ints. Refer to that section for a full table and YAML examples.

**Custom Effect Properties:**
| Key | Type | Description |
|-----|------|-------------|
| `type` | String | Effect type (e.g., `speed`, `jump_boost`) |
| `amplifier` | Integer | Effect level (0 = level 1) |
| `duration` | Integer | Duration in ticks (20 ticks = 1 second) |
| `ambient` | Boolean | Ambient particles (like beacon) |
| `show-particles` | Boolean | Show effect particles |
| `show-icon` | Boolean | Show effect icon |

```yaml
components:
  potion-contents:
    potion: speed
    # Only use one of the following formats for custom-color:
    custom-color: "#FF0000"         # Hex string (RRGGBB)
    # custom-color: "#80FF0000"       # Hex string (AARRGGBB)
    # custom-color: 16711680          # Integer RGB (decimal)
    # custom-color: [1.0, 0.0, 0.0]   # List of floats (RGB, 0.0–1.0)
    # custom-color: [1.0, 0.0, 0.0, 0.5] # List of floats (RGBA, 0.0–1.0)
    # custom-color: [255, 0, 0]     # List of ints (RGB, 0–255)
    # custom-color: [128, 255, 0, 0]# List of ints (RGBA, 0–255)
    custom-name: "<red>Super Speed Potion"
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

Scales the duration of potion effects.

**Minecraft Wiki:** [potion_duration_scale](https://minecraft.wiki/w/Data_component_format#potion_duration_scale)

```yaml
components:
  potion-duration-scale: 1.5
```

---

## profile

Configures player head appearance.

**Minecraft Wiki:** [profile](https://minecraft.wiki/w/Data_component_format#profile)

**Simple (by player name or UUID):**
```yaml
components:
  profile: "Notch"
```

```yaml
components:
  profile: "069a79f4-44e9-4726-a5be-fca90e38aaf5"
```

**By texture URL:**
```yaml
components:
  profile: "http://textures.minecraft.net/texture/abc123..."
```

**Advanced configuration:**
```yaml
components:
  profile:
    id: "069a79f4-44e9-4726-a5be-fca90e38aaf5"
    name: "Notch"
    texture: "http://textures.minecraft.net/texture/..."
    model: classic  # or "slim"
    cape: "http://textures.minecraft.net/texture/..."
```

---

## rarity

Sets the item rarity, which affects the name color.

**Minecraft Wiki:** [rarity](https://minecraft.wiki/w/Data_component_format#rarity)

```yaml
components:
  rarity: EPIC
```

**Available Values:**
- `COMMON` - White name
- `UNCOMMON` - Yellow name
- `RARE` - Aqua name
- `EPIC` - Light purple name

---

## recipes

Unlocks recipes when item is obtained (knowledge book).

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

Sets the anvil repair cost.

**Minecraft Wiki:** [repair_cost](https://minecraft.wiki/w/Data_component_format#repair_cost)

```yaml
components:
  repair-cost: 5
```

---

## sign-text-front / sign-text-back <span class="badge badge--danger">26.3+</span>

Sets the text written on the front or back side of a sign item.

**Minecraft Wiki:** [sign_text](https://minecraft.wiki/w/Data_component_format)

| Key                | Type    | Description                                      |
|--------------------|---------|--------------------------------------------------|
| `messages`         | List    | Up to 4 lines of text (MiniMessage format)       |
| `color`            | String  | Text dye color (`BLACK`, `RED`, `LIGHT_BLUE`...) |
| `has-glowing-text` | Boolean | Whether the text glows                           |

```yaml
item:
  material: OAK_SIGN
  components:
    sign-text-front:
      messages:
        - "<gold>Welcome"
        - "<gray>to the"
        - "<green>Shop"
      color: BLACK
      has-glowing-text: true
    sign-text-back:
      messages:
        - "<red>Back side"
```

Missing lines are filled with empty lines, and lines beyond the fourth are ignored with a warning.

<CalloutContainer type="warning">

<CalloutDescription>
These components need `enable-mini-message-format: true` in `config.yml`. Otherwise they are ignored with a warning.
</CalloutDescription>

</CalloutContainer>

---

## stored-enchantments

Enchantments stored in enchanted books. 
Supported enchantments are the same as the [`enchantments`](#enchantments) component, but these enchantments are only stored in the book and do not apply any effects until transferred to an item using an anvil.

**Minecraft Wiki:** [stored_enchantments](https://minecraft.wiki/w/Data_component_format#stored_enchantments)

```yaml
components:
  stored-enchantments:
    mending: 1
    unbreaking: 3
```

---

## suspicious-stew-effects

Sets potion effects for suspicious stew.

**Minecraft Wiki:** [suspicious_stew_effects](https://minecraft.wiki/w/Data_component_format#suspicious_stew_effects)

| Key            | Type    | Description                                          |
|----------------|---------|------------------------------------------------------|
| id             | String  | Potion effect type (e.g., `blindness`, `saturation`) |
| duration       | Integer | Effect duration in ticks (20 ticks = 1 second)       |
| amplifier      | Boolean | Effect level (0 = level 1)                           |
| ambient        | Boolean | Ambient particles (like beacon)                      |
| show_particles | Boolean | Show effect particles                                |
| show_icon      | Boolean | Show effect icon                                     |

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

Sets the item held by a sulfur cube bucket. Use the zMenu item syntax here.

```yaml
components:
  sulfur-cube-content:
    material: SULFUR
    name: "<yellow>Sulfur"
```

---

## swing-animation <span class="badge badge--danger">1.21.11+</span>

Configures the swing animation when using the item.

**Minecraft Wiki:** [swing_animation](https://minecraft.wiki/w/Data_component_format#swing_animation)

| Key        | Type    | Default | Description                 |
|------------|---------|---------|-----------------------------|
| `duration` | Integer | `6`     | Animation duration in ticks |
| `type`     | String  | `WHACK` | Animation type              |

```yaml
components:
  swing-animation:
    duration: 6
    type: WHACK
```

**Animation Types:** `NONE`, `WHACK`, `STAB`

<CalloutContainer type="info">

<CalloutDescription>
Minecraft 26.3 renamed this component to [`attack-animation`](#attack-animation). On a 26.3+ server, `swing-animation` still works but logs a warning asking you to rename it.
</CalloutDescription>

</CalloutContainer>

---

## tool

Turn any item into a tool with mining capabilities.

**Minecraft Wiki:** [tool](https://minecraft.wiki/w/Data_component_format#tool)

| Key                              | Type    | Default | Description                           |
|----------------------------------|---------|---------|---------------------------------------|
| `default-mining-speed`           | Float   | `1.0`   | Default speed for blocks not in rules |
| `damage-per-block`               | Integer | `1`     | Durability lost per block mined       |
| `can-destroy-blocks-in-creative` | Boolean | `true`  | Can break blocks in creative mode     |
| `rules`                          | List    | `[]`    | Block-specific mining rules           |

**Rule Properties:**
| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `blocks` | List/String | - | Block(s) or block tag |
| `speed` | Float | `1.0` | Mining speed for these blocks |
| `correct-for-drops` | Boolean | `false` | Whether blocks drop items when mined |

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

Controls tooltip visibility.

**Minecraft Wiki:** [tooltip_display](https://minecraft.wiki/w/Data_component_format#tooltip_display)

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `hide-tooltip` | Boolean | `false` | Hide the entire tooltip |
| `hidden-components` | List | `[]` | Components whose tooltip lines are hidden (for example `minecraft:attribute_modifiers`, `minecraft:enchantments`) |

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

Sets a custom tooltip style from resource packs.

**Minecraft Wiki:** [tooltip_style](https://minecraft.wiki/w/Data_component_format#tooltip_style)

```yaml
components:
  tooltip-style: "minecraft:custom_tooltip"
```

---

## trim

Applies armor trim patterns.

**Minecraft Wiki:** [trim](https://minecraft.wiki/w/Data_component_format#trim)

| Key        | Type   | Required | Description   |
|------------|--------|----------|---------------|
| `material` | String | Yes      | Trim material |
| `pattern`  | String | Yes      | Trim pattern  |

```yaml
components:
  trim:
    material: gold
    pattern: sentry
```

**Materials:** `amethyst`, `copper`, `diamond`, `emerald`, `gold`, `iron`, `lapis`, `netherite`, `quartz`, `redstone`

**Patterns:** `coast`, `dune`, `eye`, `host`, `raiser`, `rib`, `sentry`, `shaper`, `silence`, `snout`, `spire`, `tide`, `vex`, `ward`, `wayfinder`, `wild`

---

## unbreakable

Makes the item unbreakable.

**Minecraft Wiki:** [unbreakable](https://minecraft.wiki/w/Data_component_format#unbreakable)

```yaml
components:
  unbreakable: true
```

---

## use-cooldown

Adds a cooldown after using the item.

**Minecraft Wiki:** [use_cooldown](https://minecraft.wiki/w/Data_component_format#use_cooldown)

| Key              | Type   | Default | Description                                                        |
|------------------|--------|---------|--------------------------------------------------------------------|
| `seconds`        | Float  | `0`     | Cooldown duration in seconds                                       |
| `cooldown-group` | String | -       | Cooldown group identifier (items in the same group share cooldown) |

```yaml
components:
  use-cooldown:
    seconds: 1.0
    cooldown-group: "my_plugin:special_items"
```

---

## use-effects <span class="badge badge--danger">1.21.11+</span>

Configures effects when using the item (like spyglass).

**Minecraft Wiki:** [use_effects](https://minecraft.wiki/w/Data_component_format#use_effects)

| Key                   | Type    | Default | Description                            |
|-----------------------|---------|---------|----------------------------------------|
| `can-sprint`          | Boolean | `false` | Can sprint while using                 |
| `speed-multiplier`    | Float   | `0.2`   | Movement speed multiplier while using  |
| `interact-vibrations` | Boolean | `true`  | Emit sculk vibrations when interacting |

```yaml
components:
  use-effects:
    can-sprint: false
    speed-multiplier: 0.2
    interact-vibrations: true
```

---

## use-remainder

Item left after using (like bowls from stew).
Use zMenu item syntax here.

**Minecraft Wiki:** [use_remainder](https://minecraft.wiki/w/Data_component_format#use_remainder)

```yaml
components:
  use-remainder:
    material: BOWL
    amount: 1
```

---

## death-protection

Configures death protection for items (similar to a Totem of Undying).

**Minecraft Wiki:** [death_protection](https://minecraft.wiki/w/Data_component_format#death_protection)

| Key             | Type | Description                                      |
|-----------------|------|--------------------------------------------------|
| `death-effects` | List | List of effects to apply when death is prevented |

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

**Effect Types:**
- `APPLY_EFFECTS` - Apply potion effects with probability
- `PLAY_SOUND` - Play a sound
- `TELEPORT_RANDOMLY` - Teleport randomly within diameter
- `CLEAR_ALL_EFFECTS` - Clear all potion effects
- `REMOVE_EFFECTS` - Remove specific effects

---

## repairable

Configures item repair behavior.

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

Makes villagers treat the item as food, with the given nutrition value.

**Minecraft Wiki:** [villager_food](https://minecraft.wiki/w/Data_component_format#villager_food)

| Key         | Type    | Description                         |
|-------------|---------|-------------------------------------|
| `nutrition` | Integer | Nutrition of the item for villagers |

```yaml
components:
  villager-food:
    nutrition: 4
```

---

## weapon <span class="badge badge--danger">1.21.5+</span>

Configures weapon damage properties.

**Minecraft Wiki:** [weapon](https://minecraft.wiki/w/Data_component_format#weapon)

| Key                            | Type    | Default | Description                         |
|--------------------------------|---------|---------|-------------------------------------|
| `item-damage-per-attack`       | Integer | `1`     | Durability lost per attack          |
| `disable-blocking-for-seconds` | Float   | `0`     | Duration to disable shield blocking |

```yaml
components:
  weapon:
    item-damage-per-attack: 1
    disable-blocking-for-seconds: 5.0
```

---

## provides-banner-patterns <span class="badge badge--danger">1.21.5+</span>

Configures banner pattern providing behavior for items.

**Minecraft Wiki:** [provides_banner_patterns](https://minecraft.wiki/w/Data_component_format#provides_banner_patterns)

```yaml
components:
  provides-banner-patterns: "minecraft:flower_banner_pattern"
```

---

## provides-trim-material <span class="badge badge--danger">1.21.5+</span>

Configures trim material providing behavior for items.

**Minecraft Wiki:** [provides_trim_material](https://minecraft.wiki/w/Data_component_format#provides_trim_material)

```yaml
components:
  provides-trim-material: "minecraft:gold"
```

---

## provides-pottery-pattern <span class="badge badge--danger">26.3+</span>

Sets the decorated pot pattern provided by the item.

**Minecraft Wiki:** [provides_pottery_pattern](https://minecraft.wiki/w/Data_component_format#provides_pottery_pattern)

```yaml
components:
  provides-pottery-pattern: "minecraft:angler"
```

---

## waxed <span class="badge badge--danger">26.3+</span>

Marks the item as waxed. `false` removes the component from the item.

**Minecraft Wiki:** [waxed](https://minecraft.wiki/w/Data_component_format#waxed)

```yaml
components:
  waxed: true
```

---

## writable-book-content

Content for book and quill (writable book).

**Minecraft Wiki:** [writable_book_content](https://minecraft.wiki/w/Data_component_format#writable_book_content)

| Key     | Type | Description                         |
|---------|------|-------------------------------------|
| `pages` | List | List of pages with raw text content |

```yaml
components:
  writable-book-content:
    pages:
      - title: "My Journal"
        raw: "Day 1: Started my adventure..."
      - raw: "Day 2: Found a village..."
      - raw: "Day 3: Discovered a stronghold!"
```

---

## written-book-content

Content for signed written books.

**Minecraft Wiki:** [written_book_content](https://minecraft.wiki/w/Data_component_format#written_book_content)

| Key          | Type   | Description                                                                 |
|--------------|--------|-----------------------------------------------------------------------------|
| `title`      | String | Book title                                                                  |
| `author`     | String | Book author name                                                            |
| `generation` | String | Book generation: `ORIGINAL`, `COPY_OF_ORIGINAL`, `COPY_OF_COPY`, `TATTERED` |
| `pages`      | List   | List of pages with raw text content                                         |

```yaml
components:
  written-book-content:
    title: "The Legend of Herobrine"
    author: "Notch"
    generation: ORIGINAL
    pages:
      - raw: "Chapter 1\n\nIt was a dark and stormy night..."
      - raw: "Chapter 2\n\nThe mysterious figure appeared..."
      - raw: "The End"
```

---

## axolotl/variant <span class="badge badge--danger">1.21.5+</span>

Configures axolotl variant for axolotl.

```yaml
components:
  axolotl/variant: "lucy"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Axolotl.Variant.html)

---

## cat/collar <span class="badge badge--danger">1.21.5+</span>

Configures cat collar color for cat.

```yaml
components:
  cat/collar: "red"
```

---

## cat/variant <span class="badge badge--danger">1.21.5+</span>

Configures cat variant for cat.

```yaml
components:
  cat/variant: "siamese"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Cat.Type.html)

---

## cat/sound-variant <span class="badge badge--danger">26.1+</span>

Sets the cat sound variant, as a key of the `cat_sound_variant` registry.

```yaml
components:
  cat/sound-variant: "minecraft:royal"
```

---

## chicken/variant <span class="badge badge--danger">1.21.5+</span>

Configures chicken variant for chicken.

```yaml
components:
  chicken/variant: "COLD"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Chicken.Variant.html)

---

## chicken/sound-variant <span class="badge badge--danger">26.1+</span>

Sets the chicken sound variant, as a key of the `chicken_sound_variant` registry.

```yaml
components:
  chicken/sound-variant: "minecraft:picky"
```

---

## cow/variant <span class="badge badge--danger">1.21.5+</span>

Configures cow variant for cow.

```yaml
components:
  cow/variant: "COLD"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Cow.Variant.html)

---

## cow/sound-variant <span class="badge badge--danger">26.1+</span>

Sets the cow sound variant, as a key of the `cow_sound_variant` registry.

```yaml
components:
  cow/sound-variant: "minecraft:moody"
```

---

## cushion/color <span class="badge badge--danger">26.3+</span>

Configures the cushion color.

```yaml
components:
  cushion/color: "RED"
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## fox/variant <span class="badge badge--danger">1.21.5+</span>

Configures fox variant for fox.

```yaml
components:
  fox/variant: "RED"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Fox.Type.html)

---

## frog/variant <span class="badge badge--danger">1.21.5+</span>

Configures frog variant for frog.

```yaml
components:
  frog/variant: "TEMPERATE"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Frog.Variant.html)

---

## horse/variant <span class="badge badge--danger">1.21.5+</span>

Configures horse variant for horse.

```yaml
components:
  horse/variant: "BLACK"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Horse.Color.html)

---

## llama/variant <span class="badge badge--danger">1.21.5+</span>

Configures llama variant for llama.

```yaml
components:
  llama/variant: "CREAMY"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Llama.Color.html)

---

## mooshroom/variant <span class="badge badge--danger">1.21.5+</span>

Configures mooshroom variant for mooshroom.

```yamlcomponents:
  mooshroom/variant: "BROWN"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/MushroomCow.Variant.html)

---

## painting/variant <span class="badge badge--danger">1.21.5+</span>

Configures painting variant for painting.

```yaml
components:
  painting/variant: "WITHER"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/Art.html)

---

## parrot/variant <span class="badge badge--danger">1.21.5+</span>

Configures parrot variant for parrot.

```yaml
components:
  parrot/variant: "BLUE"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Parrot.Variant.html)

---

## pig/variant <span class="badge badge--danger">1.21.5+</span>

Configures pig variant for pig.

```yaml
components:
  pig/variant: "COLD"
``` 

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Pig.Variant.html)

---

## pig/sound-variant <span class="badge badge--danger">26.1+</span>

Sets the pig sound variant, as a key of the `pig_sound_variant` registry.

```yaml
components:
  pig/sound-variant: "minecraft:mini"
```

---

## rabbit/variant <span class="badge badge--danger">1.21.5+</span>

Configures rabbit variant for rabbit.

```yaml
components:
  rabbit/variant: "BLACK"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Rabbit.Type.html)

---

## salmon/size <span class="badge badge--danger">1.21.5+</span>

Configures salmon size for salmon.

```yaml
components:
  salmon/size: "SMALL"
```

**Available Sizes:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Salmon.Variant.html)

---


## sheep/color <span class="badge badge--danger">1.21.5+</span>

Configures sheep color for sheep.

```yaml
components:
  sheep/color: "BLACK"
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## shulker/color <span class="badge badge--danger">1.21.5+</span>

Configures shulker color for shulker.

```yaml
components:
  shulker/color: "PURPLE"
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

---

## tropical-fish/base-color <span class="badge badge--danger">1.21.5+</span>

Configures tropical fish base color.

```yaml
components:
  tropical-fish/base-color: "ORANGE"
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## tropical-fish/pattern-color <span class="badge badge--danger">1.21.5+</span>

Configures tropical fish pattern color.

```yaml
components:
  tropical-fish/pattern-color: "BLUE"
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## tropical-fish/pattern <span class="badge badge--danger">1.21.5+</span>

Configures the tropical fish pattern.

```yaml
components:
  tropical-fish/pattern: "SUNSTREAK"
```

**Available Patterns:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/TropicalFish.Pattern.html)

---

## villager/variant <span class="badge badge--danger">1.21.5+</span>

Configures villager variant for villager.

```yaml
components:
  villager/variant: "PLAINS"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Villager.Type.html)

---

## wolf/variant <span class="badge badge--danger">1.21.5+</span>

Configures wolf variant for wolf.

```yaml
components:
  wolf/variant: "RED"
```

**Available Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Wolf.Variant.html)

---

## wolf/collar <span class="badge badge--danger">1.21.5+</span>

Configures wolf collar color for wolf.

```yaml
components:
  wolf/collar: "BLUE"
```

**Available Colors:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/DyeColor.html)

---

## wolf/sound-variant <span class="badge badge--danger">1.21.5+</span>

Configures the wolf sound variant.

```yaml
components:
  wolf/sound-variant: "classic"
```

**Available Sound Variants:** can be found [here](https://jd.papermc.io/paper/1.21.11/org/bukkit/entity/Wolf.SoundVariant.html).

---

## zombie-nautilus/variant <span class="badge badge--danger">1.21.11+</span>

Sets the zombie nautilus variant, as a key of the `zombie_nautilus_variant` registry.

```yaml
components:
  zombie-nautilus/variant: "minecraft:warm"
```

---

## Complete Example

Here's a complete example of a custom legendary sword using components:

```yaml
item:
  material: DIAMOND_SWORD
  components:
    item-name: "<gold><bold>✦ Excalibur ✦"
    lore:
      - "<gray>The legendary sword of kings"
      - ""
      - "<gray>Damage: <red>+15"
      - "<gray>Attack Speed: <green>+1.6"
      - ""
      - "<dark_purple><italic>Forged in dragon fire"
      - ""
      - "<yellow>Right-click for special ability!"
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

## Version Compatibility

Every component without a badge works on Paper 1.21.4, the oldest version zMenu 1.2.0.0 supports.

| Components | Minimum Version |
|---|---|
| All other components | 1.21.4 |
| `blocks-attacks`, `break-sound`, `potion-duration-scale`, `tooltip-display`, `weapon`, `provides-banner-patterns`, `provides-trim-material`, every entity variant (`axolotl/variant`, `cat/collar`, `wolf/sound-variant`…) | 1.21.5 |
| `attack-range`, `damage-type`, `kinetic-weapon`, `minimum-attack-charge`, `piercing-weapon`, `swing-animation`, `use-effects`, `zombie-nautilus/variant` | 1.21.11 |
| `dye`, `cat/sound-variant`, `chicken/sound-variant`, `cow/sound-variant`, `pig/sound-variant` | 26.1 |
| `sulfur-cube-content` | 26.2 |
| `attack-animation`, `interact-animation`, `mob-visibility`, `provides-pottery-pattern`, `sign-text-front`, `sign-text-back`, `villager-food`, `waxed`, `cushion/color` | 26.3 |

## Next Steps

- Learn how to use components in [Item Configuration](./item)
- Add items to [Buttons](../buttons/button)
- Create [Patterns](../patterns) for reusable templates
