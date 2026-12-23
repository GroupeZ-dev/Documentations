---
title: Configuration des boutons
description: Référence complète de la configuration des boutons dans zMenu
---


# Configuration des boutons

Les boutons sont les éléments interactifs de vos inventaires. Chaque entrée sous `items:` d'un fichier d'inventaire est un bouton. Cette page liste toutes les clés qu'un bouton accepte ; les clés propres à un type de bouton sont sur les pages [Types de boutons](./types/none).

## Structure de base

```yaml
items:
  my-button:
    slot: 0
    item:
      material: DIAMOND
      name: "<aqua>My Button"
    actions:
      - type: message
        messages:
          - "<green>You clicked the button!"
```

Le nom du bouton (`my-button`) est libre. Il apparaît dans les messages d'erreur et sert à certaines actions (`refresh-slot`, patterns…).

<CalloutContainer type="info">

<CalloutTitle>Format du texte</CalloutTitle>

<CalloutDescription>
Tous les textes d'un bouton (nom et lore de l'item, `messages`…) sont lus en [MiniMessage](https://docs.advntr.dev/minimessage/format.html). Les anciens codes couleur `&` sont toujours lus, vos anciens fichiers continuent donc de fonctionner.
</CalloutDescription>

</CalloutContainer>

## Position

### slot

La position du bouton dans l'inventaire. Les slots sont numérotés à partir de 0.

```yaml
items:
  button:
    slot: 13
```

<img src="/img/slots.png" alt="Description" className="centered-image" />

Vous pouvez aussi écrire la page et le slot ensemble, sous la forme `page-slot` :

```yaml
items:
  page-two-button:
    slot: "2-13"   # page 2, slot 13
```

---

### slots

Utilise plusieurs slots pour le même bouton. Chaque entrée est un slot ou une plage de slots.

```yaml
items:
  border:
    slots:
      - 0-8      # Slots 0 through 8
      - 45-53    # Slots 45 through 53
      - 17
    item:
      material: BLACK_STAINED_GLASS_PANE
```

Quand l'inventaire a une `matrix`, un bouton dont le nom commence par un caractère de la matrice prend les slots de ce caractère. Voir [Configuration de l'inventaire](../inventories/inventory#matrix).

---

### page

La page sur laquelle le bouton est affiché (par défaut : `1`). Un menu a autant de pages que la plus haute page de ses boutons, ou autant que ses boutons de pagination en demandent.

```yaml
items:
  page2-only:
    slot: 0
    page: 2
    item:
      material: DIAMOND
      name: "<aqua>Page 2 Item"
```

Les `slots` sont eux aussi placés sur la page donnée par `page`.

<CalloutContainer type="warning">

<CalloutTitle>Pas de plage de pages</CalloutTitle>

<CalloutDescription>
`page` prend un seul nombre. Pour afficher un bouton sur toutes les pages, utilisez `is-permanent: true`.
</CalloutDescription>

</CalloutContainer>

---

### is-permanent

Affiche le bouton sur toutes les pages de l'inventaire. Alias : `isPermanent`.

```yaml
items:
  navigation:
    slot: 49
    is-permanent: true
    item:
      material: COMPASS
      name: "<gray>Navigation"
```

Les boutons `NEXT`, `PREVIOUS`, `pagination_next` et `pagination_previous` sont permanents par défaut.

---

## Type et apparence

### type

Le type donne au bouton un comportement intégré. Par défaut : `NONE`. Les noms de types ne tiennent pas compte de la casse, et `-` et `_` sont équivalents (`ITEM_DRAG`, `item_drag` et `item-drag` fonctionnent tous).

```yaml
items:
  back:
    slot: 45
    type: BACK
    item:
      material: ARROW
      name: "<red><bold>Back"
```

**Types disponibles :**

| Type                  | Description                                                    |
|-----------------------|----------------------------------------------------------------|
| `NONE`                | Bouton par défaut, exécute ses actions (alias `NONE_SLOT`, `PERFORM_COMMAND`) |
| `INVENTORY`           | Ouvre un autre inventaire                                      |
| `BACK`                | Retourne à l'inventaire précédent, sur la page quittée         |
| `HOME`                | Retourne au premier inventaire de l'historique du joueur       |
| `MAINMENU`            | Ouvre le menu principal défini dans `config.yml`               |
| `NEXT`                | Passe à la page suivante                                       |
| `PREVIOUS`            | Passe à la page précédente                                     |
| `JUMP`                | Va à une page donnée                                           |
| `SWITCH`              | Affiche un bouton différent selon un placeholder               |
| `ITEM_DRAG`           | Un slot où le joueur peut déposer un item                      |
| `PAGINATION_NEXT`     | Page suivante d'une pagination du menu                         |
| `PAGINATION_PREVIOUS` | Page précédente d'une pagination du menu                       |
| `PAGINATION`          | Liste d'éléments sur plusieurs pages (zMenu+)                  |
| `DYNAMIC_PAGINATION`  | Plage de nombres sur plusieurs pages (zMenu+)                  |
| `INPUT`               | Demande au joueur d'écrire une valeur dans le chat (zMenu+)    |

Voir [Types de boutons](./types/none) pour chaque type. Les plugins peuvent ajouter leurs propres types.

---

### item

L'item affiché par le bouton. Voir [Configuration des items](../items/item) pour toutes les options.

```yaml
items:
  button:
    slot: 0
    item:
      material: DIAMOND
      name: "<aqua><bold>Diamond"
      lore:
        - "<gray>A shiny diamond"
```

---

### player-head

Affiche la tête d'un joueur. La valeur est lue pour le joueur qui voit le menu : `%player%` affiche donc sa propre tête. L'item devient automatiquement une `PLAYER_HEAD`. Alias : `playerHead`, et `item.player-head` dans l'item.

```yaml
items:
  profile:
    slot: 0
    player-head: "%player%"
    item:
      name: "<green><bold>%player%"
```

La texture de la tête est chargée en arrière-plan et appliquée à l'item dès qu'elle est trouvée.

---

### use-cache

Garde l'item construit du bouton et le réutilise, au lieu de le reconstruire à chaque ouverture du menu (par défaut : `true`). Alias : `useCache`.

Seuls les items identiques pour tous les joueurs sont gardés (aucun placeholder dans leur matériau, nom, lore ou composants), et seulement quand `enable-cache-item-stack` est activé dans `config.yml`. Mettez `use-cache: false` sur un bouton dont l'item doit toujours être reconstruit.

```yaml
items:
  cached-button:
    slot: 0
    use-cache: true
    item:
      material: DIAMOND
      name: "<aqua>Cached Item"
```

---

## Comportement au clic

### actions

Les actions exécutées au clic, après la validation des exigences de clic du bouton.

```yaml
items:
  button:
    slot: 0
    item:
      material: EMERALD
    actions:
      - type: message
        messages:
          - "<green>You clicked!"
      - type: sound
        sound: UI_BUTTON_CLICK
```

Voir [Actions](./actions) pour tous les types d'actions.

---

### stop-on-empty

L'inventaire peut donner des actions par défaut à tous ses boutons avec `action-patterns` (voir [Configuration de l'inventaire](../inventories/inventory#action-patterns)). `stop-on-empty` décide de ce que reçoit un bouton sans `actions` :

- `true` (par défaut) : un bouton sans `actions` ne reçoit aucune action par défaut.
- `false` : un bouton sans `actions` reçoit les actions des action patterns de l'inventaire.

Un bouton avec des `actions` reçoit toujours les actions par défaut dont il n'utilise pas déjà le type.

```yaml
items:
  decoration:
    slot: 0
    stop-on-empty: false
    item:
      material: GRAY_STAINED_GLASS_PANE
```

---

### messages

Envoie des messages au joueur à chaque clic (raccourci d'une action `message`). Ils sont en MiniMessage, avec les placeholders du menu et PlaceholderAPI.

```yaml
items:
  button:
    slot: 0
    messages:
      - "<green>Hello!"
      - "<gray>Welcome to the server, %player%."
    item:
      material: BOOK
```

<CalloutContainer type="info">

<CalloutDescription>
`messages`, `sound` et `datas` s'exécutent à chaque clic sur le bouton, avant la vérification des exigences de clic. Utilisez des [actions](./actions) dans la liste `success` d'un `click-requirement` pour ce qui ne doit se produire que si le clic est accepté.
</CalloutDescription>

</CalloutContainer>

---

### open-link

Rend une partie des `messages` du bouton cliquable. Dans chaque message qui contient le texte `replace`, ce texte est remplacé par le `message` cliquable, qui ouvre `link` et affiche `hover` au survol.

```yaml
items:
  discord:
    slot: 0
    messages:
      - "<gray>Join our Discord: %discord%"
    open-link:
      link: "https://discord.gg/myserver"
      replace: "%discord%"
      message: "<blue><underlined>click here"
      hover:
        - "<gray>Open the Discord invite"
    item:
      material: PLAYER_HEAD
      name: "<blue><bold>Discord"
```

| Clé       | Description                                                |
|-----------|------------------------------------------------------------|
| `link`    | L'URL à ouvrir, ou la valeur utilisée par `action`         |
| `action`  | Optionnelle. Ce que le clic fait de `link` : `OPEN_URL` (par défaut), `RUN_COMMAND`, `SUGGEST_COMMAND` ou `COPY_TO_CLIPBOARD` |
| `replace` | Le texte des messages à remplacer par le texte cliquable   |
| `message` | Le texte cliquable (MiniMessage)                           |
| `hover`   | Les lignes affichées au survol du texte cliquable          |

`link`, `replace`, `message` et `hover` sont nécessaires. Une `action` inconnue affiche un avertissement et `OPEN_URL` est utilisé. Alias : `openLink`.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Le texte cliquable et son survol sont construits avec Adventure et lisent le MiniMessage et les codes couleur comme n'importe quel message (avant, seulement les codes `&`). Vous pouvez aussi écrire le lien directement dans un message avec la balise MiniMessage `click` : `<click:open_url:'https://discord.gg/myserver'>click here</click>`.
</CalloutDescription>

</CalloutContainer>

---

### sound

Joue un son à chaque clic (raccourci d'une action `sound`).

```yaml
items:
  button:
    slot: 0
    sound: UI_BUTTON_CLICK
    sound-category: MASTER   # optional, default: MASTER
    pitch: 1.5               # optional, default: 1.0
    volume: 0.8              # optional, default: 1.0
    item:
      material: DIAMOND
```

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `sound` | String | — | Nom XSound (ex. `UI_BUTTON_CLICK`, `ENTITY_PLAYER_LEVELUP`), ou la clé d'un son personnalisé d'un resource pack |
| `sound-category` | String | `MASTER` | Catégorie du son : `MASTER`, `MUSIC`, `RECORDS`, `WEATHER`, `BLOCKS`, `HOSTILE`, `NEUTRAL`, `PLAYERS`, `AMBIENT`, `VOICE`. Alias : `category` |
| `pitch` | Float | `1.0` | Hauteur du son (0.5 = plus grave, 2.0 = plus aigu) |
| `volume` | Float | `1.0` | Volume du son |

---

### close-inventory

Ferme l'inventaire au clic. Alias : `closeInventory`.

```yaml
items:
  close:
    slot: 49
    close-inventory: true
    item:
      material: BARRIER
      name: "<red><bold>Close"
```

---

### datas

Modifie des données joueur à chaque clic, comme l'[action `data`](./actions). `datas` est une section : chaque entrée a son propre nom.

```yaml
items:
  counter:
    slot: 0
    datas:
      clicks:
        key: "clicks"
        type: ADD
        value: 1
    item:
      material: PAPER
      name: "<yellow>Clicks: %zmenu_player_value_clicks%"
```

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `key` | String | — | La clé de la donnée à modifier |
| `type` | String | `SET` | `SET`, `REMOVE`, `ADD`, `SUBTRACT` ou `TOGGLE` |
| `value` | Any | `true` | La valeur à appliquer (les placeholders sont lus) |
| `math` | Boolean | `false` | Évalue d'abord la valeur comme une expression mathématique |
| `seconds` | Long | `0` | Si supérieur à 0, la valeur expire après ce nombre de secondes |
| `scope` | String | `player` | `player`, `server` ou `global`. Voir [Données joueur](../player-data) |

<CalloutContainer type="warning">

<CalloutDescription>
Dans `datas`, l'opération s'écrit `type`. Dans l'action `data`, elle s'écrit `action`.
</CalloutDescription>

</CalloutContainer>

---

### Types de clics

zMenu n'exécute un bouton que pour les types de clics listés dans `all-clicks-type`, ou pour un type de clic qu'un `click-requirement` de ce bouton nomme. La liste par défaut est `MIDDLE`, `RIGHT`, `LEFT`, `SHIFT_RIGHT`, `SHIFT_LEFT`. Elle se règle dans `config.yml` et peut être changée pour un menu dans la section `settings` de son fichier (ou d'un de ses patterns) :

```yaml
# inventories/shop.yml
name: "<gold>Shop"
size: 54
settings:
  all-clicks-type:
    - LEFT
    - RIGHT
  disable-double-click-event: true
items:
  # ...
```

| Réglage | Défaut | Description |
|---------|--------|-------------|
| `all-clicks-type` | `MIDDLE`, `RIGHT`, `LEFT`, `SHIFT_RIGHT`, `SHIFT_LEFT` | Les clics qui exécutent les boutons, et ce que signifie `ALL` dans une exigence de clic |
| `enforce-click-types` | `true` | Avec `false`, tous les types de clics exécutent les boutons. Laissez-le activé : les autres clics (touche de drop, touches numériques) passeraient outre les exigences limitées aux clics normaux |
| `disable-double-click-event` | `true` | Ignore les doubles clics. Avec `false`, un double clic exécute les actions du bouton |

Les types de clics sont ceux de Bukkit : `LEFT`, `SHIFT_LEFT`, `RIGHT`, `SHIFT_RIGHT`, `MIDDLE`, `NUMBER_KEY`, `DOUBLE_CLICK`, `DROP`, `CONTROL_DROP`, `SWAP_OFFHAND`… Pour donner à un bouton des actions différentes selon le clic, utilisez un groupe `click-requirement` par type de clic (voir [click-requirement](#click-requirement)).

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`all-clicks-type` peut être défini par menu dans sa section `settings`. Un double clic est désormais annulé au lieu d'atteindre la fenêtre, et `disable-double-click-event: false` permet vraiment aux doubles clics d'exécuter un bouton.
</CalloutDescription>

</CalloutContainer>

---

## Rafraîchissement

### update

Reconstruit régulièrement le nom et la lore du bouton, pour suivre ses placeholders. L'intervalle est le `update-interval` de l'inventaire (voir [Configuration de l'inventaire](../inventories/inventory#update-interval)).

```yaml
items:
  dynamic-info:
    slot: 0
    update: true
    item:
      material: PAPER
      name: "<yellow><bold>Balance: <green>$%vault_eco_balance%"
```

L'item n'est renvoyé que si son nom ou sa lore a changé. Un item rafraîchi est la copie propre au joueur : il ne modifie jamais l'item en cache que voient les autres joueurs (`use-cache`), et un bouton dans l'inventaire du joueur est rafraîchi dans son propre slot.

---

### update-master-button

Avec `update: true`, reconstruit le bouton entier à chaque mise à jour au lieu de seulement son nom et sa lore, en partant de son bouton parent (le bouton dont celui-ci est le `else`). Utile quand la mise à jour peut changer le bouton affiché, par exemple quand un `view-requirement` peut se mettre à passer ou à échouer. Alias : `updateMasterButton`.

```yaml
items:
  daily-reward:
    slot: 0
    update: true
    update-master-button: true
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_value_reward_ready%"
          action: EQUALS_STRING
          value: "true"
    item:
      material: CHEST
      name: "<green>Reward ready!"
    else:
      item:
        material: BARRIER
        name: "<red>Come back later"
```

Le `else` reçoit `update` et `update-master-button` de son parent : le bouton revient donc quand l'exigence passe à nouveau.

---

### refresh-on-click

Reconstruit le bouton (depuis son bouton parent) juste après le clic. Alias : `refreshOnClick`.

```yaml
items:
  toggle:
    slot: 0
    refresh-on-click: true
    item:
      material: LEVER
      name: "<yellow>Notifications: %zmenu_player_value_notifications%"
    actions:
      - type: data
        action: SET
        key: notifications
        value: "true"
```

---

### update-on-click

Reconstruit ce bouton après un clic sur **n'importe quel** bouton du menu. À utiliser sur un bouton qui affiche une valeur que d'autres boutons modifient (un total, un compteur…). Alias : `updateOnClick`.

```yaml
items:
  total:
    slot: 4
    update-on-click: true
    item:
      material: GOLD_INGOT
      name: "<gold>Total: %zmenu_player_value_total%"
```

---

### refresh-on-drag

Reconstruit ce bouton quand un joueur dépose un item dans un bouton [`ITEM_DRAG`](./types/item-drag) du menu, ou l'en retire. Alias : `refreshOnDrag`.

```yaml
items:
  repair:
    slot: 14
    refresh-on-drag: true
    item:
      material: ANVIL
      name: "<gray>Durability: %zmenu_item_inventory:22_max_dura%"
```

---

### refresh-requirements

Rafraîchit le bouton sur un minuteur, seulement quand des conditions passent. Alias : `refresh_requirements`.

```yaml
items:
  dynamic-button:
    slot: 0
    refresh-requirements:
      # When these fail, the button is not refreshed at all
      enable-requirements:
        - type: permission
          permission: "vip.access"
      # When these pass, the button is refreshed
      requirements:
        - type: placeholder
          placeholder: "%player_level%"
          action: SUPERIOR_OR_EQUAL
          value: 5
      update-interval: 500
      refresh-name: true
      refresh-lore: true
    item:
      material: DIAMOND
      name: "<green>Level %player_level%"
```

| Clé | Alias | Type | Défaut | Description |
|-----|-------|------|--------|-------------|
| `requirements` | `requirement` | List | — | Conditions à remplir pour que le bouton soit rafraîchi |
| `enable-requirements` | `enable_requirements` | List | — | Conditions vérifiées à l'affichage du bouton : si elles échouent, aucun minuteur n'est lancé |
| `update-interval` | `updateInterval` | Integer | `500` | Intervalle en millisecondes |
| `refresh-name` | `refreshName` | Boolean | `false` | Rafraîchit le nom de l'item |
| `refresh-lore` | `refreshLore` | Boolean | `false` | Rafraîchit la lore |
| `refresh-button` | `refreshButton` | Boolean | `false` | Reconstruit le bouton entier |
| `task` | — | Boolean | `false` | Lu mais sans effet |

---

### open-async

Quand au moins un bouton d'un menu a `open-async: true`, les items de ce menu sont construits en arrière-plan à l'ouverture, puis écrits et affichés sur le thread du joueur. À utiliser pour les menus dont les items sont lents à construire (beaucoup de placeholders de plugins lents). Alias : `openAsync`.

```yaml
items:
  leaderboard:
    slot: 0
    open-async: true
    item:
      material: PLAYER_HEAD
      name: "<gold>Top: %some_slow_placeholder%"
```

Si la construction échoue ou si le joueur ferme le menu entre-temps, l'ouverture est annulée et le joueur garde son inventaire.

---

## Visibilité

### view-requirement

Le bouton n'est affiché que si les exigences passent. Alias : `view_requirement`.

<Tabs items={["view-requirement","view_requirement (Alias)"]}>
    <Tab value="view-requirement">
        ```yaml
        items:
          vip-only:
            slot: 0
            view-requirement:
              requirements:
                - type: permission
                  permission: "server.vip"
            item:
              material: DIAMOND
              name: "<aqua><bold>VIP Item"
        ```
    </Tab>
    <Tab value="view_requirement (Alias)">
        ```yaml
        items:
          vip-only:
            slot: 0
            view_requirement:
              requirements:
                - type: permission
                  permission: "server.vip"
            item:
              material: DIAMOND
              name: "<aqua><bold>VIP Item"
        ```
    </Tab>
</Tabs>

Quand les exigences échouent, le bouton `else` est affiché, ou rien.

---

### else

Le bouton affiché à la place quand ce bouton ne peut pas être vu (son `view-requirement`, `permission`, `or-permission` ou `placeholder` échoue, ou son type le masque, comme un bouton `NEXT` sur la dernière page). Il accepte toutes les clés de bouton, et reprend le slot, la page, `is-permanent`, `use-cache`, `update`, `update-master-button` et `update-on-click` de son parent quand il ne les définit pas.

```yaml
items:
  vip-button:
    slot: 0
    view-requirement:
      requirements:
        - type: permission
          permission: "vip.access"
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>VIP Content"
    else:
      item:
        material: COAL_BLOCK
        name: "<gray><bold>Locked"
        lore:
          - "<red>Requires VIP rank"
```

Un `else` peut avoir son propre `else`.

---

### permission

Le joueur doit avoir la permission pour voir le bouton. Avec une liste, toutes les permissions sont nécessaires. Alias : `permissions`. Une permission qui commence par `!` signifie que le joueur ne doit pas l'avoir.

```yaml
items:
  admin-button:
    slot: 0
    permission: "server.admin"
    item:
      material: COMMAND_BLOCK
      name: "<red><bold>Admin Panel"

  special-button:
    slot: 1
    permission:
      - "server.vip"
      - "server.premium"
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>VIP Premium"
```

---

### or-permission

Le joueur doit avoir au moins une des permissions pour voir le bouton.

<Tabs items={["or-permission","orPermissions (Alias)","or-permissions (Alias)"]}>
    <Tab value="or-permission">
        ```yaml
        items:
          staff-button:
            slot: 0
            or-permission:
              - "server.admin"
              - "server.moderator"
              - "server.helper"
            item:
              material: BOOK
              name: "<gold><bold>Staff Menu"
        ```
    </Tab>
    <Tab value="orPermissions (Alias)">
        ```yaml
        items:
          staff-button:
            slot: 0
            orPermissions:
              - "server.admin"
              - "server.moderator"
              - "server.helper"
            item:
              material: BOOK
              name: "<gold><bold>Staff Menu"
        ```
    </Tab>
    <Tab value="or-permissions (Alias)">
        ```yaml
        items:
          staff-button:
            slot: 0
            or-permissions:
              - "server.admin"
              - "server.moderator"
              - "server.helper"
            item:
              material: BOOK
              name: "<gold><bold>Staff Menu"
        ```
    </Tab>
</Tabs>

`orPermission` fonctionne aussi.

---

### placeholder

N'affiche le bouton que si un placeholder se compare bien à une valeur.

<Tabs items={["placeholder","placeHolder (Alias)"]}>
    <Tab value="placeholder">
        ```yaml
        items:
          level-button:
            slot: 0
            placeholder: "%player_level%"
            action: ">="
            value: "10"
            item:
              material: EXPERIENCE_BOTTLE
              name: "<green><bold>Level 10+ Reward"
        ```
    </Tab>
    <Tab value="placeHolder (Alias)">
        ```yaml
        items:
          level-button:
            slot: 0
            placeHolder: "%player_level%"
            action: ">="
            value: "10"
            item:
              material: EXPERIENCE_BOTTLE
              name: "<green><bold>Level 10+ Reward"
        ```
    </Tab>
</Tabs>

`target` lit le placeholder pour un autre joueur, et `math: true` évalue la valeur comme une expression mathématique.

**Actions disponibles** (nom ou alias) :

| Action | Alias | Description |
|--------|-------|-------------|
| `EQUAL_TO` | `==` | Les nombres sont égaux |
| `SUPERIOR` | `>` | Supérieur à |
| `SUPERIOR_OR_EQUAL` | `>=` | Supérieur ou égal à |
| `LOWER` | `<` | Inférieur à |
| `LOWER_OR_EQUAL` | `<=` | Inférieur ou égal à |
| `EQUALS_STRING` | `s=` | Les textes sont égaux |
| `DIFFERENT_STRING` | `s!=` | Les textes sont différents |
| `EQUALSIGNORECASE_STRING` | `s==` | Les textes sont égaux, sans tenir compte de la casse |
| `CONTAINS_STRING` | `sc` | Le texte contient la valeur |
| `BOOLEAN` | `b=` | Comparaison booléenne |

---

### placeholders

Une liste de vérifications de placeholders : le bouton est masqué si l'une d'elles échoue. Chaque entrée accepte les mêmes clés que `placeholder` (`placeholder`, `action`, `value`, `target`, `math`).

```yaml
items:
  combined-check:
    slot: 0
    placeholders:
      - placeholder: "%player_level%"
        action: SUPERIOR_OR_EQUAL
        value: "10"
      - placeholder: "%vault_eco_balance%"
        action: SUPERIOR_OR_EQUAL
        value: "500"
    item:
      material: DIAMOND
      name: "<green><bold>Level 10+ with $500+"
```

---

## Exigences de clic

### click-requirement

Décide si un clic est accepté. Le bouton reste visible. Alias : `click_requirement`, `click-requirements`, `click_requirements`, `clicks-requirement`, `clicks_requirement`, `clicks-requirements`, `clicks_requirements`.

<CalloutContainer type="warning">

<CalloutTitle>Groupes nommés obligatoires</CalloutTitle>

<CalloutDescription>
Chaque entrée directement sous `click-requirement` est un groupe au nom libre (`default`, `purchase`…). Les clés `clicks`, `requirements`, `success` et `deny` se placent **dans** un groupe.
</CalloutDescription>

</CalloutContainer>

```yaml
items:
  purchase-button:
    slot: 0
    item:
      material: DIAMOND
      name: "<aqua>Buy a diamond - $100"
    click-requirement:
      buy:
        clicks:
          - LEFT
        requirements:
          - type: placeholder
            placeholder: "%vault_eco_balance%"
            action: SUPERIOR_OR_EQUAL
            value: 100
            deny:
              - type: message
                messages:
                  - "<red>You need $100 to purchase this!"
        success:
          - type: console-command
            commands:
              - "eco take %player% 100"
              - "give %player% diamond 1"
      info:
        clicks:
          - RIGHT
        success:
          - type: message
            messages:
              - "<gray>Left-click to buy a diamond."
```

- `clicks` : les types de clics du groupe. `ALL` (ou `ANY`), ou l'absence de `clicks`, correspond au `all-clicks-type` du menu.
- Un groupe ne s'exécute que pour ses types de clics. Un type de clic nommé ici exécute le bouton même s'il n'est pas dans `all-clicks-type`.
- Les `actions` du bouton s'exécutent quand tous les groupes du type de clic ont réussi.

Pour tous les types d'exigences, `success`/`deny` et la logique `and`/`or`, voir [Exigences](../requirements).

---

## Commandes (ancien format)

<CalloutContainer type="info">

<CalloutTitle>Recommandation</CalloutTitle>

<CalloutDescription>
Préférez les [actions](./actions) `player-command` et `console-command` : elles peuvent être placées dans des exigences, retardées et combinées avec d'autres actions.
</CalloutDescription>

</CalloutContainer>

### commands

Commandes exécutées par le joueur au clic.

<Tabs items={["commands","playerCommands (Alias)","player-commands (Alias)"]}>
    <Tab value="commands">
        ```yaml
        items:
          warp-button:
            slot: 0
            commands:
              - "warp spawn"
            item:
              material: ENDER_PEARL
              name: "<green><bold>Teleport to Spawn"
        ```
    </Tab>
    <Tab value="playerCommands (Alias)">
        ```yaml
        items:
          warp-button:
            slot: 0
            playerCommands:
              - "warp spawn"
            item:
              material: ENDER_PEARL
              name: "<green><bold>Teleport to Spawn"
        ```
    </Tab>
    <Tab value="player-commands (Alias)">
        ```yaml
        items:
          warp-button:
            slot: 0
            player-commands:
              - "warp spawn"
            item:
              material: ENDER_PEARL
              name: "<green><bold>Teleport to Spawn"
        ```
    </Tab>
</Tabs>

| Clé | Alias | Description |
|-----|-------|-------------|
| `commands` | `playerCommands`, `player-commands` | Exécutées par le joueur à chaque clic |
| `left-commands` | `leftCommands`, `leftPlayerCommands`, `left-player-commands` | Exécutées par le joueur au clic gauche |
| `right-commands` | `rightCommands`, `rightPlayerCommands`, `right-player-commands` | Exécutées par le joueur au clic droit |
| `console-commands` | `consoleCommands` | Exécutées par la console à chaque clic |
| `console-left-commands` | `consoleLeftCommands` | Exécutées par la console au clic gauche |
| `console-right-commands` | `consoleRightCommands` | Exécutées par la console au clic droit |
| `console-permission-commands` | `consolePermissionCommands` | Exécutées par la console si le joueur a `console-permission` |
| `console-permission` | `consolePermission` | La permission de `console-permission-commands` |

```yaml
items:
  multi-action:
    slot: 0
    console-left-commands:
      - "give %player% iron_ingot 1"
    console-right-commands:
      - "give %player% gold_ingot 1"
    console-permission: "server.vip"
    console-permission-commands:
      - "give %player% diamond 1"
    item:
      material: CHEST
      name: "<yellow>Different rewards per click"
```

---

## Options de zMenu+

Ces clés de bouton sont ajoutées par [zMenu+](../../zmenu-plus). Sans lui, zMenu les ignore.

| Clé | Description |
|-----|-------------|
| `player-inventory` | `true` affiche le bouton dans l'inventaire du joueur (slots 0 à 35) au lieu du menu |
| `error-item` | Un item (`item`, `duration` en ticks, par défaut `20`) affiché un instant dans le slot quand un clic est refusé par une exigence de clic |
| `idle-animation` | Une animation de slot jouée sur le bouton tant que le menu reste ouvert |

```yaml
items:
  reward-item:
    slot: 0
    player-inventory: true
    item:
      material: DIAMOND_SWORD
      name: "<gold><bold>Reward Sword"

  purchase-button:
    slot: 13
    click-requirement:
      purchase:
        requirements:
          - type: placeholder
            placeholder: "%vault_eco_balance%"
            action: SUPERIOR_OR_EQUAL
            value: 1000
    item:
      material: DIAMOND
      name: "<aqua><bold>Purchase - $1000"
    error-item:
      duration: 20
      item:
        material: BARRIER
        name: "<red><bold>Insufficient Funds"
```

Les boutons de l'inventaire du joueur sont toujours marqués comme items de menu et retirés dès la fermeture du menu. Quand le joueur a un item dans un de ces slots, zMenu le met de côté et le lui rend dans son propre slot quand il quitte le menu, se déconnecte, meurt ou se reconnecte après un crash. Pour masquer les items du joueur pendant que le menu est ouvert, utilisez `clear-inventory` (voir [Configuration de l'inventaire](../inventories/inventory#clear-inventory)).

---

## Exemple complet

```yaml
items:
  shop-item:
    slot: 13
    item:
      material: DIAMOND_SWORD
      name: "<gold><bold>Diamond Sword"
      lore:
        - ""
        - "<gray>A powerful sword!"
        - ""
        - "<gray>Price: <green>$500"
        - "<gray>Your balance: <yellow>$%vault_eco_balance%"
        - ""
        - "<yellow>▸ Click to purchase"
      enchantments:
        - SHARPNESS,5
      flags:
        - HIDE_ENCHANTS
    update: true
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%vault_eco_balance%"
            action: SUPERIOR_OR_EQUAL
            value: 500
            deny:
              - type: message
                messages:
                  - "<red>You need $500 to buy this!"
              - type: sound
                sound: ENTITY_VILLAGER_NO
        success:
          - type: console-command
            commands:
              - "eco take %player% 500"
              - "give %player% diamond_sword[enchantments={sharpness:5}] 1"
          - type: message
            messages:
              - "<green>Purchase successful!"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: close
```

## Bonnes pratiques

1. **Donnez des noms clairs** à vos boutons pour faciliter la maintenance
2. **Donnez un retour** au joueur avec des sons et des messages
3. **Utilisez les exigences** pour contrôler l'accès, et `else` pour afficher les états verrouillés
4. **N'utilisez `update` que là où c'est utile** : chaque bouton mis à jour lance un minuteur tant que le menu est ouvert
5. **Ajoutez des indications dans la lore** pour expliquer ce que font les boutons

## Prochaines étapes

- Découvrez chaque [type de bouton](./types/none)
- Explorez toutes les [actions](./actions) disponibles
- Créez des [patterns](../patterns) pour des boutons réutilisables
