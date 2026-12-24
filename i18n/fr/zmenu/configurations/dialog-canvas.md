---
title: Canvas de dialogue
description: Placer des images, du texte, des boutons et des widgets au pixel près dans un dialogue
---

# Canvas de dialogue

Un canvas est un corps de [dialogue](./dialogues) qui dessine des images et du texte au pixel près. Avec lui, un dialogue peut ressembler à une vraie interface : fonds, icônes, boutons, onglets, interrupteurs, curseurs, listes avec pages, menus déroulants, fenêtres… Tout est dessiné avec des polices que zMenu génère dans un pack de ressources.

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les canvas nécessitent les dialogues (Paper 1.21.7+) et des joueurs en client **1.21.6+** qui ont chargé le pack de ressources. Les autres joueurs, et tous les joueurs Bedrock, voient le texte `fallback` du canvas à la place.
</CalloutDescription>

</CalloutContainer>

## Un premier canvas

```yaml
name: "<gold>Shop"
type: notice
can-close-with-escape: true

body:
  canvas:
    type: dialog-canvas
    width: 220
    height: 90
    fallback:
      - "<gold>Shop"
      - "<gray>Load the server resource pack to see this dialog."
    elements:
      background:
        type: panel
        texture: panels/frame      # resource-pack/textures/panels/frame.png
        border: 4
        x: 0
        y: 0
        width: 220
        height: 90
      title:
        type: text
        text: "<gold>Shop of %player%"
        x: 10
        y: 8
        width: 200
        align: center
      diamond:
        type: image
        glyph: minecraft:item/diamond
        x: 12
        y: 30
      buy:
        type: button
        x: 34
        y: 30
        width: 80
        height: 16
        text: "<green>Buy a diamond"
        hover:
          - "<gray>Costs <yellow>100</yellow> coins"
        actions:
          - type: console-command
            commands:
              - "give %player% diamond 1"

notice:
  label: "<gray>Close"
  width: 120
```

Le corps canvas accepte :

| Clé | Description |
|-----|-------------|
| `type` | `dialog-canvas` |
| `width` | Largeur en pixels, de 1 à 1014. Accepte un placeholder |
| `height` | Hauteur en pixels. Accepte un placeholder |
| `fallback` | Lignes affichées à la place du canvas aux joueurs qui ne peuvent pas le voir |
| `elements` | Les éléments, dessinés dans l'ordre où ils sont écrits |

Les positions sont en pixels depuis le coin supérieur gauche du canvas. Un dialogue dont le canvas a des boutons ou des widgets reste ouvert après un clic (son [`after-action`](./dialogues#after-action) vaut `NONE` sauf si vous le définissez).

## Le pack de ressources

zMenu écrit les polices dont les canvas ont besoin dans `plugins/zMenu/resource-pack/output`, à partir des dialogues qui les utilisent, à chaque chargement des dialogues. Les joueurs doivent recevoir ces fichiers dans leur pack de ressources. La section `dialog-canvas` de [`config.yml`](./config-yml#dialog-canvas) choisit comment :

```yaml
dialog-canvas:
  resource-pack:
    target: auto          # auto, nexo, itemsadder, craftengine, standalone, none
    auto-rebuild: false   # run /nexo reload pack, /iazip or /ce reload pack when the files changed
    standalone:
      url: ""             # where you upload zmenu-pack.zip
      required: false     # kick players who decline the pack
      prompt: "<gray>Interface of the server menus"
  require-pack: auto
  click-lifetime-seconds: 600
  download-vanilla-assets: true
```

| `target` | Ce que fait zMenu |
|----------|-------------------|
| `auto` | Utilise le plugin de pack installé (Nexo, ItemsAdder ou CraftEngine). S'il y en a plusieurs, rien tant que vous n'en choisissez pas un. S'il n'y en a aucun : `standalone` si son `url` est défini, sinon `none` |
| `nexo`, `itemsadder`, `craftengine` | Ajoute ses fichiers au pack de ce plugin. Reconstruisez le pack après un changement (zMenu vous donne la commande, ou la lance avec `auto-rebuild: true`) |
| `standalone` | Envoie `plugins/zMenu/resource-pack/zmenu-pack.zip` depuis `standalone.url`. zMenu ne l'héberge pas : renvoyez le zip à chaque fois que zMenu indique que le pack a changé |
| `none` | Vous ajoutez `zmenu-pack.zip` (ou le dossier `output`) à votre propre pack |

`require-pack` choisit quand les joueurs voient le `fallback` au lieu du canvas :

| Valeur | Description |
|--------|-------------|
| `auto` | Avec `standalone` : tant que le joueur n'a pas chargé le pack de zMenu. Avec Nexo, ItemsAdder, CraftEngine ou un pack de `server.properties` : seulement après que le joueur l'a refusé ou qu'il a échoué |
| `true` | Tant qu'aucun pack de ressources n'est signalé comme chargé |
| `false` | Jamais |

Si des images sont coupées en deux, se déplacent ou disparaissent avec un autre pack de ressources, son shader de texte utilise sans doute le même repère que zMenu : changez [`width-marker-alpha`](./config-yml#dialog-canvasresource-packwidth-marker-alpha).

### D'où viennent les images

Chaque `glyph` (et `texture`) est l'un de ceux-ci :

| Référence | Image |
|-----------|-------|
| `panels/frame` ou `zmenu:panels/frame` | `plugins/zMenu/resource-pack/textures/panels/frame.png` |
| `minecraft:item/diamond` | Une texture du client vanilla (n'importe quel chemin, sans `.png`). Rien n'est ajouté au pack |
| `nexo:<id du glyph>` | Un glyph Nexo. `nexo:icons:2` dessine la case 2 d'un glyph à plusieurs cases |
| `itemsadder:<namespace>:<id>` | Une font image ItemsAdder |
| `craftengine:<namespace>:<id>` | Une image CraftEngine. `craftengine:default:emojis:1:2` dessine la ligne 1, colonne 2 d'une grille |

Les textures de `panel`, `progress`, `tabs`, `dropdown`, `slider` et `modal` doivent être des fichiers PNG de `resource-pack/textures` (lettres minuscules, chiffres, `_`, `-`, `.` et `/`). Les images de plus de 256 pixels sont découpées en tuiles et dessinées comme une seule image.

Pour mesurer le texte de la police vanilla et dessiner les images `minecraft:`, zMenu télécharge la police et les textures du client une fois par version de Minecraft (`download-vanilla-assets`), seulement quand un canvas chargé en a besoin. Elles sont gardées dans `plugins/zMenu/cache/vanilla` et jamais ajoutées au pack.

### Polices

Le texte utilise la police vanilla, appelée `default`. Vous pouvez ajouter des polices dans `plugins/zMenu/resource-pack/fonts.yml` :

```yaml
title:
  type: ttf
  file: fonts/title.ttf   # inside the resource-pack folder
  size: 11
  oversample: 4
  shift: 0
pixel:
  type: bitmap
  file: fonts/pixel.png
  chars:
    - "ABCDEFGHIJKLMNOP"
    - "QRSTUVWXYZ012345"
  height: 8
  ascent: 7
  space-width: 4
```

Écrivez ensuite `font: title` sur un texte ou un bouton.

## Éléments

Chaque élément a un nom (sa clé) et un `type`. Les clés inconnues sont refusées, avec une erreur qui nomme le fichier du dialogue.

### text

```yaml
title:
  type: text
  text: "<gold>Welcome %player%"   # a line, or a list of lines
  x: 10
  y: 8
  width: 200            # needed by align
  align: center         # left, center, right
  font: default
```

Un texte avec `max-lines` (ou `height`) devient une boîte : son texte est coupé en lignes qui tiennent dans `width`.

| Clé | Par défaut | Description |
|-----|------------|-------------|
| `max-lines` / `height` | - | Taille de la boîte (l'un ou l'autre) |
| `wrap` | `word` | `word`, `char` ou `none` |
| `vertical-align` | `top` | `top`, `center`, `bottom` |
| `overflow` | `ellipsis` | Le texte qui ne tient pas finit par `...` |
| `line-height` | `9` | Pixels entre deux lignes |
| `escape-placeholders` | `true` | Affiche comme du texte les balises MiniMessage que donnent les placeholders. `false` les lit comme des balises |

### image

```yaml
coin:
  type: image
  glyph: itemsadder:my_pack:coin
  x: 12
  y: 30
  height: 16            # optional, draws the image at this height
```

### button

Une zone cliquable, avec une image, un texte et une infobulle facultatifs.

```yaml
buy:
  type: button
  x: 20
  y: 60
  width: 80
  height: 18            # 1 to 256
  glyph: shop/button    # optional; without it the button is invisible
  text: "<green>Buy"    # optional, centred
  font: default
  hover:
    - "<gray>Costs 100 coins"
  click-requirement: {} # optional, like inventory buttons
  actions:
    - type: message
      messages:
        - "<green>Bought!"
  refresh: true         # draw the dialog again after the actions
```

Les `actions` sont des [actions zMenu](./buttons/actions). `click-requirement` fonctionne comme sur les [boutons d'inventaire](./buttons/button). `refresh: true` rouvre le dialogue pour que le joueur voie ce qui a changé.

#### click

À la place de `actions`, `click-requirement` et `refresh`, un `button` ou un `item` peut avoir une section `click`, écrite comme un [bouton de dialogue statique](./dialogues#static-type) :

```yaml
discord:
  type: button
  x: 10
  y: 70
  width: 60
  height: 14
  text: "<aqua>Discord"
  click:
    type: static
    static-type: OPEN_URL   # OPEN_FILE, RUN_COMMAND, SUGGEST_COMMAND, COPY_TO_CLIPBOARD
    url: "https://discord.gg/example"
```

`custom-click` y est refusé : utilisez `actions`.

### item

Un item avec sa quantité et sa vraie infobulle au survol, écrit dans le [format d'item de zMenu](./items/item). Il peut exécuter des actions comme un bouton (`actions`, `click-requirement`, `refresh`, `click`).

```yaml
sword:
  type: item
  x: 262
  y: 44
  item:
    material: DIAMOND_SWORD
    name: "<aqua>Showcase blade"
    lore:
      - "<gray>Hover me"
  glyph: minecraft:item/diamond_sword   # optional, minecraft:item/<material> by default
  show-amount: true
```

Un canvas ne peut pas dessiner de modèle d'item, l'icône est donc un glyph. Donnez un `glyph` pour les blocs et les items personnalisés.

### panel

Une texture étirée à n'importe quelle taille en nine-slice : les coins gardent leur taille, les bords et le milieu sont répétés.

```yaml
background:
  type: panel
  texture: panels/dark   # resource-pack/textures/panels/dark.png
  border: 4              # size of the corners
  x: 0
  y: 0
  width: 320
  height: 180
```

### progress

La partie remplie d'une barre, à partir d'une valeur et d'un maximum.

```yaml
health:
  type: progress
  texture: bars/health_full     # resource-pack/textures/bars/health_full.png
  background: bars/health_empty # optional glyph drawn under it
  value: "%player_health%"
  max: 20                       # a number or a placeholder
  steps: 20                     # optional, one per pixel by default
  x: 10
  y: 40
```

Le pack contient une texture par palier.

### head et sprite

Dessinés en 8×8 sur une ligne de texte (clients Minecraft 1.21.9+), au y de canvas `9 × line - 1`.

```yaml
head:
  type: head
  player: "%player%"    # a name, a UUID or a placeholder; the viewer by default
  hat: true
  x: 14
  line: 5
stone:
  type: sprite
  atlas: minecraft:blocks
  sprite: block/stone
  x: 30
  line: 5
```

`head` accepte aussi `texture` (une valeur de texture de skin). Un `sprite` n'a besoin de rien dans le pack et affiche les textures des packs du joueur.

### row et column

Placent leurs `children` pour vous.

```yaml
toolbar:
  type: row
  x: 10
  y: 60
  width: 200
  height: 16
  padding: 2
  gap: 4
  align: center          # start, center, end
  justify: space-between # start, center, end, space-between
  children:
    label:
      type: text
      text: "<white>Volume"
      layout-width: grow
    minus:
      type: button
      width: 16
      height: 12
      text: "-"
```

Les enfants acceptent `layout-width` et `layout-height` : un nombre, `fit`, `grow` ou un pourcentage (`50%`). Dans une `column`, `layout-height: grow-text` rend une boîte de texte aussi haute que ses lignes.

### Placeholders dans les positions et les images

`x`, `y` et la plupart des tailles acceptent des placeholders. Un `y` en placeholder liste les valeurs qu'il peut prendre dans `y-values` (`0-40` ou `[0, 10, 20]`), car le pack contient chacune d'elles :

```yaml
fish:
  type: image
  glyph: fishing/fish
  x: "%fishing_x%"
  y: "%fishing_y%"
  y-values: 0-43
```

Les clés qui choisissent ce que contient le pack (`glyph`, `font`, `texture`, `background`) acceptent un placeholder avec la liste des valeurs qu'il peut donner, et une valeur par défaut facultative pour tout autre résultat :

```yaml
rank:
  type: image
  glyph: "ranks/%luckperms_primary_group_name%"
  glyph-values: [default, vip, mvp]
  glyph-default: ranks/default
  x: 10
  y: 10
```

## Afficher des éléments à certains joueurs

Chaque élément accepte `visible` ou `view-requirement` :

```yaml
badge:
  type: image
  glyph: badges/vip
  x: 200
  y: 8
  visible: "%canvas_tab% == shop"
vip_button:
  type: button
  x: 10
  y: 40
  width: 60
  height: 14
  text: "<gold>VIP"
  view-requirement:
    requirements:
      - type: permission
        permission: "server.vip"
```

`visible` affiche l'élément quand il donne `true`, `yes` ou `1`, ou quand sa comparaison est vraie :

| Opérateur | Exemple |
|-----------|---------|
| `==`, `!=` | `"%canvas_tab% == shop"` (texte, ou nombres quand les deux côtés en sont) |
| `>`, `>=`, `<`, `<=` | `"%player_level% >= 10"` |
| `has`, `!has` | `"%canvas_alerts% has chat"` (une liste séparée par des virgules contient la valeur) |
| `contains`, `!contains` | `"%canvas_search% contains sw"` (sans tenir compte de la casse) |

Dans une `row` ou une `column`, un enfant masqué garde sa place sauf s'il définit `collapse: true` (6 au maximum par disposition).

## État du canvas

Un canvas peut garder des valeurs pendant que le joueur clique, en mémoire uniquement (jamais dans les données joueur). Les widgets y gardent leur valeur, et ces [actions](./buttons/actions) la modifient :

| Action | Clés |
|--------|------|
| `canvas-set` | `key`, `value` |
| `canvas-toggle` | `key` (`true` ↔ `false`) |
| `canvas-cycle` | `key`, `values: [a, b, c]`, `reverse` |
| `canvas-add` | `key`, `amount` (1 par défaut, peut être négatif), `min`, `max` |
| `canvas-remove` | `key` |
| `canvas-refresh` | rouvre le dialogue pour afficher les changements |

Elles acceptent aussi `dialog` (le nom du fichier du dialogue) quand elles sont utilisées hors du dialogue, et celles qui modifient une valeur acceptent `keep` : `open` (par défaut, oubliée quand le dialogue est rouvert depuis l'extérieur) ou `session` (gardée jusqu'à la déconnexion du joueur).

Lisez une valeur avec `%canvas_<clé>%` partout dans le dialogue (canvas, champs, boutons du bas). Elle est vide quand elle n'est pas définie, donc `%canvas_tab.default:shop%` donne une valeur par défaut. Hors du dialogue, utilisez `%zmenu_canvas_<dialogue>:<clé>%`. Une valeur tapée par un joueur n'est jamais résolue par PlaceholderAPI.

```yaml
xp_plus:
  type: button
  x: 160
  y: 104
  width: 34
  height: 12
  text: "<green>+10"
  actions:
    - type: canvas-add
      key: xp
      amount: "10"
      min: 0
      max: 100
  refresh: true
```

<CalloutContainer type="warning">

<CalloutTitle>Échap et canvas-refresh</CalloutTitle>

<CalloutDescription>
Échap appuie sur le seul bouton d'un `notice`, sur le « non » d'une `confirmation` et sur les boutons de sortie. Un `canvas-refresh` à cet endroit rouvre le dialogue au lieu de le fermer : zMenu vous prévient. Utilisez plutôt `refresh: true` sur un bouton du canvas.
</CalloutDescription>

</CalloutContainer>

## Widgets

Les widgets gardent leur valeur dans l'état du canvas et redessinent le dialogue après chaque clic. Ils acceptent tous :

| Clé | Description |
|-----|-------------|
| `key` | La clé d'état (`%canvas_<clé>%`), le nom de l'élément par défaut |
| `default` | La valeur avant le premier changement, peut être un placeholder |
| `keep` | `open` (par défaut) ou `session` |
| `x`, `y` | Position |
| `enabled` | Une condition écrite comme `visible` ; quand elle est fausse, le widget ne prend aucun clic |
| `hover` | Infobulle, `%value%` est la valeur actuelle |
| `on-change` | Actions exécutées après un changement, avec `%value%` et `%previous%` |
| `escape-placeholders` | Comme sur les textes |

Les textes qu'un widget dessine (`label`, `text`…) s'écrivent comme une valeur, ou comme une section avec `text` ou `glyph` (et `glyph-disabled`), `x` et `y` relatifs au widget, `width`, `align`, `font` et `hover`.

### toggle

```yaml
music:
  type: toggle
  default: "true"
  x: 14
  y: 46
  glyph-on: widgets/toggle_on
  glyph-off: widgets/toggle_off
  label: "<white>Music"       # or label-on / label-off
```

### stepper

Un nombre avec des boutons moins et plus.

```yaml
distance:
  type: stepper
  default: "12"
  min: 2
  max: 32
  step: 2
  x: 160
  y: 62
  width: 80
  minus: widgets/minus
  plus: widgets/plus
  minus-disabled: widgets/minus_off   # optional, at the limits
  plus-disabled: widgets/plus_off
  text: "<white>%value% <gray>chunks" # text-min and text-max at the limits
```

### slider

Un nombre choisi en cliquant le long d'une piste.

```yaml
volume:
  type: slider
  default: "50"
  min: 0
  max: 100
  step: 5
  x: 160
  y: 46
  width: 90
  track: widgets/track      # texture of resource-pack/textures
  track-height: 6
  border: 2
  knob: widgets/knob
  clickable-steps: 19       # number of click areas, 21 at most by default
  text: "<white>%value%"
```

### tabs et radio

Une option parmi plusieurs. `tabs` dessine chaque option comme un panneau étiré et peut afficher des `pages` d'éléments pour l'option choisie. `radio` dessine chaque option comme un glyph et un texte.

```yaml
tabs:
  type: tabs
  key: tab
  x: 10
  y: 22
  gap: 4
  height: 14
  panel-selected: widgets/tab_on
  panel-idle: widgets/tab_off
  border: 3
  options:
    profile: { label: "<gray>Profile", label-selected: "<white>Profile", width: 67 }
    shop: { label: "<gray>Shop", label-selected: "<white>Shop", width: 67 }
  pages:
    profile:
      name: { type: text, text: "<white>%player%", x: 14, y: 45 }
    shop:
      info: { type: text, text: "<gray>Coming soon", x: 14, y: 45 }
difficulty:
  type: radio
  default: normal
  x: 14
  y: 92
  glyph-selected: widgets/radio_on
  glyph-idle: widgets/radio_off
  options:
    easy: "<green>Easy"
    normal: "<yellow>Normal"
    hard: "<red>Hard"
```

`direction` vaut `row` (tabs) ou `column` (radio) par défaut. Une option peut être un texte, ou une section avec `label`, `width`, `x`, `y`, `hover`, `label-selected` et son propre style (`panel-selected` / `panel-idle`, `glyph-selected` / `glyph-idle`).

### checklist

Plusieurs options à la fois. Sa valeur est une liste séparée par des virgules, comme `chat,sound`.

```yaml
alerts:
  type: checklist
  default: "chat"
  max: 2                       # optional
  x: 120
  y: 92
  glyph-on: widgets/checkbox_on
  glyph-off: widgets/checkbox_off
  options:
    chat: "<white>Chat"
    sound: "<white>Sound"
    title: "<white>Title"
```

### dropdown

Une boîte qui ouvre une liste d'options en dessous, avec des pages quand il y en a plus que `max-visible`. Un clic en dehors la ferme.

```yaml
language:
  type: dropdown
  default: en
  x: 60
  y: 127
  width: 110
  height: 14
  panel: widgets/dropdown
  selected-panel: widgets/dropdown_selected   # optional
  arrow: widgets/arrow_down
  option-height: 12          # 9 or more
  max-visible: 4
  options:
    en: { label: "English", hover: "<gray>Default language" }
    fr: "Français"
    de: "Deutsch"
```

Autres clés : `list-panel`, `border`, `previous-text`, `next-text`, et les parties `text` (avec `%label%`), `list` et `option-text`.

### rating

Une rangée d'étoiles remplies jusqu'à celle cliquée.

```yaml
rating:
  type: rating
  keep: session
  x: 100
  y: 127
  max: 5
  gap: 2
  glyph-on: widgets/star_on
  glyph-off: widgets/star_off
  star-hover: "<gray>Give %value% stars"
```

Avec `clear: true` (par défaut), un clic sur la dernière étoile remplie les vide toutes. Sa valeur est le nombre d'étoiles (`0` par défaut), et `stars` place chaque étoile (`[{ x: 0, y: 0 }, …]`).

### confirm

Un bouton qui demande un second clic avant d'exécuter ses actions.

```yaml
reset:
  type: confirm
  x: 14
  y: 130
  width: 140
  height: 14
  text: "<red>Reset the settings"
  text-armed: "<dark_red>Sure? Click again"
  actions:
    - type: canvas-remove
      key: music
```

Il accepte aussi `glyph`, `glyph-armed`, `click-requirement` et `refresh` (par défaut `true`).

### list

Des entrées affichées page par page, chacune dessinée avec un élément `template`. Dans le modèle, `%entry%` est l'entrée, `%index%` sa position à partir de 0 et `%number%` à partir de 1.

```yaml
goods:
  type: list
  entries: [ Diamond, Emerald, Gold ingot, Iron ingot, Redstone ]
  per-page: 4
  x: 14
  y: 46
  slot-width: 272
  slot-height: 16
  gap: 3
  template:
    type: row
    gap: 4
    align: center
    children:
      label:
        type: text
        text: "<white>%number%. %entry%"
        layout-width: grow
      buy:
        type: button
        width: 40
        height: 12
        text: "<green>Buy"
        actions:
          - type: canvas-set
            key: cart
            value: "%entry%"
        refresh: true
  empty-text: "<gray>Nothing here"
  previous: { x: 14, y: 126, width: 50, height: 12, text: "<gray>« Prev" }
  next: { x: 236, y: 126, width: 50, height: 12, text: "<gray>Next »" }
  page-text: { x: 64, y: 128, width: 172, align: center, text: "<white>%page%<gray>/%pages%" }
```

| Clé | Par défaut | Description |
|-----|------------|-------------|
| `entries` | - | Une liste, un placeholder qui donne une liste (découpée par `separator`, `,` par défaut), ou `{ source: "<plugin:clé>" }` |
| `per-page` | `4` | Entrées par page |
| `columns` | `1` | Emplacements par ligne, pour une grille |
| `slot-width`, `slot-height` | `100`, `12` | Taille d'un emplacement |
| `filter` | - | Seulement les entrées qui contiennent ce texte (sans tenir compte de la casse), comme `"%canvas_search%"` |
| `filter-on` | `%entry%` | Le texte dans lequel le filtre cherche |
| `previous`, `next` | - | Boutons de page : `x`, `y`, `width`, `height`, `text` ou `glyph` (`glyph-disabled`) |
| `page-text` | - | `x`, `y`, `width`, `align`, `text` avec `%page%` et `%pages%` |

#### Entrées fournies par un plugin

Un plugin peut fournir les entrées : `entries: { source: "myhomes:homes" }`. Dans le modèle, `%entry%` est l'identifiant d'une entrée, `%entry_<champ>%` ses champs, et `%entry_material%`, `%entry_amount%` et `%entry_item_name%` son item, tous affichés tels quels. Un élément `item` avec `item: entry` dessine l'item de l'entrée avec sa vraie infobulle.

```yaml
homes:
  type: list
  entries: { source: "myhomes:homes" }
  filter: "%canvas_search%"
  filter-on: "%entry% %entry_world%"
  per-page: 4
  x: 10
  y: 40
  slot-width: 240
  slot-height: 18
  template:
    type: row
    gap: 4
    align: center
    children:
      icon:
        type: item
        item: entry
      label:
        type: text
        text: "<white>%entry% <gray>%entry_world%"
        layout-width: grow
  empty-text: "<gray>No home"
  previous: { x: 10, y: 126, width: 50, height: 12, text: "<gray>« Prev" }
  next: { x: 200, y: 126, width: 50, height: 12, text: "<gray>Next »" }
```

Une source reçoit aussi les valeurs de l'ouverture (`%open_<clé>%`, voir [Valeurs pour une ouverture](./dialogues#valeurs-pour-une-ouverture)). Un `dropdown` prend ses options d'une source avec `options-source: "myplugin:languages"`. Les sources qu'un plugin propose sont listées par ce plugin ; en écrire une est expliqué dans les [pages développeur](../development/api-dialogs). Une source inconnue n'affiche rien et apparaît dans `/zm dialog canvas` ; une source qui échoue affiche `empty-text`.

### pages

Des pages d'éléments écrites à la main, une à la fois, avec des boutons précédent et suivant. `next-requirement` en fait un assistant : une condition par page pour avancer.

```yaml
wizard:
  type: pages
  pages:
    intro:
      text: { type: text, text: "<white>Welcome!", x: 14, y: 48 }
    rules:
      agree:
        type: checklist
        key: agree
        x: 14
        y: 62
        glyph-on: widgets/checkbox_on
        glyph-off: widgets/checkbox_off
        options:
          agreed: "<white>I agree"
    done:
      text: { type: text, text: "<green>Done.", x: 14, y: 48 }
  next-requirement:
    rules: "%canvas_agree% == agreed"
  previous: { x: 14, y: 100, width: 50, height: 12, text: "<gray>« Prev" }
  next: { x: 236, y: 100, width: 50, height: 12, text: "<gray>Next »" }
  page-text: { x: 64, y: 102, width: 172, align: center, text: "<white>Step %page%<gray>/%pages%" }
```

### modal

Une fenêtre dessinée par-dessus tout tant que sa clé vaut `true`. Rien derrière elle ne peut être cliqué ; un clic en dehors la ferme (`close-on-outside: true`, par défaut).

```yaml
buy:
  type: modal
  x: 65
  y: 65
  width: 170
  height: 70
  panel: panels/dark
  border: 4
  dim: widgets/dim        # optional layer over the whole canvas
  elements:
    question:
      type: text
      text: "<white>Buy <gold>%canvas_cart%</gold>?"
      x: 75
      y: 75
      width: 150
      align: center
    accept:
      type: button
      x: 85
      y: 106
      width: 60
      height: 14
      text: "<green>Yes"
      actions:
        - { type: canvas-set, key: bought, value: "%canvas_cart%" }
        - { type: canvas-set, key: buy, value: "false" }
      refresh: true
```

Ouvrez-la depuis un bouton avec `canvas-set` (`key: buy`, `value: "true"`) et `refresh: true`.

## Vérifier les canvas

Au chargement des dialogues, zMenu signale une fois par dialogue les erreurs de canvas : glyphs manquants, polices inconnues, éléments hors du canvas, texte coupé parce qu'il ne tient pas, lignes ou options espacées de moins de 9 pixels (les anciens clients trouvent les clics par lignes de 9 pixels).

```
/zm dialog canvas [player]
```

Permission `zmenu.dialog.canvas`. Affiche la cible du pack, le pack, ces problèmes, et pour un joueur sa version de client, s'il est sur Bedrock, l'état de son pack de ressources, s'il voit les canvas et l'état de ses canvas.

## Bon à savoir

- Les boutons d'un canvas cessent de fonctionner après `click-lifetime-seconds` (600 par défaut). Rouvrir le dialogue remet le compteur à zéro.
- Dans le texte d'un canvas, les balises MiniMessage qu'un placeholder donne sont affichées comme du texte, donc un pseudo ne peut pas ajouter de couleurs ni de clics. `escape-placeholders: false` les lit.
- Un canvas sans placeholders, boutons, têtes ni sprites est dessiné une fois et réutilisé pour tous les joueurs.
- Les plugins de pack qui ajoutent des shaders sur le texte (effets de texte ItemsAdder, shaders GIF de Nexo, plugins de HUD) peuvent casser les canvas.
- `dialog-canvas.hide-focus-outline` (expérimental, désactivé par défaut) masque le contour blanc que le client dessine autour d'un canvas après un clic. Il remplace les shaders `gui` des autres packs.
