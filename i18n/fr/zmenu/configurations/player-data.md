---
title: Variables (données joueur)
description: Stocker des valeurs par joueur, par serveur ou pour tout le réseau, et les lire avec des placeholders
---

# Variables (données joueur)

zMenu peut stocker des valeurs pour vous : pièces, interrupteurs, progression de quête, temps de recharge, événement en cours... Chaque valeur a une **clé** (son nom), une **valeur** (du texte ou un nombre) et une **expiration** facultative.

Les valeurs sont enregistrées dans le stockage de zMenu (SQLite par défaut) et survivent aux redémarrages.

## Portées

Chaque variable appartient à une portée (`scope`) :

| Portée | Une valeur par | Lecture |
|--------|----------------|---------|
| `player` (par défaut) | joueur | `%zmenu_player_value_<key>%` |
| `server` | serveur (nommé par `server-id` dans `config.yml`) | `%zmenu_server_value_<key>%` |
| `global` | tous les serveurs qui utilisent la même base de données | `%zmenu_global_value_<key>%` |

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les données joueur sont devenues des **variables**. Les valeurs des joueurs fonctionnent comme avant, et deux nouvelles portées ont été ajoutées : `server` et `global`. Au premier démarrage, zMenu copie vos anciennes données joueur dans la nouvelle table `variables` (l'ancienne table n'est pas modifiée).
</CalloutDescription>

</CalloutContainer>

## Placeholders

Remplacez `<scope>` par `player`, `server` ou `global` :

| Placeholder | Renvoie |
|-------------|---------|
| `%zmenu_<scope>_value_<key>%` | La valeur |
| `%zmenu_<scope>_key_exist_<key>%` | `true` si la valeur existe (et n'a pas expiré), sinon `false` |
| `%zmenu_<scope>_is_expired_<key>%` | `true` si la valeur n'existe pas ou a expiré, sinon `false` |
| `%zmenu_<scope>_expire_<key>%` | La date d'expiration en timestamp Unix en millisecondes (`0` = jamais) |
| `%zmenu_<scope>_expire_format_<key>%` | Le temps restant avant l'expiration, formaté (ou le message « jamais ») |

```yaml
item:
  material: GOLD_NUGGET
  name: "<gold>Coins: %zmenu_player_value_coins%"
  lore:
    - "<gray>Kills: %zmenu_player_value_kills%"
    - "<gray>Event running: %zmenu_global_value_event_started%"
```

Ces placeholders fonctionnent dans zMenu sans PlaceholderAPI. Avec PlaceholderAPI, les autres plugins peuvent aussi les utiliser.

Quand une clé n'existe pas, `%zmenu_<scope>_value_<key>%` renvoie la valeur de `default_values.yml` (voir [Valeurs par défaut](#valeurs-par-défaut)), ou le texte `Key '<key>' doesn't exist for this player`.

## L'action `data`

```yaml
actions:
  - type: data
    action: SET      # SET, ADD, SUBTRACT, REMOVE ou TOGGLE
    key: "coins"
    value: "100"
    scope: player    # player (par défaut), server ou global
    seconds: 0       # facultatif : la valeur expire après ce nombre de secondes (0 = jamais)
    math: false      # facultatif : lire la valeur comme une expression mathématique
```

| Clé | Description | Défaut |
|-----|-------------|--------|
| `action` | `SET`, `ADD`, `SUBTRACT`, `REMOVE` ou `TOGGLE` | `SET` |
| `key` | Nom de la variable. Placeholders acceptés | - |
| `value` | La valeur. Placeholders acceptés | - |
| `scope` | `player`, `server` ou `global` | `player` |
| `seconds` | Expiration en secondes, `0` pour jamais. Placeholders acceptés | `0` |
| `math` | Évaluer `value` comme une expression mathématique | `false` |

| Action | Description |
|--------|-------------|
| `SET` | Remplace la valeur |
| `ADD` | Ajoute un nombre à la valeur (une valeur absente compte pour 0) |
| `SUBTRACT` | Soustrait un nombre de la valeur |
| `REMOVE` | Supprime la variable |
| `TOGGLE` | Change `true` en `false`, et `false` ou une valeur absente en `true`. `value` est inutile |

<CalloutContainer type="warning">

<CalloutTitle>Pas de MULTIPLY ni de DIVIDE</CalloutTitle>

<CalloutDescription>
Seuls `SET`, `ADD`, `SUBTRACT`, `REMOVE` et `TOGGLE` existent. Pour multiplier ou diviser, utilisez `SET` avec `math: true`, par exemple `value: "%zmenu_player_value_coins%*2"`.
</CalloutDescription>

</CalloutContainer>

### Nombres et décimales

`ADD` et `SUBTRACT` acceptent les décimales (`1.5`), la virgule comme séparateur décimal (`1,5`) et les espaces autour du nombre. Les résultats sont écrits sans zéros inutiles (`2.50` devient `2.5`, `3.0` devient `3`). Un nombre de plus de 64 chiffres avant ou après la virgule est stocké comme du texte.

Si la valeur n'est pas un nombre (par exemple un placeholder non résolu), zMenu affiche une erreur dans la console, ignore cette action et exécute les suivantes.

Quand deux serveurs ajoutent à la même valeur au même moment, les deux ajouts comptent.

### Expressions mathématiques

Avec `math: true`, la valeur est calculée avant d'être utilisée :

```yaml
actions:
  - type: data
    action: SET
    key: "total"
    value: "%zmenu_player_value_base%*1.5+100"
    math: true
```

### Expiration

Avec `seconds`, la valeur disparaît après ce délai. Utilisez-le pour les temps de recharge :

```yaml
actions:
  - type: data
    action: SET
    key: "daily_claimed"
    value: "true"
    seconds: 86400
```

Une valeur expirée est masquée tout de suite, puis supprimée de la base de données plus tard par un nettoyage périodique.

## L'exigence `data`

Pour vérifier une variable dans une exigence, utilisez `type: data`. Aucun placeholder n'est nécessaire :

```yaml
view-requirement:
  requirements:
    - type: data
      key: "coins"
      action: SUPERIOR_OR_EQUAL
      value: 100
```

Sans `value`, la variable doit seulement exister. Voir l'[exigence `data`](./requirements#data) pour toutes les clés.

## `datas` sur un bouton

Un bouton peut modifier des variables à chaque clic avec une section `datas`. Ici la clé est `type` (et non `action`) ; les autres clés sont les mêmes que pour l'action `data` :

```yaml
items:
  click-counter:
    slot: 13
    item:
      material: STONE_BUTTON
      name: "<yellow>Clicks: %zmenu_player_value_clicks%"
    datas:
      count:
        type: ADD
        key: "clicks"
        value: 1
      last-click:
        type: SET
        key: "last_click"
        value: "%player%"
        scope: server
    actions:
      - type: refresh
```

Les `datas` s'exécutent en premier lors d'un clic, avant les messages, le son, les conditions de clic et les actions.

## Valeurs par défaut

`plugins/zMenu/default_values.yml` donne une valeur aux clés qui n'existent pas encore :

```yaml
values:
  # %zmenu_player_value_playtime_level% renvoie 0 même si le joueur n'a pas de playtime_level
  playtime_level: 0
  coins: 0
```

Les valeurs par défaut sont utilisées par les placeholders, l'exigence `data` et `TOGGLE` : elles ne sont pas écrites dans la base de données.

## Commandes

### Variables des joueurs

| Commande | Permission | Description |
|----------|------------|-------------|
| `/zm players set <player> <key> <expire-after> <value>` | `zmenu.players.set` | Définit une valeur. `expire-after` en secondes, `0` pour jamais |
| `/zm players add <player> <key> <number>` | `zmenu.players.add` | Ajoute un nombre entier |
| `/zm players subtract <player> <key> <number>` | `zmenu.players.subtract` | Soustrait un nombre entier |
| `/zm players get <player> <key>` | `zmenu.players.get` | Affiche une valeur |
| `/zm players remove <player> <key>` | `zmenu.players.remove` | Supprime une valeur |
| `/zm players keys <player>` | `zmenu.players.keys` | Liste les clés d'un joueur |
| `/zm players clear <player>` | `zmenu.players.clear.player` | Supprime toutes les valeurs d'un joueur |
| `/zm players removeall <key>` | `zmenu.players.remove.all` | Supprime une clé pour tous les joueurs |
| `/zm players clearall` | `zmenu.players.clear.all` | Supprime toutes les valeurs des joueurs |
| `/zm players convert` | `zmenu.players.convert` | Importe l'ancien fichier `players.json` |

`/zm players` (alias `/zm p`) demande `zmenu.players`. Les commandes fonctionnent aussi sur les joueurs hors ligne.

### Variables de serveur et globales

```
/zm variables set <server|global> <key> <expire-after> <value>
/zm variables add <server|global> <key> <number>
/zm variables subtract <server|global> <key> <number>
/zm variables get <server|global> <key>
/zm variables remove <server|global> <key>
/zm variables keys <server|global>
```

`/zm variables` (alias `/zm vars`) demande `zmenu.variables`, et chaque action sa propre permission : `zmenu.variables.get`, `zmenu.variables.set`, `zmenu.variables.add`, `zmenu.variables.subtract`, `zmenu.variables.remove`, `zmenu.variables.keys`. Ici, `add` et `subtract` acceptent les décimales.

## Plusieurs serveurs

- Les variables **player** et **global** sont partagées par tous les serveurs qui utilisent la même base de données (MySQL, MariaDB...).
- Les variables **server** appartiennent à un seul serveur. Donnez à chaque serveur son propre `server-id` dans `config.yml`.
- Avec `messaging-type` dans `config.yml`, une modification faite sur un serveur arrive sur les autres. Quand un joueur change de serveur, le nouveau serveur attend que l'ancien ait enregistré les modifications du joueur : rien n'est perdu.

Voir [Stockage](./storage) pour les types de stockage, `messaging-type`, `server-id` et les commandes `/zm storage`.

## Exemples

### Pièces

```yaml
items:
  coin-display:
    slot: 4
    item:
      material: GOLD_NUGGET
      name: "<gold><bold>Your Coins"
      lore:
        - "<gray>Balance: <yellow>%zmenu_player_value_coins%"

  add-coins:
    slot: 11
    item:
      material: GOLD_INGOT
      name: "<green><bold>+100 Coins"
    actions:
      - type: data
        action: ADD
        key: "coins"
        value: "100"
      - type: message
        messages:
          - "<green>+100 coins!"
      - type: refresh

  spend-coins:
    slot: 15
    item:
      material: DIAMOND
      name: "<aqua><bold>Buy Diamond"
      lore:
        - "<gray>Cost: <yellow>50 coins"
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_coins%"
            action: SUPERIOR_OR_EQUAL
            value: 50
            deny:
              - type: message
                messages:
                  - "<red>You need 50 coins!"
        success:
          - type: data
            action: SUBTRACT
            key: "coins"
            value: "50"
          - type: console-command
            commands:
              - "give %player% diamond 1"
          - type: refresh
```

Ajoutez `coins: 0` à `default_values.yml` pour que la condition lise `0` pour les nouveaux joueurs.

### Interrupteur

```yaml
items:
  toggle-notifications:
    type: SWITCH
    slot: 13
    key: "%zmenu_player_value_notifications%"
    item:
      material: LIME_DYE
      name: "<green><bold>Notifications: ON"
      lore:
        - "<gray>Click to turn off"
    actions:
      - type: data
        action: SET
        key: "notifications"
        value: "false"
      - type: refresh
    buttons:
      "false":
        slot: 13
        item:
          material: GRAY_DYE
          name: "<gray><bold>Notifications: OFF"
          lore:
            - "<gray>Click to turn on"
        actions:
          - type: data
            action: SET
            key: "notifications"
            value: "true"
          - type: refresh
```

L'item principal est affiché quand aucun sous-bouton ne correspond (ici : pas encore de valeur, ou `true`). Voir [Switch](./buttons/types/switch).

### Récompense quotidienne

L'expiration `seconds` fait office de temps de recharge :

```yaml
items:
  daily-reward:
    slot: 22
    item:
      material: CHEST
      name: "<yellow><bold>Daily Reward"
      lore:
        - "<gray>Claim your daily reward!"
        - "<gray>Streak: <white>%zmenu_player_value_daily_streak%"
    click-requirement:
      claim:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_key_exist_daily_claimed%"
            action: EQUALS_STRING
            value: "false"
            deny:
              - type: message
                messages:
                  - "<red>Come back in %zmenu_player_expire_format_daily_claimed%!"
        success:
          - type: data
            action: SET
            key: "daily_claimed"
            value: "true"
            seconds: 86400
          - type: data
            action: ADD
            key: "daily_streak"
            value: "1"
          - type: console-command
            commands:
              - "give %player% diamond 5"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: refresh
```

### Événement réseau (variable globale)

```yaml
items:
  event:
    slot: 4
    item:
      material: NETHER_STAR
      name: "<light_purple>Event running: %zmenu_global_key_exist_event_started%"
    actions:
      - type: data
        action: SET
        scope: global
        key: "event_started"
        value: "true"
        seconds: 3600
      - type: refresh
```

Tous les serveurs qui partagent la base de données voient la nouvelle valeur.

## Bonnes pratiques

1. **Utilisez des clés explicites** : `daily_reward_claimed`, pas `drc`.
2. **Définissez des valeurs par défaut** dans `default_values.yml` pour les clés numériques.
3. **Utilisez `seconds`** pour les temps de recharge plutôt que de comparer des timestamps.
4. **Faites le ménage** dans les clés inutilisées avec `/zm players removeall <key>`.
5. **Sauvegardez votre base de données**, surtout avant `/zm storage migrate`.

## Prochaines étapes

- Créer des [boutons Switch](./buttons/types/switch) avec des variables
- Configurer des [commandes personnalisées](./custom-commands)
- Configurer le [stockage](./storage) et le [config.yml](./config-yml)
