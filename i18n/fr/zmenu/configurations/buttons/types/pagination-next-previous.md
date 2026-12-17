---
title: Boutons PAGINATION_NEXT / PAGINATION_PREVIOUS
description: Boutons qui font défiler une liste d'un menu sans changer la page du menu
---

# Types de boutons PAGINATION_NEXT et PAGINATION_PREVIOUS

Certains boutons paginés gardent leur propre page au lieu d'utiliser les pages du menu : plusieurs listes peuvent ainsi être affichées dans le même menu, chacune avec sa page. Chacune de ces listes a un **context id**. `PAGINATION_NEXT` et `PAGINATION_PREVIOUS` passent l'une de ces listes à sa page suivante ou précédente, et laissent le menu sur sa page actuelle.

Ces listes viennent de plugins qui ajoutent des boutons paginés avec l'API de zMenu (voir [Boutons paginés](../../../development/api-paginate-button) pour les développeurs). Pour les pages du menu lui-même, utilisez [NEXT](./next) et [PREVIOUS](./previous).

## Utilisation

```yaml
items:
  list-previous:
    type: PAGINATION_PREVIOUS
    slot: 45
    context-id: "my_list"
    item:
      material: ARROW
      name: "<red>Previous"

  list-next:
    type: PAGINATION_NEXT
    slot: 53
    context-id: "my_list"
    item:
      material: ARROW
      name: "<green>Next (%zmenu_pagination_page_one_indexed_my_list%/%zmenu_pagination_max_page_my_list%)"
```

## Propriétés

### context-id

**Obligatoire.** Le context id de la liste à faire défiler, tel que défini par le bouton paginé du menu. Sans lui, le bouton n'est pas chargé et une erreur est affichée dans la console.

---

### only-refresh-button

Avec `true`, seule la liste est redessinée après un changement de page. Avec `false` (par défaut), tout le menu est rouvert sur la même page.

```yaml
items:
  list-next:
    type: PAGINATION_NEXT
    slot: 53
    context-id: "my_list"
    only-refresh-button: true
    item:
      material: ARROW
      name: "<green>Next"
```

## Fonctionnement

- La page de chaque liste est gardée par joueur et par context id tant que le menu est ouvert.
- `PAGINATION_NEXT` ne fait rien sur la dernière page de la liste, `PAGINATION_PREVIOUS` ne fait rien sur sa première page.
- Les deux boutons sont permanents : ils s'affichent sur toutes les pages du menu.
- Si le menu n'a aucun bouton paginé avec ce context id, un clic ne fait rien.
- L'action `reset-pagination` peut ramener une liste à sa première page (voir [Actions](../actions)).

## Placeholders

Remplacez `<id>` par le context id :

| Placeholder | Description |
|-------------|-------------|
| `%zmenu_pagination_page_<id>%` | Page actuelle de la liste, à partir de 0 |
| `%zmenu_pagination_page_one_indexed_<id>%` | Page actuelle de la liste, à partir de 1 |
| `%zmenu_pagination_next_page_<id>%` | Page suivante de la liste, comptée à partir de 1 |
| `%zmenu_pagination_previous_page_<id>%` | Page précédente de la liste, comptée à partir de 0 |
| `%zmenu_pagination_max_page_<id>%` | Nombre de pages de la liste |

## Types de boutons liés

- [NEXT](./next) et [PREVIOUS](./previous) - Changer la page du menu
- [PAGINATION](./pagination) - Une liste qui utilise les pages du menu (zMenu+)
