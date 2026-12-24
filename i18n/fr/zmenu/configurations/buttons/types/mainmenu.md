---
title: Bouton MAINMENU
description: Bouton qui ouvre le menu principal configuré
---

# Type de bouton MAINMENU

Le type de bouton `MAINMENU` ouvre l'inventaire défini comme menu principal dans `config.yml`.

<CalloutContainer type="warning">

<CalloutTitle>Nom du type</CalloutTitle>

<CalloutDescription>
Écrivez `type: MAINMENU` (ou `mainmenu`), en un seul mot. `MAIN_MENU` n'est pas un type de bouton et le bouton ne se charge pas.
</CalloutDescription>

</CalloutContainer>

## Configuration

Définissez d'abord le menu principal dans `config.yml` (par défaut : `basic_inventory`). Vous pouvez aussi le changer en jeu avec `/zm settings`.

```yaml
# config.yml
main-menu: "main"  # Name of the main menu inventory
```

Si votre serveur n'a pas de menu principal, mettez `main-menu: ""`. Le bouton ferme alors le menu et indique au joueur qu'il n'y a pas de menu principal (message `inventory-open-error-no-main-menu`), et la touche d'échange de main échange les items comme d'habitude.

## Utilisation

```yaml
items:
  main-menu:
    type: MAINMENU
    slot: 49
    item:
      material: NETHER_STAR
      name: "<gold><bold>Main Menu"
      lore:
        - "<gray>Return to the main menu"
```

## Différence avec HOME

| Bouton | Comportement |
|--------|--------------|
| `HOME` | Retourne au premier inventaire ouvert par le joueur |
| `MAINMENU` | Ouvre toujours l'inventaire défini dans `config.yml` |

**Exemple :**
- Le joueur ouvre directement le menu Shop avec `/zm open shop`
- Le joueur navigue : Shop → Swords → Diamond Sword Details
- `HOME` retourne à Shop (le premier ouvert)
- `MAINMENU` ouvre le menu principal configuré (ex. `main`)

## Propriétés

`MAINMENU` n'a pas de clé propre. Il accepte toutes les [clés de bouton](../button).

## Exemples

### Bouton menu principal simple

```yaml
items:
  main-menu:
    type: MAINMENU
    slot: 49
    item:
      material: NETHER_STAR
      name: "<gold><bold>Main Menu"
    sound: UI_BUTTON_CLICK
```

### Dans une barre de navigation

```yaml
items:
  back:
    type: BACK
    slot: 45
    is-permanent: true
    item:
      material: ARROW
      name: "<red><bold>Back"

  main-menu:
    type: MAINMENU
    slot: 49
    is-permanent: true
    item:
      material: NETHER_STAR
      name: "<gold><bold>Main Menu"

  close:
    slot: 53
    is-permanent: true
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"
```

Pour partager une telle barre entre plusieurs menus, placez-la dans un pattern d'inventaire (voir [Patterns](../../patterns)).

## Quand l'utiliser

Utilisez les boutons `MAINMENU` quand :
- Vous avez un menu central que les joueurs doivent pouvoir atteindre partout
- Les joueurs peuvent ouvrir des sous-menus directement par commande
- Vous voulez la même navigation dans tous les menus

## Types de boutons liés

- [HOME](./home) - Retour au premier inventaire ouvert
- [BACK](./back) - Revenir d'un cran
- [INVENTORY](./inventory) - Ouvrir un inventaire précis

## Prochaines étapes

- Découvrez le type de bouton [SWITCH](./switch)
- Créez des [patterns](../../patterns) pour une navigation réutilisable
- Voir tous les [types de boutons](./none)
