---
title: Bouton BACK
description: Bouton qui retourne à l'inventaire précédent
---

# Type de bouton BACK

Le type de bouton `BACK` ramène le joueur à l'inventaire qu'il a ouvert avant, sur la page qu'il a quittée. zMenu garde un historique des inventaires ouverts pour chaque joueur.

## Utilisation

```yaml
items:
  back:
    type: BACK
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>Back"
      lore:
        - "<gray>Return to previous menu"
```

## Fonctionnement

1. Le joueur ouvre le Menu A et va à la page 2
2. Le joueur clique pour ouvrir le Menu B (historique : [Menu A page 2])
3. Le joueur clique pour ouvrir le Menu C (historique : [Menu A page 2, Menu B])
4. Le joueur clique sur BACK → le Menu B s'ouvre
5. Le joueur clique sur BACK → le Menu A s'ouvre à la page 2

Si l'historique est vide, cliquer sur un bouton `BACK` ne fait rien. Les valeurs données à un menu à son ouverture (le `data` de l'action `inventory`) reviennent avec lui.

L'historique est celui du joueur qui clique : deux joueurs qui ouvrent le même menu reviennent chacun à leur propre menu précédent.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`BACK` revient désormais sur la page que le joueur a quittée au lieu de la page 1, et lit l'historique du joueur qui clique (il était partagé entre les joueurs).
</CalloutDescription>

</CalloutContainer>

## Propriétés

`BACK` n'a pas de clé propre. Il accepte toutes les [clés de bouton](../button) (`slot`, `item`, `sound`, `is-permanent`, `view-requirement`…).

## Exemples

### Bouton retour simple

```yaml
items:
  back:
    type: BACK
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>Back"
    sound: UI_BUTTON_CLICK
```

### Bouton retour permanent

```yaml
items:
  back:
    type: BACK
    slot: 45
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>Back"
```

Le bouton retour s'affiche ainsi sur toutes les pages d'un inventaire paginé.

### Bouton retour conditionnel

N'affiche le bouton retour que s'il existe un inventaire précédent :

```yaml
items:
  back:
    type: BACK
    slot: 45
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_previous_inventories%"
          action: SUPERIOR
          value: 0
    item:
      material: ARROW
      name: "<red><bold>Back"
    else:
      item:
        material: GRAY_STAINED_GLASS_PANE
        name: " "
```

### Barre de navigation du bas

```yaml
items:
  back:
    type: BACK
    slot: 48
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>Back"

  info:
    slot: 49
    is-permanent: true
    item:
      material: BOOK
      name: "<yellow><bold>Page %page%/%max-page%"

  home:
    type: HOME
    slot: 50
    is-permanent: true
    item:
      material: NETHER_STAR
      name: "<gold><bold>Home"
```

## Alternative : utiliser les actions

L'action `back` fait la même chose depuis n'importe quel bouton :

```yaml
items:
  back:
    slot: 45
    item:
      material: ARROW
      name: "<red><bold>Back"
    actions:
      - type: back
```

## Bonnes pratiques

1. **Placez-le toujours au même endroit** dans tous les menus
2. **Utilisez des icônes claires** : flèches ou têtes pointant vers la gauche
3. **Ajoutez des sons** pour le retour
4. **Ajoutez HOME** pour les arborescences profondes
5. **Utilisez `is-permanent: true`** dans les menus paginés

## Types de boutons liés

- [HOME](./home) - Retour au premier inventaire de l'historique
- [MAINMENU](./mainmenu) - Ouvre le menu principal configuré
- [INVENTORY](./inventory) - Ouvre un inventaire précis

## Prochaines étapes

- Découvrez les boutons [HOME](./home)
- Voir [PREVIOUS](./previous) pour la navigation entre pages
- Voir tous les [types de boutons](./none)
