---
title: Dialog canvases
description: Draw images, text, buttons and widgets at pixel positions inside a dialog
---

# Dialog canvases

A canvas is a [dialog](./dialogues) body that draws images and text at pixel positions. With it, a dialog can look like a real interface: backgrounds, icons, buttons, tabs, toggles, sliders, lists with pages, dropdowns, popup windows… Everything is drawn with fonts that zMenu generates into a resource pack.

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Canvases need dialogs (Paper 1.21.7+) and players on a **1.21.6+** client who loaded the resource pack. Other players, and every Bedrock player, see the `fallback` text of the canvas instead.
</CalloutDescription>

</CalloutContainer>

## A first canvas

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

The canvas body takes:

| Key | Description |
|-----|-------------|
| `type` | `dialog-canvas` |
| `width` | Width in pixels, 1 to 1014. Accepts a placeholder |
| `height` | Height in pixels. Accepts a placeholder |
| `fallback` | Lines shown instead of the canvas to players who cannot see it |
| `elements` | The elements, drawn in the order they are written |
| `item-render` | `glyph` (default) or `item`: how its [`item`](#item) elements are drawn when they do not say it themselves |

Positions are in pixels from the top left corner of the canvas. A dialog whose canvas has buttons or widgets stays open after a click (its [`after-action`](./dialogues#after-action) is `NONE` unless you set it).

## The resource pack

zMenu writes the fonts the canvases need into `plugins/zMenu/resource-pack/output`, from the dialogs that use them, every time dialogs load. Players must get these files in their resource pack. The `dialog-canvas` section of [`config.yml`](./config-yml#dialog-canvas) chooses how:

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

| `target` | What zMenu does |
|----------|-----------------|
| `auto` | Uses the pack plugin installed (Nexo, ItemsAdder or CraftEngine). With several, nothing until you choose one. With none: `standalone` when its `url` is set, else `none` |
| `nexo`, `itemsadder`, `craftengine` | Adds its files to the pack of that plugin. Rebuild the pack after a change (zMenu tells you the command, or runs it with `auto-rebuild: true`) |
| `standalone` | Sends `plugins/zMenu/resource-pack/zmenu-pack.zip` from `standalone.url`. zMenu does not host it: upload the zip again each time zMenu says the pack changed |
| `none` | You add `zmenu-pack.zip` (or the `output` folder) to your own pack |

`require-pack` chooses when players see the `fallback` instead of the canvas:

| Value | Description |
|-------|-------------|
| `auto` | With `standalone`: until the player loaded zMenu's pack. With Nexo, ItemsAdder, CraftEngine or a pack of `server.properties`: only after the player declined it or it failed |
| `true` | Until a resource pack is reported loaded |
| `false` | Never |

If images are cut in half, move or disappear with another resource pack, its text shader probably uses the same marker as zMenu: change [`width-marker-alpha`](./config-yml#dialog-canvasresource-packwidth-marker-alpha).

### Where images come from

Every `glyph` (and `texture`) is one of these:

| Reference | Image |
|-----------|-------|
| `panels/frame` or `zmenu:panels/frame` | `plugins/zMenu/resource-pack/textures/panels/frame.png` |
| `minecraft:item/diamond` | A texture of the vanilla client (any path, without `.png`). Nothing is added to the pack |
| `nexo:<glyph id>` | A Nexo glyph. `nexo:icons:2` draws cell 2 of a multi-bitmap glyph |
| `itemsadder:<namespace>:<id>` | An ItemsAdder font image |
| `craftengine:<namespace>:<id>` | A CraftEngine image. `craftengine:default:emojis:1:2` draws row 1, column 2 of a grid |

`panel`, `progress`, `tabs`, `dropdown`, `slider` and `modal` textures must be PNG files of `resource-pack/textures` (lowercase letters, digits, `_`, `-`, `.` and `/`). Images larger than 256 pixels are cut into tiles and drawn as one image.

To measure text in the vanilla font and draw `minecraft:` images, zMenu downloads the client's font and textures once per Minecraft version (`download-vanilla-assets`), only when a loaded canvas needs them. They are kept in `plugins/zMenu/cache/vanilla` and never added to the pack.

### Fonts

Text uses the vanilla font, called `default`. You can add fonts in `plugins/zMenu/resource-pack/fonts.yml`:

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

Then write `font: title` on a text or a button.

## Elements

Every element has a name (its key) and a `type`. Unknown keys are refused, with an error that names the dialog file.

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

A text with `max-lines` (or `height`) becomes a box: its text is broken into lines that fit `width`.

| Key | Default | Description |
|-----|---------|-------------|
| `max-lines` / `height` | - | Size of the box (one of the two) |
| `wrap` | `word` | `word`, `char` or `none` |
| `vertical-align` | `top` | `top`, `center`, `bottom` |
| `overflow` | `ellipsis` | Text that does not fit ends with `...` |
| `line-height` | `9` | Pixels between two lines |
| `escape-placeholders` | `true` | Show the MiniMessage tags that placeholders give as text. `false` reads them as tags |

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

A click area, with an optional image, label and tooltip.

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

`actions` are [zMenu actions](./buttons/actions). `click-requirement` works like on [inventory buttons](./buttons/button). `refresh: true` opens the dialog again so the player sees what changed.

#### click

Instead of `actions`, `click-requirement` and `refresh`, a `button` or an `item` can take a `click` section, written like a [static dialog button](./dialogues#static-type):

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

`custom-click` is refused there: use `actions`.

### item

An item with its amount and its real tooltip on hover, written in the [zMenu item format](./items/item). It can run actions like a button (`actions`, `click-requirement`, `refresh`, `click`).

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
  glyph: minecraft-item:diamond_sword   # optional, minecraft-item:<material> by default
  height: 16                            # optional, the height of the icon
  show-amount: true                     # optional, the amount at the bottom right when above 1
  render: glyph                         # optional, item to have the client draw the real item
```

| Key | Description |
|-----|-------------|
| `item` | The item, in the [zMenu item format](./items/item). `playerHead` (or `player-head`) gives a `PLAYER_HEAD` the skin of the player named there, as on a button |
| `glyph` | The icon, when the item is drawn as a glyph. `minecraft-item:<material>` by default |
| `height` | The height of the icon, 16 by default |
| `show-amount` | Draw the amount at the bottom right when it is above 1 |
| `render` | `glyph` or `item`, see below. By default the `item-render` of the canvas |

#### Icons

By default the icon is `minecraft-item:<material>`: zMenu bakes it from the item's model the way the inventory draws it. Blocks, stairs and beds are in 3D with the inventory's lighting, flat items show their texture. Chests, shulker boxes, shields, heads, banners (base color), the conduit, the decorated pot and the copper golem statue are drawn from their models too. An item with an `item-model` (Nexo, ItemsAdder, CraftEngine…) gets the icon of that model, read from your resource pack: `minecraft-item:<namespace>:<id>`. Icons need [`download-vanilla-assets`](./config-yml#dialog-canvas); with `dialog-canvas.item-icons: texture` the icon is the item's flat texture instead.

Any other glyph works too, such as `minecraft:item/diamond_sword` or a glyph of Nexo or ItemsAdder.

#### Real items

With `render: item`, the client draws the real item itself, exactly as in an inventory: its exact model, the enchantment glint, the skin of a head, any item of your resource pack. To draw every item of a canvas this way, write `item-render: item` on the canvas.

```yaml
body:
  canvas:
    type: dialog-canvas
    width: 200
    height: 60
    item-render: item
    elements:
      head:
        type: item
        x: 20
        y: 20
        item:
          material: PLAYER_HEAD
          playerHead: "%player%"
          name: "<green>%player%"
```

The canvas adds a small item body per real item after itself, and the resource pack moves each item onto its place on the canvas. The element keeps its click area, its tooltip and its amount. A real item needs:

- an item model (or a `material`) without a placeholder;
- a fixed `x` and `y`;
- a `height` of 16;
- a canvas whose `width` and `height` have no placeholder.

Otherwise `render: item` is an error. From `item-render`, such an element just stays a glyph. Players the pack cannot draw an item for see its icon. A hidden element (`visible`, `view-requirement`) leaves an empty item body, so the others keep their place.

### panel

A texture stretched to any size by nine-slice: the corners keep their size, the edges and middle are repeated.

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

The filled part of a bar, from a value and a maximum.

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

The pack holds one texture per step.

### head and sprite

Drawn 8×8 on a text line (Minecraft 1.21.9+ clients), at canvas y `9 × line - 1`.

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

`head` also takes `texture` (a skin texture value). A `sprite` needs nothing in the pack and shows the textures of the player's own packs.

### row and column

Lay their `children` out for you.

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

Children take `layout-width` and `layout-height`: a number, `fit`, `grow` or a percentage (`50%`). In a `column`, `layout-height: grow-text` makes a text box as tall as its lines.

### Placeholders in positions and images

`x`, `y` and most sizes accept placeholders. A placeholder `y` lists the values it can take in `y-values` (`0-40` or `[0, 10, 20]`), because the pack holds each one:

```yaml
fish:
  type: image
  glyph: fishing/fish
  x: "%fishing_x%"
  y: "%fishing_y%"
  y-values: 0-43
```

The keys that choose what the pack holds (`glyph`, `font`, `texture`, `background`) accept a placeholder with the list of values it can give, and an optional default for any other result:

```yaml
rank:
  type: image
  glyph: "ranks/%luckperms_primary_group_name%"
  glyph-values: [default, vip, mvp]
  glyph-default: ranks/default
  x: 10
  y: 10
```

## Showing elements to some players

Every element takes `visible` or `view-requirement`:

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

`visible` is shown when it gives `true`, `yes` or `1`, or when its comparison is true:

| Operator | Example |
|----------|---------|
| `==`, `!=` | `"%canvas_tab% == shop"` (text, or numbers when both sides are) |
| `>`, `>=`, `<`, `<=` | `"%player_level% >= 10"` |
| `has`, `!has` | `"%canvas_alerts% has chat"` (a comma list holds the value) |
| `contains`, `!contains` | `"%canvas_search% contains sw"` (any case) |

Inside a `row` or `column`, a hidden child keeps its space unless it sets `collapse: true` (at most 6 per layout).

## Canvas state

A canvas can keep values while the player clicks, in memory only (never in player data). Widgets keep their value there, and these [actions](./buttons/actions) change it:

| Action | Keys |
|--------|------|
| `canvas-set` | `key`, `value` |
| `canvas-toggle` | `key` (`true` ↔ `false`) |
| `canvas-cycle` | `key`, `values: [a, b, c]`, `reverse` |
| `canvas-add` | `key`, `amount` (default 1, may be negative), `min`, `max` |
| `canvas-remove` | `key` |
| `canvas-refresh` | opens the dialog again to show the changes |

They also take `dialog` (the dialog file name) when used outside the dialog, and the setters take `keep`: `open` (default, forgotten when the dialog is opened again from outside) or `session` (kept until the player leaves).

Read a value with `%canvas_<key>%` anywhere in the dialog (canvas, inputs, footer buttons). It is empty when unset, so `%canvas_tab.default:shop%` gives a default. Outside the dialog, use `%zmenu_canvas_<dialog>:<key>%`. A value a player typed is never resolved by PlaceholderAPI.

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

<CalloutTitle>Escape and canvas-refresh</CalloutTitle>

<CalloutDescription>
Escape presses the only button of a `notice`, the "no" of a `confirmation` and exit buttons. A `canvas-refresh` there opens the dialog again instead of closing it: zMenu warns about it. Use `refresh: true` on a canvas button instead.
</CalloutDescription>

</CalloutContainer>

## Widgets

Widgets keep their value in the canvas state and draw the dialog again after each click. They all take:

| Key | Description |
|-----|-------------|
| `key` | The state key (`%canvas_<key>%`), the element name by default |
| `default` | The value before the first change, may be a placeholder |
| `keep` | `open` (default) or `session` |
| `x`, `y` | Position |
| `enabled` | A condition written like `visible`; when false the widget takes no click |
| `hover` | Tooltip, `%value%` is the current value |
| `on-change` | Actions run after a change, with `%value%` and `%previous%` |
| `escape-placeholders` | Like on texts |

The texts a widget draws (`label`, `text`…) are written as a value, or as a section with `text` or `glyph` (and `glyph-disabled`), `x` and `y` relative to the widget, `width`, `align`, `font` and `hover`.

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

A number with minus and plus buttons.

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

A number chosen by clicking along a track.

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

### tabs and radio

One option among several. `tabs` draws each option as a stretched panel and can show `pages` of elements for the selected option. `radio` draws each option as a glyph and a label.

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

`direction` is `row` (tabs) or `column` (radio) by default. Options can be a label, or a section with `label`, `width`, `x`, `y`, `hover`, `label-selected` and their own look (`panel-selected` / `panel-idle`, `glyph-selected` / `glyph-idle`).

### checklist

Several options at once. Its value is a comma list such as `chat,sound`.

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

A box that opens a list of options under it, with pages when there are more than `max-visible`. A click outside closes it.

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

Other keys: `list-panel`, `border`, `previous-text`, `next-text`, and the parts `text` (with `%label%`), `list` and `option-text`.

### rating

A row of stars filled up to the one clicked.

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

With `clear: true` (default), a click on the last filled star empties them all. Its value is the number of stars (`0` by default), and `stars` places each star (`[{ x: 0, y: 0 }, …]`).

### confirm

A button that asks for a second click before running its actions.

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

It also takes `glyph`, `glyph-armed`, `click-requirement` and `refresh` (default `true`).

### list

Entries shown a page at a time, each drawn with a `template` element. In the template, `%entry%` is the entry, `%index%` its position from 0 and `%number%` from 1.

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

| Key | Default | Description |
|-----|---------|-------------|
| `entries` | - | A list, a placeholder giving a list (split by `separator`, `,` by default), or `{ source: "<plugin:key>" }` |
| `per-page` | `4` | Entries per page |
| `columns` | `1` | Slots per row, for a grid |
| `slot-width`, `slot-height` | `100`, `12` | Size of a slot |
| `filter` | - | Only the entries containing this text (any case), such as `"%canvas_search%"` |
| `filter-on` | `%entry%` | The text the filter searches |
| `previous`, `next` | - | Page buttons: `x`, `y`, `width`, `height`, `text` or `glyph` (`glyph-disabled`) |
| `page-text` | - | `x`, `y`, `width`, `align`, `text` with `%page%` and `%pages%` |

#### Entries from a plugin

A plugin can give the entries: `entries: { source: "myhomes:homes" }`. In the template, `%entry%` is the id of an entry, `%entry_<field>%` its fields, and `%entry_material%`, `%entry_amount%` and `%entry_item_name%` its item, all shown as written. An `item` element with `item: entry` draws the entry's item with its real tooltip.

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

A source also receives the values of the opening (`%open_<key>%`, see [Values for one opening](./dialogues#values-for-one-opening)). A `dropdown` takes its options from a source with `options-source: "myplugin:languages"`. The sources a plugin offers are listed by that plugin; writing one is covered in the [developer pages](../development/api-dialogs). An unknown source shows nothing and is listed by `/zm dialog canvas`; a source that fails shows `empty-text`.

### pages

Hand-written pages of elements, one at a time, with previous and next buttons. `next-requirement` turns it into a wizard: a condition per page to go further.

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

A window drawn over everything while its key is `true`. Nothing behind it can be clicked; a click outside closes it (`close-on-outside: true`, default).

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

Open it from a button with `canvas-set` (`key: buy`, `value: "true"`) and `refresh: true`.

## Checking canvases

When dialogs load, zMenu warns once per dialog about canvas mistakes: missing glyphs, unknown fonts, elements outside the canvas, text cut because it does not fit, rows or options closer than 9 pixels (older clients find clicks by lines of 9 pixels).

```
/zm dialog canvas [player]
```

Permission `zmenu.dialog.canvas`. Shows the pack target, the pack, these problems, and for a player their client version, whether they are on Bedrock, their resource pack status, whether they see canvases and their canvas state.

## Good to know

- Canvas buttons stop working after `click-lifetime-seconds` (600 by default). Opening the dialog again resets it.
- In canvas text, the MiniMessage tags a placeholder gives are shown as text, so a nickname cannot add colours or clicks. `escape-placeholders: false` reads them.
- A canvas without placeholders, buttons, heads or sprites is drawn once and reused for every player.
- Pack plugins that add shaders over text (ItemsAdder text effects, Nexo GIF shaders, HUD plugins) can break canvases.
- `dialog-canvas.hide-focus-outline` (experimental, off by default) hides the white outline the client draws around a canvas after a click. It replaces the `gui` shaders of other packs.
