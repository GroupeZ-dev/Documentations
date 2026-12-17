---
title: Patterns
description: Reusable buttons, button templates and default actions shared by your inventories
---

# Patterns

zMenu has three types of patterns, each solving a different reuse problem:

| Type | Folder | Purpose | Referenced via |
|---|---|---|---|
| **Inventory Pattern** | `patterns/` | Reusable decoration / layout buttons shared across inventories | `patterns: ["name"]` on the inventory |
| **Button Pattern** | `patterns/` | Reusable single-button template with variable substitution | `pattern:` section inside an item |
| **Action Pattern** | `actions_patterns/` | Default actions applied to every button in an inventory | `action-patterns: ["name"]` on the inventory |

The first two live in the same folder but are distinguished by the `type` key in the file.

## File Locations

```
plugins/zMenu/
├── patterns/               # Inventory patterns and button patterns
│   ├── my_decoration.yml   # type: INVENTORY (default)
│   └── my_button.yml       # type: BUTTON
└── actions_patterns/       # Action patterns
    └── default-actions.yml
```

Subfolders are supported: `patterns/borders/simple.yml` works. Inventory patterns and action patterns are named by their `name` key, never by their file or folder. Names are read without case, and `-` and `_` are the same.

---

## Inventory Patterns

An inventory pattern defines a set of buttons (decorations, navigation, etc.) that can be applied to any inventory. Think of it as a reusable layer.

### Structure

```yaml
name: "pattern_example"        # Unique name used to reference this pattern
size: 54                       # Inventory size (must be a multiple of 9)
# type: INVENTORY              # Optional - INVENTORY is the default
# enable-multi-page: false     # Place the buttons by page, like the inventory's own buttons
# matrix:                      # Optional slot matrix (same syntax as inventories)
# settings:                    # Optional settings given to every inventory using the pattern

items:
  example1:
    isPermanent: true
    item:
      material: IRON_INGOT
      name: "&fDecoration"
    slots:
      - 0
      - 8
      - 45
      - 53
```

| Key | Required | Description |
|---|---|---|
| `name` | Yes | Unique identifier. Inventories reference this name. |
| `size` | No | Defaults to `54`. Must be a multiple of 9. |
| `type` | No | `INVENTORY` (default) or `BUTTON`. If set to `BUTTON` the file is loaded as a button pattern instead. |
| `enable-multi-page` | No | Alias `enableMultiPage`. `false` (default): every button of the pattern is shown on every page of the inventory. `true`: the pattern's buttons are placed by page (`page`, slots beyond the inventory size), like the inventory's own buttons. |
| `matrix` | No | Optional slot matrix, same format as in inventories. |
| `settings` | No | Settings given to every inventory using the pattern (see [settings](#settings)). |
| `items` | Yes | The buttons to place. Same syntax as the `items` section in an inventory file. A pattern without `items` is not loaded. |

### Using in an Inventory

Reference one or more inventory patterns by name in the `patterns` list:

```yaml
name: "&6Shop"
size: 54
patterns:
  - "pattern_example"
  - "pagination"

items:
  # your inventory-specific buttons ...
```

The buttons of the patterns are placed first, in the order of the list, then the inventory's own buttons: on a shared slot, the inventory's button wins. An inventory that uses a pattern not loaded yet waits for it and loads as soon as the pattern is there.

### Example: Decoration

File `patterns/pattern_example.yml` (shipped with zMenu):

```yaml
name: "pattern_example"
size: 54
items:
  example1:
    isPermanent: true
    item:
      material: IRON_INGOT
      name: "&fExample of pattern"
    slots:
      - 0
      - 8
      - 45
      - 53
```

Usage in an inventory:

```yaml
name: "&eExample"
size: 54
patterns:
  - "pattern_example"

items:
  # ...
```

### Example: Navigation with Pagination

File `patterns/pagination.yml`:

```yaml
name: "pagination"
size: 54
enableMultiPage: true
items:
  next:
    type: NEXT
    slot: 52
    is-permanent: true
    item:
      material: PAPER
      name: "&fNext Page"

  previous:
    type: PREVIOUS
    slot: 49
    is-permanent: true
    item:
      material: PAPER
      name: "&fPrevious Page"
```

With `enable-multi-page: true`, the pattern's buttons follow the pages of the inventory.

### settings

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
An inventory pattern can have a `settings` section, like an [inventory](./inventories/inventory#settings).
</CalloutDescription>

</CalloutContainer>

Every inventory using the pattern takes its settings; the inventory's own `settings` section wins. Use it to share options between many menus:

```yaml
name: "no_combat_close"
size: 54
settings:
  close-on-damage: false
  close-on-move: false
items:
  border:
    is-permanent: true
    slots:
      - 0-8
    item:
      material: BLACK_STAINED_GLASS_PANE
      name: " "
```

The keys are those an inventory can change (`close-on-move`, `cooldown-click-milliseconds`, `all-clicks-type`...); see [Settings](./settings). A wrong value or an unknown key stops the pattern from loading. A pattern using the settings of an addon (`settings.myaddon.max-claims`) waits for the addon, like an inventory. `/zm settings menu <menu>` shows `[pattern <name>]` next to the values that come from a pattern.

---

## Button Patterns

A button pattern is a template for a **single button**. The inventory that uses it passes variables (`%key%` placeholders) which are replaced before the button is loaded. This is the most powerful pattern type.

### Structure

```yaml
name: "pattern_cookies"       # Unique name
type: BUTTON                  # Must be BUTTON

button:                       # Everything under here becomes the button definition
  slot: '%slot%'
  item:
    material: '%material%'
    name: "&a%name%"
    lore:
      - "&7Click to buy"
  # click-requirement, actions, view_requirement, else ... all go here
```

| Key | Required | Description |
|---|---|---|
| `name` | Yes | Unique identifier. |
| `type` | Yes | Must be `BUTTON`. If omitted the file is treated as an inventory pattern and `button:` is ignored. |
| `button` | Yes | The button definition. Supports every property a normal button supports (slot, item, actions, click-requirement, view_requirement, else, etc.). |
| `default-values` | No | Fallback values for variables (see [below](#default-values)). |
| `local-placeholders` | No | Additional placeholders loaded from the pattern file (see [below](#local-placeholders)). |

### Using in an Inventory

Inside the `items` section of an inventory, add a `pattern` key to the button:

```yaml
items:
  grandma:
    pattern:
      file-name: "pattern_cookies"   # The pattern's name
      slot: 20                       # Passed as %slot%
      material: CAKE                 # Passed as %material%
      name: "Grand Ma"              # Passed as %name%
      key: "grandma"                # Passed as %key%
      price: 10                      # Passed as %price%
```

Every key under `pattern:` (except `file-name`, `plugin-name`, and their aliases) becomes a variable. The plugin collects all keys, then replaces `%key%` placeholders in the pattern's `button` section before loading.

### Variable Substitution

Any value wrapped in `%...%` inside the pattern file is replaced with the value provided by the inventory. For example, given:

**Pattern file:**
```yaml
button:
  slot: '%slot%'
  item:
    material: '%material%'
    name: "&a%name%"
```

**Inventory usage:**
```yaml
pattern:
  file-name: "my_pattern"
  slot: 13
  material: DIAMOND
  name: "Shiny"
```

**Result:** slot `13`, material `DIAMOND`, name `&aShiny`.

### Variable Modifiers

A modifier transforms the value of a variable. Write it after the variable name, with a dot: `%key.upper%`. Modifiers can be chained (`%name.lower.capitalize%`) and some take an argument after a colon (`%price.add:10%`).

| Modifier | Example (`key = hello`) | Result |
|---|---|---|
| `upper` | `%key.upper%` | `HELLO` |
| `lower` | `%key.lower%` | `hello` |
| `capitalize` | `%key.capitalize%` | `Hello` |
| `add_one` | `%key.add_one%` (key = `5`) | `6` |
| `remove_one` | `%key.remove_one%` (key = `5`) | `4` |
| `add:<n>` / `sub:<n>` | `%key.add:10%` (key = `5`) | `15` |

Number modifiers give an empty text when the value is not a number. Other modifiers exist too, such as `comma`, `round`, `trim` or `default:<text>`.

The older prefix form still works for `upper_`, `lower_`, `capitalize_`, `add_one_` and `remove_one_`: if the inventory passes `level: 3`, `%remove_one_level%` and `%level.remove_one%` both give `2`.

### Special Keys

These keys are **not** passed as variables - they control how the pattern is loaded:

| Key | Aliases | Description |
|---|---|---|
| `file-name` | `fileName`, `file` | Path of the pattern file inside the `patterns/` folder, without `.yml` (`my_template`, `shop/item_template`) |
| `plugin-name` | `pluginName`, `plugin` | Load the pattern from another plugin's `patterns/` folder |

### default-values

You can define fallback values directly in the pattern file. If the inventory does not provide a variable, the default is used instead:

```yaml
name: "my_template"
type: BUTTON

default-values:
  material: STONE
  name: "Default Name"
  slot: 0

button:
  slot: '%slot%'
  item:
    material: '%material%'
    name: "%name%"
```

If the inventory only provides `slot: 5`, the button will use material `STONE` and name `Default Name`.

**Priority:** Inventory values take precedence over default values.

### local-placeholders

Additional values can be defined in the pattern file under `local-placeholders`. They are loaded **last** and replace a value of the same name given by the inventory (see [Variable Resolution Order](#variable-resolution-order)):

```yaml
name: "my_template"
type: BUTTON

local-placeholders:
  prefix: "&7[Shop] "

button:
  item:
    name: "%prefix%%name%"
```

### List Variables

When a variable's value is a YAML list, zMenu expands each entry into a separate line in contexts like `lore`. This is useful for dynamic reward descriptions:

**Inventory:**
```yaml
items:
  reward:
    pattern:
      fileName: "playtime_reward"
      rewards:
        - '&f50$'
        - '&fx4 Iron Ingots'
      commands:
        - 'eco give %player% 50'
        - 'give %player% iron_ingot 4'
```

**Pattern file (lore section):**
```yaml
lore:
  - '&eRewards:'
  - '%rewards%'
  - ''
```

**Result:** The `%rewards%` line is expanded into two lines (`&f50$` and `&fx4 Iron Ingots`), so the lore shows:
```
&eRewards:
&f50$
&fx4 Iron Ingots

```

The same expansion applies to `commands` lists used in actions - a `%commands%` placeholder in a `console_command` action's `commands` list will expand into multiple commands.

### view-requirement and else at Item Level

You can add `view-requirement` and `else` from the **inventory side**, outside the pattern's `button` section. These are loaded separately and applied on top of the pattern button:

```yaml
items:
  my_button:
    pattern:
      file-name: "my_template"
      slot: 10
      name: "VIP Item"
    view-requirement:
      requirements:
        - type: permission
          permission: "vip.access"
    else:
      item:
        material: BARRIER
        name: "&cVIP Only"
```

This lets you reuse the same pattern but add different visibility conditions per inventory without modifying the pattern file.

Note: The pattern file itself can also contain `view-requirement` and `else` inside its `button` section - both sources are supported.

### Example: Cookie Clicker

**Pattern file** `patterns/pattern_cookies.yml`:

```yaml
name: "pattern_cookies"
type: BUTTON

button:
  click-requirement:
    purchase:
      clicks:
        - ALL
      requirements:
        - type: placeholder
          math: true
          placeholder: "%zmenu_player_value_cookie%"
          value: "%price%+(%price%*%zmenu_player_value_%key%%*1.15)"
          action: SUPERIOR_OR_EQUAL
      success:
        - type: data
          action: SUBTRACT
          key: 'cookie'
          value: '%price%+(%price%*%zmenu_player_value_%key%%*1.15)'
          math: true
        - type: data
          action: ADD
          key: '%key%'
          value: '1'
        - type: inventory
          inventory: 'cookies'
      deny:
        - type: message
          messages:
            - "&cYou don't have enough cookies"

  slot: '%slot%'

  item:
    material: '%material%'
    name: "&a%name% #353535(&7%zmenu_player_value_%key%%#353535)"
    lore:
      - ""
      - "&fPrice&8: &b%zmenu_formatted_math_%price%+(%price%*{zmenu_player_value_%key%}*1.15)% cookies"
      - ""
      - "&aClick to buy"
```

**Inventory file** `inventories/examples/cookies.yml`:

```yaml
name: "&8Cookies"
size: 36
items:
  cookie:
    slot: 13
    item:
      material: COOKIE
      name: "#77ff77Cookies#353535: &f%zmenu_player_value_cookie%"
      lore:
        - ""
        - "&fCookie per click&8: &b%zmenu_formatted_math_1+({zmenu_player_value_grandma}*2)+({zmenu_player_value_factory}*5)+({zmenu_player_value_mine}*10)%"
        - ""
        - "&7Click on me !"
    actions:
      - type: data
        action: ADD
        key: 'cookie'
        value: '1+(%zmenu_player_value_grandma%*2)+(%zmenu_player_value_factory%*5)+(%zmenu_player_value_mine%*10)'
        math: true
      - type: refresh

  grandma:
    pattern:
      file-name: "pattern_cookies"
      plugin-name: "zMenu"
      slot: 20
      material: CAKE
      name: "Grand Ma"
      key: "grandma"
      price: 10

  factory:
    pattern:
      file-name: "pattern_cookies"
      plugin-name: "zMenu"
      slot: 22
      material: WHEAT
      name: "Factory"
      key: "factory"
      price: 20

  mine:
    pattern:
      file-name: "pattern_cookies"
      plugin-name: "zMenu"
      slot: 24
      material: IRON_PICKAXE
      name: "Mine"
      key: "mine"
      price: 50
```

The same `pattern_cookies` template is reused three times with different variables, creating three upgrade buttons from a single pattern.

### Example: Playtime Rewards

This example shows nested `else` chains and the `%remove_one_level%` modifier. The pattern displays a different item depending on the player's state (already claimed, not enough playtime, must claim previous level, or ready to claim).

**Pattern file** `patterns/playtime_reward.yml` (simplified):

```yaml
name: "playtime_reward"
type: BUTTON
button:
  updateOnClick: true
  page: '%page%'
  slot: '%slot%'

  # State 1: Already claimed (level >= current)
  view-requirement:
    requirements:
      - type: placeholder
        placeholder: "%zmenu_player_value_playtime_level%"
        value: '%level%'
        action: SUPERIOR_OR_EQUAL
  item:
    url: '%head%'
    name: '%color%Level %level%'
    lore:
      - '%rewards%'          # List variable - expands into multiple lines
      - '&cAlready claimed'

  else:
    # State 2: Not enough playtime
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_statistic_hours_played%"
          value: '%hour%'
          action: LOWER
    item:
      url: '%head%'
      name: '%color%Level %level%'
      lore:
        - '%rewards%'
        - '&cNot enough play time'

    else:
      # State 3: Must claim previous level first
      view-requirement:
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_playtime_level%"
            value: '%remove_one_level%'    # level minus 1
            action: LOWER
      item:
        url: '%head%'
        name: '%color%Level %level%'
        lore:
          - '%rewards%'
          - '&cClaim the previous reward first'

      else:
        # State 4: Ready to claim
        click-requirement:
          right_click:
            clicks:
              - ALL
            requirements:
              - type: placeholder
                placeholder: "%zmenu_player_value_playtime_level%"
                value: '%remove_one_level%'
                action: EQUAL_TO
              - type: placeholder
                placeholder: "%zmenu_statistic_hours_played%"
                value: '%hour%'
                action: SUPERIOR_OR_EQUAL
            success:
              - type: data
                action: SET
                key: 'playtime_level'
                value: '%level%'
              - type: console_command
                commands:
                  - '%commands%'       # List variable - expands into multiple commands
              - type: sound
                sound: ENTITY_PLAYER_LEVELUP
        item:
          url: '%head%'
          name: '%color%Level %level%'
          lore:
            - '%rewards%'
            - '&aClick to claim'
```

**Inventory usage** (one button shown):

```yaml
items:
  btn-10:
    pattern:
      fileName: "playtime_reward"
      slot: 10
      level: 1
      hour: 1
      color: "#7f7f7f"
      head: "eyJ0ZXh0dXJlcyI6..."
      rewards:
        - '&f50$'
        - '&fx4 Iron Ingots'
      commands:
        - 'eco give %player% 50'
        - 'give %player% iron_ingot 4'
```

Key points:
- `%remove_one_level%` uses the `remove_one` modifier on the `level` variable - if `level` is `3`, this becomes `2`
- `%rewards%` is a list variable - it expands into two lore lines
- `%commands%` is a list variable - it expands into two console commands
- The nested `else` chain creates a state machine with four visual states

---

## Action Patterns

Action patterns add default actions to the buttons of an inventory. Their files are in the `plugins/zMenu/actions_patterns/` folder.

### Structure

```yaml
name: default-actions
actions:
  - type: sound
    sound: ENTITY_VILLAGER_YES

deny-actions:
  - type: sound
    sound: ENTITY_VILLAGER_NO
```

| Key | Description |
|---|---|
| `name` | Unique identifier for this action pattern |
| `actions` | Added to the `actions` of the buttons and to the `success` actions of their click requirements |
| `deny-actions` | Added to the `deny` actions of the buttons' click requirements |

An action of the pattern is only added when the button's list has no action of the same `type`, so a button replaces a pattern action by writing its own action of that type. A button whose `actions` list is empty gets no pattern actions, unless it sets `stop-on-empty: false`.

### Using in an Inventory

Reference action patterns by name in the `action-patterns` list:

```yaml
name: "&6Shop"
size: 54
action-patterns:
  - "default-actions"

items:
  # ...
```

<CalloutContainer type="warning">

<CalloutDescription>
Like `patterns`, the `action-patterns` list only accepts **strings**. Objects are not supported.
</CalloutDescription>

</CalloutContainer>

### Example

File `actions_patterns/default-actions.yml` (shipped with zMenu):

```yaml
name: default-actions
actions:
  - type: sound
    sound: ENTITY_VILLAGER_YES
deny-actions:
  - type: sound
    sound: ENTITY_VILLAGER_NO
```

With this pattern applied, every button with actions plays `ENTITY_VILLAGER_YES` when clicked, and every denied click requirement plays `ENTITY_VILLAGER_NO`, unless the button has its own `sound` action there.

---

## Variable Resolution Order

When using button patterns, the values are collected in this order, each step replacing a value of the same name from the previous ones:

1. **Inventory values**: the keys under `pattern:` in the inventory file
2. **default-values**: only for the keys the inventory did not give
3. **Global placeholders**: the values of [`global-placeholders.yml`](./global-placeholders)
4. **local-placeholders**: the values of the pattern file

So, from highest to lowest priority: `local-placeholders`, global placeholders, inventory values, `default-values`. Avoid giving a pattern variable the name of a global placeholder.

---

## Cross-Plugin Patterns

To load a pattern from another plugin's `patterns/` folder, use `plugin-name`:

```yaml
items:
  my_button:
    pattern:
      file-name: "shared_template"
      plugin-name: "OtherPlugin"
      slot: 13
```

This looks for the file `plugins/OtherPlugin/patterns/shared_template.yml`.

Accepted aliases: `plugin-name`, `pluginName`, `plugin`.

---

## Synchronizing from the Inventory Builder

Managed button patterns created in the Inventory Builder can be downloaded as YAML or applied directly
to a linked server. The server writes them to `plugins/<plugin-name>/patterns/<file-name>.yml`, verifies
the downloaded hash, and hot-reloads the pattern.

When an inventory uses one or more managed button patterns, the sync confirmation also lets you install
those dependencies before the inventory itself is downloaded and reloaded. This prevents the inventory
from being reloaded while one of its pattern files is missing or outdated.

Only saved pattern revisions are synchronized. Link the server with the website commands before using
this action in the builder.

---

## Reloading

```
/zm reload
```

All patterns (inventory, button and action) are loaded when the server starts and again with `/zm reload`. A pattern file that cannot be read logs an error. Button patterns are read from their file each time an inventory using them is loaded.

---

## Common Mistakes

### Objects in the `patterns` list

```yaml
# WRONG - will be silently ignored
patterns:
  - pattern:
      file-name: "my_decoration"

# CORRECT
patterns:
  - "my_decoration"
```

The `patterns` list only accepts strings. To use a button pattern with variables, place the `pattern:` key inside the `items` section on a specific button - not in the top-level `patterns` list.

### Forgetting `type: BUTTON`

```yaml
# WRONG - treated as an inventory pattern, "button:" section is ignored
name: "my_template"
button:
  slot: '%slot%'
  item:
    material: DIAMOND

# CORRECT
name: "my_template"
type: BUTTON
button:
  slot: '%slot%'
  item:
    material: DIAMOND
```

Without `type: BUTTON`, the file is loaded as an inventory pattern. Since it has no `items` section, it will fail to load.

### Confusing inventory patterns and button patterns

- **Inventory patterns** are referenced in the top-level `patterns: ["name"]` list. They define a set of buttons. They do **not** support variable substitution.
- **Button patterns** are referenced via `pattern:` inside a single item definition. They define one button with `%variable%` placeholders.

### Expecting variables in inventory patterns

Inventory patterns do not perform variable substitution. If you need `%placeholders%`, use a button pattern (`type: BUTTON`) instead.
