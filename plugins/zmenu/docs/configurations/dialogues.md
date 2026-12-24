---
title: Dialogues
description: Create interactive dialog popups with forms, confirmations, and multi-action buttons
---

# Dialogues

Dialogues are popup windows drawn by the Minecraft client. Players can read text, fill in forms (text fields, checkboxes, lists, sliders) and click buttons that run zMenu actions. They are a modern alternative to inventory menus.

<CalloutContainer type="warning">

<CalloutTitle>Requirements</CalloutTitle>

<CalloutDescription>
Dialogues need **Paper 1.21.7+** and `enable-mini-message-format: true` in `config.yml` (the default). Players need a **1.21.6+** client: older clients get the [`fallback-inventory`](#fallback-inventory) instead.
</CalloutDescription>

</CalloutContainer>

## File Location

Dialogues are stored in the `plugins/zMenu/dialogs/` folder, sub folders included. Each YAML file is one dialogue. zMenu generates a few examples on first start (`default-dialog.yml`, `confirmation-dialog.yml`, `multi_action-dialog.yml`, `server_link-dialog.yml`, `dialog_list-dialog.yml`, `dynamic-dialog-example.yml`).

```
plugins/zMenu/dialogs/
├── welcome.yml
├── confirmation.yml
├── server-links.yml
└── feedback-form.yml
```

### Dialog names

A dialog is opened by its **file name** without `.yml` (`welcome`), or by its `name`. A dialog loaded by another plugin is written `plugin:name` (`MyPlugin:welcome`).

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Two dialogs with the same file name in different sub folders now both load. With [`enable-inventory-paths`](./config-yml#enable-inventory-paths) turned on, a name without a plugin only finds a dialog of zMenu. A dialog file that cannot be read on reload keeps its previous version instead of disappearing.
</CalloutDescription>

</CalloutContainer>

## Dialog Types

zMenu supports every vanilla dialog type:

| Type | Description |
|------|-------------|
| `notice` | Informational dialog with a body, optional inputs and one button |
| `confirmation` | Yes/No confirmation dialog |
| `multi_action` | Several action buttons in a grid |
| `server_links` | The server links as buttons |
| `dialog_list` | A hub listing other dialogs, one button per dialog |

## Basic Structure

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

Text is MiniMessage (`<gold>`, `<bold>`…). Legacy `&` colour codes are still read.

## Configuration Options

### name

The title shown at the top of the dialog. It can also be used to open the dialog.

```yaml
name: "<gold><bold>Welcome"
```

### external-title

The label of the button that opens this dialog from a [dialog list](#dialog-list). `external_title` is accepted too. When it is empty, the client uses the dialog name.

```yaml
external-title: "Server Information"
```

### type

The dialog type. See [Dialog Types](#dialog-types).

### can-close-with-escape

Allow players to close the dialog with Escape. Default `true`.

### pause

Pause the game while the dialog is open (singleplayer only). Default `false`.

### after-action

What happens after a button is clicked. It accepts a placeholder, resolved for each player when the dialog opens.

| Value | Description |
|-------|-------------|
| `CLOSE` | Close the dialog (default) |
| `NONE` | Do nothing, the dialog stays open |
| `WAIT_FOR_RESPONSE` | Show a "waiting for response" screen until the server opens or closes another screen |

A dialog with a [canvas](./dialog-canvas) that has clickable elements uses `NONE` when `after-action` is not set.

### open-requirement

[Requirements](./requirements) checked before the dialog opens. A player who does not meet them does not see it.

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

### open-actions and close-actions

[Actions](./buttons/actions) run when the dialog is shown (`open-actions`) and when it leaves the screen (`close-actions`).

```yaml
open-actions:
  - type: sound
    sound: UI_BUTTON_CLICK
close-actions:
  - type: message
    messages:
      - "<gray>See you soon!"
```

A dialog leaves the screen when a button that runs actions closes it (`after-action: CLOSE`, Escape included when it presses such a button), when another dialog or a menu opens over it, or when the player leaves. Showing the dialog again while it is on screen (a canvas refresh, a button with `after-action: NONE`) runs neither list.

<CalloutContainer type="warning">

<CalloutTitle>When close-actions do not run</CalloutTitle>

<CalloutDescription>
The server is never told when a button with only a static action (`OPEN_URL`, `RUN_COMMAND`…) closes the dialog, nor when Escape closes a dialog that has no exit button. `close-actions` do not run then.
</CalloutDescription>

</CalloutContainer>

### settings

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Dialogs read a `settings` section with the settings that apply to them. Today that is only `enable-toast` (run the `toast` actions of the dialog). Any other key makes the dialog fail to load.
</CalloutDescription>

</CalloutContainer>

```yaml
settings:
  enable-toast: false
```

Without it, the value of `config.yml` is used.

### open-with-item

An item that opens this dialog when the player clicks with it.

```yaml
open-with-item:
  item:
    material: BOOK
    name: "<gold>Server guide"
```

Every option is the same as for an [inventory](./inventories/inventory#open-with-item): clicks, hand, cooldown, uses… `page` does nothing. The values of `data` are read with `%open_<key>%`, see [Values for one opening](#values-for-one-opening).

Give the item with `/zm giveopenitem <dialog>`, or from a button with the [`open_item`](./buttons/actions#open_item) action. An older client that gets the [`fallback-inventory`](#fallback-inventory) spends a use too.

### fallback-inventory

The inventory opened instead of the dialog for players whose client is older than 1.21.6 and cannot show dialogs. Without it, those players get a message.

```yaml
fallback-inventory:
  name: my_menu   # inventory file name, without .yml
  plugin: zMenu   # optional, zMenu by default
  page: 1         # optional, 1 by default
```

---

## Body Content

The `body` section defines what the dialog shows. You can combine several sections.

### dialog_plain_message

Text lines. `plain_message` is accepted too.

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
| `messages` | The lines |
| `width` | Width in pixels (1-1024) |
| `localized-messages` | Lines for one client language (`fr_fr`, `de_de`…), shown instead of `messages` to those players |

### dialog_item

An item with an optional description. `item` is accepted too.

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

`width`, `height`, `show-decoration` and `show-tooltip` accept placeholders.

### dialog-canvas

Images and text drawn at pixel positions, with buttons and widgets. See [Dialog canvases](./dialog-canvas).

---

## Input Fields

Inputs go in the `inputs` section. The value a player gives is available in the button actions as `%<input key>%`: an input named `feedback` gives `%feedback%`.

### dialog_text

A text field.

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

| Option | Default | Description |
|--------|---------|-------------|
| `label` | empty | Label displayed above the input |
| `label-visible` | `true` | Show the label |
| `width` | `200` | Width of the field |
| `default-value` | empty | Text the field starts with |
| `max-length` | `32` | Maximum number of characters |
| `multiline.max-lines` | `0` | Number of lines, for a multiline field |
| `multiline.height` | `20` | Height of a multiline field |

### dialog_boolean

A checkbox.

```yaml
inputs:
  subscribe:
    type: dialog_boolean
    label: "<yellow>Would you like updates?"
    initial-value: true
    text-true: "yes"
    text-false: "no"
```

`text-true` and `text-false` (default `True` and `False`) are the values the input gives to `%subscribe%`.

### dialog_single_option

One choice from a list.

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

`id` is the value given to `%gamemode%` (the option key when missing), `display` is what the player sees.

### dialog_number_range

A slider.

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

| Option | Default | Description |
|--------|---------|-------------|
| `start` | `0` | Lowest value |
| `end` | `100` | Highest value |
| `step` | `1` | Step between two values |
| `initial-value` | middle | Starting value |
| `label-format` | `options.generic_value` | Translation key used to show the label and the value |
| `width` | `200` | Width of the slider |

`width`, `label-visible`, `max-length`, `multiline`, `start`, `end`, `step` and `initial-value` accept placeholders, resolved for each player when the dialog opens. An invalid result falls back to the default.

### What players type

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
Values players type are **raw**: they are shown exactly as typed. Their colour codes, MiniMessage tags and placeholders are never read, so a player cannot colour a menu, add a click event or make the server resolve a placeholder. In `console-command`, `player-command`, `player-command-as-op` and `chat` actions, the line breaks of a multiline input become spaces. To read placeholders in an input on purpose, turn on [`enable-placeholders`](#enable-placeholders) on the button.
</CalloutDescription>

</CalloutContainer>

zMenu also checks what the client sends. A click whose values the dialog could not have sent (an option that is not in the list, a number outside the slider or off its steps, a text longer than `max-length` or with line breaks in a single-line field, a missing value) is ignored and logged, so a modified client cannot pick something it was not offered.

---

## Dynamic Buttons

Dynamic buttons repeat one body section or input over a range of numbers. Use them when the number of elements depends on a placeholder, or to avoid copying the same block.

| Option  | Type    | Description                                   |
|---------|---------|-----------------------------------------------|
| `start` | Integer | First index, inclusive. Placeholder-aware.    |
| `end`   | Integer | Last index, inclusive. Placeholder-aware.     |

Inside the template, `%index%` is the current number.

### dialog-dynamic-body-button

In the `body:` section. Repeats the `body:` element.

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

In the `inputs:` section. Repeats the `input:` element. Each input is named `<button name>_<index>`, so its value is `%<button name>_<index>%`.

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

See the bundled `dialogs/dynamic-dialog-example.yml` for a complete example.

---

## Notice Dialog

An informational dialog with one button, written in the `notice` section. The button runs the `actions` of the file.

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

The notice button is also what Escape presses.

---

## Confirmation Dialog

A dialog with a Yes and a No button, written in `confirmation.yes` and `confirmation.no`.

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

The No button is also what Escape presses.

<CalloutContainer type="info">

<CalloutTitle>Older layout</CalloutTitle>

<CalloutDescription>
The flat keys still work: `confirmation.yes-text`, `yes-tooltip`, `yes-width`, `no-text`… and the `yes-actions` / `no-actions` sections at the root of the file.
</CalloutDescription>

</CalloutContainer>

---

## Multi-Action Dialog

Several buttons in a grid, written in `multi-actions`.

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

| Option | Default | Description |
|--------|---------|-------------|
| `number-of-columns` | `3` | Number of buttons per row |
| `multi-actions` | - | The buttons (at least one) |
| `exit-button` | none | Optional button at the bottom, also pressed by Escape |

---

## Server Links Dialog

Shows the server links as clickable buttons. The `server-links` section sets the exit button.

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

`number-of-columns` (default `1`) sets how many links are in a row.

---

## Dialog List

A `dialog_list` dialog is a hub: it shows one button per dialog listed under `dialogs:`, each labelled with the `external-title` of its dialog (or its name when it has none). Clicking a button opens that dialog. An example is generated in `dialogs/dialog_list-dialog.yml`.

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

### Dialog List Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `dialogs` | List | - | The dialogs to list. Each entry is a zMenu dialog name (`name` or `plugin:name`, also written `dialog: <name>`), or a vanilla/datapack dialog written `registry-key: <namespace:key>` |
| `number-of-columns` | Integer | `2` | Number of buttons in a row |
| `button-width` | Integer | `150` | Width of each button (1-1024) |
| `back-button.enabled` | Boolean | `true` | Adds a back button to the listed dialogs |
| `back-button.label` | String | `Back` | Label of the back button |
| `back-button.tooltip` | String | empty | Tooltip of the back button |
| `back-button.width` | Integer | `150` | Width of the back button (1-1024) |
| `exit-button` | Section | none | Optional button at the bottom of the list, also pressed by Escape. Supports `label`, `tooltip`, `width` and `actions` |

**Good to know:**
- **Back button**: the client does not return to the list when a listed dialog is closed. The back button is added to the listed dialogs that have no exit button of their own (`multi_action`, `server_links` and `dialog_list`). `notice` and `confirmation` dialogs have no exit slot and are left unchanged. To write your own back button instead, give the dialog an `exit-button` with the [`dialog`](./buttons/actions#dialog) action.
- **Requirements**: listed dialogs whose `open-requirement` the player does not meet are hidden. The requirement is checked when the list is opened, because the client opens the listed dialogs on its own.
- **Nesting**: a list can contain other lists. How deep is set by [`dialog-list-max-depth`](./config-yml#dialog-list-max-depth) in `config.yml` (default `4`).

---

## Action Button Options

Every button (`notice`, `confirmation.yes` / `confirmation.no`, each entry of `multi-actions`, `exit-button`, `server-links`) takes these options:

| Option | Default | Description |
|--------|---------|-------------|
| `label` | empty | Text of the button (`text` is accepted too) |
| `tooltip` | empty | Text shown on hover |
| `width` | `100` | Width of the button |
| `type` | `custom-click` | What a click does, see below |
| `actions` | - | The actions run by a `custom-click` button |

Labels and tooltips read PlaceholderAPI and the dialog's own placeholders (input values, `%open_<key>%`…).

### type

| Value          | Description |
|----------------|-------------|
| `custom-click` | *(default)* Runs the zMenu `actions` of the button. |
| `static`       | Runs a client action (see `static-type`), without asking the server. |

The `actions` of a button are written like a [requirement](./requirements): numbered blocks with `requirements`, `success` and `deny`. When a button has none, zMenu reads `<button>-actions` (`yes-actions`), then the `actions` section at the root of the file.

### static-type

Only with `type: static`.

| `static-type`       | Required field | Description                          |
|---------------------|----------------|--------------------------------------|
| `OPEN_URL`          | `url`          | Open a URL in the player's browser   |
| `OPEN_FILE`         | `file`         | Open a local file                    |
| `RUN_COMMAND`       | `command`      | Run a command as the player          |
| `SUGGEST_COMMAND`   | `command`      | Pre-fill the chat box with a command |
| `COPY_TO_CLIPBOARD` | `text`         | Copy text to the clipboard           |

```yaml
multi-actions:
  website:
    label: "<aqua>Our Website"
    type: static
    static-type: OPEN_URL
    url: "https://example.com"
```

### usage-limit

How many times the button can be clicked (unlimited by default).

```yaml
usage-limit: 1
```

### duration-limit

How long the button keeps working after the dialog opens. A number of seconds, or a section with a unit. Without it, a button works for 12 hours.

```yaml
duration-limit: 30         # 30 seconds
```

```yaml
duration-limit:
  value: 2
  type: MINUTES            # SECONDS, MILLISECONDS, MINUTES, HOURS, ...
```

<CalloutContainer type="warning">

<CalloutTitle>Buttons that give something</CalloutTitle>

<CalloutDescription>
Buttons stop working when the dialog closes through a button, when a menu or another dialog opens, and after `/zm reload`. A dialog closed with Escape is not seen by the server: its buttons keep working until their `duration-limit` ends or another dialog opens. Give buttons that grant something a `usage-limit` or a short `duration-limit`.
</CalloutDescription>

</CalloutContainer>

### enable-placeholders

Read the placeholders inside the values players typed. `true` for every input, or a section to choose per input. Off by default: input values are raw (see [What players type](#what-players-type)).

```yaml
enable-placeholders:
  feedback: true
```

---

## Opening Dialogs

### With a command

```
/zm dialog open <dialog> [player] [display-message]
```

Permission `zmenu.open.dialog`. `/zm dialogs` and `/zm d` work too. `<dialog>` is a dialog name (`plugin:name` for a dialog of another plugin). The player must be online. `display-message` (default `true`) sends the "dialog opened" message. Other commands: `/zm dialog reload` (`zmenu.reload.dialog`) and `/zm dialog canvas [player]` (`zmenu.dialog.canvas`, see [Dialog canvases](./dialog-canvas#checking-canvases)).

### From a button

Use the [`dialog`](./buttons/actions#dialog) action:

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

### Values for one opening

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The `dialog` and `inventory` actions take `data:`, values that belong to this opening only. The dialog reads them as `%open_<key>%` in its canvas, bodies, inputs and buttons.
</CalloutDescription>

</CalloutContainer>

```yaml
actions:
  - type: dialog
    dialog: "player-profile"
    data:
      target: "%player_name%"
```

In the dialog, `%open_target%` gives the name. These values are shown as written: never read as colours, MiniMessage tags or placeholders, so a home or a player name is safe there. They stay through canvas clicks and refreshes, and `back` gives a menu the values it was opened with. Outside the dialog, `%zmenu_open_<key>%` reads them for the menu the player sees.

Unlike `data`, `arguments` set values of the player for every menu (`%zmenu_argument_<name>%`):

```yaml
actions:
  - type: dialog
    dialog: "confirmation"
    arguments:
      - "diamond_sword"
      - "500"
```

### From another plugin

```yaml
actions:
  - type: dialog
    dialog: "my-dialog"
    plugin: "MyPlugin"
```

Plugins can also ship dialogs written in code and react to clicks in Java: see the [developer pages](../development/api-dialogs).

### Going back

The `back` action in a dialog returns to the menu it was opened from, and `close` closes the dialog. `refresh`, `refresh-slot` and `set-item` do nothing in a dialog.

---

## Complete Examples

### Feedback Form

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

### Kit Selection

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

## Best Practices

1. **Keep dialogs focused**: one purpose per dialog.
2. **Use clear labels** so inputs are easy to understand.
3. **Limit rewarding buttons** with `usage-limit` or `duration-limit`.
4. **Set a `fallback-inventory`** for players on older clients.
5. **Define actions for every outcome**, including `close-actions` when needed.

## Next Steps

- [Dialog canvases](./dialog-canvas): images, buttons and widgets inside a dialog
- [Actions](./buttons/actions) for button behaviors
- [Requirements](./requirements) for conditions
- [Inventories](./inventories/inventory) for classic menus
