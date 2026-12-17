---
title: Bouton JUMP
description: Bouton qui va à une page précise
---

# Type de bouton JUMP

Le type de bouton `JUMP` ouvre une page donnée de l'inventaire actuel.

## Utilisation

```yaml
items:
  go_to_page_5:
    type: JUMP
    slot: 49
    to-page: 5
    item:
      material: PAPER
      name: "<yellow><bold>Go to Page 5"
```

## Fonctionnement

- Un clic ouvre la page `to-page`, une seule fois, et conserve l'historique du joueur (un bouton [BACK](./back) fonctionne toujours ensuite).
- Sur sa propre page, le bouton est masqué. S'il a un `else`, le `else` est affiché à la place : utilisez-le pour mettre en avant la page actuelle.
- Contrairement à `NEXT` et `PREVIOUS`, un bouton `JUMP` n'est pas permanent par défaut. Ajoutez `is-permanent: true` pour l'afficher sur toutes les pages.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`JUMP` ouvrait la page suivante puis sa propre page (deux ouvertures pour un clic) et perdait l'historique. Il ouvre maintenant sa page une seule fois et conserve l'historique, comme `NEXT` et `PREVIOUS`.
</CalloutDescription>

</CalloutContainer>

## Propriétés

### to-page

**Obligatoire.** Le numéro de la page à ouvrir. Alias : `toPage`.

```yaml
items:
  jump:
    type: JUMP
    slot: 0
    to-page: 3
```

## Exemples

### Index des pages avec la page actuelle

```yaml
items:
  page_1:
    type: JUMP
    slot: 45
    to-page: 1
    is-permanent: true
    item:
      material: PAPER
      amount: 1
      name: "<gray>Page 1"
    else:
      item:
        material: ENCHANTED_BOOK
        amount: 1
        name: "<yellow><bold>Page 1 <gray>(Current)"

  page_2:
    type: JUMP
    slot: 46
    to-page: 2
    is-permanent: true
    item:
      material: PAPER
      amount: 2
      name: "<gray>Page 2"
    else:
      item:
        material: ENCHANTED_BOOK
        amount: 2
        name: "<yellow><bold>Page 2 <gray>(Current)"
```

### Navigation par catégories

Aller aux sections d'un grand inventaire :

```yaml
items:
  weapons:
    type: JUMP
    slot: 0
    to-page: 1
    is-permanent: true
    item:
      material: DIAMOND_SWORD
      name: "<aqua><bold>Weapons"

  armor:
    type: JUMP
    slot: 1
    to-page: 3
    is-permanent: true
    item:
      material: DIAMOND_CHESTPLATE
      name: "<blue><bold>Armor"

  tools:
    type: JUMP
    slot: 2
    to-page: 5
    is-permanent: true
    item:
      material: DIAMOND_PICKAXE
      name: "<green><bold>Tools"
```

### Masquer les pages qui n'existent pas

```yaml
items:
  page_3:
    type: JUMP
    slot: 47
    to-page: 3
    is-permanent: true
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_max_page%"
          action: SUPERIOR_OR_EQUAL
          value: 3
    item:
      material: PAPER
      amount: 3
      name: "<gray>Page 3"
```

## Limites

- Le numéro de page est fixé dans la configuration.

## Types de boutons liés

- [NEXT](./next) - Page suivante
- [PREVIOUS](./previous) - Page précédente
- [INVENTORY](./inventory) - Ouvrir un autre inventaire (`to-page` aussi)

## Prochaines étapes

- Voir [NEXT](./next) et [PREVIOUS](./previous) pour la navigation page par page
- Voir tous les [types de boutons](./none)
