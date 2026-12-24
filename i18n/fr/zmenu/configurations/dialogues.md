---
title: Dialogues
description: Créer des fenêtres de dialogue interactives avec des formulaires, des confirmations et des boutons multi-actions
---

# Dialogues

Les dialogues sont des fenêtres affichées par le client Minecraft. Les joueurs peuvent y lire du texte, remplir des formulaires (champs de texte, cases à cocher, listes, curseurs) et cliquer sur des boutons qui exécutent des actions zMenu. Ils sont une alternative moderne aux menus d'inventaire.

<CalloutContainer type="warning">

<CalloutTitle>Prérequis</CalloutTitle>

<CalloutDescription>
Les dialogues nécessitent **Paper 1.21.7+** et `enable-mini-message-format: true` dans `config.yml` (la valeur par défaut). Les joueurs doivent avoir un client **1.21.6+** : les clients plus anciens reçoivent le [`fallback-inventory`](#fallback-inventory) à la place.
</CalloutDescription>

</CalloutContainer>

## Emplacement des fichiers

Les dialogues sont stockés dans le dossier `plugins/zMenu/dialogs/`, sous-dossiers compris. Chaque fichier YAML est un dialogue. zMenu génère quelques exemples au premier démarrage (`default-dialog.yml`, `confirmation-dialog.yml`, `multi_action-dialog.yml`, `server_link-dialog.yml`, `dialog_list-dialog.yml`, `dynamic-dialog-example.yml`).

```
plugins/zMenu/dialogs/
├── welcome.yml
├── confirmation.yml
├── server-links.yml
└── feedback-form.yml
```

### Noms des dialogues

Un dialogue s'ouvre par son **nom de fichier** sans `.yml` (`welcome`), ou par son `name`. Un dialogue chargé par un autre plugin s'écrit `plugin:nom` (`MyPlugin:welcome`).

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Deux dialogues portant le même nom de fichier dans des sous-dossiers différents sont maintenant tous les deux chargés. Avec [`enable-inventory-paths`](./config-yml#enable-inventory-paths) activé, un nom sans plugin ne trouve qu'un dialogue de zMenu. Un fichier de dialogue illisible au rechargement garde sa version précédente au lieu de disparaître.
</CalloutDescription>

</CalloutContainer>

## Types de dialogues

zMenu prend en charge tous les types de dialogues vanilla :

| Type | Description |
|------|-------------|
| `notice` | Dialogue d'information avec un corps, des champs facultatifs et un bouton |
| `confirmation` | Dialogue de confirmation Oui/Non |
| `multi_action` | Plusieurs boutons d'action en grille |
| `server_links` | Les liens du serveur sous forme de boutons |
| `dialog_list` | Un hub qui liste d'autres dialogues, un bouton par dialogue |

## Structure de base

```yaml
name: "<gold><bold>Dialog Title"
external-title: "Window Title"
type: notice

can-close-with-escape: true
pause: false
after-action: CLOSE

body:
  # Body content sections...

inputs:
  # Input fields...
```

Le texte est en MiniMessage (`<gold>`, `<bold>`…). Les anciens codes couleur `&` sont toujours lus.

## Options de configuration

### name

Le titre affiché en haut du dialogue. Il peut aussi servir à ouvrir le dialogue.

```yaml
name: "<gold><bold>Welcome"
```

### external-title

Le texte du bouton qui ouvre ce dialogue depuis une [liste de dialogues](#liste-de-dialogues). `external_title` est aussi accepté. Quand il est vide, le client utilise le nom du dialogue.

```yaml
external-title: "Server Information"
```

### type

Le type de dialogue. Voir [Types de dialogues](#types-de-dialogues).

### can-close-with-escape

Permet aux joueurs de fermer le dialogue avec Échap. Par défaut `true`.

### pause

Met le jeu en pause pendant que le dialogue est ouvert (solo uniquement). Par défaut `false`.

### after-action

Ce qui se passe après un clic sur un bouton. Accepte un placeholder, résolu pour chaque joueur à l'ouverture du dialogue.

| Valeur | Description |
|--------|-------------|
| `CLOSE` | Ferme le dialogue (par défaut) |
| `NONE` | Ne fait rien, le dialogue reste ouvert |
| `WAIT_FOR_RESPONSE` | Affiche un écran « en attente de réponse » jusqu'à ce que le serveur ouvre ou ferme un autre écran |

Un dialogue dont le [canvas](./dialog-canvas) a des éléments cliquables utilise `NONE` quand `after-action` n'est pas défini.

### open-requirement

Des [conditions](./requirements) vérifiées avant l'ouverture du dialogue. Un joueur qui ne les remplit pas ne le voit pas.

```yaml
open-requirement:
  requirements:
    - type: permission
      permission: "server.vip"
  deny:
    - type: message
      messages:
        - "<red>This dialog is for VIP players."
```

### open-actions et close-actions

Des [actions](./buttons/actions) exécutées quand le dialogue s'affiche (`open-actions`) et quand il quitte l'écran (`close-actions`).

```yaml
open-actions:
  - type: sound
    sound: UI_BUTTON_CLICK
close-actions:
  - type: message
    messages:
      - "<gray>See you soon!"
```

Un dialogue quitte l'écran quand un bouton qui exécute des actions le ferme (`after-action: CLOSE`, Échap compris quand elle appuie sur un tel bouton), quand un autre dialogue ou un menu s'ouvre par-dessus, ou quand le joueur se déconnecte. Afficher à nouveau le dialogue alors qu'il est à l'écran (un rafraîchissement de canvas, un bouton avec `after-action: NONE`) n'exécute aucune des deux listes.

<CalloutContainer type="warning">

<CalloutTitle>Quand les close-actions ne s'exécutent pas</CalloutTitle>

<CalloutDescription>
Le serveur n'est jamais prévenu quand un bouton qui n'a qu'une action statique (`OPEN_URL`, `RUN_COMMAND`…) ferme le dialogue, ni quand Échap ferme un dialogue sans bouton de sortie. Les `close-actions` ne s'exécutent pas dans ces cas.
</CalloutDescription>

</CalloutContainer>

### settings

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les dialogues lisent une section `settings` avec les paramètres qui s'appliquent à eux. Aujourd'hui, il n'y a que `enable-toast` (exécuter les actions `toast` du dialogue). Toute autre clé empêche le dialogue de se charger.
</CalloutDescription>

</CalloutContainer>

```yaml
settings:
  enable-toast: false
```

Sans cette section, la valeur de `config.yml` est utilisée.

### open-with-item

Un item qui ouvre ce dialogue quand le joueur clique avec.

```yaml
open-with-item:
  item:
    material: BOOK
    name: "<gold>Guide du serveur"
```

Les options sont les mêmes que pour un [inventaire](./inventories/inventory#open-with-item) : clics, main, temps d'attente, utilisations… `page` ne fait rien. Les valeurs de `data` se lisent avec `%open_<clé>%`, voir [Valeurs pour une ouverture](#valeurs-pour-une-ouverture).

Donnez l'item avec `/zm giveopenitem <dialogue>`, ou depuis un bouton avec l'action [`open_item`](./buttons/actions#open_item). Un ancien client qui reçoit le [`fallback-inventory`](#fallback-inventory) dépense aussi une utilisation.

### fallback-inventory

L'inventaire ouvert à la place du dialogue pour les joueurs dont le client est plus ancien que la 1.21.6 et ne peut pas afficher de dialogues. Sans lui, ces joueurs reçoivent un message.

```yaml
fallback-inventory:
  name: my_menu   # inventory file name, without .yml
  plugin: zMenu   # optional, zMenu by default
  page: 1         # optional, 1 by default
```

---

## Contenu du corps

La section `body` définit ce que le dialogue affiche. Vous pouvez combiner plusieurs sections.

### dialog_plain_message

Des lignes de texte. `plain_message` est aussi accepté.

```yaml
body:
  welcome:
    type: dialog_plain_message
    messages:
      - "<gold><bold>Welcome to our server!"
      - ""
      - "<gray>Server IP: <white>play.example.com"
      - "<gray>Discord: <white>discord.gg/example"
    width: 400
    localized-messages:
      fr_fr:
        - "<gold><bold>Bienvenue sur notre serveur !"
```

| Option | Description |
|--------|-------------|
| `messages` | Les lignes |
| `width` | Largeur en pixels (1-1024) |
| `localized-messages` | Des lignes pour une langue du client (`fr_fr`, `de_de`…), affichées à la place de `messages` pour ces joueurs |

### dialog_item

Un item avec une description facultative. `item` est aussi accepté.

```yaml
body:
  featured-item:
    type: dialog_item
    item:
      material: DIAMOND_SWORD
      name: "<aqua><bold>Legendary Sword"
      lore:
        - "<gray>A powerful weapon"
    description:
      messages:
        - "<gray>Shown next to the item."
      width: 350
    show-decoration: true
    show-tooltip: true
    width: 16
    height: 16
```

`width`, `height`, `show-decoration` et `show-tooltip` acceptent des placeholders.

### dialog-canvas

Des images et du texte placés au pixel près, avec des boutons et des widgets. Voir [Canvas de dialogue](./dialog-canvas).

---

## Champs de saisie

Les champs vont dans la section `inputs`. La valeur donnée par le joueur est disponible dans les actions des boutons sous la forme `%<clé du champ>%` : un champ nommé `feedback` donne `%feedback%`.

### dialog_text

Un champ de texte.

```yaml
inputs:
  feedback:
    type: dialog_text
    label: "<gold>Share your thoughts:"
    label-visible: true
    width: 400
    default-value: "This server is amazing because..."
    max-length: 200
    multiline:
      max-lines: 4
      height: 80
```

| Option | Par défaut | Description |
|--------|------------|-------------|
| `label` | vide | Texte affiché au-dessus du champ |
| `label-visible` | `true` | Affiche le texte |
| `width` | `200` | Largeur du champ |
| `default-value` | vide | Texte de départ du champ |
| `max-length` | `32` | Nombre maximum de caractères |
| `multiline.max-lines` | `0` | Nombre de lignes, pour un champ multiligne |
| `multiline.height` | `20` | Hauteur d'un champ multiligne |

### dialog_boolean

Une case à cocher.

```yaml
inputs:
  subscribe:
    type: dialog_boolean
    label: "<yellow>Would you like updates?"
    initial-value: true
    text-true: "yes"
    text-false: "no"
```

`text-true` et `text-false` (par défaut `True` et `False`) sont les valeurs que le champ donne à `%subscribe%`.

### dialog_single_option

Un choix dans une liste.

```yaml
inputs:
  gamemode:
    type: dialog_single_option
    label: "<gold>Select your gamemode:"
    label-visible: true
    width: 200
    options:
      survival:
        id: "survival"
        display: "<dark_green>Survival"
        initial: true
      creative:
        id: "creative"
        display: "<aqua>Creative"
```

`id` est la valeur donnée à `%gamemode%` (la clé de l'option s'il manque), `display` est ce que voit le joueur.

### dialog_number_range

Un curseur.

```yaml
inputs:
  amount:
    type: dialog_number_range
    label: "<yellow>Select amount:"
    width: 200
    start: 1
    end: 64
    step: 1
    initial-value: 16
```

| Option | Par défaut | Description |
|--------|------------|-------------|
| `start` | `0` | Valeur minimale |
| `end` | `100` | Valeur maximale |
| `step` | `1` | Écart entre deux valeurs |
| `initial-value` | milieu | Valeur de départ |
| `label-format` | `options.generic_value` | Clé de traduction utilisée pour afficher le texte et la valeur |
| `width` | `200` | Largeur du curseur |

`width`, `label-visible`, `max-length`, `multiline`, `start`, `end`, `step` et `initial-value` acceptent des placeholders, résolus pour chaque joueur à l'ouverture du dialogue. Un résultat invalide revient à la valeur par défaut.

### Ce que tapent les joueurs

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les valeurs tapées par les joueurs sont **brutes** : elles sont affichées exactement comme elles ont été tapées. Leurs codes couleur, balises MiniMessage et placeholders ne sont jamais lus, donc un joueur ne peut pas colorer un menu, ajouter un événement de clic ou faire résoudre un placeholder par le serveur. Dans les actions `console-command`, `player-command`, `player-command-as-op` et `chat`, les retours à la ligne d'un champ multiligne deviennent des espaces. Pour lire volontairement les placeholders d'un champ, activez [`enable-placeholders`](#enable-placeholders) sur le bouton.
</CalloutDescription>

</CalloutContainer>

zMenu vérifie aussi ce que le client envoie. Un clic dont les valeurs n'ont pas pu être envoyées par le dialogue (une option absente de la liste, un nombre hors du curseur ou hors de ses pas, un texte plus long que `max-length` ou avec des retours à la ligne dans un champ d'une ligne, une valeur manquante) est ignoré et journalisé, donc un client modifié ne peut pas choisir ce qui ne lui a pas été proposé.

---

## Boutons dynamiques

Les boutons dynamiques répètent une section du corps ou un champ sur une plage de nombres. Utilisez-les quand le nombre d'éléments dépend d'un placeholder, ou pour éviter de copier le même bloc.

| Option  | Type    | Description                                     |
|---------|---------|-------------------------------------------------|
| `start` | Entier  | Premier index, inclus. Accepte les placeholders. |
| `end`   | Entier  | Dernier index, inclus. Accepte les placeholders. |

Dans le modèle, `%index%` est le nombre en cours.

### dialog-dynamic-body-button

Dans la section `body:`. Répète l'élément `body:`.

```yaml
body:
  dynamic_message:
    type: dialog-dynamic-body-button
    start: 1
    end: 5
    body:
      type: dialog_plain_message
      messages:
        - "<yellow>This is body section #%index%"
      width: 300
```

### dialog-dynamic-input-button

Dans la section `inputs:`. Répète l'élément `input:`. Chaque champ est nommé `<nom du bouton>_<index>`, sa valeur est donc `%<nom du bouton>_<index>%`.

```yaml
inputs:
  # If the player types "Hello" in the first field, %my_input_1% is "Hello"
  my_input:
    type: dialog-dynamic-input-button
    start: 1
    end: 3
    input:
      type: dialog_text
      label: "<gold>Enter value #%index%:"
      width: 300
      max-length: 50
```

Voir le fichier fourni `dialogs/dynamic-dialog-example.yml` pour un exemple complet.

---

## Dialogue Notice

Un dialogue d'information avec un bouton, écrit dans la section `notice`. Le bouton exécute les `actions` du fichier.

```yaml
name: "<gold><bold>Server Rules"
external-title: "Rules"
type: notice

body:
  rules:
    type: dialog_plain_message
    messages:
      - "<red><bold>Server Rules"
      - ""
      - "<gray>1. Be respectful to all players"
      - "<gray>2. No cheating or exploits"
      - "<gray>3. Have fun!"
    width: 350

inputs:
  accept:
    type: dialog_boolean
    label: "<yellow>I agree to the rules"

notice:
  label: "<green>Continue"
  tooltip: "<gray>Click to continue"
  width: 200

actions:
  1:
    success:
      - type: message
        messages:
          - "<green>Thanks! Accepted: %accept%"
```

Le bouton notice est aussi celui sur lequel appuie Échap.

---

## Dialogue Confirmation

Un dialogue avec un bouton Oui et un bouton Non, écrits dans `confirmation.yes` et `confirmation.no`.

```yaml
name: "<red><bold>Confirm Purchase"
external-title: "Confirmation"
type: confirmation

body:
  message:
    type: dialog_plain_message
    messages:
      - "<gray>Are you sure you want to buy"
      - "<gold>Diamond Sword <gray>for <green>$500<gray>?"
    width: 300

confirmation:
  yes:
    label: "<green><bold>Confirm Purchase"
    tooltip: "Click to confirm"
    width: 150
    actions:
      1:
        success:
          - type: console-command
            commands:
              - "give %player% diamond_sword 1"
          - type: message
            messages:
              - "<green>Purchase successful!"
  no:
    label: "<red><bold>Cancel"
    tooltip: "Click to cancel"
    width: 150
    actions:
      1:
        success:
          - type: message
            messages:
              - "<gray>Purchase cancelled."
```

Le bouton Non est aussi celui sur lequel appuie Échap.

<CalloutContainer type="info">

<CalloutTitle>Ancienne écriture</CalloutTitle>

<CalloutDescription>
Les clés à plat fonctionnent toujours : `confirmation.yes-text`, `yes-tooltip`, `yes-width`, `no-text`… ainsi que les sections `yes-actions` / `no-actions` à la racine du fichier.
</CalloutDescription>

</CalloutContainer>

---

## Dialogue Multi-Action

Plusieurs boutons en grille, écrits dans `multi-actions`.

```yaml
name: "<gold><bold>Teleport Menu"
external-title: "Teleport"
type: multi_action

number-of-columns: 2

body:
  header:
    type: dialog_plain_message
    messages:
      - "<gray>Select a destination:"
    width: 300

multi-actions:
  spawn:
    label: "<green><bold>Spawn"
    tooltip: "<gray>Teleport to spawn"
    width: 150
    actions:
      1:
        success:
          - type: player-command
            commands:
              - "spawn"
  shop:
    label: "<yellow><bold>Shop"
    tooltip: "<gray>Visit the shop"
    width: 150
    actions:
      1:
        success:
          - type: player-command
            commands:
              - "warp shop"

exit-button:
  label: "<gray>Close"
  width: 150
```

| Option | Par défaut | Description |
|--------|------------|-------------|
| `number-of-columns` | `3` | Nombre de boutons par ligne |
| `multi-actions` | - | Les boutons (au moins un) |
| `exit-button` | aucun | Bouton facultatif en bas, sur lequel appuie aussi Échap |

---

## Dialogue Server Links

Affiche les liens du serveur sous forme de boutons cliquables. La section `server-links` définit le bouton de sortie.

```yaml
name: "<gold><bold>Server Links"
external-title: "Links"
type: server_links

server-links:
  label: "<gold><bold>Close"
  tooltip: "<gray>Back to the game"
  width: 300
  number-of-columns: 2
  actions:
    1:
      success:
        - type: message
          messages:
            - "<green>See you soon!"
```

`number-of-columns` (par défaut `1`) définit le nombre de liens par ligne.

---

## Liste de dialogues

Un dialogue `dialog_list` est un hub : il affiche un bouton par dialogue listé sous `dialogs:`, chacun avec l'`external-title` de son dialogue (ou son nom s'il n'en a pas). Un clic sur un bouton ouvre ce dialogue. Un exemple est généré dans `dialogs/dialog_list-dialog.yml`.

```yaml
name: "<gold><bold>Server Hub"
external-title: "<gold>Server hub"
type: dialog_list

number-of-columns: 2
button-width: 150

dialogs:
  - "default-dialog"                       # zMenu dialog, by file name or name
  - "multi_action-dialog"
  - dialog: "confirmation-dialog"          # same, written as a map
  - registry-key: "minecraft:server_links" # vanilla or datapack dialog

back-button:
  enabled: true
  label: "<gray>« Back"
  tooltip: "<gray>Return to the server hub"
  width: 150

exit-button:
  label: "<red>Close"
  tooltip: "<gray>Close the server hub"
  width: 150
  actions:
    1:
      success:
        - type: message
          messages:
            - "<gray>See you soon!"

body:
  welcome:
    type: dialog_plain_message
    messages:
      - "<gray>Welcome <white>%player_name%<gray>, pick a section below."
    width: 300
```

### Options de la liste de dialogues

| Option | Type | Par défaut | Description |
|--------|------|------------|-------------|
| `dialogs` | Liste | - | Les dialogues à lister. Chaque entrée est un nom de dialogue zMenu (`nom` ou `plugin:nom`, aussi écrit `dialog: <nom>`), ou un dialogue vanilla/datapack écrit `registry-key: <namespace:clé>` |
| `number-of-columns` | Entier | `2` | Nombre de boutons par ligne |
| `button-width` | Entier | `150` | Largeur de chaque bouton (1-1024) |
| `back-button.enabled` | Booléen | `true` | Ajoute un bouton retour aux dialogues listés |
| `back-button.label` | Texte | `Back` | Texte du bouton retour |
| `back-button.tooltip` | Texte | vide | Infobulle du bouton retour |
| `back-button.width` | Entier | `150` | Largeur du bouton retour (1-1024) |
| `exit-button` | Section | aucun | Bouton facultatif en bas de la liste, sur lequel appuie aussi Échap. Accepte `label`, `tooltip`, `width` et `actions` |

**Bon à savoir :**
- **Bouton retour** : le client ne revient pas à la liste quand un dialogue listé est fermé. Le bouton retour est ajouté aux dialogues listés qui n'ont pas leur propre bouton de sortie (`multi_action`, `server_links` et `dialog_list`). Les dialogues `notice` et `confirmation` n'ont pas d'emplacement de sortie et restent inchangés. Pour écrire votre propre bouton retour, donnez au dialogue un `exit-button` avec l'action [`dialog`](./buttons/actions#dialog).
- **Conditions** : les dialogues listés dont le joueur ne remplit pas l'`open-requirement` sont masqués. La condition est vérifiée à l'ouverture de la liste, car le client ouvre les dialogues listés de lui-même.
- **Imbrication** : une liste peut contenir d'autres listes. La profondeur est réglée par [`dialog-list-max-depth`](./config-yml#dialog-list-max-depth) dans `config.yml` (par défaut `4`).

---

## Options des boutons d'action

Chaque bouton (`notice`, `confirmation.yes` / `confirmation.no`, chaque entrée de `multi-actions`, `exit-button`, `server-links`) accepte ces options :

| Option | Par défaut | Description |
|--------|------------|-------------|
| `label` | vide | Texte du bouton (`text` est aussi accepté) |
| `tooltip` | vide | Texte affiché au survol |
| `width` | `100` | Largeur du bouton |
| `type` | `custom-click` | Ce que fait un clic, voir ci-dessous |
| `actions` | - | Les actions exécutées par un bouton `custom-click` |

Les textes et infobulles lisent PlaceholderAPI et les placeholders propres au dialogue (valeurs des champs, `%open_<clé>%`…).

### type

| Valeur         | Description |
|----------------|-------------|
| `custom-click` | *(par défaut)* Exécute les `actions` zMenu du bouton. |
| `static`       | Exécute une action du client (voir `static-type`), sans passer par le serveur. |

Les `actions` d'un bouton s'écrivent comme une [condition](./requirements) : des blocs numérotés avec `requirements`, `success` et `deny`. Quand un bouton n'en a pas, zMenu lit `<bouton>-actions` (`yes-actions`), puis la section `actions` à la racine du fichier.

### static-type

Uniquement avec `type: static`.

| `static-type`       | Champ requis | Description                                |
|---------------------|--------------|--------------------------------------------|
| `OPEN_URL`          | `url`        | Ouvre une URL dans le navigateur du joueur |
| `OPEN_FILE`         | `file`       | Ouvre un fichier local                     |
| `RUN_COMMAND`       | `command`    | Exécute une commande en tant que joueur    |
| `SUGGEST_COMMAND`   | `command`    | Pré-remplit le chat avec une commande      |
| `COPY_TO_CLIPBOARD` | `text`       | Copie un texte dans le presse-papiers      |

```yaml
multi-actions:
  website:
    label: "<aqua>Our Website"
    type: static
    static-type: OPEN_URL
    url: "https://example.com"
```

### usage-limit

Nombre de clics autorisés sur le bouton (illimité par défaut).

```yaml
usage-limit: 1
```

### duration-limit

Durée pendant laquelle le bouton fonctionne après l'ouverture du dialogue. Un nombre de secondes, ou une section avec une unité. Sans lui, un bouton fonctionne pendant 12 heures.

```yaml
duration-limit: 30         # 30 seconds
```

```yaml
duration-limit:
  value: 2
  type: MINUTES            # SECONDS, MILLISECONDS, MINUTES, HOURS, ...
```

<CalloutContainer type="warning">

<CalloutTitle>Boutons qui donnent quelque chose</CalloutTitle>

<CalloutDescription>
Les boutons cessent de fonctionner quand le dialogue est fermé par un bouton, quand un menu ou un autre dialogue s'ouvre, et après `/zm reload`. Un dialogue fermé avec Échap n'est pas vu par le serveur : ses boutons continuent de fonctionner jusqu'à la fin de leur `duration-limit` ou l'ouverture d'un autre dialogue. Donnez aux boutons qui accordent quelque chose un `usage-limit` ou un `duration-limit` court.
</CalloutDescription>

</CalloutContainer>

### enable-placeholders

Lit les placeholders dans les valeurs tapées par les joueurs. `true` pour tous les champs, ou une section pour choisir champ par champ. Désactivé par défaut : les valeurs sont brutes (voir [Ce que tapent les joueurs](#ce-que-tapent-les-joueurs)).

```yaml
enable-placeholders:
  feedback: true
```

---

## Ouvrir des dialogues

### Avec une commande

```
/zm dialog open <dialog> [player] [display-message]
```

Permission `zmenu.open.dialog`. `/zm dialogs` et `/zm d` fonctionnent aussi. `<dialog>` est un nom de dialogue (`plugin:nom` pour un dialogue d'un autre plugin). Le joueur doit être en ligne. `display-message` (par défaut `true`) envoie le message « dialogue ouvert ». Autres commandes : `/zm dialog reload` (`zmenu.reload.dialog`) et `/zm dialog canvas [player]` (`zmenu.dialog.canvas`, voir [Canvas de dialogue](./dialog-canvas#vérifier-les-canvas)).

### Depuis un bouton

Utilisez l'action [`dialog`](./buttons/actions#dialog) :

```yaml
items:
  open-dialog:
    slot: 13
    item:
      material: BOOK
      name: "<gold>Open Dialog"
    actions:
      - type: dialog
        dialog: "welcome"
```

### Valeurs pour une ouverture

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les actions `dialog` et `inventory` acceptent `data:`, des valeurs qui n'appartiennent qu'à cette ouverture. Le dialogue les lit sous la forme `%open_<clé>%` dans son canvas, son corps, ses champs et ses boutons.
</CalloutDescription>

</CalloutContainer>

```yaml
actions:
  - type: dialog
    dialog: "player-profile"
    data:
      target: "%player_name%"
```

Dans le dialogue, `%open_target%` donne le nom. Ces valeurs sont affichées telles quelles : jamais lues comme des couleurs, des balises MiniMessage ou des placeholders, donc un nom de home ou de joueur y est sans risque. Elles restent après les clics et rafraîchissements du canvas, et `back` redonne à un menu les valeurs avec lesquelles il a été ouvert. Hors du dialogue, `%zmenu_open_<clé>%` les lit pour le menu que voit le joueur.

Contrairement à `data`, `arguments` définit des valeurs du joueur pour tous les menus (`%zmenu_argument_<nom>%`) :

```yaml
actions:
  - type: dialog
    dialog: "confirmation"
    arguments:
      - "diamond_sword"
      - "500"
```

### Depuis un autre plugin

```yaml
actions:
  - type: dialog
    dialog: "my-dialog"
    plugin: "MyPlugin"
```

Les plugins peuvent aussi fournir des dialogues écrits en code et réagir aux clics en Java : voir les [pages développeur](../development/api-dialogs).

### Revenir en arrière

Dans un dialogue, l'action `back` revient au menu depuis lequel il a été ouvert, et `close` ferme le dialogue. `refresh`, `refresh-slot` et `set-item` ne font rien dans un dialogue.

---

## Exemples complets

### Formulaire d'avis

```yaml
name: "<gold><bold>Feedback Form"
external-title: "Share Your Feedback"
type: notice

body:
  header:
    type: dialog_plain_message
    messages:
      - "<gold><bold>We Value Your Feedback!"
      - ""
      - "<gray>Please share your thoughts about the server."
    width: 400

inputs:
  rating:
    type: dialog_single_option
    label: "<yellow>How would you rate your experience?"
    options:
      excellent:
        id: "5"
        display: "<green>Excellent"
      good:
        id: "4"
        display: "<yellow>Good"
      average:
        id: "3"
        display: "<gold>Average"
      poor:
        id: "2"
        display: "<red>Poor"
  comments:
    type: dialog_text
    label: "<gray>Additional comments:"
    width: 400
    max-length: 500
    multiline:
      max-lines: 5
      height: 100

notice:
  label: "<green>Send"
  width: 200

actions:
  1:
    success:
      - type: console-command
        commands:
          - "say %player% rated the server %rating%/5: %comments%"
```

### Choix de kit

```yaml
name: "<gold><bold>Select Your Kit"
external-title: "Kit Selection"
type: multi_action

can-close-with-escape: false
number-of-columns: 3

body:
  info:
    type: dialog_plain_message
    messages:
      - "<gray>Choose your starting kit wisely!"
    width: 400

multi-actions:
  warrior:
    label: "<red><bold>Warrior"
    tooltip: "<gray>Iron armor and sword"
    width: 120
    usage-limit: 1
    actions:
      1:
        success:
          - type: console-command
            commands:
              - "kit warrior %player%"
  archer:
    label: "<green><bold>Archer"
    tooltip: "<gray>Leather armor and bow"
    width: 120
    usage-limit: 1
    actions:
      1:
        success:
          - type: console-command
            commands:
              - "kit archer %player%"
```

---

## Bonnes pratiques

1. **Un objectif par dialogue**.
2. **Des textes clairs** pour que les champs soient faciles à comprendre.
3. **Limitez les boutons qui récompensent** avec `usage-limit` ou `duration-limit`.
4. **Définissez un `fallback-inventory`** pour les joueurs sur d'anciens clients.
5. **Prévoyez des actions pour chaque issue**, y compris des `close-actions` si besoin.

## Prochaines étapes

- [Canvas de dialogue](./dialog-canvas) : images, boutons et widgets dans un dialogue
- [Actions](./buttons/actions) pour le comportement des boutons
- [Conditions](./requirements)
- [Inventaires](./inventories/inventory) pour les menus classiques
