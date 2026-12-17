---
title: Bouton ITEM_DRAG
description: Un slot où le joueur peut déposer un item
---

# Type de bouton ITEM_DRAG

Le type de bouton `ITEM_DRAG` crée un slot du menu où le joueur peut déposer un de ses items, par exemple pour le réparer, le vendre ou l'améliorer. D'autres boutons peuvent lire l'item avec des placeholders et le modifier avec des actions.

## Utilisation

```yaml
items:
  drop-here:
    type: ITEM_DRAG
    slot: 22
    item:
      material: ANVIL
      name: "<gray>Put an item here"
    check-item:
      type: MATERIAL
      item:
        material: STONE_PICKAXE
    error-item:
      duration: 30
      item:
        material: BARRIER
        name: "<red>This item is not accepted"
```

## Fonctionnement

- Tant que le slot est vide, il affiche l'`item` du bouton.
- Le joueur dépose un item en cliquant sur le slot avec l'item sur son curseur. L'item est accepté s'il passe `check-item` et `rule`. Sans l'un ni l'autre, tout item est accepté.
- Un item refusé reste sur le curseur, et l'`error-item` s'affiche un instant dans le slot.
- Le joueur peut reprendre son item en cliquant dessus.
- À la fermeture du menu, l'item du slot est rendu au joueur. Ce qui ne rentre pas dans son inventaire tombe à ses pieds ; si le joueur est mort, l'item tombe là où il est mort.
- Peu après qu'un item a été déposé ou retiré, chaque bouton avec [`refresh-on-drag: true`](../button#refresh-on-drag) est reconstruit.

Les shift-clics et doubles clics dans l'inventaire du joueur ne déplacent jamais d'items dans le menu : le joueur doit déposer l'item lui-même dans le slot.

## Propriétés

### check-item

L'item déposé doit ressembler à celui-ci. Alias : `check_item`.

| Clé | Description | Défaut |
|-----|-------------|--------|
| `item` | L'item de comparaison (voir [Configuration des items](../../items/item)) | — |
| `type` | Méthode de comparaison : `full`, `material`, `name`, `lore`, `modelId`, `itemModel` | `full` |

Un `type` inconnu affiche un avertissement et utilise `full`.

---

### rule

Une [règle d'item](../../item-rules) que l'item doit respecter.

```yaml
items:
  diamond-slot:
    type: ITEM_DRAG
    slot: 13
    item:
      material: LIGHT_GRAY_STAINED_GLASS_PANE
      name: "<gray>Put a diamond here"
    rule:
      type: material
      materials:
        - DIAMOND
```

Si la règle est invalide, un avertissement est affiché au chargement du menu et le slot refuse tous les items.

---

### error-item

L'item affiché dans le slot quand un item est refusé. Alias : `error_item`.

| Clé | Description | Défaut |
|-----|-------------|--------|
| `item` | L'item à afficher | — |
| `duration` | Durée d'affichage, en ticks | `20` |
| `use-cache` | Réutilise l'item construit (alias `use_cache`) | `true` |

## Exemple : station de réparation

```yaml
name: "<dark_gray>Repair"
size: 36

items:
  item-slot:
    type: ITEM_DRAG
    slot: 22
    item:
      material: ANVIL
      name: "<gray>Put a pickaxe here"
    check-item:
      type: MATERIAL
      item:
        material: STONE_PICKAXE
    error-item:
      duration: 30
      item:
        material: BARRIER
        name: "<red>Only stone pickaxes"

  repair:
    slot: 14
    refresh-on-drag: true
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_item_inventory:22_is_player_item%"
          value: true
          action: BOOLEAN
    item:
      material: ANVIL
      name: "<green>Repair your item"
      lore:
        - "<gray>Durability to repair: %zmenu_item_inventory:22_max_dura%"
    actions:
      - type: item_edit
        slot: "inventory:22"
        item:
          durability: 0
    else:
      item:
        material: BARRIER
        name: "<red>Put an item first"
```

Le fichier `inventories/examples/item_drag.yml` créé par zMenu montre cet exemple.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les items déposés dans un slot `ITEM_DRAG` ne sont plus perdus ni donnés deux fois : ils sont rendus à la fermeture du menu sur n'importe quelle page, à l'arrêt du serveur, quand le joueur se déconnecte ou meurt, et une touche de la barre d'action ou de la main secondaire ne peut plus placer un item dans un slot rempli sans la vérification `check-item` ou `rule`.
</CalloutDescription>

</CalloutContainer>

## Pages liées

- [Règles d'items](../../item-rules) - Les règles avec lesquelles un item déposé peut être vérifié
- [Configuration des boutons](../button#refresh-on-drag) - `refresh-on-drag`
- [Exigences](../../requirements) - Exigences `check-inventory` et `item-rule`
