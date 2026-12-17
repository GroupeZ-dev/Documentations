---
title: Bouton NEXT
description: Bouton qui passe à la page suivante
---

# Type de bouton NEXT

Le type de bouton `NEXT` passe à la page suivante d'un inventaire paginé.

## Utilisation

```yaml
items:
  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next Page →"
      lore:
        - "<gray>Go to page %zmenu_player_next_page%"
```

## Fonctionnement

- Un clic gauche (ou shift + clic gauche) ouvre la page suivante. Tout autre type de clic autorisé dans le menu (clic droit…) ouvre la dernière page.
- Sur la dernière page, le bouton est masqué. S'il a un `else`, le `else` est affiché à la place.
- Les boutons `NEXT` sont permanents par défaut : ils s'affichent sur toutes les pages sans `is-permanent: true`. Écrivez `is-permanent: false` pour désactiver cela.
- Changer de page conserve l'historique du joueur : un bouton [BACK](./back) fonctionne toujours ensuite.

## Fonctionnement des pages

Un menu a autant de pages que ses boutons en demandent :

- un bouton avec `page: 3` (ou `slot: "3-13"`) donne au menu au moins 3 pages ;
- un bouton de pagination (`PAGINATION` de zMenu+, ou un bouton ajouté par un autre plugin) ajoute les pages dont ses éléments ont besoin.

```yaml
items:
  first-page-item:
    slot: 13
    item:
      material: DIAMOND

  second-page-item:
    slot: 13
    page: 2
    item:
      material: EMERALD

  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green>Next"
```

## Propriétés

`NEXT` n'a pas de clé propre. Il accepte toutes les [clés de bouton](../button).

## Exemples

### Paire de navigation (précédent et suivant)

```yaml
items:
  previous:
    type: PREVIOUS
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>← Previous"
    sound: UI_BUTTON_CLICK

  page-info:
    slot: 49
    is-permanent: true
    item:
      material: PAPER
      name: "<yellow><bold>Page %page%/%max-page%"

  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next →"
      lore:
        - "<gray>Left click: next page"
        - "<gray>Right click: last page"
    sound: UI_BUTTON_CLICK
```

### Remplacement sur la dernière page

```yaml
items:
  next:
    type: NEXT
    slot: 53
    item:
      material: ARROW
      name: "<green><bold>Next →"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

Sur la dernière page, la vitre grise s'affiche à la place de la flèche.

## Placeholders de pagination

| Placeholder | Description |
|-------------|-------------|
| `%page%` | Numéro de la page actuelle |
| `%maxPage%` / `%max-page%` | Nombre de pages |
| `%zmenu_player_page%` | Page actuelle (PlaceholderAPI) |
| `%zmenu_player_max_page%` | Nombre de pages (PlaceholderAPI) |
| `%zmenu_player_next_page%` | Numéro de la page suivante |
| `%zmenu_player_previous_page%` | Numéro de la page précédente (`0` sur la première page) |

## Bonnes pratiques

1. **Affichez la page** entre les boutons précédent et suivant
2. **Utilisez des sons** au changement de page
3. **Utilisez `else`** pour garder la barre remplie sur la dernière page
4. **Placez-les toujours au même endroit**, sur la ligne du bas (slots 45 et 53)

## Types de boutons liés

- [PREVIOUS](./previous) - Page précédente
- [JUMP](./jump) - Aller à une page donnée
- [PAGINATION_NEXT / PAGINATION_PREVIOUS](./pagination-next-previous) - Paginer une seule liste du menu

## Prochaines étapes

- Découvrez les boutons [PREVIOUS](./previous)
- Voir [JUMP](./jump) pour aller directement à une page
- Voir tous les [types de boutons](./none)
