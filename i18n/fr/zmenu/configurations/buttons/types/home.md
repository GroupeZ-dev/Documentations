---
title: Bouton HOME
description: Bouton qui retourne au premier inventaire de l'historique
---

# Type de bouton HOME

Le type de bouton `HOME` ramène le joueur au tout premier inventaire de son historique de navigation. C'est utile pour les arborescences de menus profondes, quand les joueurs veulent revenir au début.

## Utilisation

```yaml
items:
  home:
    type: HOME
    slot: 49
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
      lore:
        - "<gray>Return to the first menu"
```

## Fonctionnement

Contrairement à [BACK](./back), qui revient d'un cran, `HOME` va directement au premier inventaire et repart d'un historique vide :

1. Le joueur ouvre le Menu A (racine)
2. Le joueur navigue : A → B → C → D
3. Le joueur clique sur HOME → le Menu A s'ouvre, à la page 1
4. L'historique est maintenant vide

Si l'historique est vide (le joueur est sur le premier menu), cliquer sur `HOME` ne fait rien. L'historique est celui du joueur qui clique.

## Différence avec BACK et MAINMENU

| Bouton | Comportement |
|--------|--------------|
| `BACK` | Va à l'inventaire précédent, sur la page quittée |
| `HOME` | Va au premier inventaire de l'historique |
| `MAINMENU` | Ouvre le menu principal de `config.yml` (peut être un autre menu) |

## Propriétés

`HOME` n'a pas de clé propre. Il accepte toutes les [clés de bouton](../button).

## Exemples

### Bouton home simple

```yaml
items:
  home:
    type: HOME
    slot: 49
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
    sound: ENTITY_ENDERMAN_TELEPORT
```

### Barre de navigation avec home

```yaml
items:
  back:
    type: BACK
    slot: 45
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>← Back"
    sound: UI_BUTTON_CLICK

  previous:
    type: PREVIOUS
    slot: 47
    item:
      material: ARROW
      name: "<gray>Previous"

  home:
    type: HOME
    slot: 49
    is-permanent: true
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
    sound: UI_BUTTON_CLICK

  next:
    type: NEXT
    slot: 51
    item:
      material: ARROW
      name: "<gray>Next"

  close:
    slot: 53
    is-permanent: true
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"
```

### Bouton home conditionnel

Ne l'affiche que si le joueur n'est pas sur le premier menu :

```yaml
items:
  home:
    type: HOME
    slot: 49
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_previous_inventories%"
          action: SUPERIOR
          value: 0
    item:
      material: NETHER_STAR
      name: "<yellow><bold>Home"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

## Quand l'utiliser

Utilisez les boutons `HOME` quand :
- Vous avez des arborescences profondes (3 niveaux ou plus)
- Les joueurs ont besoin de recommencer rapidement leur navigation
- Vos menus se divisent en nombreuses catégories

## Types de boutons liés

- [BACK](./back) - Revenir d'un cran
- [MAINMENU](./mainmenu) - Ouvrir le menu principal configuré
- [INVENTORY](./inventory) - Ouvrir un inventaire précis

## Prochaines étapes

- Découvrez les boutons [MAINMENU](./mainmenu)
- Voir le bouton [JUMP](./jump) pour la navigation entre pages
- Voir tous les [types de boutons](./none)
