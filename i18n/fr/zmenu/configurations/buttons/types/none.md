---
title: Bouton NONE
description: Le type de bouton par défaut, sans comportement particulier
---

# Type de bouton NONE

Le type `NONE` est le type de bouton par défaut. Il affiche un item et exécute ses actions au clic, sans comportement intégré. `NONE_SLOT` et `PERFORM_COMMAND` sont d'autres noms pour le même type.

## Utilisation

```yaml
items:
  my-button:
    type: NONE  # Optional - NONE is the default
    slot: 13
    item:
      material: DIAMOND
      name: "<aqua><bold>My Button"
    actions:
      - type: message
        messages:
          - "<green>You clicked the button!"
```

Comme `NONE` est le type par défaut, vous pouvez omettre `type` :

```yaml
items:
  my-button:
    slot: 13
    item:
      material: DIAMOND
      name: "<aqua><bold>My Button"
```

## Quand l'utiliser

Utilisez les boutons `NONE` pour :
- Afficher des informations
- Exécuter des commandes
- Envoyer des messages ou des liens cliquables
- Jouer des sons
- Exécuter n'importe quelle [action](../actions)

## Exemples

### Affichage d'informations

```yaml
items:
  info:
    slot: 4
    update: true
    item:
      material: BOOK
      name: "<gold><bold>Server Information"
      lore:
        - "<gray>Welcome to our server!"
        - ""
        - "<gray>Players online: <green>%server_online%"
        - "<gray>Your rank: <yellow>%luckperms_primary_group_name%"
```

### Exécuteur de commande

```yaml
items:
  spawn:
    slot: 11
    item:
      material: RED_BED
      name: "<red><bold>Spawn"
      lore:
        - "<gray>Teleport to spawn"
    actions:
      - type: close
      - type: player-command
        commands:
          - "spawn"
```

### Bouton de lien

```yaml
items:
  website:
    slot: 15
    messages:
      - "<gray>Our website: <click:open_url:'https://myserver.com'><green><underlined>myserver.com</click>"
    item:
      material: PAPER
      name: "<green><bold>Website"
      lore:
        - "<gray>Click to get the link"
```

Voir aussi [`open-link`](../button#open-link).

### Bouton interactif avec retour

```yaml
items:
  reward:
    slot: 22
    item:
      material: CHEST
      name: "<yellow><bold>Daily Reward"
      lore:
        - "<gray>Click to claim your daily reward!"
    click-requirement:
      claim:
        requirements:
          - type: placeholder
            placeholder: "%dailyreward_claimed%"
            action: EQUALS_STRING
            value: "false"
            deny:
              - type: message
                messages:
                  - "<red>You already claimed today's reward!"
        success:
          - type: console-command
            commands:
              - "dailyreward claim %player%"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: message
            messages:
              - "<green>Reward claimed!"
```

## Propriétés

Toutes les clés de la page [Configuration des boutons](../button) fonctionnent avec les boutons `NONE` : `slot`/`slots`, `page`, `item`, `actions`, `click-requirement`, `view-requirement`, `else`, `sound`, `messages`, `close-inventory`, `update`, `refresh-on-click`, `update-on-click`, `is-permanent`…

## Prochaines étapes

- Découvrez les boutons [INVENTORY](./inventory) pour ouvrir d'autres menus
- Explorez les boutons [BACK](./back) pour la navigation
- Voir toutes les [actions](../actions) disponibles
