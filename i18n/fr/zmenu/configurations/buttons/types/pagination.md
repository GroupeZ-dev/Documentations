---
title: Bouton PAGINATION
description: Afficher du contenu paginé dans vos menus
---

# Type de bouton PAGINATION

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ requis</CalloutTitle>

<CalloutDescription>
Ce type de bouton nécessite [zMenu+](../../../zmenu-plus) pour fonctionner.
</CalloutDescription>

</CalloutContainer>

Le type de bouton `PAGINATION` affiche une liste d'éléments sur les pages du menu. Chaque élément est dessiné avec l'`item` du bouton, en utilisant les valeurs de l'élément comme placeholders. Quand il y a plus d'éléments que de slots, le menu obtient plus de pages : utilisez [NEXT](./next) et [PREVIOUS](./previous) pour passer de l'une à l'autre.

## Utilisation

```yaml
items:
  paginated-items:
    type: PAGINATION
    slots:
      - 10-16
      - 19-25
      - 28-34
    elements:
      - display_name: "Diamond"
      - display_name: "Emerald"
    item:
      material: STONE
      name: "<gray>%display_name%"
```

## Configuration

| Propriété | Description | Obligatoire |
|-----------|-------------|-------------|
| `type` | Doit être `PAGINATION` | Oui |
| `slots` | Slots où les éléments apparaissent | Oui |
| `elements` | Liste d'éléments ; chaque clé d'un élément est un placeholder | Oui |
| `item` | Item dessiné pour chaque élément | Oui |

Chaque élément peut aussi avoir un `view-requirement` : un élément dont l'exigence échoue est ignoré et ne compte pas dans le nombre de pages.

<CalloutContainer type="info">

<CalloutDescription>
Si une valeur d'un élément est une liste (par exemple pour la lore), ses lignes sont jointes par des retours à la ligne. Une ligne de lore contenant ce placeholder devient plusieurs lignes.
</CalloutDescription>

</CalloutContainer>

Un bouton `PAGINATION` est permanent : il s'affiche sur toutes les pages.

## Exemple

```yaml
size: 54
name: "<dark_gray>Paginated Menu"

items:
  content:
    type: PAGINATION
    slots:
      - 10-16
      - 19-25
      - 28-34
    elements:
      - display_name: "Diamond"
        lore_value: "Valuable"
      - display_name: "Emerald"
        lore_value: "Traded"
      - display_name: "Netherite"
        lore_value: "Rare"
        view-requirement:
          requirements:
            - type: permission
              permission: "shop.netherite"
    item:
      material: PAPER
      name: "<yellow><bold>%display_name%"
      lore:
        - "<gray>This item is %lore_value%"
        - "<dark_gray>#%current%"

  previous:
    type: PREVIOUS
    slot: 48
    item:
      material: ARROW
      name: "<red><bold>Previous Page"

  next:
    type: NEXT
    slot: 50
    item:
      material: ARROW
      name: "<green><bold>Next Page"
```

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%index%` | Position de l'élément dans la liste, à partir de 0 |
| `%current%` | Position de l'élément dans la liste, à partir de 1 |
| `%<clé>%` | Chaque clé de l'élément |
| `%page%` | Numéro de la page actuelle |
| `%max-page%` | Nombre de pages |

## Prochaines étapes

- Découvrez [DYNAMIC_PAGINATION](./dynamic-pagination) pour une plage de nombres
- Voir [NEXT](./next) et [PREVIOUS](./previous) pour les boutons de navigation
