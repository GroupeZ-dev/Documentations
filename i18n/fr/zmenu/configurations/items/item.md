---
title: Configuration d'item
description: Référence complète de la configuration des items dans zMenu
---


# Configuration d'item

Les items sont les éléments visuels affichés par les boutons de vos inventaires. Cette page décrit toutes les options de configuration d'un item.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu 1.2.0.0 nécessite Paper 1.21.4 ou plus récent. Les noms et le lore des items s'écrivent en MiniMessage (`<gold>`, `<bold>`, `<#FF5500>`) ; les anciens codes couleur `&` sont toujours lus. Les composants de données se configurent sous `components` (voir [Composants](./components)).
</CalloutDescription>

</CalloutContainer>

## Structure de base d'un item

```yaml
item:
  material: DIAMOND
  name: "<aqua>My Item"
  lore:
    - "<gray>Line 1"
    - "<gray>Line 2"
```

## Options de configuration

### material

Le type de matériau de l'item. zMenu accepte les matériaux vanilla de Minecraft et les items de nombreux plugins.

```yaml
item:
  material: DIAMOND_SWORD
```

Un bloc qui n'existe pas en item (`WATER`, `FIRE`, `NETHER_PORTAL`...) ne peut pas être affiché : de la pierre est affichée à la place, avec une erreur dans la console.

#### Sources de matériaux

zMenu accepte de nombreuses sources de matériaux grâce à ses loaders :

| Plugin               | Syntaxe                                                 | Prix     | Lien                                                                           |
|----------------------|---------------------------------------------------------|----------|--------------------------------------------------------------------------------|
| **Bukkit**           | `STONE`, `DIAMOND_SWORD`                                | Intégré  | Minecraft vanilla                                                              |
| **Placeholder**      | `%your_placeholder_material%`                           | Intégré  | Tout placeholder qui donne un matériau                                         |
| **Armor (slot)**     | `armor:HEAD`, `armor:CHEST`, `armor:LEGS`, `armor:FEET` | Intégré  | Armure portée par le joueur                                                        |
| **zHead**            | `zhd:<id>`                                              | Gratuit  | [Polymart](https://polymart.org/resource/2070)                                 |
| **MagicCosmetics**   | `magic_cosmetics:HAT`, `magic_cosmetics:BAG`, etc.      | Payant   | [Polymart](https://polymart.org/product/6981/magic-cosmetics-gui-non-animated) |
| **HMCCosmetics**     | `hmc_cosmetics:<type>`, `hmc_cosmetics:<type>-<player>` | Payant   | [SpigotMC](https://www.spigotmc.org/resources/100107/)                         |
| **zItems**           | `zitems:<id>`                                           | Payant   | [SpigotMC](https://www.spigotmc.org/resources/118638/)                         |
| **HeadDatabase**     | `hdb:<id>`                                              | Payant   | [SpigotMC](https://www.spigotmc.org/resources/14280/)                          |
| **Oraxen**           | `oraxen:<item name>`                                    | Payant   | [SpigotMC](https://www.spigotmc.org/resources/72448/)                          |
| **ItemsAdder**       | `itemsadder:<item name>`                                | Payant   | [SpigotMC](https://www.spigotmc.org/resources/73355/)                          |
| **SlimeFun**         | `slimefun:<item name>`                                  | Gratuit  | [GitHub](https://github.com/Slimefun/Slimefun4)                                |
| **Nova**             | `nova:<item/block name>`                                | Gratuit  | [GitHub](https://github.com/xenondevs/Nova)                                    |
| **Base64**           | `base64:<item in base64>`                               | Intégré  | Item importé en chaîne base64                                                  |
| **CraftEngine**      | `craftengine:<item id>`                                 | Gratuit  | [Modrinth](https://modrinth.com/plugin/craftengine)                            |
| **ExecutableItems**  | `ei:<item id>`                                          | Payant   | [SpigotMC](https://www.spigotmc.org/resources/83070/)                          |
| **ExecutableBlocks** | `eb:<block id>`                                         | Payant   | [SpigotMC](https://www.spigotmc.org/resources/94696/)                          |
| **Nexo**             | `nexo:<item id>`                                        | Payant   | [MCModels](https://mcmodels.net/products/13172/nexo)                           |
| **PhoenixPack**      | `phoenixpack:<item id>`                                 | -        | -                                                                              |
| **MMOItems**         | `mmoitems:<type>:<item id>`                             | Payant   | [SpigotMC](https://www.spigotmc.org/resources/39267/)                          |
| **MythicMobs**       | `mythicmobs:<item id>`                                  | Gratuit  | [SpigotMC](https://www.spigotmc.org/resources/5702/)                           |
| **Eco**              | `eco:<item id>`                                         | Gratuit  | [GitHub](https://github.com/Auxilor/eco)                                       |
| **BreweryX**         | `breweryx:<recipe>`                                     | Gratuit  | [GitHub](https://github.com/BreweryTeam/BreweryX)                              |
| **NextGens**         | `nextgens_generators:<generator id>`                    | Payant   | [SpigotMC](https://www.spigotmc.org/resources/111857/)                         |
| **BaseHead**         | `basehead-<head-url>`                                   | Intégré  | Texture de tête base64 directement dans le matériau                       |

**Exemples :**

```yaml
# Matériau vanilla
material: DIAMOND_SWORD

# Tête HeadDatabase
material: "hdb:1234"

# Tête zHead
material: "zhd:123"

# Item ItemsAdder
material: "itemsadder:my_namespace:ruby_gem"

# Item Oraxen
material: "oraxen:amethyst_sword"
```

Pour afficher la tête d'un joueur, utilisez [`player-head`](#player-head) au lieu d'un matériau.

<CalloutContainer type="tip">

<CalloutTitle>Les items hdb: et base64: sont mis en cache</CalloutTitle>

<CalloutDescription>
Un matériau `hdb:<id>` ou `base64:<data>` écrit sans placeholder donne le même item à tous les joueurs : zMenu le construit une fois et le réutilise (voir [Cache des items](#cache-des-items)). Tant que HeadDatabase charge encore ses têtes, l'item n'est pas gardé et il est redemandé à l'affichage suivant. Les matériaux des autres plugins sont reconstruits à chaque affichage.
</CalloutDescription>

</CalloutContainer>

---

### name

Le nom affiché de l'item.

<Tabs items={["name","display-name","display_name"]}>
    <Tab value="name">
        ```yaml
        item:
        material: DIAMOND
        name: "<aqua><bold>Shiny Diamond"
        ```
    </Tab>
    <Tab value="display-name">
        ```yaml
        item:
        material: DIAMOND
        display-name: "<aqua><bold>Shiny Diamond"
        ```
    </Tab>
    <Tab value="display_name">
        ```yaml
        item:
        material: DIAMOND
        display_name: "<aqua><bold>Shiny Diamond"
        ```
    </Tab>
</Tabs>

**Alias :**
- `name`
- `display-name`
- `display_name`

**Fonctionnalités :**
- Mise en forme MiniMessage (`<gold>`, `<#FF5500>`, `<gradient:...>`) ; les anciens codes `&` sont toujours lus
- Placeholders : valeurs du menu (`%player%`), placeholders `%zmenu_...%` de zMenu et PlaceholderAPI

---

### translated-name

Traductions du nom de l'item par langue. Chaque entrée associe une `locale` à un `name`, et le plugin utilise celle qui correspond à la langue du client du joueur. Si aucune locale ne correspond, la valeur `name` par défaut est utilisée.

<Tabs items={["translatedName","translated-name"]}>
    <Tab value="translatedName">
        ```yaml
        item:
          material: DIAMOND_SWORD
          name: "<aqua><bold>Shiny Diamond"
          translatedName:
            - locale: fr-fr
              name: "Nom en français"
            - locale: it-it
              name: "Nome in italiano"
        ```
    </Tab>
    <Tab value="translated-name">
        ```yaml
        item:
          material: DIAMOND_SWORD
          name: "<aqua><bold>Shiny Diamond"
          translated-name:
            - locale: fr-fr
              name: "Nom en français"
            - locale: it-it
              name: "Nome in italiano"
        ```
    </Tab>
</Tabs>

Le nom s'affiche dans la langue du client du joueur. Les joueurs dont la locale n'est pas listée voient le `name` par défaut.

---

### lore

Les lignes de description affichées sous le nom de l'item.

```yaml
item:
  material: DIAMOND_SWORD
  name: "<gold><bold>Legendary Sword"
  lore:
    - "<gray>A powerful weapon"
    - ""
    - "<gray>Damage: <red>+50"
    - "<gray>Speed: <green>+10%"
    - ""
    - "<yellow>Click to equip!"
```

Chaque élément de la liste est une nouvelle ligne. Les chaînes vides (`""`) créent des lignes vides.

---

### lore-type

Définit comment le lore se combine avec le lore déjà présent sur l'item. C'est surtout utile avec les items de plugins (ItemsAdder, Oraxen, etc.) qui ont déjà un lore.

<Tabs items={["REPLACE (default)","APPEND","PREPEND"]}>
    <Tab value="REPLACE (default)">
        ```yaml
        item:
          material: "oraxen:custom_item"
          lore:
            - "<gray>This replaces all existing lore"
          lore-type: REPLACE
        ```
    </Tab>
    <Tab value="APPEND">
        ```yaml
        item:
          material: "itemsadder:namespace:item"
          lore:
            - ""
            - "<yellow>Click to use!"
          lore-type: APPEND
        ```
    </Tab>
    <Tab value="PREPEND">
        ```yaml
        item:
          material: "zitems:legendary_sword"
          lore:
            - "<gold><bold>LEGENDARY"
            - ""
          lore-type: PREPEND
        ```
    </Tab>
</Tabs>

**Types disponibles :**

| Type      | Description                                      |
|-----------|----------------------------------------------|
| `REPLACE` | Remplace entièrement le lore existant (défaut)   |
| `APPEND`  | Ajoute les lignes après le lore existant         |
| `PREPEND` | Ajoute les lignes avant le lore existant         |

---

### center-name

Centre le nom de l'item dans l'infobulle. Par défaut : `false`.

```yaml
item:
  material: DIAMOND
  name: "<gold>Shop"
  center-name: true
  center-lore: true
  lore:
    - "<gray>Buy and sell every item of the server"
    - "<yellow>Click to open"
```

Des espaces sont ajoutés avant la ligne, pour la placer au milieu de la ligne la plus large du nom et du lore. Les largeurs sont celles de la police par défaut de Minecraft : avec une autre police ou un pack de ressources, le résultat est approximatif.

### center-lore

Centre chaque ligne du lore de la même façon. Par défaut : `false`.

---

### lore-wrap

Coupe les lignes du lore plus larges que ce nombre de pixels, entre deux mots. Par défaut : `0` (les lignes ne sont pas coupées).

```yaml
item:
  material: BOOK
  name: "<gold>Quête"
  lore-wrap: 200
  lore:
    - "<gray>Apportez 64 bûches de chêne au bûcheron à la lisière de la forêt, puis revenez chercher votre récompense"
```

- Les nouvelles lignes gardent les couleurs du texte, et les placeholders sont mesurés avec leur valeur.
- La plus petite largeur est `20`.
- Avec `center-lore`, les lignes obtenues sont centrées.
- Les lignes que l'item d'un autre plugin possède déjà ne sont pas touchées.
- Les largeurs sont celles de la police par défaut de Minecraft : avec une autre police ou un pack de ressources, le résultat est approximatif.

---

### translated-lore

Traductions du lore de l'item par langue. Chaque entrée associe une `locale` à une liste `lore`, et le plugin utilise celle qui correspond à la langue du client du joueur. Si aucune locale ne correspond, le `lore` par défaut est utilisé.

<Tabs items={["translatedLore","translated-lore"]}>
    <Tab value="translatedLore">
        ```yaml
        item:
          material: DIAMOND_SWORD
          lore:
            - "<gray>A powerful weapon"
          translatedLore:
            - locale: fr-fr
              lore:
                - "Lore en français"
            - locale: it-it
              lore:
                - "Lore in italiano"
        ```
    </Tab>
    <Tab value="translated-lore">
        ```yaml
        item:
          material: DIAMOND_SWORD
          lore:
            - "<gray>A powerful weapon"
          translated-lore:
            - locale: fr-fr
              lore:
                - "Lore en français"
            - locale: it-it
              lore:
                - "Lore in italiano"
        ```
    </Tab>
</Tabs>

Le lore s'affiche dans la langue du client du joueur. Les joueurs dont la locale n'est pas listée voient le `lore` par défaut.

---

### amount

La quantité de l'item.

```yaml
item:
  material: DIAMOND
  amount: 64
```

Vous pouvez aussi utiliser des placeholders :

```yaml
item:
  material: DIAMOND
  amount: "%zmenu_player_value_coins%"  # Quantité dynamique
```

---

### amount-type

Définit comment la valeur `amount` est appliquée quand l'item est construit.

| Valeur | Description |
|-------|-------------|
| `SET` | Fixe la quantité à la valeur donnée (défaut) |
| `ADD` | Ajoute la valeur à la quantité actuelle de l'item |
| `REMOVE` | Retire la valeur de la quantité actuelle de l'item |

```yaml
item:
  material: DIAMOND
  amount: 5
  amount-type: ADD
```

---

### durability

Définit la durabilité utilisée des outils et armures.

```yaml
item:
  material: DIAMOND_SWORD
  durability: 100  # 100 points de durabilité utilisés
```

---

### data

Ancienne valeur de data (sous-types d'avant 1.13), gardée pour les anciens fichiers de menu. Sur Paper 1.21.4+, chaque variante a son propre matériau : écrivez `material: RED_WOOL` au lieu d'une valeur `data`.

---

### max-stack-size

Définit une taille de pile maximale personnalisée.

```yaml
item:
  material: DIAMOND
  max-stack-size: 16
```

---

### max-damage

Définit une durabilité maximale personnalisée.

```yaml
item:
  material: DIAMOND_SWORD
  max-damage: 500
```

---

### damage

Définit les dégâts de durabilité actuels de l'item.

```yaml
item:
  material: DIAMOND_SWORD
  damage: 50  # 50 points de durabilité utilisés
```

---

### repair-cost

Définit le coût de réparation à l'enclume.

```yaml
item:
  material: DIAMOND_SWORD
  repair-cost: 10
```

---

### unbreakable

Rend l'item incassable (durabilité infinie).

```yaml
item:
  material: DIAMOND_SWORD
  unbreakable: true
```

---

### unbreakable-show-in-tooltip

Affiche « Incassable » dans l'infobulle quand l'item est incassable.

```yaml
item:
  material: DIAMOND_SWORD
  unbreakable: true
  unbreakable-show-in-tooltip: false
```

---

### fire-resistant

Rend l'item résistant au feu (il ne brûle pas dans la lave ou le feu).

```yaml
item:
  material: DIAMOND
  fire-resistant: true
```

---

### hide-tooltip

Masque entièrement l'infobulle de l'item au survol dans l'inventaire.

```yaml
item:
  material: DIAMOND
  name: "<gold><bold>Hidden Tooltip" # Le nom et le lore restent configurables, mais ne s'affichent pas
  hide-tooltip: true
```

---

### hide-additional-tooltip

Masque les lignes supplémentaires de l'infobulle (enchantements, attributs, etc.). Le nom et le lore restent visibles.

```yaml
item:
  material: DIAMOND_SWORD
  name: "<gold><bold>Hidden Additional Tooltip"
  enchantments:
    - SHARPNESS,5
  hide-additional-tooltip: true
```

---

### enchantment-glint

Active l'effet brillant d'enchantement sans afficher d'enchantement dans l'infobulle.

```yaml
item:
  material: DIAMOND
  name: "<gold><bold>Glowing Diamond"
  enchantment-glint: true
```

---

### enchantment-show-in-tooltip

Définit si les enchantements sont listés dans l'infobulle.

```yaml
item:
  material: DIAMOND_SWORD
  name: "<gold><bold>Tooltip Enchantments"
  enchantments:
    - SHARPNESS,5
  enchantment-show-in-tooltip: false
```

---

### attribute-show-in-tooltip

Définit si les modificateurs d'attributs sont listés dans l'infobulle.

```yaml
item:
  material: DIAMOND_SWORD
  name: "<gold><bold>Tooltip Attributes"
  attributes:
    - attribute: ATTACK_DAMAGE
      amount: 10
      operation: ADD_NUMBER
      slot: MAINHAND
  attribute-show-in-tooltip: false
```

---

### item-rarity

Définit la rareté de l'item, que les resource packs peuvent utiliser pour appliquer des couleurs ou effets.

```yaml
item:
  material: DIAMOND
  name: "<gold><bold>Rare Diamond"
  item-rarity: RARE
```

<details>
<summary>Cliquez pour voir les raretés</summary>

    Raretés disponibles :
    - `COMMON`
    - `UNCOMMON`
    - `RARE`
    - `EPIC`

</details>

---

### tooltip-style

Définit le style d'infobulle, utilisable par les resource packs.

```yaml
item:
  material: DIAMOND
  name: "<gold><bold>Styled Diamond"
  tooltip-style: "fancy"
```

---

### model-id

<Tabs items={["model-id","modelID","modelId","customModelId","customModelData","model_data","custom-model-id","custom-model-data","model-data"]}>
    <Tab value="model-id">
        ```yaml
        item:
          material: DIAMOND
          model-id: 12345
        ```
    </Tab>
    <Tab value="modelID">
        ```yaml
        item:
          material: DIAMOND
          modelID: 12345
        ```
    </Tab>
    <Tab value="modelId">
        ```yaml
        item:
          material: DIAMOND
          modelId: 12345
        ```
    </Tab>
    <Tab value="customModelId">
        ```yaml
        item:
          material: DIAMOND
          customModelId: 12345
        ```
    </Tab>
    <Tab value="customModelData">
        ```yaml
        item:
          material: DIAMOND
          customModelData: 12345
        ```
    </Tab>
    <Tab value="model_data">
        ```yaml
        item:
          material: DIAMOND
          model_data: 12345
        ```
    </Tab>
    <Tab value="custom-model-id">
        ```yaml
        item:
          material: DIAMOND
          custom-model-id: 12345
        ```
    </Tab>
    <Tab value="custom-model-data">
        ```yaml
        item:
          material: DIAMOND
          custom-model-data: 12345
        ```
    </Tab>
    <Tab value="model-data">
        ```yaml
        item:
          material: DIAMOND
          model-data: 12345
        ```
    </Tab>
</Tabs>

Cela permet aux resource packs d'afficher des modèles personnalisés.

---

### item-model

Définit le modèle de l'item avec une clé namespacée.

```yaml
item:
  material: DIAMOND_SWORD
  item-model: "minecraft:custom/my_sword"
```

Ou avec un namespace personnalisé :

```yaml
item:
  material: DIAMOND_SWORD
  item-model: "mypack:weapons/legendary_blade"
```

---

### equipped-model

Définit le modèle affiché quand l'item est équipé.

```yaml
item:
  material: DIAMOND_CHESTPLATE
  equipped-model: "minecraft:custom/my_armor"
```

Utilisé pour les armures et équipements qui changent d'apparence une fois portés.

---

### glow

Ajoute l'effet brillant sans afficher d'enchantement. Équivaut à ajouter le flag `HIDE_ENCHANTS` avec un enchantement factice.

```yaml
item:
  material: NETHER_STAR
  name: "<gold><bold>Special Item"
  glow: true
```

---

### player-head

Affiche la tête d'un joueur. Le matériau devient automatiquement `PLAYER_HEAD`. Cette clé est lue par le bouton : écrivez-la dans le bouton (`player-head: "%player%"`) ou dans sa section `item`, comme ci-dessous.

```yaml
item:
  player-head: "%player%"  # Tête du joueur
  name: "<green>%player%'s Head"
```

Vous pouvez aussi utiliser le pseudo d'un joueur précis :

```yaml
item:
  player-head: "Notch"
```

<CalloutContainer type="info">

<CalloutDescription>
Inutile d'indiquer `material: PLAYER_HEAD` avec `player-head` : le plugin s'en charge.
</CalloutDescription>

</CalloutContainer>

---

### url

Utilise une texture de tête personnalisée (texture encodée en base64).

```yaml
item:
  material: PLAYER_HEAD
  url: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUv..."
  name: "<gold>Custom Head"
```

Trouvez des textures sur des sites comme [minecraft-heads.com](https://minecraft-heads.com/).

---

### color

Définit la couleur des armures en cuir ou des flèches/potions. Accepte une valeur RGB ou ARGB en entiers séparés par des virgules.

```yaml
# Armure en cuir teinte en cyan
item:
  material: LEATHER_CHESTPLATE
  color: "0,170,170"         # R,G,B

# Format ARGB (alpha en premier)
item:
  material: LEATHER_HELMET
  color: "255,255,0,0"       # A,R,G,B
```

---

### potion

Transforme l'item en potion (ou potion jetable / persistante). Le matériau doit être un type de potion (`POTION`, `SPLASH_POTION`, `LINGERING_POTION` ou `TIPPED_ARROW`).

```yaml
item:
  material: SPLASH_POTION
  potion: STRENGTH
  level: 2
  splash: true
  extended: false
```

| Clé | Type | Défaut | Description |
|-----|------|---------|-------------|
| `potion` | String | — | Type de potion (par ex. `SPEED`, `STRENGTH`, `HEALING`). Voir la [Javadoc PotionType](https://jd.papermc.io/paper/1.21.4/org/bukkit/potion/PotionType.html) |
| `level` | Integer | `1` | Niveau de l'effet (1 = niveau I, 2 = niveau II, …) |
| `splash` | Boolean | `false` | Potion jetable |
| `extended` | Boolean | `false` | Durée prolongée |
| `arrow` | Boolean | `false` | Flèche à effet au lieu d'une potion à boire |
| `color` | String | — | Couleur des particules au format `R,G,B` |

---

### banner

Affiche une bannière avec des motifs. Le matériau doit être une bannière (par ex. `WHITE_BANNER`, `RED_BANNER`).

```yaml
item:
  material: WHITE_BANNER
  banner: WHITE         # Couleur de base (DyeColor)
  patterns:
    - "RED:STRIPE_TOP"    # couleur:motif
    - "BLUE:CROSS"
```

La clé `banner` définit la **couleur de base** (`DyeColor`). Chaque entrée de `patterns` s'écrit `COULEUR:TYPE_DE_MOTIF`.

Types de motifs : [Javadoc PatternType](https://jd.papermc.io/paper/1.21.4/org/bukkit/block/banner/PatternType.html)
Couleurs : [Javadoc DyeColor](https://jd.papermc.io/paper/1.21.4/org/bukkit/DyeColor.html)

---

### firework

Configure une étoile ou une fusée de feu d'artifice avec une seule explosion. Placez `firework` directement dans la section `item` du bouton.

**Étoile de feu d'artifice colorée :** utilisez `material: FIREWORK_STAR` et `star: true`. L'option `star` choisit le type d'item ; `type: STAR` ne choisit que la forme de l'explosion.

```yaml
item:
  material: FIREWORK_STAR
  firework:
    star: true
    flicker: false
    trail: false
    type: BALL
    colors:
      - "255,255,255,255" # A,R,G,B : blanc opaque
    fadeColors:
      - "255,255,255,255"
```

**Fusée :** mettez `star: false`. Cet exemple utilise des couleurs rouge et verte, un fondu bleu, une grosse boule, une traînée et un scintillement.

```yaml
item:
  material: FIREWORK_ROCKET
  firework:
    star: false
    flicker: true
    trail: true
    type: BALL_LARGE
    colors:
      - "255,255,0,0" # A,R,G,B : rouge opaque
      - "255,0,255,0" # A,R,G,B : vert opaque
    fadeColors:
      - "255,0,0,255" # A,R,G,B : bleu opaque
```

| Clé | Type | Défaut | Description |
|-----|------|---------|-------------|
| `star` | Boolean | `false` | `true` crée une `FIREWORK_STAR` ; `false` crée une `FIREWORK_ROCKET` |
| `flicker` | Boolean | `false` | Effet de scintillement |
| `trail` | Boolean | `false` | Traînée de particules |
| `type` | String | `BALL` | Forme de l'explosion : `BALL`, `BALL_LARGE`, `STAR`, `CREEPER`, `BURST` (en majuscules) |
| `colors` | Liste de chaînes | Obligatoire | Couleurs initiales ; au moins une |
| `fadeColors` | Liste de chaînes | `[]` | Couleurs de fondu facultatives ; écrivez la clé exactement ainsi |

**Format des couleurs :** chaque entrée est une chaîne entre guillemets, séparée par des virgules : `"R,G,B"` ou `"A,R,G,B"`, avec des entiers de `0` à `255` sans espace. Dans le format à quatre valeurs, l'alpha vient **en premier** : `"255,255,0,0"` est un rouge opaque. `"255,0,0"` fonctionne aussi en RGB. Les noms de couleurs comme `RED`, les chaînes hexadécimales et les tableaux YAML comme `[255,0,0]` ne sont pas acceptés dans cette section `firework`.

N'imbriquez pas l'effet sous `effects` et n'utilisez pas `fade_colors` ni `power` ici : le loader lit les propriétés directement sous `firework`. La [configuration `components.fireworks`](./components#fireworks) a son propre format.

**Partir d'un item existant :**

1. Tenez l'étoile ou la fusée et lancez `/zm save firework_example YML` pour un export lisible.
2. Ouvrez `plugins/zMenu/save_items.yml` et trouvez `items.firework_example`.
3. Copiez ses propriétés dans la section `item` du bouton, sans l'enveloppe `items`.

Le format généré peut varier selon la version (par exemple `firework` ou `components`) ; gardez ses clés et sa structure. Sans l'argument `YML`, `/zm save` exporte en Base64.

---

### target

Définit le joueur ciblé par les placeholders du nom et du lore.

```yaml
item:
  material: DIAMOND_SWORD
  target: "%zmenu_argument_player%"  # Un placeholder qui donne un pseudo
  name: "<gold><bold>%player_name%'s Sword"
```

Si le placeholder cible donne « Notch », le nom affiché sera « Notch's Sword ».

---

### attributes

Définit les modificateurs d'attributs de l'item.

```yaml
item:
  material: DIAMOND_SWORD
  attributes:
    - attribute: ATTACK_SPEED
      amount: 5
      operation: ADD_NUMBER
      slot: MAINHAND
```

<details>
    <summary>Cliquez pour voir les options d'attributs</summary>

    Liste des attributs [ici](https://jd.papermc.io/paper/1.21.4/org/bukkit/attribute/Attribute.html).
    Opérations disponibles :
    - `ADD_NUMBER`
    - `ADD_SCALAR`
    - `MULTIPLY_SCALAR_1`
    Emplacements disponibles [ici](https://jd.papermc.io/paper/1.21.4/org/bukkit/inventory/EquipmentSlotGroup.html).

</details>

---

### attribute-merge-strategy

Définit comment les modificateurs se combinent avec les attributs existants de l'item.

```yaml
item:
  material: DIAMOND_SWORD
  attributes:
    - attribute: ATTACK_DAMAGE
      amount: 10
      operation: ADD_NUMBER
      slot: MAINHAND
  attribute-merge-strategy: REPLACE
```

<details>
    <summary>Cliquez pour voir les stratégies</summary>

    **Stratégies :**
    - `REPLACE` - Remplace tous les attributs existants par ceux définis.
    - `ADD` - Ajoute les attributs définis aux attributs existants.
    - `KEEP_HIGHEST` - Pour chaque attribut, garde la valeur la plus haute.
    - `KEEP_LOWEST` - Pour chaque attribut, garde la valeur la plus basse.
    - `SUM` - Additionne les valeurs existantes et définies.

</details>

---

### clear-default-attributes

Retire les attributs par défaut (par ex. les dégâts d'attaque d'une épée).

```yaml
item:
  material: DIAMOND_SWORD
  clear-default-attributes: true
```

---

### enchantments

<Tabs items={["enchantments","enchants"]}>
    <Tab value="enchantments">
        ```yaml
        item:
          material: DIAMOND_SWORD
          enchantments:
            - SHARPNESS,5
            - UNBREAKING,3
        ```
    </Tab>
    <Tab value="enchants">
        ```yaml
        item:
          material: DIAMOND_SWORD
          enchants:
            - SHARPNESS,5
            - UNBREAKING,3
        ```
    </Tab>
</Tabs>

Vous pouvez utiliser `enchantments` ou `enchants`.

<details>
<summary>Cliquez pour voir les enchantements et alias</summary>

**Enchantements et alias :**

| Nom principal         | Alias                                                                                                                                                 |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| SHARPNESS             | DAMAGE_ALL, SHARPNESS, alldamage, alldmg, sharpness, sharp, dal                                                                                       |
| BANE_OF_ARTHROPODS    | DAMAGE_ARTHROPODS, BANE_OF_ARTHROPODS, ardmg, baneofarthropods, baneofarthropod, arthropod, dar                                                       |
| SMITE                 | DAMAGE_UNDEAD, undeaddamage, smite, du                                                                                                                |
| EFFICIENCY            | DIG_SPEED, EFFICIENCY, digspeed, efficiency, minespeed, cutspeed, ds, eff                                                                             |
| UNBREAKING            | DURABILITY, dura, unbreaking, d                                                                                                                       |
| THORNS                | thorns, highcrit, thorn, highercrit, t                                                                                                                |
| FIRE_ASPECT           | FIRE_ASPECT, fireaspect, fire, meleefire, meleeflame, fa                                                                                              |
| KNOCKBACK             | knockback, kback, kb, k                                                                                                                               |
| FORTUNE               | LOOT_BONUS_BLOCKS, FORTUNE, blockslootbonus, fortune, fort, lbb                                                                                       |
| LOOTING               | LOOT_BONUS_MOBS, LOOTING, mobslootbonus, mobloot, looting, lbm                                                                                        |
| RESPIRATION           | OXYGEN, RESPIRATION, oxygen, respiration, breathing, breath, o                                                                                        |
| PROTECTION            | PROTECTION_ENVIRONMENTAL, PROTECTION, protection, prot, protect, p                                                                                    |
| BLAST_PROTECTION      | PROTECTION_EXPLOSIONS, BLAST_PROTECTION, explosionsprotection, explosionprotection, expprot, blastprotection, bprotection, bprotect, blastprotect, pe |
| FEATHER_FALLING       | PROTECTION_FALL, FEATHER_FALLING, fallprotection, fallprot, featherfall, featherfalling, pfa                                                          |
| FIRE_PROTECTION       | PROTECTION_FIRE, FIRE_PROTECTION, fireprotection, flameprotection, fireprotect, flameprotect, fireprot, flameprot, pf                                 |
| PROJECTILE_PROTECTION | PROTECTION_PROJECTILE, PROJECTILE_PROTECTION, projectileprotection, projprot, pp                                                                      |
| SILK_TOUCH            | SILK_TOUCH, silktouch, softtouch, st                                                                                                                  |
| AQUA_AFFINITY         | WATER_WORKER, AQUA_AFFINITY, waterworker, aquaaffinity, watermine, ww                                                                                 |
| FLAME                 | ARROW_FIRE, FLAME, firearrow, flame, flamearrow, af                                                                                                   |
| POWER                 | ARROW_DAMAGE, POWER, arrowdamage, power, arrowpower, ad                                                                                               |
| PUNCH                 | ARROW_KNOCKBACK, PUNCH, arrowknockback, arrowkb, punch, arrowpunch, ak                                                                                |
| INFINITY              | ARROW_INFINITE, INFINITY, infinitearrows, infarrows, infinity, infinite, unlimited, unlimitedarrows, ai                                               |
| LUCK_OF_THE_SEA       | LUCK, LUCK_OF_THE_SEA, luck, luckofsea, luckofseas, rodluck                                                                                           |
| LURE                  | lure, rodlure                                                                                                                                         |
| DEPTH_STRIDER         | DEPTH_STRIDER, depthstrider, depth, strider                                                                                                           |
| FROST_WALKER          | FROST_WALKER, frostwalker, frost, walker                                                                                                              |
| MENDING               | mending                                                                                                                                               |
| BINDING_CURSE         | BINDING_CURSE, bindingcurse, bindcurse, binding, bind                                                                                                 |
| VANISHING_CURSE       | VANISHING_CURSE, vanishingcurse, vanishcurse, vanishing, vanish                                                                                       |
| SWEEPING_EDGE         | SWEEPING_EDGE, sweepingedge, sweepedge, sweeping                                                                                                      |
| LOYALTY               | loyalty, loyal, return                                                                                                                                |
| IMPALING              | impaling, impale, oceandamage, oceandmg                                                                                                               |
| RIPTIDE               | riptide, rip, tide, launch                                                                                                                            |
| CHANNELING            | channelling, chanelling, channeling, chaneling, channel                                                                                               |
| MULTISHOT             | multishot, tripleshot                                                                                                                                 |
| QUICK_CHARGE          | QUICK_CHARGE, quickcharge, quickdraw, fastcharge, fastdraw                                                                                            |
| PIERCING              | piercing                                                                                                                                              |
| SOUL_SPEED            | SOUL_SPEED, soulspeed, soilspeed, sandspeed                                                                                                           |
| SWIFT_SNEAK           | swiftsneak, SWIFT_SNEAK                                                                                                                               |
| BREACH                | breach                                                                                                                                                |
| DENSITY               | density                                                                                                                                               |
| WIND_BURST            | WIND_BURST, windburst, wind, burst                                                                                                                    |

</details>

**Utilisation :**
- Chaque entrée s'écrit `NOM_ENCHANTEMENT,niveau` ou `NOM_ENCHANTEMENT:niveau` (par ex. `SHARPNESS,5`).
- Vous pouvez utiliser n'importe quel alias ci-dessus.
- Les clés namespacées fonctionnent aussi, y compris les enchantements ajoutés par des datapacks et des plugins : `minecraft:sharpness:2`, `myplugin:custom,1`. zMenu cherche d'abord un alias, puis la clé dans le registre des enchantements du serveur.
- Une entrée illisible (enchantement inconnu, niveau manquant) est ignorée et signalée dans la console.
- Ces options concernent la configuration principale de l'item. Le [composant `enchantments`](./components#enchantments) a son propre format.

---

### trim

Définit le motif et le matériau d'ornement d'armure.

```yaml
item:
  material: DIAMOND_CHESTPLATE
  trim:
    enable: true
    pattern: "coast"
    material: "iron"
```

**Motifs disponibles :** [ici](https://jd.papermc.io/paper/1.21.4/org/bukkit/inventory/meta/trim/TrimPattern.html)
**Matériaux disponibles :** [ici](https://jd.papermc.io/paper/1.21.4/org/bukkit/inventory/meta/trim/TrimMaterial.html)

---

### flags

Masque certaines informations de l'item avec des flags.

```yaml
item:
  material: DIAMOND_SWORD
  enchantments:
    - SHARPNESS,5
  flags:
    - HIDE_ENCHANTS
    - HIDE_ATTRIBUTES
```

Un flag inconnu est signalé dans la console avec l'item, le fichier et les noms valides. Pour masquer le contenu d'un sac (bundle), utilisez `HIDE_ADDITIONAL_TOOLTIP`.

<details>
<summary>Cliquez pour voir tous les flags</summary>

| Flag |
|------|
| `HIDE_ENCHANTS` |
| `HIDE_ATTRIBUTES` |
| `HIDE_UNBREAKABLE` |
| `HIDE_DESTROYS` |
| `HIDE_PLACED_ON` |
| `HIDE_ADDITIONAL_TOOLTIP` |
| `HIDE_DYE` |
| `HIDE_ARMOR_TRIM` |
| `HIDE_CUSTOM_DATA` |
| `HIDE_MAX_STACK_SIZE` |
| `HIDE_MAX_DAMAGE` |
| `HIDE_DAMAGE` |
| `HIDE_CUSTOM_NAME` |
| `HIDE_ITEM_NAME` |
| `HIDE_ITEM_MODEL` |
| `HIDE_LORE` |
| `HIDE_RARITY` |
| `HIDE_ENCHANTMENTS` |
| `HIDE_CAN_PLACE_ON` |
| `HIDE_CAN_BREAK` |
| `HIDE_ATTRIBUTE_MODIFIERS` |
| `HIDE_CUSTOM_MODEL_DATA` |
| `HIDE_TOOLTIP_DISPLAY` |
| `HIDE_REPAIR_COST` |
| `HIDE_CREATIVE_SLOT_LOCK` |
| `HIDE_ENCHANTMENT_GLINT_OVERRIDE` |
| `HIDE_INTANGIBLE_PROJECTILE` |
| `HIDE_FOOD` |
| `HIDE_CONSUMABLE` |
| `HIDE_USE_REMAINDER` |
| `HIDE_USE_COOLDOWN` |
| `HIDE_DAMAGE_RESISTANT` |
| `HIDE_TOOL` |
| `HIDE_WEAPON` |
| `HIDE_ENCHANTABLE` |
| `HIDE_EQUIPPABLE` |
| `HIDE_REPAIRABLE` |
| `HIDE_GLIDER` |
| `HIDE_TOOLTIP_STYLE` |
| `HIDE_DEATH_PROTECTION` |
| `HIDE_BLOCKS_ATTACKS` |
| `HIDE_STORED_ENCHANTMENTS` |
| `HIDE_DYED_COLOR` |
| `HIDE_MAP_COLOR` |
| `HIDE_MAP_ID` |
| `HIDE_MAP_DECORATIONS` |
| `HIDE_MAP_POST_PROCESSING` |
| `HIDE_CHARGED_PROJECTILES` |
| `HIDE_BUNDLE_CONTENTS` |
| `HIDE_POTION_CONTENTS` |
| `HIDE_POTION_DURATION_SCALE` |
| `HIDE_SUSPICIOUS_STEW_EFFECTS` |
| `HIDE_WRITABLE_BOOK_CONTENT` |
| `HIDE_WRITTEN_BOOK_CONTENT` |
| `HIDE_TRIM` |
| `HIDE_DEBUG_STICK_STATE` |
| `HIDE_ENTITY_DATA` |
| `HIDE_BUCKET_ENTITY_DATA` |
| `HIDE_BLOCK_ENTITY_DATA` |
| `HIDE_INSTRUMENT` |
| `HIDE_PROVIDES_TRIM_MATERIAL` |
| `HIDE_OMINOUS_BOTTLE_AMPLIFIER` |
| `HIDE_JUKEBOX_PLAYABLE` |
| `HIDE_PROVIDES_BANNER_PATTERNS` |
| `HIDE_RECIPES` |
| `HIDE_LODESTONE_TRACKER` |
| `HIDE_FIREWORK_EXPLOSION` |
| `HIDE_FIREWORKS` |
| `HIDE_PROFILE` |
| `HIDE_NOTE_BLOCK_SOUND` |
| `HIDE_BANNER_PATTERNS` |
| `HIDE_BASE_COLOR` |
| `HIDE_POT_DECORATIONS` |
| `HIDE_CONTAINER` |
| `HIDE_BLOCK_STATE` |
| `HIDE_BEES` |
| `HIDE_LOCK` |
| `HIDE_CONTAINER_LOOT` |
| `HIDE_BREAK_SOUND` |
| `HIDE_VILLAGER_VARIANT` |
| `HIDE_WOLF_VARIANT` |
| `HIDE_WOLF_SOUND_VARIANT` |
| `HIDE_WOLF_COLLAR` |
| `HIDE_FOX_VARIANT` |
| `HIDE_SALMON_SIZE` |
| `HIDE_PARROT_VARIANT` |
| `HIDE_TROPICAL_FISH_PATTERN` |
| `HIDE_TROPICAL_FISH_BASE_COLOR` |
| `HIDE_TROPICAL_FISH_PATTERN_COLOR` |
| `HIDE_MOOSHROOM_VARIANT` |
| `HIDE_RABBIT_VARIANT` |
| `HIDE_PIG_VARIANT` |
| `HIDE_COW_VARIANT` |
| `HIDE_CHICKEN_VARIANT` |
| `HIDE_FROG_VARIANT` |
| `HIDE_HORSE_VARIANT` |
| `HIDE_PAINTING_VARIANT` |
| `HIDE_LLAMA_VARIANT` |
| `HIDE_AXOLOTL_VARIANT` |
| `HIDE_CAT_VARIANT` |
| `HIDE_CAT_COLLAR` |
| `HIDE_SHEEP_COLOR` |
| `HIDE_SHULKER_COLOR` |

</details>

---

### skip-first-cache

Ne pré-construit pas l'item au chargement du menu. L'item peut quand même être mis en cache après sa première construction. Utilisez-le quand l'item a besoin de quelque chose qui n'est pas prêt au chargement des menus, comme les glyphes Nexo.

```yaml
item:
  material: PAPER
  name: "<white>:my_glyph: Shop"
  skip-first-cache: true
```

---

## Cache des items

Avec `enable-cache-item-stack: true` dans `config.yml` (par défaut), zMenu construit une fois un item **statique**, le garde et en donne une copie à chaque joueur jusqu'au prochain rechargement, au lieu de le reconstruire à chaque affichage.

Un item est statique seulement si rien en lui ne dépend du joueur ni ne change avec le temps :

- son nom et son lore n'ont ni placeholder ni balise dont le résultat change selon le joueur ou le temps (`<papi:...>`, balises du joueur) ;
- toutes les autres valeurs (matériau, quantité, durabilité, couleur, potion, modèle...) et tous les composants sont écrits sans placeholder ;
- il n'a ni `target`, ni `translated-name`, ni `translated-lore` ;
- ce n'est pas une `PLAYER_HEAD` sans `url` (le skin d'un joueur) ;
- son matériau est vanilla, `hdb:<id>` ou `base64:<data>` ; les matériaux des autres plugins sont toujours reconstruits.

Un `%` qui n'est pas un placeholder (`50%`) n'empêche pas la mise en cache. Un item en cache est reconstruit quand le moteur de texte change (rechargement, nouvelles balises ou font images). Mettez `enable-cache-item-stack: false` pour reconstruire chaque item à chaque affichage.

<CalloutContainer type="info">

<CalloutTitle>Corrigé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Avant 1.2.0.0, un item était mis en cache dès que son nom et son lore n'avaient pas de `%` : un item avec des placeholders dans ses composants, sa quantité, sa couleur ou ses traductions pouvait montrer à tous les valeurs du premier joueur. Vous n'avez plus besoin de `skip-first-cache` pour ces items.
</CalloutDescription>

</CalloutContainer>

---

## Composants

Sur Paper 1.21.4+, les items sont faits de composants de données. zMenu les configure sous `components` : nourriture, outils, armes, équipement, affichage de l'infobulle, et bien d'autres.

```yaml
item:
  material: DIAMOND_SWORD
  components:
    custom-name: "<gold><bold>Legendary Sword"
    rarity: EPIC
    enchantments:
      sharpness: 5
```

La référence complète est sur la page [Composants](./components).

---

## Exemples complets

### Item simple

```yaml
item:
  material: DIAMOND
  name: "<aqua><bold>Diamond"
  lore:
    - "<gray>A precious gem"
```

### Tête de joueur avec texture

```yaml
item:
  player-head: "%player%"
  name: "<gold><bold>Player Profile"
  lore:
    - "<gray>Click to view!"
  glow: true
```

Ou avec une texture personnalisée :

```yaml
item:
  url: "eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA..."
  name: "<gold><bold>Treasure Chest"
  lore:
    - "<gray>Click to open!"
  glow: true
```

### Outil enchanté

```yaml
item:
  material: DIAMOND_PICKAXE
  name: "<green><bold>Miner's Dream"
  lore:
    - "<gray>The ultimate mining tool"
    - ""
    - "<gray>Efficiency V"
    - "<gray>Fortune III"
    - "<gray>Unbreaking III"
  enchantments:
    - EFFICIENCY,5
    - FORTUNE,3
    - UNBREAKING,3
  flags:
    - HIDE_ENCHANTS
  glow: true
```

### Item dynamique avec placeholders

```yaml
item:
  player-head: "%player%"
  name: "<gold><bold>%player%'s Profile"
  lore:
    - "<dark_gray><strikethrough>─────────────────"
    - ""
    - "<gray>Level: <green>%player_level%"
    - "<gray>Health: <red>%player_health%/%player_max_health%"
    - "<gray>Balance: <gold>$%vault_eco_balance_formatted%"
    - ""
    - "<gray>Kills: <green>%statistic_player_kills%"
    - "<gray>Deaths: <red>%statistic_deaths%"
    - ""
    - "<dark_gray><strikethrough>─────────────────"
```

### Item avec modèle personnalisé

```yaml
item:
  material: PAPER
  name: "<yellow><bold>Magic Wand"
  lore:
    - "<gray>Cast powerful spells!"
  model-id: 10001
  glow: true
```

## Utiliser ItemsAdder/Oraxen

Pour les items d'ItemsAdder :

```yaml
item:
  material: "itemsadder:my_namespace:ruby_gem"
  name: "<red><bold>Ruby Gem"
```

Pour les items d'Oraxen :

```yaml
item:
  material: "oraxen:amethyst_sword"
  name: "<light_purple><bold>Amethyst Sword"
```

## Bonnes pratiques

1. **Des noms parlants** - Des noms d'items clairs et descriptifs
2. **Un lore cohérent** - Séparateurs et espacements pour la lisibilité
3. **Masquer l'inutile** - Utilisez les flags pour masquer enchantements et attributs
4. **Des placeholders seulement si besoin** - Les items sans placeholder sont mis en cache et coûtent moins
5. **Tester avec les resource packs** - Avec un modèle personnalisé, vérifiez l'affichage

## Étapes suivantes

- Utiliser les items dans les [boutons](../buttons/button)
- Créer des items que les joueurs peuvent tenir avec les [items personnalisés](./custom-items)
- Ajouter des [actions](../buttons/actions) pour rendre les items interactifs
- Créer des [patterns](../patterns) réutilisables
