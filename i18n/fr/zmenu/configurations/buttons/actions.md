---
title: Actions
description: Référence complète de tous les types d'actions de zMenu
---


# Actions

Les actions sont ce que fait zMenu quand un joueur interagit avec un bouton : envoyer un message, exécuter une commande, ouvrir un autre menu, donner un item... Les mêmes actions servent partout : `actions` des boutons, blocs `success` et `deny` des [exigences](../requirements), `open-actions` et `close-actions` des menus et des dialogues, [commandes personnalisées](../custom-commands) et [patterns](../patterns).

## Utilisation de base

```yaml
items:
  my-button:
    slot: 0
    item:
      material: DIAMOND
    actions:
      - type: message
        messages:
          - "<green>Bonjour, %player% !"
      - type: sound
        sound: UI_BUTTON_CLICK
```

### Écrire le type

Le `type` ignore la casse, et `-`, `_` et les espaces sont équivalents : `console-command`, `console_command`, `Console Command` et `CONSOLE_COMMAND` sont un seul et même type. Les alias listés sur cette page sont donc uniquement des mots différents, pas des orthographes différentes.

Un `type` inconnu est ignoré, avec une erreur dans la console qui nomme le fichier.

### Format du texte

Tous les textes des actions (messages, titres, barres d'action, livres, toasts) s'écrivent en [MiniMessage](https://docs.advntr.dev/minimessage/format.html) : `<green>`, `<bold>`, `<gradient:gold:yellow>`, `<newline>`... Les anciens codes couleur `&` sont toujours lus, vos fichiers existants continuent donc de fonctionner, mais MiniMessage est recommandé.

Le texte est compilé une seule fois au chargement du fichier, puis rendu pour chaque joueur avec les valeurs du menu et les placeholders de PlaceholderAPI.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
L'ancien formateur est supprimé : zMenu formate toujours le texte avec MiniMessage. Un message contenant `\n` est envoyé comme **un seul** message avec un saut de ligne, et non plus comme plusieurs messages.
</CalloutDescription>

</CalloutContainer>

## Options communes

Toutes les actions acceptent ces clés optionnelles :

| Option                | Type    | Défaut  | Description                                                                  |
|-----------------------|---------|---------|------------------------------------------------------------------------------|
| `delay`               | Entier  | `0`     | Délai en ticks avant l'exécution de l'action (20 ticks = 1 seconde)          |
| `chance`              | Nombre  | `100`   | Chance, de `0` à `100`, que l'action s'exécute. Les décimales sont acceptées (`12.5`) |
| `deny-chance-actions` | Liste   | -       | Actions exécutées à la place quand le tirage échoue                          |
| `debug`               | Booléen | `false` | Affiche des lignes de debug dans la console pendant l'action (utilisé par `take-item`) |

### delay

```yaml
actions:
  - type: refresh
    delay: 10 # Attendre 10 ticks avant de rafraîchir
```

Une action retardée qui écrirait dans un menu que le joueur a déjà fermé ne fait rien.

Un `withdraw` ou un `take_item` retardé retient les actions écrites après lui : elles s'exécutent une fois qu'il s'est exécuté, et seulement s'il a réussi. Chacune garde son propre délai, compté depuis le début de la liste. Si le joueur est parti entre-temps, le reste de la liste ne s'exécute pas.

```yaml
actions:
  - type: withdraw
    amount: 50
    delay: 20
  - type: console-command # S'exécute après 20 ticks, seulement si l'argent a été retiré
    commands:
      - "give %player% diamond 1"
```

### chance et deny-chance-actions

```yaml
actions:
  - type: console-command
    commands:
      - "give %player% diamond 1"
    chance: 50 # 50 % de chance de s'exécuter
    deny-chance-actions: # Exécutées si le tirage échoue
      - type: message
        messages:
          - "<red>Pas de chance cette fois !"
```

Une `chance` inférieure à `0` ou supérieure à `100` est lue comme `100`.

## Actions de message

### message

Envoie un ou plusieurs messages dans le chat du joueur.

<Tabs items={["message","messages (Alias)"]}>
<Tab value="message">

```yaml
- type: message
  messages:
    - "<green>Ligne 1"
    - "<aqua>Ligne 2"
```

</Tab>
<Tab value="messages (Alias)">

```yaml
- type: messages
  message: "<green>Une seule ligne"
```

</Tab>
</Tabs>

| Option        | Type             | Défaut | Description                                                                |
|---------------|------------------|--------|----------------------------------------------------------------------------|
| `messages`    | Liste ou texte   | -      | Les lignes à envoyer                                                       |
| `message`     | Texte            | -      | Une seule ligne (utilisée à la place de `messages` si présente)            |
| `minimessage` | Booléen          | `true` | Mettez `false` pour envoyer le texte avec les couleurs legacy uniquement. Alias : `mini-message` |

Alias : `message`, `messages`.

---

### message-to

Envoie un message à un autre joueur, choisi par son nom.

```yaml
- type: message-to
  target-player: "%zmenu_argument_target%"
  messages:
    - "<green>%player% vous dit bonjour !"
```

| Option          | Type           | Défaut | Description                                        |
|-----------------|----------------|--------|----------------------------------------------------|
| `target-player` | Texte          | -      | Nom du joueur qui reçoit le message (placeholders acceptés) |
| `messages`      | Liste ou texte | -      | Les lignes à envoyer (`message` pour une seule)    |
| `minimessage`   | Booléen        | `true` | Comme pour `message`. Alias : `mini-message`       |

Alias : `message-to`, `messages-to`.

---

### broadcast

Envoie un message à tous les joueurs connectés. Les placeholders sont résolus **à nouveau pour chaque destinataire**, et une liste `requirements` peut filtrer qui le reçoit.

```yaml
- type: broadcast
  messages:
    - "<gold>[Annonce] <white>%sender% a acheté un objet spécial !"
  requirements:
    - type: permission
      permission: "server.announcements"
```

| Option         | Type    | Défaut | Description                                                               |
|----------------|---------|--------|---------------------------------------------------------------------------|
| `messages`     | Liste   | -      | Les lignes à envoyer (obligatoirement une liste YAML)                     |
| `minimessage`  | Booléen | `true` | Comme pour `message`. Alias : `mini-message`                              |
| `requirements` | Liste   | -      | [Exigences](../requirements#types-dexigences) qu'un destinataire doit remplir pour recevoir le message |

`%sender%` est le nom du joueur qui a lancé l'action, `%receiver%` celui de chaque destinataire.

---

### broadcast_message

Envoie des lignes de chat à tous les joueurs connectés. Les placeholders sont résolus **une seule fois**, pour le joueur qui a lancé l'action, et le même texte part à tout le monde (seul `%receiver%` change).

<Tabs items={["broadcast_message","broadcast message (Alias)"]}>
<Tab value="broadcast_message">

```yaml
- type: broadcast_message
  messages:
    - "<gold>[Boutique] <white>%sender% <gray>vient d'acheter un grade !"
```

</Tab>
<Tab value="broadcast message (Alias)">

```yaml
- type: "broadcast message"
  messages:
    - "<gold>[Boutique] <white>%sender% <gray>vient d'acheter un grade !"
```

</Tab>
</Tabs>

| Option        | Type    | Requis | Description                                                    |
|---------------|---------|--------|----------------------------------------------------------------|
| `messages`    | Liste   | Oui    | Les lignes envoyées à tous les joueurs. Obligatoirement une liste YAML. |
| `minimessage` | Booléen | Non    | Défaut `true`. Alias : `mini-message`.                         |

<CalloutContainer type="info">

<CalloutTitle>Différence avec `broadcast`</CalloutTitle>

<CalloutDescription>
Utilisez [`broadcast`](#broadcast) quand le texte doit varier selon le destinataire ou être filtré par des exigences, et `broadcast_message` pour une simple annonce sur le joueur qui a cliqué. Aucun des deux n'accepte la clé `message` seule.
</CalloutDescription>

</CalloutContainer>

---

### actionbar

Affiche un message dans la barre d'action.

<Tabs items={["action","actionbar (Alias)"]}>
<Tab value="action">

```yaml
- type: action
  message: "<green>Bienvenue dans la boutique !"
```

</Tab>
<Tab value="actionbar (Alias)">

```yaml
- type: actionbar
  message: "<green>Bienvenue dans la boutique !"
```

</Tab>
</Tabs>

| Option        | Type    | Défaut | Description              |
|---------------|---------|--------|--------------------------|
| `message`     | Texte   | -      | Le texte à afficher      |
| `minimessage` | Booléen | `true` | Comme pour `message`     |

Alias : `action`, `actionbar`.

---

### title

Affiche un titre et un sous-titre au joueur.

```yaml
- type: title
  title: "<gold><bold>Bienvenue !"
  subtitle: "<gray>Bon séjour parmi nous"
  start: 1000    # Apparition, en millisecondes
  duration: 3000 # Temps à l'écran, en millisecondes
  end: 1000      # Disparition, en millisecondes
```

| Option     | Type   | Défaut | Description                     |
|------------|--------|--------|---------------------------------|
| `title`    | Texte  | -      | La ligne du titre               |
| `subtitle` | Texte  | -      | La ligne du sous-titre          |
| `start`    | Nombre | `0`    | Durée d'apparition, en millisecondes |
| `duration` | Nombre | `0`    | Temps à l'écran, en millisecondes    |
| `end`      | Nombre | `0`    | Durée de disparition, en millisecondes |

---

### broadcast_title

Affiche un titre et un sous-titre à tous les joueurs connectés. Mêmes options que [`title`](#title). Les placeholders sont résolus une seule fois, pour le joueur qui a lancé l'action.

<Tabs items={["broadcast_title","broadcast title (Alias)"]}>
<Tab value="broadcast_title">

```yaml
- type: broadcast_title
  title: "<gold><bold>ÉVÉNEMENT"
  subtitle: "<gray>Lancé par <white>%player%"
  start: 20
  duration: 60
  end: 20
```

</Tab>
<Tab value="broadcast title (Alias)">

```yaml
- type: "broadcast title"
  title: "<gold><bold>ÉVÉNEMENT"
  subtitle: "<gray>Lancé par <white>%player%"
  start: 20
  duration: 60
  end: 20
```

</Tab>
</Tabs>

<CalloutContainer type="warning">

<CalloutTitle>Écrivez toujours les deux lignes et les trois durées</CalloutTitle>

<CalloutDescription>
Pour `title` et `broadcast_title`, écrivez `title` et `subtitle`. Les trois durées valent `0` par défaut, ce qui fait apparaître et disparaître le titre immédiatement sur la plupart des clients : indiquez-les explicitement.
</CalloutDescription>

</CalloutContainer>

---

### change-title

Change le titre de l'inventaire ouvert.

<CalloutContainer type="warning">

<CalloutTitle>Nécessite PacketEvents</CalloutTitle>

<CalloutDescription>
Cette action n'est enregistrée que si [PacketEvents](https://github.com/retrooper/packetevents) est installé. Sans lui, le type est inconnu.
</CalloutDescription>

</CalloutContainer>

```yaml
- type: change-title
  inventory-name: "<dark_gray>Mon nouveau titre"
```

| Option           | Type  | Défaut | Description                 |
|------------------|-------|--------|-----------------------------|
| `inventory-name` | Texte | `menu` | Le nouveau titre            |

Alias : `change-title`, `change-title-name`.

---

### toast

Affiche une notification toast (popup de progrès).

```yaml
- type: toast
  material: DIAMOND
  message: "<green>Succès débloqué !"
  toast-type: CHALLENGE
  model-id: "0"
  glowing: false
```

| Option       | Type    | Défaut            | Description                                     |
|--------------|---------|-------------------|-------------------------------------------------|
| `material`   | Texte   | `PAPER`           | Matériau de l'icône                             |
| `message`    | Texte   | `Default message` | Le texte du toast                               |
| `toast-type` | Texte   | `CHALLENGE`       | Style du cadre : `TASK`, `GOAL` ou `CHALLENGE`  |
| `model-id`   | Texte   | `0`               | Custom model data de l'icône                    |
| `glowing`    | Booléen | `false`           | Fait briller l'icône                            |

Alias : `toast`, `send toast`. Les toasts peuvent être désactivés avec `enable-toast: false` dans `config.yml`, ou dans la section `settings` d'un menu.

## Actions de son

### sound

Joue un son au joueur.

```yaml
- type: sound
  sound: ENTITY_EXPERIENCE_ORB_PICKUP
  pitch: 1.0
  volume: 1.0
  sound-category: MASTER
```

| Option           | Type   | Défaut   | Description                                                   |
|------------------|--------|----------|---------------------------------------------------------------|
| `sound`          | Texte  | -        | Un son Minecraft, ou un son personnalisé d'un pack de ressources |
| `pitch`          | Nombre | `1.0`    | Hauteur, de `0.5` à `2.0`                                     |
| `volume`         | Nombre | `1.0`    | Volume (distance à laquelle le son est entendu)               |
| `sound-category` | Texte  | `MASTER` | Catégorie du son. Alias : `category`                          |

**Sons courants :** `UI_BUTTON_CLICK`, `ENTITY_EXPERIENCE_ORB_PICKUP`, `ENTITY_PLAYER_LEVELUP`, `ENTITY_VILLAGER_YES`, `ENTITY_VILLAGER_NO`, `BLOCK_NOTE_BLOCK_PLING`, `BLOCK_CHEST_OPEN`, `BLOCK_CHEST_CLOSE`.

<CalloutContainer type="info">

<CalloutTitle>Liste des sons</CalloutTitle>

<CalloutDescription>
La liste complète des sons est dans la [JavaDoc Sound de Paper](https://jd.papermc.io/paper/1.21.4/org/bukkit/Sound.html).
</CalloutDescription>

</CalloutContainer>

---

### broadcast_sound

Joue un son à tous les joueurs connectés. Mêmes options que [`sound`](#sound).

```yaml
- type: broadcast_sound
  sound: ENTITY_ENDER_DRAGON_DEATH
  pitch: 1.0
  volume: 1.0
```

Alias : `broadcast_sound`, `broadcast sound`.

## Actions de commande

<CalloutContainer type="info">

<CalloutTitle>Valeurs tapées dans les commandes</CalloutTitle>

<CalloutDescription>
Dans `console-command`, `player-command`, `player-command-as-op` et `chat`, les sauts de ligne d'une valeur tapée par un joueur (un champ multiligne de dialogue) deviennent des espaces : un joueur ne peut donc pas ajouter ses propres commandes. Les valeurs avec `enable-placeholders` et les valeurs de canvas (`%canvas_…%`) ne sont pas couvertes : vérifiez-les d'abord avec une [exigence `regex`](../requirements#regex).
</CalloutDescription>

</CalloutContainer>

### player-command

Exécute des commandes en tant que joueur.

```yaml
- type: player-command
  commands:
    - "spawn"
    - "kit starter"
  command-in-chat: false
```

| Option            | Type    | Défaut  | Description                                                          |
|-------------------|---------|---------|----------------------------------------------------------------------|
| `commands`        | Liste   | -       | Les commandes, sans `/`                                              |
| `command-in-chat` | Booléen | `false` | Envoie la commande par le chat au lieu de l'exécuter directement. Alias : `commandInChat` |

Alias : `player-command`, `player-commands`, `player command`, `player commands`.

---

### player-command-as-op

Exécute des commandes en tant que joueur, avec des permissions élevées temporaires.

```yaml
- type: player-command-as-op
  commands:
    - "gamemode creative"
```

| Option     | Type  | Description                  |
|------------|-------|------------------------------|
| `commands` | Liste | Les commandes à exécuter     |

Alias : `player-command-as-op`, `player-commands-as-op`, `player command as op`, `player commands as op`.

<CalloutContainer type="warning">

<CalloutTitle>Désactivée par défaut</CalloutTitle>

<CalloutDescription>
Cette action n'existe que si `enable-player-commands-as-op-action: true` est défini dans `config.yml` (redémarrage nécessaire). `op-grant-method` choisit comment les permissions sont données : `ATTACHMENT` (permission `*`, par défaut), `SET_OP` ou `BOTH`. À utiliser avec prudence.
</CalloutDescription>

</CalloutContainer>

---

### console-command

Exécute des commandes depuis la console.

```yaml
- type: console-command
  commands:
    - "give %player% diamond 64"
    - "eco give %player% 1000"
```

| Option            | Type    | Défaut  | Description                                                                 |
|-------------------|---------|---------|-----------------------------------------------------------------------------|
| `commands`        | Liste   | -       | Les commandes à exécuter                                                    |
| `stop-on-failure` | Booléen | `false` | Arrête les commandes restantes dès que l'une signale un échec. Alias : `stop_on_failure` |

Alias : `console-command`, `console-commands`, `console command`, `console commands`, `command`, `commands`.

**Arrêter une chaîne qui a échoué**

Avec `stop-on-failure: true`, la première commande qui signale un échec arrête les suivantes : une chaîne comme « retirer l'argent » puis « donner le grade » ne donne plus le grade si le paiement a échoué.

```yaml
- type: console-command
  stop-on-failure: true
  commands:
    - "eco take %player% 1000"
    - "lp user %player% parent add vip"
```

<CalloutContainer type="warning">

<CalloutTitle>Pourquoi c'est désactivé par défaut</CalloutTitle>

<CalloutDescription>
Le serveur signale un échec aussi bien pour une commande qui n'existe pas **que** pour une commande qui a seulement affiché son usage. Activer cette option à l'aveugle peut arrêter une chaîne qui fonctionnait : testez chaque chaîne avant de l'activer.
</CalloutDescription>

</CalloutContainer>

---

### chat

Fait envoyer des messages dans le chat par le joueur.

```yaml
- type: chat
  messages:
    - "Bonjour à tous !"
```

| Option     | Type  | Description                          |
|------------|-------|--------------------------------------|
| `messages` | Liste | Les messages envoyés par le joueur   |

---

### random-player-command

<CalloutContainer type="info">

<CalloutTitle>zMenu+</CalloutTitle>

<CalloutDescription>
Cette action nécessite [zMenu+](../../zmenu-plus).
</CalloutDescription>

</CalloutContainer>

Exécute une sélection aléatoire de commandes en tant que joueur. Les commandes sont tirées **sans remise** (pas de doublon dans une même exécution).

```yaml
- type: random_player_command
  commands:
    - "say J'ai eu l'option 1 !"
    - "say J'ai eu l'option 2 !"
    - "say J'ai eu l'option 3 !"
  amount: 1
  command-in-chat: false
```

| Option            | Type    | Défaut  | Description                                  |
|-------------------|---------|---------|----------------------------------------------|
| `commands`        | Liste   | Requis  | Les commandes parmi lesquelles tirer         |
| `amount`          | Entier  | `1`     | Nombre de commandes à exécuter               |
| `command-in-chat` | Booléen | `false` | Envoie les commandes par le chat             |

Alias : `random_player_command`, `random_player_commands`.

---

### random-console-command

<CalloutContainer type="info">

<CalloutTitle>zMenu+</CalloutTitle>

<CalloutDescription>
Cette action nécessite [zMenu+](../../zmenu-plus).
</CalloutDescription>

</CalloutContainer>

Exécute une sélection aléatoire de commandes console, tirées **sans remise**.

```yaml
- type: random_console_command
  commands:
    - "give %player% diamond 1"
    - "give %player% emerald 1"
    - "give %player% gold_ingot 1"
  amount: 2
```

| Option     | Type   | Défaut | Description                              |
|------------|--------|--------|------------------------------------------|
| `commands` | Liste  | Requis | Les commandes console parmi lesquelles tirer |
| `amount`   | Entier | `1`    | Nombre de commandes à exécuter           |

Alias : `random_console_command`, `random_console_commands`, `random-command`, `random-commands`.

## Actions d'inventaire

### inventory

Ouvre un inventaire zMenu.

```yaml
- type: inventory
  inventory: "shop"
  page: 1
  arguments:
    - "weapons"
  data:
    target: "%player_name%"
```

| Option      | Type   | Défaut | Description                                                                  |
|-------------|--------|--------|------------------------------------------------------------------------------|
| `inventory` | Texte  | -      | Nom de l'inventaire (avec `enable-inventory-paths`, son chemin comme `admin/shop`) |
| `plugin`    | Texte  | -      | Plugin propriétaire de l'inventaire, quand ce n'est pas zMenu                |
| `page`      | Entier | `1`    | Page à ouvrir (placeholders acceptés)                                        |
| `arguments` | Liste  | -      | Arguments donnés au joueur, lus avec `%zmenu_argument_<name>%`               |
| `data`      | Map    | -      | Valeurs pour cette ouverture uniquement, lues dans le menu ouvert avec `%open_<key>%` |

Alias : `inventory`, `inv`.

#### Valeurs pour une ouverture (`data`)

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les actions `inventory` et `dialog` acceptent une section `data`. Chaque clé est lue dans le menu ouvert avec `%open_<key>%` : dans son titre, ses items et ses actions (et dans un dialogue, son canvas, ses corps, ses champs et ses boutons).
</CalloutDescription>

</CalloutContainer>

```yaml
# Dans le menu de la liste des joueurs
- type: inventory
  inventory: "player-profile"
  data:
    target: "%player_name%"
    home: "spawn"

# Dans player-profile.yml
name: "<dark_gray>Profil de %open_target%"
```

- Les valeurs sont rendues quand l'action s'exécute (les placeholders y fonctionnent), puis affichées **telles quelles** : elles ne sont jamais lues comme des couleurs, des balises MiniMessage ou des placeholders, un nom de joueur ou de home y est donc sans danger.
- Elles sont conservées entre les pages, les rafraîchissements et les clics de canvas. `back` et `home` redonnent à un menu les valeurs avec lesquelles il a été ouvert.
- `%zmenu_open_<key>%` les lit pour le menu ouvert par le joueur, depuis n'importe où ailleurs (un scoreboard, un autre plugin).
- Contrairement à `arguments`, conservés pour le joueur dans tous les menus, `data` n'appartient qu'à cette ouverture.

---

### close

Ferme l'inventaire actuel.

```yaml
- type: close
```

Dans un dialogue ou un formulaire Bedrock, `close` le ferme.

---

### back

Rouvre l'inventaire précédent.

```yaml
- type: back
```

Depuis un dialogue ou un formulaire Bedrock ouvert depuis un menu, `back` revient à ce menu.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`close`, `back` et `inventory` fonctionnent désormais dans les dialogues et les formulaires Bedrock. `refresh`, `refresh_slot` et `set_item` n'y font rien au lieu d'échouer.
</CalloutDescription>

</CalloutContainer>

---

### refresh

Reconstruit le bouton qui a lancé l'action. Il n'arrête pas le rafraîchissement automatique du bouton (`update`).

```yaml
- type: refresh
```

---

### refresh-inventory

Reconstruit tous les boutons de l'inventaire.

```yaml
- type: refresh-inventory
```

Alias : `refresh-inventory`, `refresh inventory`, `ri`.

---

### refresh_slot

Reconstruit uniquement les slots indiqués.

```yaml
- type: refresh_slot
  slots: [13, 14, 15]
  in-player-inventory: false
```

| Option                | Type    | Défaut  | Description                                                   |
|-----------------------|---------|---------|---------------------------------------------------------------|
| `slots`               | Liste   | -       | Les slots à reconstruire                                      |
| `in-player-inventory` | Booléen | `false` | Reconstruit des slots de l'inventaire du joueur au lieu du menu |

Alias : `refresh_slot`, `refresh-slot`.

---

### reset-pagination

Remet à zéro la page d'un ou plusieurs contextes de pagination du joueur, ou de tous.

```yaml
# Réinitialiser des contextes précis
- type: reset-pagination
  reset-type: context
  context-id: "my_list"
  # context-ids: ["list1", "list2"]

# Réinitialiser tous les contextes du joueur
- type: reset-pagination
  reset-type: all
```

| Option        | Type  | Défaut    | Description                                                    |
|---------------|-------|-----------|----------------------------------------------------------------|
| `reset-type`  | Texte | `context` | `context` (les identifiants ci-dessous) ou `all` (tous)        |
| `context-id`  | Texte | -         | Un identifiant de contexte                                     |
| `context-ids` | Liste | -         | Plusieurs identifiants de contexte (prioritaire sur `context-id`) |

Avec `reset-type: context` et aucun identifiant, l'action n'est pas chargée.

<CalloutContainer type="warning">

<CalloutDescription>
Le mode s'écrit `reset-type`, pas `type` : `type` est déjà le type de l'action.
</CalloutDescription>

</CalloutContainer>

## Actions joueur

### teleport

Téléporte le joueur.

```yaml
- type: teleport
  world: "world"
  x: 0
  y: 100
  z: 0
  yaw: 0
  pitch: 0
```

| Option  | Type   | Défaut  | Description           |
|---------|--------|---------|-----------------------|
| `world` | Texte  | `world` | Nom du monde          |
| `x`, `y`, `z` | Nombre | `0.0` | Coordonnées     |
| `yaw`   | Nombre | `0.0`   | Rotation horizontale  |
| `pitch` | Nombre | `0.0`   | Rotation verticale    |

Alias : `teleport`, `tp`.

---

### connect

Envoie le joueur sur un autre serveur de votre réseau BungeeCord ou Velocity.

```yaml
- type: connect
  server: "lobby"
```

| Option   | Type  | Défaut | Description         |
|----------|-------|--------|---------------------|
| `server` | Texte | `hub`  | Nom du serveur      |

## Actions de données

### data

Modifie une valeur enregistrée : une valeur de joueur, une variable de serveur ou une variable globale. Voir [Données joueur](../player-data).

```yaml
- type: data
  action: ADD
  key: "coins"
  value: 2.5
  scope: player
```

| Option    | Type    | Défaut   | Description                                                                 |
|-----------|---------|----------|-----------------------------------------------------------------------------|
| `action`  | Texte   | `SET`    | `SET`, `ADD`, `SUBTRACT`, `REMOVE` ou `TOGGLE`                                     |
| `key`     | Texte   | -        | La clé de la valeur                                                         |
| `value`   | Tout    | -        | La valeur (placeholders acceptés). Inutile pour `REMOVE` et `TOGGLE`                    |
| `math`    | Booléen | `false`  | Lit `value` comme une expression mathématique                               |
| `seconds` | Nombre  | `0`      | La valeur expire après ce nombre de secondes. `0` ou négatif : jamais (placeholders acceptés) |
| `scope`   | Texte   | `player` | `player`, `server` ou `global`                                              |

| `action`   | Description                                   |
|------------|-----------------------------------------------|
| `SET`      | Définit la valeur                             |
| `ADD`      | Ajoute à la valeur actuelle                   |
| `SUBTRACT` | Soustrait de la valeur actuelle               |
| `REMOVE`   | Supprime la clé                               |
| `TOGGLE`   | Change `true` en `false`, et `false` ou une valeur absente en `true` |

#### Portées

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`scope` enregistre la valeur pour le joueur (par défaut), pour ce serveur, ou pour tous les serveurs qui utilisent la même base de données.
</CalloutDescription>

</CalloutContainer>

| `scope`  | Enregistrée pour                                                      | Placeholder                    |
|----------|-----------------------------------------------------------------------|--------------------------------|
| `player` | Le joueur qui a lancé l'action                                        | `%zmenu_player_value_<key>%`   |
| `server` | Ce serveur (nommé par `server-id` dans `config.yml`)                  | `%zmenu_server_value_<key>%`   |
| `global` | Tous les serveurs qui utilisent la même base de données               | `%zmenu_global_value_<key>%`   |

Les variables de serveur et globales se gèrent aussi avec `/zm variables`.

```yaml
- type: data
  scope: global
  action: ADD
  key: "event_kills"
  value: 1
```

#### Nombres et décimales

Les nombres sont enregistrés comme des nombres : `ADD` et `SUBTRACT` acceptent les décimales (`2.5`), et le résultat de `math` garde ses décimales. Ajouter à une valeur qui n'est pas un nombre la remplace par le montant. Un `seconds` supérieur à 100 ans est ramené à 100 ans.

```yaml
- type: data
  action: ADD
  key: "total"
  value: "%zmenu_player_value_base%*1.5"
  math: true
```

**Basculer entre `true` et `false` :**

```yaml
- type: data
  action: TOGGLE
  key: "fly_enabled"
```

`TOGGLE` laisse toute autre valeur telle quelle, avec une erreur dans la console. Sans `seconds`, la valeur garde son expiration. Lisez-la avec l'[exigence `data`](../requirements#data).

**Valeur temporaire (expire après 24 heures) :**

```yaml
- type: data
  action: SET
  key: "cooldown"
  value: 1
  seconds: 86400
```

## Actions d'économie

### deposit

Ajoute de l'argent au solde du joueur.

```yaml
- type: deposit
  currency: VAULT
  amount: 50
  reason: "Achat"
```

| Option     | Type   | Défaut      | Description                                                                  |
|------------|--------|-------------|------------------------------------------------------------------------------|
| `amount`   | Nombre | -           | Le montant (placeholders acceptés)                                           |
| `currency` | Texte  | `VAULT`     | Le plugin d'économie ([liste des monnaies](../../../currenciesapi/currencies)) |
| `economy`  | Texte  | -           | Le nom de la monnaie, pour les plugins qui en ont plusieurs                  |
| `reason`   | Texte  | `no reason` | Raison transmise au plugin d'économie                                        |

Alias : `deposit`, `money add`.

---

### withdraw

Retire de l'argent du solde du joueur. Mêmes options que [`deposit`](#deposit).

```yaml
- type: withdraw
  currency: VAULT
  amount: 50
  reason: "Achat"
```

Alias : `withdraw`, `money remove`.

## Action livre

### book

Ouvre un livre écrit.

```yaml
- type: book
  author: "Serveur"
  title: "<gold>Livre de bienvenue"
  lines:
    1:
      - "<gold>Bienvenue !"
      - "<gray>Ceci est la page 1"
    2:
      - "<gold>Page 2"
      - "<gray>Encore du contenu."
```

| Option   | Type  | Description                                              |
|----------|-------|----------------------------------------------------------|
| `title`  | Texte | Titre du livre                                           |
| `author` | Texte | Auteur du livre                                          |
| `lines`  | Map   | Une entrée par page, chacune avec une liste de lignes    |

Le livre lit aussi les valeurs du menu (`%page%`...).

## Action dialogue

### dialog

Ouvre un dialogue. Voir [Dialogues](../dialogues).

<CalloutContainer type="warning">

<CalloutTitle>Prérequis</CalloutTitle>

<CalloutDescription>
Les dialogues nécessitent **Paper 1.21.7+**. Sur les serveurs plus anciens, le type `dialog` n'existe pas.
</CalloutDescription>

</CalloutContainer>

```yaml
- type: dialog
  dialog: "purchase-confirm"
  arguments:
    - "diamond_sword"
  data:
    price: "500"
```

| Option      | Type  | Description                                                              |
|-------------|-------|--------------------------------------------------------------------------|
| `dialog`    | Texte | Nom du fichier du dialogue (sans `.yml`)                                 |
| `plugin`    | Texte | Plugin propriétaire du dialogue, quand ce n'est pas zMenu                |
| `arguments` | Liste | Arguments donnés au joueur                                               |
| `data`      | Map   | Valeurs pour cette ouverture uniquement, lues avec `%open_<key>%` ([voir plus haut](#valeurs-pour-une-ouverture-data)) |

Les canvas de dialogue ont aussi leurs propres actions `canvas-set`, `canvas-toggle`, `canvas-cycle`, `canvas-add`, `canvas-remove` et `canvas-refresh`, décrites dans [Dialogues](../dialogues).

## Action Bedrock

### bedrock

Ouvre un formulaire Bedrock pour les joueurs connectés via Geyser/Floodgate. Voir [Formulaires Bedrock](../bedrock).

<CalloutContainer type="warning">

<CalloutTitle>Prérequis</CalloutTitle>

<CalloutDescription>
Les formulaires Bedrock nécessitent **Geyser** ou **Floodgate**. Sans eux, le type `bedrock` n'existe pas.
</CalloutDescription>

</CalloutContainer>

```yaml
- type: bedrock
  bedrock: "feedback-form"
  arguments:
    - "arg1"
```

| Option      | Type  | Description                                          |
|-------------|-------|------------------------------------------------------|
| `bedrock`   | Texte | Nom du fichier du formulaire (sans `.yml`)           |
| `plugin`    | Texte | Plugin propriétaire du formulaire, quand ce n'est pas zMenu |
| `arguments` | Liste | Arguments donnés au joueur                           |

## Actions Discord

### discord

Envoie un message à un webhook Discord.

```yaml
- type: discord
  webhook: "https://discord.com/api/webhooks/..."
  message: "%player% a effectué un achat !"
  username: "Shop Bot"
  avatar: "https://example.com/avatar.png"
  embeds:
    - title: "Nouvel achat"
      description: "%player% a acheté un objet"
      color: "#00FF00"
      url: "https://example.com/purchase"
      footer:
        text: "Propulsé par zMenu"
        icon-url: "https://example.com/icon.png"
      thumbnail:
        url: "https://example.com/thumbnail.png"
      image:
        url: "https://example.com/image.png"
      author:
        name: "zMenu Bot"
        url: "https://example.com/bot"
        icon-url: "https://example.com/bot-icon.png"
      fields:
        - name: "Objet"
          value: "Épée en diamant"
          inline: true
```

| Option     | Type  | Requis | Description                        |
|------------|-------|--------|------------------------------------|
| `webhook`  | Texte | Oui    | L'URL du webhook                   |
| `message`  | Texte | Non    | Message texte simple               |
| `username` | Texte | Non    | Nom affiché du webhook             |
| `avatar`   | URL   | Non    | URL de l'avatar du webhook         |
| `embeds`   | Liste | Non    | Embeds Discord                     |

Alias : `discord`, `send discord`, `discord webhook`, `discordwebhook`. Sans `webhook`, l'action n'est pas chargée.

---

### discord_component

Envoie un message Discord construit avec le système de [composants](https://discord.com/developers/docs/components/reference).

```yaml
- type: discord_component
  webhook: "https://discord.com/api/webhooks/..."
  username: "Shop Bot"
  avatar-url: "https://example.com/avatar.png"
  component:
    - type: 10
      content: "%player% a acheté un objet"
```

| Option       | Type  | Requis | Description                                          |
|--------------|-------|--------|------------------------------------------------------|
| `webhook`    | Texte | Oui    | L'URL du webhook                                     |
| `component`  | Liste | Oui    | Les composants, écrits comme le JSON de Discord en YAML |
| `username`   | Texte | Non    | Nom affiché du webhook                               |
| `avatar-url` | URL   | Non    | URL de l'avatar du webhook. Alias : `avatar_url`     |

Alias : `discord_component`, `discord component`, `discord webhook component`, `discordwebhookcomponent`.

## Actions d'intégration

### permission-set

Donne ou retire une permission avec LuckPerms. Nécessite [LuckPerms](https://luckperms.net/).

```yaml
- type: permission-set
  permission: "server.vip"
  value: true
  expiration: 30
  time-unit: DAYS
```

| Option       | Type    | Défaut    | Description                                                    |
|--------------|---------|-----------|----------------------------------------------------------------|
| `permission` | Texte   | -         | Le nœud de permission                                          |
| `value`      | Booléen | `true`    | `true` pour donner, `false` pour retirer                       |
| `expiration` | Nombre  | `-1`      | Durée avant expiration ; `-1` = permanente                     |
| `time-unit`  | Texte   | `SECONDS` | Unité de `expiration` : `SECONDS`, `MINUTES`, `HOURS`, `DAYS`  |

Alias : `permission-set`, `permission set`, `set permission`, `set-permission`.

---

### shopkeeper

Ouvre une boutique du plugin Shopkeepers. Nécessite [Shopkeepers](https://www.spigotmc.org/resources/shopkeepers.80756/).

```yaml
- type: shopkeeper
  name: "shop_name"
```

| Option | Type  | Description              |
|--------|-------|--------------------------|
| `name` | Texte | Nom du shopkeeper        |

## Actions d'items

### set_item

Place un item dans un ou plusieurs slots, du menu ou de l'inventaire du joueur.

```yaml
- type: set_item
  slots: [13, 14]
  in-player-inventory: false
  dupe-protection: true
  item:
    material: DIAMOND
    name: "<aqua>Récompense"
```

| Option                | Type    | Défaut  | Description                                                   |
|-----------------------|---------|---------|---------------------------------------------------------------|
| `slot`                | Entier  | -       | Le slot (utilisez `slots` pour plusieurs)                     |
| `slots`               | Liste   | -       | Les slots                                                     |
| `in-player-inventory` | Booléen | `false` | Place l'item dans l'inventaire du joueur au lieu du menu      |
| `dupe-protection`     | Booléen | `true`  | Marque l'item comme item de menu (anti-dupe)                  |
| `item`                | Item    | -       | L'item ; il peut aussi être écrit directement dans l'action   |

Alias : `set_item`, `set-item`. Sans `slot` ni `slots`, l'action n'est pas chargée.

---

### take_item

Retire des items de l'inventaire du joueur.

```yaml
- type: take_item
  amount: "%zmenu_player_value_price%"
  verification: SIMILAR
  item:
    material: DIAMOND
```

| Option         | Type    | Défaut    | Description                                                                |
|----------------|---------|-----------|----------------------------------------------------------------------------|
| `amount`       | Nombre  | `1`       | Nombre d'items à retirer : un nombre ou un placeholder                     |
| `verification` | Texte   | `SIMILAR` | Comparaison des items : `SIMILAR`, `MATERIAL` ou `MODELID` (casse ignorée) |
| `use-cache`    | Booléen | `false`   | Utilise l'item en cache pour construire l'item à comparer                  |
| `item`         | Item    | -         | L'item à comparer ; il peut aussi être écrit directement dans l'action     |

| `verification` | Correspond à                                                    |
|----------------|-----------------------------------------------------------------|
| `SIMILAR`      | Le même item (matériau, nom, lore, meta), quelle que soit la quantité |
| `MATERIAL`     | Le même matériau uniquement                                     |
| `MODELID`      | Le même custom model data que le `model-id` de l'item           |

Alias : `take_item`, `take-item`.

<CalloutContainer type="warning">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`take_item` ne retire désormais **rien** si le joueur n'a pas la quantité complète, et arrête alors les actions écrites après elle dans la même liste (la récompense ne s'exécute pas). Avant, elle retirait ce que le joueur avait et la récompense s'exécutait quand même. Utilisez `debug: true` pour voir dans la console pourquoi elle a échoué.
</CalloutDescription>

</CalloutContainer>

```yaml
actions:
  - type: take_item
    amount: 10
    item:
      material: DIAMOND
  - type: console-command # S'exécute seulement si les 10 diamants ont été retirés
    commands:
      - "give %player% diamond_block 1"
```

---

### item_give

Donne un item au joueur. Si l'inventaire est plein, le reste tombe à ses pieds.

```yaml
- type: item_give
  item:
    material: DIAMOND
    name: "<aqua>Diamant gratuit"
    amount: 1
```

| Option | Type | Description          |
|--------|------|----------------------|
| `item` | Item | L'item à donner      |

Alias : `item_give`, `item-give`.

---

### open_item

Donne au joueur l'item qui ouvre un menu : son [`open-with-item`](../inventories/inventory#open-with-item). Si l'inventaire est plein, le reste tombe à ses pieds.

```yaml
- type: open_item
  menu: shop
  amount: 2
  uses: 1
```

| Option | Type | Défaut | Description |
|--------|------|--------|-------------|
| `menu` | String | - | L'inventaire, le dialogue ou le formulaire Bedrock. Si plusieurs ont le même nom, écrivez `dialog/<nom>` ou `bedrock/<nom>` |
| `amount` | Integer | quantité de l'item | Le nombre d'items à donner |
| `uses` | Integer | toutes | Les utilisations restantes de chaque item, au plus le `uses` de son fichier. Sans effet sur un item sans `uses` |

Chaque option accepte les placeholders. Rien n'est donné si `amount` ou `uses` est inférieur à 1.

Alias : `open_item`, `open-item`.

---

### item_edit

Remplace l'item d'un slot de l'inventaire du joueur.

```yaml
- type: item_edit
  slot: "player:5"
  item:
    material: DIAMOND_SWORD
    name: "<gold>Épée améliorée"
```

| Option | Type  | Description                           |
|--------|-------|---------------------------------------|
| `slot` | Texte | `<source>:<slot>` : `player:5` (un slot de l'inventaire du joueur), `armor:helmet`… Un nombre seul ne modifie rien |
| `item` | Item  | Le nouvel item                        |

Alias : `item_edit`, `item-edit`.

## Exemples complets

### Achat avec retour

```yaml
items:
  buy-item:
    slot: 13
    item:
      material: DIAMOND_SWORD
      name: "<gold><bold>Épée en diamant"
      lore:
        - "<gray>Prix : <green>500 $"
    click-requirement:
      purchase:
        requirements:
          - type: money
            amount: 500
            deny:
              - type: message
                messages:
                  - "<red>Il vous faut 500 $ !"
              - type: sound
                sound: ENTITY_VILLAGER_NO
        success:
          - type: withdraw
            amount: 500
          - type: console-command
            commands:
              - "give %player% diamond_sword 1"
          - type: message
            messages:
              - "<green>Achat réussi !"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: close
```

### Option à bascule avec des données

```yaml
items:
  toggle:
    slot: 22
    type: SWITCH
    placeholder: "%zmenu_player_value_setting%"
    buttons:
      "on":
        item:
          material: LIME_DYE
          name: "<green><bold>Option : ON"
        actions:
          - type: data
            action: SET
            key: "setting"
            value: "off"
          - type: sound
            sound: UI_BUTTON_CLICK
          - type: refresh
      "off":
        item:
          material: GRAY_DYE
          name: "<gray><bold>Option : OFF"
        actions:
          - type: data
            action: SET
            key: "setting"
            value: "on"
          - type: sound
            sound: UI_BUTTON_CLICK
          - type: refresh
```

### Bouton à actions multiples

```yaml
items:
  reward:
    slot: 13
    item:
      material: CHEST
      name: "<yellow><bold>Récompense quotidienne"
    actions:
      - type: console-command
        commands:
          - "give %player% diamond 5"
      - type: deposit
        amount: 1000
      - type: data
        action: SET
        key: "last_reward"
        value: "%zmenu_time_unix_timestamp%"
      - type: title
        title: "<gold><bold>Récompense récupérée !"
        subtitle: "<gray>5 diamants + 1000 $"
        start: 10
        duration: 60
        end: 10
      - type: sound
        sound: ENTITY_PLAYER_LEVELUP
      - type: broadcast
        messages:
          - "<gold>%sender% <gray>a récupéré sa récompense quotidienne !"
      - type: close
```

## Ordre des actions

Les actions s'exécutent dans l'ordre où elles sont écrites. Pour fermer l'inventaire avant une téléportation, mettez `close` en premier :

```yaml
actions:
  - type: close
  - type: teleport
    world: "world"
    x: 0
    y: 100
    z: 0
```

Une action qui échoue d'une manière qui doit arrêter la suite (comme `take_item` sans assez d'items, ou `withdraw` sans assez d'argent) arrête les actions suivantes de la même liste, même avec un [`delay`](#delay).

## Utiliser les actions dans les exigences

Les actions servent aussi dans les blocs `deny` et `success` des [exigences](../requirements) :

```yaml
click-requirement:
  vip-check:
    requirements:
      - type: permission
        permission: "server.vip"
        deny:
          - type: message
            messages:
              - "<red>Il vous faut le grade VIP !"
    success:
      - type: message
        messages:
          - "<green>Accès autorisé !"
```

## Tableau récapitulatif

| Action | Description |
|--------|-------------|
| `message` | Envoie un message au joueur |
| `message-to` | Envoie un message à un autre joueur |
| `broadcast` | Envoie un message à tous, résolu par destinataire et filtrable |
| `broadcast_message` | Envoie un message à tous, résolu une seule fois |
| `actionbar` | Affiche une barre d'action |
| `title` | Affiche un titre et un sous-titre |
| `broadcast_title` | Affiche un titre et un sous-titre à tous |
| `change-title` | Change le titre de l'inventaire (PacketEvents) |
| `toast` | Affiche un toast |
| `sound` | Joue un son |
| `broadcast_sound` | Joue un son à tous |
| `player-command` | Exécute des commandes en tant que joueur |
| `player-command-as-op` | Exécute des commandes en tant que joueur avec des permissions élevées (désactivée par défaut) |
| `console-command` | Exécute des commandes depuis la console |
| `chat` | Fait envoyer des messages par le joueur |
| `random_player_command` | Exécute des commandes aléatoires en tant que joueur (zMenu+) |
| `random_console_command` | Exécute des commandes console aléatoires (zMenu+) |
| `inventory` | Ouvre un inventaire |
| `close` | Ferme l'inventaire, le dialogue ou le formulaire |
| `back` | Rouvre l'inventaire précédent |
| `refresh` | Reconstruit le bouton actuel |
| `refresh-inventory` | Reconstruit tous les boutons |
| `refresh_slot` | Reconstruit certains slots |
| `reset-pagination` | Réinitialise des contextes de pagination |
| `teleport` | Téléporte le joueur |
| `connect` | Envoie le joueur sur un autre serveur |
| `data` | Modifie une valeur de joueur, de serveur ou globale |
| `deposit` | Ajoute de l'argent |
| `withdraw` | Retire de l'argent |
| `book` | Ouvre un livre écrit |
| `dialog` | Ouvre un dialogue (Paper 1.21.7+) |
| `bedrock` | Ouvre un formulaire Bedrock (Geyser/Floodgate) |
| `discord` | Envoie un message via un webhook Discord |
| `discord_component` | Envoie un message Discord à composants |
| `permission-set` | Donne ou retire une permission (LuckPerms) |
| `shopkeeper` | Ouvre une boutique Shopkeepers |
| `set_item` | Place un item dans des slots |
| `take_item` | Retire des items au joueur |
| `item_give` | Donne un item au joueur |
| `open_item` | Donne l'item qui ouvre un menu |
| `item_edit` | Remplace un item de l'inventaire du joueur |

## Étapes suivantes

- Découvrez les [Données joueur](../player-data) pour enregistrer des valeurs
- Consultez les [Exigences](../requirements) pour des actions conditionnelles
- Créez des [Patterns](../patterns) avec des actions par défaut
