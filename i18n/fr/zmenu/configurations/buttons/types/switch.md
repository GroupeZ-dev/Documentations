---
title: Bouton SWITCH
description: Bouton qui affiche différents items selon des conditions
---

# Type de bouton SWITCH

Le type de bouton `SWITCH` affiche un bouton parmi plusieurs, choisi par la valeur d'un placeholder. Utilisez-le pour des interrupteurs, des états ou l'affichage de grades.

## Utilisation

```yaml
items:
  toggle:
    type: SWITCH
    slot: 13
    key: "%zmenu_player_value_notifications%"
    buttons:
      "true":
        slot: 13
        item:
          material: LIME_DYE
          name: "<green><bold>Notifications: ON"
          lore:
            - "<gray>Click to disable"
        actions:
          - type: data
            action: SET
            key: "notifications"
            value: "false"
          - type: refresh-inventory
      "false":
        slot: 13
        item:
          material: GRAY_DYE
          name: "<gray><bold>Notifications: OFF"
          lore:
            - "<gray>Click to enable"
        actions:
          - type: data
            action: SET
            key: "notifications"
            value: "true"
          - type: refresh-inventory
    # Default state, when the value matches no case
    item:
      material: GRAY_DYE
      name: "<gray><bold>Notifications: OFF"
    actions:
      - type: data
        action: SET
        key: "notifications"
        value: "true"
      - type: refresh-inventory
```

## Propriétés

### key

**Obligatoire.** Le placeholder dont la valeur choisit le bouton. Il est lu pour le joueur qui voit le menu.

```yaml
key: "%zmenu_player_value_setting%"
```

---

### buttons

**Obligatoire.** Les cas : chaque clé est une valeur, chaque valeur est un bouton complet (toutes les [clés de bouton](../button), y compris `type`, `else` et les exigences).

Un cas correspond quand :
- la valeur est exactement la clé (`"true"`, `"vip"`…), ou
- la clé commence par `>=`, `<=`, `>` ou `<` et la valeur est un nombre qui se compare bien (`">=10"` correspond à `10`, `25`…).

Le premier cas qui correspond, dans l'ordre du fichier, est affiché.

<CalloutContainer type="warning">

<CalloutTitle>Donnez son slot à chaque cas</CalloutTitle>

<CalloutDescription>
Un cas est placé avec son propre `slot`/`slots`, pas celui du `SWITCH`. Écrivez le slot dans chaque cas.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutDescription>
Avec un seul cas, ce cas est toujours affiché, quelle que soit la valeur.
</CalloutDescription>

</CalloutContainer>

---

### État par défaut

Quand aucun cas ne correspond, le `SWITCH` s'affiche lui-même : son propre `item`, ses `actions` et ses autres clés, à son propre slot.

```yaml
items:
  my-switch:
    type: SWITCH
    slot: 13
    key: "%placeholder%"
    buttons:
      "value1":
        slot: 13
        item:
          material: DIAMOND
      "value2":
        slot: 13
        item:
          material: EMERALD
    # Default state
    item:
      material: BARRIER
      name: "<red>Unknown State"
```

## Exemples

### Bouton à plusieurs états

```yaml
items:
  difficulty:
    type: SWITCH
    slot: 13
    key: "%zmenu_player_value_difficulty%"
    buttons:
      "easy":
        slot: 13
        item:
          material: LIME_WOOL
          name: "<green><bold>Difficulty: EASY"
          lore:
            - "<yellow>▸ Click to change to Normal"
        actions:
          - type: data
            action: SET
            key: "difficulty"
            value: "normal"
          - type: refresh-inventory
      "hard":
        slot: 13
        item:
          material: RED_WOOL
          name: "<red><bold>Difficulty: HARD"
          lore:
            - "<yellow>▸ Click to change to Easy"
        actions:
          - type: data
            action: SET
            key: "difficulty"
            value: "easy"
          - type: refresh-inventory
    # Default state: normal
    item:
      material: YELLOW_WOOL
      name: "<yellow><bold>Difficulty: NORMAL"
      lore:
        - "<yellow>▸ Click to change to Hard"
    actions:
      - type: data
        action: SET
        key: "difficulty"
        value: "hard"
      - type: refresh-inventory
```

### Affichage selon le grade

```yaml
items:
  rank-display:
    type: SWITCH
    slot: 4
    key: "%luckperms_primary_group_name%"
    buttons:
      "vip":
        slot: 4
        item:
          material: IRON_INGOT
          name: "<green><bold>VIP"
      "mvp":
        slot: 4
        item:
          material: GOLD_INGOT
          name: "<gold><bold>MVP"
      "admin":
        slot: 4
        item:
          material: DIAMOND
          name: "<aqua><bold>Admin"
    # Default state
    item:
      material: COAL
      name: "<gray><bold>Member"
```

### Paliers numériques

```yaml
items:
  level-badge:
    type: SWITCH
    slot: 22
    key: "%player_level%"
    buttons:
      ">=50":
        slot: 22
        item:
          material: NETHERITE_INGOT
          name: "<dark_purple><bold>Master"
      ">=20":
        slot: 22
        item:
          material: DIAMOND
          name: "<aqua><bold>Expert"
      ">=5":
        slot: 22
        item:
          material: IRON_INGOT
          name: "<white><bold>Apprentice"
    item:
      material: DIRT
      name: "<gray><bold>Beginner"
```

Placez le palier le plus haut en premier : le premier cas qui correspond l'emporte.

## Remarques importantes

- Le placeholder `key` est lu quand le menu est construit : à l'ouverture, au changement de page, ou avec `refresh-inventory`.
- Après avoir changé la valeur, utilisez l'action `refresh-inventory` pour que le bon cas s'affiche. Une action `refresh`, `refresh-on-click` ou `update` sur un cas ne reconstruit que ce cas : ils ne choisissent pas le cas à nouveau.

## Cas d'usage courants

1. **Réglages on/off** - Interrupteurs
2. **Affichage d'états** - Progression de quête, statut
3. **Indicateurs de grade** - Afficher le grade du joueur
4. **Badges de niveau** - Paliers numériques

## Fonctionnalités liées

- [Données joueur](../../player-data) - Stocker les valeurs lues par un switch
- [Exigences](../../requirements) - D'autres façons d'afficher ou masquer des boutons

## Prochaines étapes

- Découvrez les [actions](../actions) pour gérer les clics
- Voir tous les [types de boutons](./none)
