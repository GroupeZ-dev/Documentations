---
title: Configuration d'inventaire
description: Référence complète des options de configuration d'inventaire
---


# Configuration d'inventaire

Cette page documente chaque clé d'un fichier d'inventaire dans zMenu.

## Emplacement des fichiers

Les inventaires sont stockés dans le dossier `plugins/zMenu/inventories/`. Chaque fichier YAML est un inventaire. Vous pouvez organiser les inventaires dans des sous-dossiers.

```
plugins/zMenu/inventories/
├── main_menu.yml
├── shop.yml
├── warps/
│   ├── spawn.yml
│   └── hub.yml
└── admin/
    └── admin_menu.yml
```

Par défaut, un inventaire porte le nom de son fichier, sans `.yml` et sans son dossier : `inventories/warps/spawn.yml` s'ouvre avec `/zm open spawn`. Voir [Chemins d'inventaires](#chemins-dinventaires) pour nommer les inventaires par leur chemin.

## Structure de base

```yaml
# Titre de l'inventaire
name: "<gold>Mon Inventaire"

# Taille de l'inventaire (9, 18, 27, 36, 45 ou 54)
size: 54

# Définition des boutons
items:
  nom-bouton:
    # Configuration du bouton...
```

<CalloutContainer type="info">

<CalloutTitle>Format du texte</CalloutTitle>

<CalloutDescription>
Les titres, noms d'items et lores s'écrivent en MiniMessage (`<gold>`, `<#FF5500>`, `<bold>`...). Les anciens codes couleur `&` (`&6`, `&#FF5500`) sont toujours lus.
</CalloutDescription>

</CalloutContainer>

## Options de configuration

### name

Le titre affiché en haut de l'inventaire.

<Tabs items={["Name","Name avec liste","Title"]}>
    <Tab value="Name">
        ```yaml
        name: "<gold><bold>Menu du serveur"
        ```
    </Tab>
    <Tab value="Name avec liste">
        Chaque ligne est collée à la précédente pour former un seul titre.

        ```yaml
        name:
          - "<gold><bold>Menu du serveur "
          - "<gray>Bienvenue, <white>%player%<gray> !"
        ```
    </Tab>
    <Tab value="Title">
        ```yaml
        title: "<gold><bold>Menu du serveur"
        ```
    </Tab>
</Tabs>

**Alias :** `name` et `title` sont interchangeables.

**Titres par langue :**

Utilisez `translated-name` (ou `translatedName`) pour donner un titre différent selon la langue du client. `name` est utilisé quand aucune langue ne correspond.

```yaml
name: "<gold>My Inventory"
translated-name:
  - locale: fr-fr
    name: "<gold>Mon Inventaire"
  - locale: de-de
    name: "<gold>Mein Inventar"
```

Le titre accepte les placeholders, dont ceux des pages :

```yaml
name: "<gold>Boutique <gray>(Page %page%/%max-page%)"
```

| Placeholder | Description |
|---|---|
| `%page%` | La page actuelle |
| `%max-page%` (ou `%maxPage%`) | Le nombre de pages |

---

### center-name

Centre le titre dans la fenêtre. Par défaut : `false`.

```yaml
name: "<gold><bold>Menu du serveur"
center-name: true
```

- Fonctionne dans les menus coffre et entonnoir. Le jeu place lui-même le titre des autres fenêtres : l'option n'y fait rien et un avertissement le signale.
- Le titre est mesuré avec ses placeholders, et chaque image d'une [`title-animation`](#title-animation) est centrée aussi.
- Les largeurs sont celles de la police par défaut de Minecraft : avec une autre police ou un pack de ressources, le résultat est approximatif.

---

### size

Le nombre de cases d'un inventaire `CHEST` : un multiple de 9 entre 9 et 54. Par défaut : `54`. Toute autre valeur empêche le chargement de l'inventaire, avec une erreur qui indique la taille valide la plus proche.

| Taille | Lignes |
|------|------|
| 9    | 1    |
| 18   | 2    |
| 27   | 3    |
| 36   | 4    |
| 45   | 5    |
| 54   | 6    |

```yaml
size: 54
```

Quand l'inventaire a une [`matrix`](#matrix), sa taille vient du nombre de lignes de la matrice.

---

### type

Le type d'inventaire (la fenêtre montrée au joueur). Par défaut : `CHEST`.

```yaml
type: HOPPER
```

Vous pouvez utiliser n'importe quel type d'inventaire Bukkit, par exemple `CHEST`, `DISPENSER`, `DROPPER`, `FURNACE`, `WORKBENCH`, `ENCHANTING`, `BREWING`, `ANVIL`, `BEACON`, `HOPPER`, `SHULKER_BOX`, `BARREL`, `BLAST_FURNACE`, `LECTERN`, `SMOKER`, `LOOM`, `CARTOGRAPHY`, `GRINDSTONE`, `STONECUTTER` ou `SMITHING`. `CRAFTING` et `PLAYER` ne sont pas utilisables : un inventaire qui les utilise n'est pas chargé.

<CalloutContainer type="info">

<CalloutDescription>
Pour tout type autre que `CHEST`, `size` est ignoré : le type a sa propre taille (5 pour un entonnoir, 3 pour une enclume...).
</CalloutDescription>

</CalloutContainer>

```yaml
name: "<dark_gray>Choix rapide"
type: HOPPER

items:
  option1:
    slot: 0
    item:
      material: DIAMOND
      name: "<aqua>Option 1"
```

---

### menu-type

Le genre de menu que zMenu construit. Vous n'en avez besoin que pour les types de menus ajoutés par un addon : sans cette clé, zMenu utilise le type de menu du [`type`](#type) d'inventaire (`zmenu:chest`, `zmenu:anvil`...).

```yaml
type: CHEST
menu-type: "myaddon:my_menu"
```

Le type de menu doit s'afficher dans le même type d'inventaire que `type`, sinon l'inventaire n'est pas chargé et une erreur nomme les deux. Un nom sans namespace appartient à zMenu (`chest` correspond à `zmenu:chest`).

---

### Menus enclume

Avec `type: ANVIL`, l'inventaire devient une **saisie de texte** : le joueur écrit dans le champ de renommage de l'enclume. À chaque changement du texte, zMenu exécute les requirements de `rename-requirements`, ce qui vous permet de vérifier ce que le joueur tape pendant qu'il le tape.

L'enclume a 3 cases : les deux entrées (`0` et `1`) et le résultat (`2`).

`rename-requirements` est une section de blocs de requirements nommés, chacun écrit comme un [click requirement](../requirements) (`requirements`, `success`, `deny`) :

```yaml
name: "<dark_gray>Écrivez quelque chose"
type: ANVIL

rename-requirements:
  no-admin:
    requirements:
      - type: placeholder
        placeholder: "%new_text%"
        action: CONTAINS_STRING
        value: "admin"
    deny:
      - type: message
        messages:
          - "<red>Vous ne pouvez pas utiliser ce mot !"

items:
  input:
    slot: 0
    item:
      material: PAPER
      name: "Écrivez ici"
  result:
    slot: 2
    item:
      material: NETHER_STAR
      name: "<green>Vous avez écrit : <white>%new_text%"
```

**Placeholders disponibles dans `rename-requirements` :**

| Placeholder  | Description |
|--------------|-------------|
| `%type%`     | Le genre de changement : `ADDED`, `REMOVED`, `CLEARED`, `REPLACED` ou `EQUAL` |
| `%old_text%` | Le texte avant le changement |
| `%new_text%` | Le texte actuellement dans le champ |
| `%char%`     | Le caractère ajouté ou retiré (seulement pour `ADDED` et `REMOVED`) |

Le texte suit les vérifications de l'enclume vanilla : un nom de plus de 50 caractères est ignoré, et les codes couleur et caractères de contrôle sont retirés. `%old_text%`, `%new_text%` et `%char%` sont affichés exactement comme le joueur les a tapés : leurs codes couleur, balises MiniMessage et placeholders ne sont jamais lus.

<CalloutContainer type="info">

<CalloutDescription>
L'item résultat de la case `2` est envoyé au joueur et mis à jour à chaque touche, ce qui permet d'afficher un aperçu en direct de ce qu'il tape.
</CalloutDescription>

</CalloutContainer>

---

### enable

Désactive l'inventaire sans supprimer son fichier. Par défaut : `true`. Un inventaire désactivé n'est pas chargé.

```yaml
enable: false
```

---

### update-interval

L'intervalle, en millisecondes, auquel les boutons de cet inventaire qui ont [`update: true`](../buttons/button#update) sont rafraîchis. Par défaut : `1000`. Alias : `updateInterval`.

```yaml
update-interval: 1000
```

<CalloutContainer type="info">

<CalloutDescription>
Les boutons qui utilisent des [`refresh-requirements`](../buttons/button#refresh-requirements) ont leur propre `update-interval`. Les rafraîchissements tournent sur le scheduler du joueur (compatible Folia) et s'arrêtent dès que le joueur ferme l'inventaire.
</CalloutDescription>

</CalloutContainer>

---

### settings

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Un inventaire peut changer certaines options de `config.yml` pour lui seul.
</CalloutDescription>

</CalloutContainer>

La section `settings` utilise les mêmes clés que `config.yml`. Un réglage que l'inventaire ne change pas garde la valeur de `config.yml`.

```yaml
settings:
  close-on-move: false
  close-on-damage: false
  enable-cooldown-click: true
  cooldown-click-milliseconds: 500
  all-clicks-type:
    - LEFT
    - RIGHT
```

Les réglages qu'un inventaire peut changer sont `close-on-move`, `max-move-distance`, `close-on-damage`, `enable-cooldown-click`, `cooldown-click-milliseconds`, `disable-double-click-event`, `enforce-click-types`, `skip-close-actions-on-inventory-switch`, `enable-toast`, `enable-packet-event-click-limiter`, `packet-event-click-limiter-milliseconds` et `all-clicks-type`. `all-clicks-type` décide quels clics exécutent les boutons de cet inventaire et ce que `ALL` veut dire dans ses click requirements.

Une valeur incorrecte, ou une clé qui n'est pas l'un de ces réglages, empêche le chargement de l'inventaire avec une erreur. Les addons ajoutent leurs propres réglages sous le nom de leur plugin (`settings.myaddon.max-claims`) ; un inventaire qui les utilise attend l'addon. Un [pattern](../patterns#settings) peut aussi avoir une section `settings` : l'inventaire la reprend, et sa propre section l'emporte.

`/zm settings menu [menu]` (permission `zmenu.settings.get`) affiche chaque réglage d'un inventaire, sa valeur et d'où elle vient. Voir [Réglages](../settings) pour tous les réglages.

<CalloutContainer type="warning">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`click-limiter-enabled` est remplacé par `settings.enable-packet-event-click-limiter`. L'ancienne clé fonctionne encore, avec un avertissement dans la console.
</CalloutDescription>

</CalloutContainer>

---

### title-animation

Anime le titre de l'inventaire avec plusieurs images.

<CalloutContainer type="warning">

<CalloutTitle>Prérequis</CalloutTitle>

<CalloutDescription>
Cette fonctionnalité **nécessite** [PacketEvents](https://github.com/retrooper/packetevents). Sans lui, la section `title-animation` est ignorée et un avertissement est affiché au chargement de l'inventaire.
</CalloutDescription>

</CalloutContainer>

```yaml
title-animation:
  plugin: packet-events
  titles:
    - "<aqua>Bienvenue dans le <green>Menu !"
    - "<yellow>Profitez de <white>nos <blue>fonctionnalités !"
    - "<red>Titre <gold>animé <dark_green>rotatif !"
  cycles: 5
  initial-delay: 1
  interval: 2
  time-unit: SECONDS
  show-items-after-animation: true
  item-update-interval: 1
```

| Option | Type | Défaut | Description |
|---|---|---|---|
| `plugin` | String | - | Le fournisseur d'animation de titre. zMenu enregistre `packet-events` quand PacketEvents est installé. Sans cette clé, le premier fournisseur enregistré est utilisé |
| `titles` | List | - | Les images du titre, dans l'ordre |
| `cycles` | Integer | `-1` | Nombre de cycles (`-1` ou `0` : sans fin) |
| `initial-delay` | Integer | `20` | Délai avant la première image, en `time-unit` |
| `interval` | Integer | `20` | Temps entre deux images, en `time-unit` |
| `time-unit` | String | `SECONDS` | `NANOSECONDS`, `MICROSECONDS`, `MILLISECONDS`, `SECONDS`, `MINUTES`, `HOURS` ou `DAYS` |
| `show-items-after-animation` | Boolean | `false` | N'afficher les items qu'à la fin du dernier cycle (nécessite un nombre de `cycles`) |
| `item-update-interval` | Integer | `1` | Renvoyer les items toutes les N images, tant que `show-items-after-animation` vaut `false` |

**Exemple complet :**

```yaml
name: "<gold>Chargement"
size: 27

title-animation:
  titles:
    - "<gold><bold>⏳ Chargement."
    - "<gold><bold>⏳ Chargement.."
    - "<gold><bold>⏳ Chargement..."
    - "<green><bold>✓ Bienvenue !"
  cycles: 1
  initial-delay: 0
  interval: 500
  time-unit: MILLISECONDS
  show-items-after-animation: true

items:
  content:
    slot: 13
    item:
      material: NETHER_STAR
      name: "<yellow>Contenu du menu"
```

**Exemple**
<div style={{ display: 'flex', justifyContent: 'center' }}>
  <img src="https://img.groupez.dev/zmenu/title-animation.gif" alt="Description" style={{ width: '600px', height: 'auto' }} />
</div>

---

### clear-inventory

Montre au joueur un inventaire vide tant que le menu est ouvert, et lui rend tout à la fermeture.

```yaml
clear-inventory: true
clear-inventory-type: nms
```

Alias : `clearInventory`. Par défaut : `false`.

**Cas d'utilisation :**
- Resource packs dont la texture du menu couvre tout l'écran
- Afficher des boutons dans l'inventaire du joueur sans ses propres items autour
- Empêcher toute utilisation des items du joueur tant que le menu est ouvert

### clear-inventory-type

La façon dont l'inventaire est vidé. Par défaut : `default`. La valeur est lue sans tenir compte de la casse, et `-` équivaut à `_` (`PACKET_EVENT`, `packet_event` et `packet-event` sont identiques).

| Type | Ce qui se passe |
|---|---|
| `nms` | **Recommandé.** Les items ne quittent jamais l'inventaire du joueur : on lui montre seulement un inventaire vide. Rien n'a besoin d'être rendu. Aucun autre plugin n'est nécessaire, et cela fonctionne sur tous les serveurs supportés (Paper 1.21.4 à 26.x, Folia). Sur un serveur où cela ne peut pas fonctionner, un avertissement est affiché au démarrage et les menus qui l'utilisent fonctionnent comme `default`. |
| `default` | Les items sont retirés de l'inventaire tant que le menu est ouvert, puis rendus à la fermeture. |
| `packet_event` | Comme `nms`, via [PacketEvents](https://github.com/retrooper/packetevents) (nécessite le plugin PacketEvents). |

Un type inconnu revient à `default` (avec une erreur quand `enable-debug` est activé).

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`nms` est nouveau. Le menu d'exemple `inventories/examples/hidden_inventory.yml` l'utilise : ouvrez-le avec `/zm open hidden_inventory`.
</CalloutDescription>

</CalloutContainer>

#### Ce que deviennent les items du joueur

Avec `default`, l'inventaire vidé est gardé **dans les données du joueur**, sauvegardées par le serveur avec l'inventaire lui-même. zMenu le rend dans les mêmes cases quand le joueur ferme le menu, passe à un autre menu, se déconnecte, meurt, ou quand le serveur s'arrête. Après un crash, la copie est rendue quand le joueur se reconnecte. Les items reçus pendant que le menu était ouvert sont conservés. Cela fonctionne aussi avec `storage-type: NONE`.

- Les items qui ne rentrent pas ne sont jamais jetés au sol : ils attendent dans les données du joueur et reviennent dès qu'il y a de la place (à la connexion ou à la fermeture d'un menu). Le joueur peut les récupérer avec `/zm inventory claim`.
- Un item qui ne peut plus être lu (retour à une version antérieure du serveur, plugin d'items retiré) est mis de côté, jamais supprimé.
- Si le serveur a déjà rendu l'inventaire de lui-même, la copie n'est pas rendue deux fois : elle est mise de côté comme doublon suspect, et notée dans la console.

Le staff peut vérifier et corriger cela avec `/zm inventory` :

| Commande | Permission | Description |
|---|---|---|
| `/zm inventory inspect <player>` | `zmenu.inventory.inspect` | Affiche l'inventaire vidé, les items en attente de place, les items illisibles et les copies mises de côté |
| `/zm inventory restore <player> <aside\|quarantine\|pending>` | `zmenu.inventory.restore` | `aside` rend les copies mises de côté (à lancer deux fois pour confirmer), `quarantine` réessaie les items illisibles, `pending` les items en attente de place |
| `/zm inventory claim` | `zmenu.inventory.claim` | Donne à l'expéditeur ses propres items en attente de place |

Avec `nms` et `packet_event`, rien n'est retiré, donc rien n'a besoin d'être rendu.

---

### cancel-item-pickup

Empêche les joueurs de ramasser des items tant que l'inventaire est ouvert. Alias : `cancelItemPickup`. Par défaut : `false`.

```yaml
cancel-item-pickup: true
```

---

### prevent-close

Affiche à nouveau le menu quand le joueur le ferme avec Échap ou la touche d'inventaire. Par défaut : `false`.

```yaml
prevent-close: true

items:
  accept:
    slot: 13
    item:
      material: LIME_DYE
      name: "<green>J'accepte les règles"
    actions:
      - type: close
```

Le client ferme la fenêtre avant que le serveur le sache, le menu peut donc clignoter. Le menu se ferme quand même :

- avec un bouton, une action, un autre menu, un autre plugin, une téléportation ou une mort,
- pour un joueur avec la permission `zmenu.prevent-close.bypass` (donnée à personne par défaut),
- quand le joueur le ferme plus de 10 fois en 5 secondes.

Donnez au menu un bouton qui le ferme ou qui en ouvre un autre : un avertissement est affiché quand rien dans le menu ne le fait.

---

### target-player-name-placeholder

Le placeholder qui donne le nom du joueur ciblé, utilisé pour les têtes et les textes des boutons quand l'inventaire est ouvert pour un autre joueur. Alias : `target_player_name_placeholder`. Par défaut : `%player_name%`.

```yaml
name: "<gold>Profil de %target%"
target-player-name-placeholder: "%target%"

items:
  info:
    slot: 13
    item:
      material: PLAYER_HEAD
      name: "<yellow>%target%"
```

---

### fill-item

Un item placé dans chaque case qu'aucun bouton n'utilise.

<Tabs items={["fill-item","fillItem"]}>
    <Tab value="fill-item">
        ```yaml
        fill-item:
          material: BLACK_STAINED_GLASS_PANE
          name: " "
        ```
    </Tab>
    <Tab value="fillItem">
        ```yaml
        fillItem:
          material: BLACK_STAINED_GLASS_PANE
          name: " "
        ```
    </Tab>
</Tabs>

**Alias :** `fill-item` et `fillItem` sont interchangeables. Ajoutez `use-cache: false` dans la section quand l'item change d'un joueur à l'autre (par défaut : `true`).

---

### patterns

Ajoute les boutons d'un ou plusieurs [patterns](../patterns) à cet inventaire. La liste ne prend que des noms de patterns (la clé `name` du fichier de pattern).

```yaml
patterns:
  - "navigation_bar"
  - "border_pattern"
```

Un inventaire qui utilise un pattern pas encore chargé l'attend. Les `settings` d'un pattern s'appliquent aussi à l'inventaire.

---

### action-patterns

Ajoute les actions d'un ou plusieurs [patterns d'actions](../patterns#patterns-dactions) aux boutons de cet inventaire. Les patterns d'actions sont des fichiers du dossier `plugins/zMenu/actions_patterns/`.

```yaml
action-patterns:
  - "default-actions"
```

---

### matrix

Dessine la disposition de l'inventaire avec des caractères. Chaque ligne est une rangée de 9 caractères, chaque caractère est un bouton de `items`, et les espaces sont des cases vides. La taille de l'inventaire est le nombre de lignes × 9.

```yaml
matrix:
  - "AAAAAAAAA"
  - "A       A"
  - "A   B   A"
  - "A       A"
  - "AAAAAAAAA"

items:
  A:
    item:
      material: BLACK_STAINED_GLASS_PANE
      name: " "
  B:
    item:
      material: DIAMOND
      name: "<aqua>Item central"
```

---

### items

Les boutons de l'inventaire.

```yaml
items:
  my-button:
    slot: 0
    item:
      material: DIAMOND
      name: "<aqua>Diamant"
    actions:
      - type: message
        messages:
          - "<green>Vous avez cliqué sur le diamant !"
```

Voir [Configuration des boutons](../buttons/button) pour toutes les options des boutons.

---

### open-requirement

Requirements vérifiés avant l'ouverture de l'inventaire. S'ils ne sont pas remplis, l'inventaire ne s'ouvre pas et les actions `deny` sont exécutées.

<Tabs items={["open-requirement","open_requirement"]}>
    <Tab value="open-requirement">
        ```yaml
        open-requirement:
          requirements:
            - type: permission
              permission: "myserver.premium"
          deny:
            - type: message
              messages:
                - "<red>Il vous faut le grade premium pour ouvrir ce menu !"
        ```
    </Tab>
    <Tab value="open_requirement">
        ```yaml
        open_requirement:
          requirements:
            - type: permission
              permission: "myserver.premium"
        ```
    </Tab>
</Tabs>

**Alias :** `open_requirement` et `open-requirement` sont interchangeables. Voir [Requirements](../requirements).

<CalloutContainer type="warning">

<CalloutDescription>
Un inventaire n'a pas de `view-requirement` : cette clé n'existe que sur les boutons. Utilisez `open-requirement` pour limiter qui peut ouvrir un inventaire.
</CalloutDescription>

</CalloutContainer>

---

### open-actions

Actions exécutées à l'ouverture de l'inventaire.

```yaml
open-actions:
  - type: sound
    sound: ENTITY_EXPERIENCE_ORB_PICKUP
  - type: message
    messages:
      - "<green>Bienvenue dans le menu !"
```

### close-actions

Actions exécutées à la fermeture de l'inventaire.

```yaml
close-actions:
  - type: message
    messages:
      - "<gray>Merci de votre visite !"
```

Quand le joueur passe d'un inventaire zMenu à un autre, les actions de fermeture dont le type figure dans `skip-close-actions-on-inventory-switch` (dans `config.yml` ou dans les [`settings`](#settings) de l'inventaire) ne sont pas exécutées. Voir [Actions](../buttons/actions) pour toutes les actions.

---

### inventory-replacement

Envoie les joueurs Bedrock vers un formulaire Bedrock (ou vers un autre inventaire) quand ils ouvrent cet inventaire. Les joueurs Java voient l'inventaire normalement.

<CalloutContainer type="warning">

<CalloutTitle>Prérequis</CalloutTitle>

<CalloutDescription>
Cette fonctionnalité nécessite **Geyser** ou **Floodgate**.
</CalloutDescription>

</CalloutContainer>

```yaml
inventory-replacement:
  name: "shop-form"
  plugin: "zMenu"
  pages:
    - 1
```

| Option | Type | Défaut | Description |
|--------|------|---------|-------------|
| `name` | String | - | Le formulaire Bedrock (ou l'inventaire) à ouvrir |
| `plugin` | String | `zMenu` | Le plugin qui possède le formulaire |
| `pages` | List | vide | Ne rediriger que sur ces pages (vide : toutes les pages) |
| `mode` | String | `CUMULUS` | `CUMULUS` : ouvre un formulaire Bedrock. `CHEST` : ouvre plutôt l'inventaire zMenu nommé `name` |

Voir [Formulaires Bedrock](../bedrock).

---

### open-with-item

Un item qui ouvre cet inventaire quand le joueur clique avec.

```yaml
open-with-item:
  item:
    material: COMPASS
    name: "<gold><bold>Menu"
    lore:
      - "<gray>Clic droit pour ouvrir"
  clicks:
    - RIGHT
    - SHIFT_RIGHT
```

**Alias :** `open-with-item` et `openWithItem` sont interchangeables.

| Option | Type | Défaut | Description |
|---|---|---|---|
| `item` | Section | aucun | L'[item](../items/item). |
| `item-id` | Texte | aucun | Utilise un [item personnalisé](../items/custom-items) à la place de `item`, voir [plus bas](#utiliser-un-item-personnalisé). |
| `clicks` | Liste | `RIGHT`, `SHIFT_RIGHT` | Les clics qui ouvrent l'inventaire : `LEFT`, `RIGHT`, `SHIFT_LEFT`, `SHIFT_RIGHT` ou `ALL`. Les variantes `SHIFT_` sont pour un joueur accroupi. |
| `target` | Texte | `both` | Ce que le joueur doit cliquer : `air`, `block`, `entity` (une créature, un joueur, un support d'armure...), `both` (air et bloc) ou `any` (tout). |
| `hand` | Texte | `any` | La main qui tient l'item : `main` (principale), `off` (secondaire) ou `any` (les deux). |
| `type` | Texte | `full` | La façon dont l'item tenu est reconnu, voir [plus bas](#comment-litem-est-reconnu). |
| `priority` | Entier | `0` | Quand le même item ouvre plusieurs inventaires, celui qui a la plus haute priorité s'ouvre. À priorité égale, le premier par ordre de nom s'ouvre et un avertissement s'affiche dans la console. |
| `page` | Entier | `1` | La page à ouvrir. |
| `data` | Section | aucun | Des valeurs données à l'inventaire, lues dedans avec `%open_<clé>%`. Les placeholders sont acceptés. |
| `uses` | Entier | aucun | Le nombre de fois où l'item ouvre l'inventaire avant de disparaître, voir [plus bas](#utilisations-limitées). |
| `last-use-actions` | Liste | aucun | [Actions](../buttons/actions) exécutées quand l'item ouvre l'inventaire pour la dernière fois. |
| `cooldown` | Nombre | `0` | Secondes à attendre avant que l'item ouvre de nouveau l'inventaire, voir [plus bas](#temps-dattente). |
| `cooldown-actions` | Liste | aucun | [Actions](../buttons/actions) exécutées quand le joueur clique trop tôt. `%cooldown%` est le nombre de secondes restantes. |
| `show-cooldown` | Booléen | `false` | Montre l'attente sur l'item avec un voile gris, comme sur une perle de l'Ender. |
| `convert` | Booléen | `true` | Donne le [tag caché](#le-tag-caché) à un item qui n'en a pas à son premier clic. Mettez `false` quand un autre plugin donne l'item et le cherche dans l'inventaire : avec le tag, c'est un item différent pour ce plugin. |
| `usable` | Booléen | `false` | Permet aux joueurs de poser, manger, lancer ou utiliser l'item dans un craft. |
| `live-text` | Booléen | `true` | Garde à jour les placeholders du nom et du lore, y compris ceux des [composants](../items/components) `item-name`, `custom-name` et `lore`. Avec `false`, ils sont lus une seule fois, quand l'item est donné, et l'item garde ce texte, même si vous modifiez le nom ou le lore dans le fichier. |

Une erreur dans une option est signalée dans la console avec le fichier et les valeurs possibles.

```yaml
# Clic droit sur un joueur ou une créature avec la main principale
open-with-item:
  item:
    material: BOOK
    name: "<gold>Signalement"
  clicks: [RIGHT]
  target: entity
  hand: main
  page: 2
  data:
    from: book     # %open_from% dans l'inventaire
```

- Avec `target: entity` ou `any`, le clic ne fait rien d'autre : un villageois n'ouvre pas ses échanges, et une créature frappée avec `LEFT` n'est pas blessée.
- Minecraft envoie aussi un clic droit sur une entité qui n'en fait rien, comme une vache, comme un clic dans l'air. `both` ouvre donc l'inventaire dans ce cas.
- Minecraft n'envoie un clic gauche dans l'air que si aucun bloc n'est à portée, pas même de l'herbe. Gardez `target: both` pour accepter tous les clics gauches.
- La main secondaire ne fait que des clics droits.
- Un clic refusé par un autre plugin, par exemple dans une zone protégée, n'ouvre pas l'inventaire.

**Les fichiers faits avant la 1.2.0.0** utilisent `actions` avec `RIGHT_CLICK_AIR`, `RIGHT_CLICK_BLOCK`, `LEFT_CLICK_AIR` et `LEFT_CLICK_BLOCK`. Ils fonctionnent toujours et ouvrent l'inventaire avec les mêmes clics. `actions` n'est pas utilisé quand `clicks`, `target` ou `hand` est présent.

#### Comment l'item est reconnu

`type` indique comment l'item tenu est comparé à `item`. Avec `full`, l'item entier doit correspondre. Les autres comparaisons sont `material`, `name`, `lore`, `modelId` et `itemModel`. Un type inconnu est signalé dans la console et lu comme `full`. Deux autres types existent ici :

- `tag` : seuls les items donnés par zMenu ouvrent l'inventaire.
- `rule` : tous les items acceptés par la section `rule` l'ouvrent, voir [Règles d'items](../item-rules).

```yaml
open-with-item:
  item:
    material: COMPASS
    name: "<gold>Menu"
  type: rule
  rule:
    type: material
    materials:
      - COMPASS
      - CLOCK
```

#### Utiliser un item personnalisé

Avec `item-id`, l'inventaire s'ouvre avec un [item personnalisé](../items/custom-items) du dossier `items/`. L'item garde ses [mécaniques](../items/mechanics) : donnez-le à la connexion ou bloquez-le dans un emplacement avec `itemjoin`, par exemple.

```yaml
open-with-item:
  item-id: server-guide
```

- L'item est reconnu par son identifiant uniquement. `type`, `convert` et `live-text` ne sont pas utilisés.
- Il ne peut pas être posé, mangé, lancé ou utilisé dans un craft, sauf avec `usable: true`.
- Quand l'item a aussi une mécanique `on-click`, elle répond en premier : l'inventaire s'ouvre avec les clics qu'elle n'utilise pas.

#### Temps d'attente

```yaml
open-with-item:
  item:
    material: PAPER
    name: "<gold>Ticket de boutique"
  cooldown: 10
  show-cooldown: true
  cooldown-actions:
    - type: message
      messages:
        - "<red>Attendez %cooldown% secondes."
```

- Chaque joueur a un temps d'attente par inventaire. Il est oublié quand le joueur quitte le serveur.
- Il commence quand l'inventaire s'ouvre. Quand l'`open-requirement` refuse le joueur, rien ne commence.
- `0.5` vaut une demi-seconde. `%cooldown%` est arrondi à la seconde supérieure.
- Le voile couvre seulement les items de cet inventaire, pas les autres items du même matériau. Les items que les joueurs ont déjà le montrent une fois mis à jour, voir [le tag caché](#le-tag-caché).
- Un item sans le tag ne montre pas de voile, sauf avec `type: material` : tous les items de ce matériau deviennent alors gris.
- Un item avec un [composant](../items/components) `use-cooldown` et son propre `cooldown-group` garde ce groupe. Tous les items du groupe deviennent alors gris ensemble.

#### Utilisations limitées

```yaml
open-with-item:
  item:
    material: PAPER
    name: "<gold>Ticket de boutique <gray>(%uses% restantes)"
  uses: 3
  last-use-actions:
    - type: message
      messages:
        - "<gray>C'était votre dernier ticket."
```

- `%uses%` est le nombre d'utilisations restantes et `%max-uses%` celui d'un item neuf. Les deux marchent dans le nom et le lore, aussi ceux d'un item personnalisé (`item-id`).
- Une utilisation est dépensée seulement quand le joueur voit l'inventaire. Elle est rendue quand l'ouverture échoue, ou quand le joueur part ou meurt juste avant. S'il n'y a pas de place pour l'item, le joueur le récupère en fermant son prochain inventaire ou en revenant sur le serveur.
- Dans une pile, un seul item est utilisé à la fois. La première utilisation met cet item dans la main, et le reste de la pile va dans un emplacement libre, ou au sol quand l'inventaire est plein.
- Le compte est enregistré sur l'item : il reste après un rechargement, ou quand l'item change de joueur. Si vous baissez `uses` dans le fichier, les items qui ont plus d'utilisations descendent au nouveau nombre.
- Les items que les joueurs ont déjà commencent avec toutes leurs utilisations. Il faut pour cela le type `full`, `convert`, et un item avec un nom, un lore ou un modèle. Sinon, seuls les items donnés par zMenu ouvrent l'inventaire, et un avertissement s'affiche dans la console.
- Avec `live-text: false`, le nom et le lore sont lus de nouveau après chaque utilisation.
- Les joueurs en mode créatif peuvent copier n'importe quel item, avec ses utilisations. Aucun plugin ne peut l'empêcher.

#### Donner l'item

Donnez l'item à un joueur avec :
```
/zm giveopenitem <inventory> <player> [amount] [uses]
```

`uses` donne des items avec moins d'[utilisations](#utilisations-limitées) restantes que les nouveaux. Un bouton peut aussi donner l'item, avec l'action [`open_item`](../buttons/actions#open_item).

Les [dialogues](../dialogues#open-with-item) et les [formulaires Bedrock](../bedrock#open-with-item) peuvent aussi avoir un `open-with-item`.

Ce qui ne rentre pas dans l'inventaire tombe aux pieds du joueur.

#### Le tag caché

Un item donné par zMenu porte un tag caché avec le nom de son inventaire :

- Il continue d'ouvrir l'inventaire quand un placeholder de son nom ou de son lore change, ou quand vous modifiez l'item dans le fichier.
- Les placeholders de son nom et de son lore sont relus quand le joueur s'arrête ou ouvre son inventaire en marchant, ouvre un coffre ou un menu, clique dans un inventaire ou change d'emplacement en main. Seul le texte envoyé au joueur change, jamais le vrai item. Minecraft ne prévient pas le serveur quand un joueur survole un item : une valeur qui change pendant que le joueur reste immobile est mise à jour au prochain de ces moments.
- Il prend son apparence actuelle quand le joueur se connecte et après un reload. Tout autre changement fait sur lui, comme un enchantement, est alors perdu. Un item qui contient d'autres items, comme un sac rempli, est laissé tel quel.
- Il n'est pas posé, mangé, lancé, utilisé dans un craft, ni donné à un bloc ou à une créature par erreur. Un coffre cliqué avec lui s'ouvre toujours. Avec `usable: true`, il s'utilise comme n'importe quel item, et son apparence n'est plus mise à jour.

Les items sans tag, donnés avant cette version ou par un autre plugin, sont reconnus avec `type`. Ils reçoivent le tag la première fois qu'un joueur clique avec, même si ce clic n'ouvre pas l'inventaire, quand ces deux conditions sont vraies :

- `type` vaut `full`.
- `item` a un nom, un lore ou un modèle. Une boussole ordinaire ne reçoit jamais le tag.

Les options `convert`, `usable` et `live-text` changent ce comportement.

---

### local-placeholders

Des valeurs écrites une fois et utilisables partout dans le fichier sous la forme `%clé%`. Elles sont remplacées au chargement du fichier et ne s'appliquent qu'à ce fichier.

```yaml
local-placeholders:
  server-ip: "play.myserver.com"
  discord: "discord.gg/myserver"

items:
  info:
    slot: 4
    item:
      material: BOOK
      lore:
        - "<gray>IP : <white>%server-ip%"
        - "<gray>Discord : <white>%discord%"
```

Pour des valeurs partagées par tous les fichiers, utilisez les [placeholders globaux](../global-placeholders).

---

## Animations de cases

Les inventaires peuvent révéler leurs items un par un à l'ouverture (`open-animation`), les retirer à la fermeture (`close-animation`) et animer des boutons tant que le menu reste ouvert (`idle-animation`). zMenu fournit le moteur d'animation et le dossier `plugins/zMenu/animations/` (`fancy_open`, `glint`, `heartbeat`, `pulse`, `sparkle`, `wave_in`), mais ces clés ne sont lues dans les fichiers de menus que par [zMenu+](../../zmenu-plus).

`/zm resetanimation <player> [menu]` (permission `zmenu.animation.reset`) permet de rejouer une animation qui ne se joue qu'une fois, ou qui a un délai.

---

## Chemins d'inventaires

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`enable-inventory-paths` dans `config.yml` (par défaut `false`, rien ne change tant que l'option est désactivée).
</CalloutDescription>

</CalloutContainer>

Avec `enable-inventory-paths: true`, un inventaire est nommé par son chemin dans le dossier `inventories`, sans `.yml` :

| Fichier | Nom |
|---|---|
| `inventories/shop.yml` | `shop` |
| `inventories/admin/shop.yml` | `admin/shop` |

Ce nom est utilisé partout : `/zm open admin/shop`, `/zm giveopenitem`, `/zm reload inventory`, l'action et le bouton `inventory`, les commandes. Plusieurs fichiers de même nom dans des dossiers différents sont alors tous chargés.

- Le nom du fichier seul n'ouvre plus un inventaire d'un sous-dossier.
- Un nom sans plugin ne désigne qu'un inventaire de zMenu. Un inventaire d'un autre plugin s'écrit `plugin:nom` (`zEssentials:baltop`).
- Le préfixe `zMenu:` accepte aussi un chemin : `zMenu:admin/shop`.

L'option s'applique au chargement des inventaires : `/zm reload` et `/zm reload config` les rechargent quand elle a changé. Les patterns et patterns d'actions sont nommés par leur clé `name`, leurs dossiers n'ont donc jamais d'importance.

---

## Valeurs pour une ouverture

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
L'action `inventory` accepte une section `data`.
</CalloutDescription>

</CalloutContainer>

L'action `inventory` peut donner des valeurs à l'inventaire qu'elle ouvre. L'inventaire les lit sous la forme `%open_<clé>%` dans son titre, ses items et ses actions :

```yaml
actions:
  - type: inventory
    inventory: "player_profile"
    data:
      target: "%player_name%"
      reason: "report"
```

```yaml
# player_profile.yml
name: "<gold>Profil de %open_target%"
```

- Les valeurs sont affichées exactement comme écrites, jamais lues comme des couleurs, des balises MiniMessage ou des placeholders : un nom de joueur ou de home y est donc sans risque. Les placeholders des valeurs de `data` elles-mêmes sont résolus quand l'action s'exécute.
- Elles sont conservées entre les pages et les rafraîchissements, et les actions `back` et `home` redonnent à un inventaire les valeurs avec lesquelles il a été ouvert.
- `%zmenu_open_<clé>%` les lit pour le menu ouvert par le joueur depuis n'importe où ailleurs (un scoreboard, un autre plugin).
- Contrairement à `arguments`, qui fixent des valeurs du joueur pour tous les menus, elles n'appartiennent qu'à cette ouverture.

---

## Exemple complet

```yaml
name: "<gold><bold>Menu du serveur <gray>(<white>%page%<gray>/<white>%max-page%<gray>)"
size: 54
update-interval: 2000

settings:
  close-on-damage: false

fill-item:
  material: GRAY_STAINED_GLASS_PANE
  name: " "

patterns:
  - "navigation"

open-requirement:
  requirements:
    - type: permission
      permission: "server.menu.use"
  deny:
    - type: message
      messages:
        - "<red>Vous n'avez pas la permission d'utiliser ce menu !"

open-actions:
  - type: sound
    sound: BLOCK_CHEST_OPEN
    pitch: 1.2

close-actions:
  - type: sound
    sound: BLOCK_CHEST_CLOSE

local-placeholders:
  menu-version: "1.0"

items:
  title:
    slot: 4
    item:
      material: NETHER_STAR
      name: "<gold><bold>Menu du serveur"
      lore:
        - "<dark_gray>Version %menu-version%"
        - ""
        - "<gray>Bienvenue, <white>%player%<gray> !"

  teleports:
    slot: 20
    item:
      material: ENDER_PEARL
      name: "<aqua><bold>Téléportations"
    actions:
      - type: inventory
        inventory: "teleports_menu"

  shop:
    slot: 22
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Boutique"
    actions:
      - type: inventory
        inventory: "shop_menu"

  close:
    slot: 49
    item:
      material: BARRIER
      name: "<red><bold>Fermer"
    actions:
      - type: close
```

## Inventaires à plusieurs pages

zMenu crée des pages quand des boutons utilisent `page` ou quand un bouton a plus d'éléments que de cases :

```yaml
items:
  shop-item:
    slots:
      - 10-16
      - 19-25
      - 28-34
    item:
      material: DIAMOND
```

Utilisez les types de boutons `NEXT` et `PREVIOUS` pour changer de page. Voir [Types de boutons](../buttons/types/next).

## Bonnes pratiques

1. **Organisez vos inventaires** en sous-dossiers par catégorie
2. **Utilisez les patterns** pour les éléments répétés comme les bordures
3. **Utilisez les placeholders locaux** pour les valeurs utilisées plusieurs fois dans un fichier
4. **Utilisez `clear-inventory-type: nms`** quand vous cachez l'inventaire du joueur
5. **Testez avec `/zm reload inventory <name>`** pour itérer rapidement
6. **Adaptez la taille** : n'utilisez pas 54 cases si 27 suffisent

## Étapes suivantes

- Apprenez à [créer un inventaire](./create-inventory) pas à pas
- Configurez les [boutons](../buttons/button) de votre inventaire
- Ajoutez des [actions](../buttons/actions) pour rendre les boutons interactifs
