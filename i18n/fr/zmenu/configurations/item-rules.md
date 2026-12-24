---
title: Règles d'items
description: Système flexible de correspondance d'items utilisé pour valider les items déposés dans un menu
---

# Règles d'items

Les règles d'items sont un **système flexible de correspondance d'items**. Au lieu de comparer un item à un seul item fixe, une règle décrit un ensemble de conditions qu'un item doit respecter (son matériau, son nom, son lore, une plage de custom-model-data, l'identifiant d'un item de plugin, etc.).

Les règles sont principalement utilisées par le bouton [`item_drag`](#le-bouton-item_drag) pour décider si un joueur a le droit de déposer un item dans une case.

## Définir une règle

Une règle se définit avec une section `rule`. Chaque règle a un `type` et ses propres options :

```yaml
rule:
  type: material
  materials:
    - DIAMOND
    - EMERALD
```

Vous pouvez combiner plusieurs règles avec les types composites `and` / `or` (voir [Combiner des règles](#combiner-des-règles)).

Les types de règles sont lus sans tenir compte de la casse, et `-` et `_` sont équivalents : `material-contains` et `material_contains` fonctionnent tous les deux. Un type inconnu est signalé dans la console avec la liste des types disponibles.

## Le bouton item_drag

Le bouton `item_drag` permet à un joueur de placer (glisser) un item dans une case. Vous pouvez valider l'item déposé avec une `rule`, afficher un `check-item` et montrer un `error-item` quand l'item est refusé.

```yaml
items:
  drop-here:
    slot: 13
    type: item_drag

    # Optionnel : item affiché dans la case quand elle est vide
    check-item:
      type: full
      item:
        material: LIGHT_GRAY_STAINED_GLASS_PANE
        name: "&7Drop a diamond here"

    # Optionnel : item affiché brièvement quand l'item déposé est refusé
    error-item:
      duration: 20      # En ticks (défaut : 20)
      use-cache: true   # Défaut : true
      item:
        material: RED_STAINED_GLASS_PANE
        name: "&cInvalid item!"

    # Seuls les items qui respectent cette règle sont acceptés
    rule:
      type: material
      materials:
        - DIAMOND
```

| Option       | Type   | Description                                                        |
|--------------|--------|--------------------------------------------------------------------|
| `check-item` | Item   | Item affiché dans la case (avec un `type` de comparaison, `full` par défaut) |
| `error-item` | Item   | Item affiché quand un item refusé est déposé (`duration`, `use-cache`) |
| `rule`       | Règle  | La règle que l'item déposé doit respecter pour être accepté        |

<CalloutContainer type="info">

<CalloutDescription>
`check-item` / `check_item`, `error-item` / `error_item` et `use-cache` / `use_cache` sont interchangeables (les deux écritures fonctionnent).
</CalloutDescription>

</CalloutContainer>

Le `type` de comparaison du `check-item` peut être `full` (défaut), `material`, `name`, `lore`, `modelId` ou `itemModel`. Un type inconnu affiche un avertissement au chargement de l'inventaire et `full` est utilisé à la place.

<CalloutContainer type="warning">

<CalloutDescription>
Si la section `rule` est invalide (type de règle inconnu, valeurs manquantes, etc.), zMenu affiche un avertissement au chargement de l'inventaire et le bouton **refuse tous les items**. Vérifiez votre console après un `/zm reload` si une case n'accepte plus rien.
</CalloutDescription>

</CalloutContainer>

## Types de règles

### material

Correspondance sur un matériau exact. Les noms sont lus sans tenir compte de la casse ; un matériau qui n'existe pas est ignoré.

```yaml
rule:
  type: material
  materials:
    - DIAMOND
    - EMERALD_BLOCK
```

| Clé | Type | Description |
|-----|------|-------------|
| `materials` | List | La liste des matériaux acceptés |

---

### material-contains / material-prefix / material-suffix

Correspondance sur le **nom** du matériau par sous-chaîne, préfixe ou suffixe. Pratique pour accepter des familles entières de matériaux (toutes les laines, toutes les bûches, etc.).

```yaml
rule:
  type: material-contains
  patterns:
    - "WOOL"        # correspond à WHITE_WOOL, RED_WOOL, ...
```

```yaml
rule:
  type: material-prefix
  prefixes:
    - "DIAMOND_"    # correspond à DIAMOND_SWORD, DIAMOND_PICKAXE, ...
```

```yaml
rule:
  type: material-suffix
  suffixes:
    - "_LOG"        # correspond à OAK_LOG, BIRCH_LOG, ...
```

| Type | Clé | Description |
|------|-----|-------------|
| `material-contains` | `patterns` | Sous-chaînes que le nom du matériau doit contenir |
| `material-prefix` | `prefixes` | Préfixes par lesquels le nom du matériau doit commencer |
| `material-suffix` | `suffixes` | Suffixes par lesquels le nom du matériau doit finir |

---

### name

Correspondance sur le nom affiché de l'item.

```yaml
rule:
  type: name
  match-type: CONTAINS   # EXACT (défaut), PREFIX, SUFFIX ou CONTAINS
  ignore-case: true      # Défaut : true
  names:
    - "Legendary"
```

| Clé | Type | Description |
|-----|------|-------------|
| `names` | List | La liste des noms à rechercher |
| `match-type` | String | `EXACT` (défaut), `PREFIX`, `SUFFIX` ou `CONTAINS` |
| `ignore-case` | Boolean | Ignorer la casse (défaut : `true`) |

---

### lore

Correspondance sur le lore de l'item.

```yaml
rule:
  type: lore
  match-type: CONTAINS   # CONTAINS (défaut) ou EQUALS
  ignore-case: true      # Défaut : true
  values:
    - "Soulbound"
```

| Clé | Type | Description |
|-----|------|-------------|
| `values` | List | Les lignes à chercher dans le lore |
| `match-type` | String | `CONTAINS` (défaut) ou `EQUALS` |
| `ignore-case` | Boolean | Ignorer la casse (défaut : `true`) |

---

### tag

Correspondance sur un tag de matériau : l'item correspond quand son matériau est dans l'un des tags.

```yaml
rule:
  type: tag
  tags:
    - "planks"
    - "wool"
    - "logs"
```

| Clé | Type | Description |
|-----|------|-------------|
| `tags` | List | La liste des tags de matériaux à rechercher |

**Alias :** `tag`, `material-tag`, `material_tag`, `tags`.

zMenu enregistre chaque tag de matériau de l'API Bukkit sous le nom de sa constante : `PLANKS` devient `planks`, `WOOL` devient `wool`, `ITEMS_SWORDS` devient `items_swords`. Les noms de tags sont lus sans tenir compte de la casse (`wool` et `WOOL` sont identiques). Les tags ajoutés par un plugin s'écrivent avec son namespace (`myplugin:gems`) ; un nom sans namespace est un tag de zMenu. Les noms vanilla `minecraft:` ne sont pas lus : écrivez `planks`, pas `minecraft:planks`. Les tags inconnus sont ignorés, et une règle sans aucun tag connu est invalide.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les noms de tags sont maintenant lus sans tenir compte de la casse, et les plugins peuvent ajouter leurs propres tags.
</CalloutDescription>

</CalloutContainer>

---

### custom-model-data

Correspondance sur le custom model data de l'item, par valeur exacte ou par plage.

```yaml
rule:
  type: custom-model-data
  values:
    - 1001
    - 1002
  ranges:
    - min: 2000
      max: 2999
```

| Clé | Type | Description |
|-----|------|-------------|
| `values` | List | Valeurs de custom-model-data acceptées |
| `ranges` | List | Plages acceptées, chacune avec `min` et `max` |

---

### Règles d'items de plugins

Ces règles reconnaissent un item personnalisé par son identifiant de plugin. Elles acceptent les jokers et une option `ignore-case` (défaut `true`), et nécessitent que le plugin soit installé (zMenu enregistre le type de règle quand il trouve le plugin).

```yaml
rule:
  type: itemsadder
  ignore-case: true
  items:
    - "myitems:ruby"
    - "myitems:*"      # joker
```

**Types de règles de plugins disponibles :** `craftengine`, `denizen`, `eco`, `executableblocks`, `executableitems`, `headdatabase`, `itemsadder`, `mmoitems`, `nexo`, `nextgens`, `nova`, `oraxen`, `phoenixpack`, `slimefun`.

| Clé | Type | Description |
|-----|------|-------------|
| `items` | List | La liste des identifiants d'items à rechercher (jokers acceptés) |
| `ignore-case` | Boolean | Ignorer la casse (défaut : `true`) |

**Jokers :** `*` correspond à n'importe quel texte, même vide : `myitems:*` correspond à tous les items de `myitems`, `myplugin:sword_*` à tous les identifiants qui commencent par `myplugin:sword_`. Tous les autres caractères sont comparés exactement tels qu'écrits.

<CalloutContainer type="info">

<CalloutTitle>Corrigé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les caractères comme `+`, `(`, `[` ou `.` dans un identifiant avec joker étaient lus comme une expression régulière. Ils se comparent maintenant à eux-mêmes.
</CalloutDescription>

</CalloutContainer>

## Combiner des règles

Utilisez `and` / `or` pour combiner plusieurs règles.

**and** : l'item doit respecter **toutes** les sous-règles :

```yaml
rule:
  type: and
  rules:
    - type: material
      materials:
        - DIAMOND_SWORD
    - type: name
      match-type: CONTAINS
      names:
        - "Legendary"
```

**or** : l'item doit respecter **au moins une** sous-règle :

```yaml
rule:
  type: or
  rules:
    - type: material
      materials:
        - DIAMOND
    - type: material
      materials:
        - EMERALD
```

| Clé | Type | Description |
|-----|------|-------------|
| `rules` | List | La liste des sous-règles à combiner |

## Voir aussi

- [Validation `item_drag` avec `check-inventory`](./requirements#check-inventory)
- [Plugins supportés](../supported-plugins)
