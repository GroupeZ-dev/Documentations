---
title: Bouton DYNAMIC_PAGINATION
description: Afficher une plage de nombres sur plusieurs pages
---

# Type de bouton DYNAMIC_PAGINATION

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ requis</CalloutTitle>

<CalloutDescription>
Ce type de bouton nécessite [zMenu+](../../../zmenu-plus) pour fonctionner.
</CalloutDescription>

</CalloutContainer>

Le type de bouton `DYNAMIC_PAGINATION` dessine son item une fois pour chaque nombre de `start` à `end` (exclu), sur les pages du menu. `start` et `end` peuvent être des placeholders : le nombre d'entrées peut donc changer d'un joueur à l'autre (une liste de homes, de niveaux, de récompenses…).

## Utilisation

```yaml
items:
  levels:
    type: DYNAMIC_PAGINATION
    slots:
      - 10-16
      - 19-25
    start: 1
    end: "%zmenu_player_value_max_level%"
    item:
      material: EXPERIENCE_BOTTLE
      name: "<green>Level %value%"
```

## Configuration

| Propriété | Description | Obligatoire |
|-----------|-------------|-------------|
| `type` | Doit être `DYNAMIC_PAGINATION` | Oui |
| `slots` | Slots où les entrées apparaissent | Oui |
| `start` | Premier nombre (un nombre ou un placeholder) | Oui |
| `end` | Nombre après le dernier (un nombre ou un placeholder) | Oui |
| `item` | Item dessiné pour chaque entrée | Oui |

Une valeur qui n'est pas un nombre vaut `0`. Un bouton `DYNAMIC_PAGINATION` est permanent : il s'affiche sur toutes les pages.

## Exemple

### Parcours de récompenses

```yaml
size: 54
name: "<dark_gray>Rewards"

items:
  rewards:
    type: DYNAMIC_PAGINATION
    slots:
      - 10-16
      - 19-25
      - 28-34
    start: 1
    end: 101
    item:
      material: CHEST
      name: "<gold><bold>Reward #%value%"
      lore:
        - "<gray>Entry %current% of the list"
    actions:
      - type: player-command
        commands:
          - "rewards claim %value%"

  previous:
    type: PREVIOUS
    slot: 48
    item:
      material: ARROW
      name: "<red><bold>Previous"

  next:
    type: NEXT
    slot: 50
    item:
      material: ARROW
      name: "<green><bold>Next"

  info:
    slot: 49
    is-permanent: true
    item:
      material: PAPER
      name: "<gray>Page %page%/%max-page%"
```

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%value%` | Le nombre de l'entrée |
| `%index%` | Position de l'entrée, à partir de 0 |
| `%current%` | Position de l'entrée, à partir de 1 |
| `%page%` | Numéro de la page actuelle |
| `%max-page%` | Nombre de pages |

## Prochaines étapes

- Découvrez [PAGINATION](./pagination) pour une liste fixe d'éléments
- Voir [INPUT](./input) pour la saisie du joueur
