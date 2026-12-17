---
title: Bouton PREVIOUS
description: Bouton qui passe à la page précédente
---

# Type de bouton PREVIOUS

Le type de bouton `PREVIOUS` passe à la page précédente d'un inventaire paginé.

## Utilisation

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous Page"
      lore:
        - "<gray>Go to page %zmenu_player_previous_page%"
```

## Fonctionnement

- Un clic gauche (ou shift + clic gauche) ouvre la page précédente. Tout autre type de clic autorisé dans le menu (clic droit…) ouvre la première page.
- Sur la première page, le bouton est masqué. S'il a un `else`, le `else` est affiché à la place.
- Les boutons `PREVIOUS` sont permanents par défaut : ils s'affichent sur toutes les pages sans `is-permanent: true`. Écrivez `is-permanent: false` pour désactiver cela.
- Changer de page conserve l'historique du joueur.

Voir [NEXT](./next#fonctionnement-des-pages) pour savoir comment un menu obtient ses pages.

## Propriétés

`PREVIOUS` n'a pas de clé propre. Il accepte toutes les [clés de bouton](../button).

## Exemples

### Bouton précédent simple

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"
      lore:
        - "<gray>Left click: previous page"
        - "<gray>Right click: first page"
    sound: UI_BUTTON_CLICK
```

### Remplacement sur la première page

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

### Barre de navigation complète

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"

  back:
    type: BACK
    slot: 48
    is-permanent: true
    item:
      material: DARK_OAK_DOOR
      name: "<gray><bold>Back"

  page-info:
    slot: 49
    is-permanent: true
    item:
      material: BOOK
      name: "<yellow><bold>Page %page%/%max-page%"

  close:
    slot: 50
    is-permanent: true
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"

  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next →"
```

## Types de boutons liés

- [NEXT](./next) - Page suivante
- [JUMP](./jump) - Aller à une page donnée
- [PAGINATION_NEXT / PAGINATION_PREVIOUS](./pagination-next-previous) - Paginer une seule liste du menu

## Prochaines étapes

- Voir [JUMP](./jump) pour aller directement à une page
- Voir tous les [types de boutons](./none)
