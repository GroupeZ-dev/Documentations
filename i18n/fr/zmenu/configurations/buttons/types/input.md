---
title: Bouton INPUT
description: Récupérer une saisie du joueur dans le chat
---

# Type de bouton INPUT

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ requis</CalloutTitle>

<CalloutDescription>
Ce type de bouton nécessite [zMenu+](../../../zmenu-plus) pour fonctionner.
</CalloutDescription>

</CalloutContainer>

Le type de bouton `INPUT` demande au joueur d'écrire une valeur dans le chat. Après un clic, le message suivant du joueur n'est pas envoyé dans le chat : il est vérifié, puis les `success-actions` ou les `error-actions` s'exécutent avec la valeur dans `%input%`.

Le bouton ne ferme pas le menu lui-même : ajoutez `close-inventory: true` pour que le joueur puisse écrire.

## Utilisation

```yaml
items:
  input-button:
    type: INPUT
    slot: 13
    close-inventory: true
    inputType: TEXT
    conditions:
      regex: "^[a-zA-Z0-9]*$"
    messages:
      - "<yellow>Type your text in the chat."
    success-actions:
      - type: message
        messages:
          - "<green>Valid input: %input%"
    error-actions:
      - type: message
        messages:
          - "<red>Invalid input! Only letters and numbers are allowed."
    item:
      material: NAME_TAG
      name: "<green><bold>Enter Text"
```

## Configuration

| Propriété | Description | Défaut |
|-----------|-------------|--------|
| `inputType` | `TEXT`, `NUMBER` ou `ONLINE_PLAYER` | `TEXT` |
| `conditions.regex` | `TEXT` : le texte doit correspondre à cette expression régulière | — |
| `conditions.min` | `NUMBER` : le plus petit nombre accepté | `0` |
| `conditions.max` | `NUMBER` : le plus grand nombre accepté. Quand `max` n'est pas supérieur à `min`, tout nombre est accepté | `0` |
| `success-actions` | Actions exécutées avec une valeur valide. Alias : `success_actions` | — |
| `error-actions` | Actions exécutées avec une valeur invalide. Alias : `error_actions` | — |

- `TEXT` : n'importe quel texte, vérifié avec `regex` si défini.
- `NUMBER` : un nombre (`,` ou `.` pour les décimales), vérifié avec `min` et `max`.
- `ONLINE_PLAYER` : le pseudo d'un joueur en ligne.

`min`, `max` et `regex` peuvent contenir des placeholders.

## Exemples

### Changement de pseudo

```yaml
size: 27
name: "<dark_gray>Change Nickname"

items:
  change-nick:
    type: INPUT
    slot: 13
    close-inventory: true
    inputType: TEXT
    conditions:
      regex: "^[a-zA-Z0-9_]{3,16}$"
    messages:
      - "<yellow>Type your new nickname in the chat."
    success-actions:
      - type: console-command
        commands:
          - "nick %player% %input%"
      - type: message
        messages:
          - "<green>Your nickname has been changed to <yellow>%input%"
    error-actions:
      - type: message
        messages:
          - "<red>Invalid nickname! Use 3 to 16 letters, numbers or _."
    item:
      material: NAME_TAG
      name: "<green><bold>Change Nickname"
```

### Saisie d'une quantité

```yaml
items:
  set-amount:
    type: INPUT
    slot: 13
    close-inventory: true
    inputType: NUMBER
    conditions:
      min: 1
      max: 64
    success-actions:
      - type: data
        action: SET
        key: "amount"
        value: "%input%"
      - type: message
        messages:
          - "<green>Amount set to %input%"
    error-actions:
      - type: message
        messages:
          - "<red>Please enter a number between 1 and 64"
    item:
      material: HOPPER
      name: "<gold><bold>Set Amount"
      lore:
        - "<gray>Current: <yellow>%zmenu_player_value_amount%"
```

## Placeholders

| Placeholder | Description |
|-------------|-------------|
| `%input%` | La valeur écrite par le joueur, dans `success-actions` et `error-actions` |
| `%zmenu_input%` | La dernière valeur valide écrite par le joueur (jusqu'à sa déconnexion) |

## Prochaines étapes

- Découvrez les [actions](../actions) pour utiliser la valeur
- Voir [NONE](./none) pour les boutons standards
