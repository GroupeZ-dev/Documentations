---
title: Patterns
description: Boutons réutilisables, modèles de boutons et actions par défaut partagés par vos inventaires
---

# Patterns

zMenu a trois types de patterns, chacun pour un besoin de réutilisation différent :

| Type | Dossier | Rôle | Utilisé via |
|---|---|---|---|
| **Pattern d'inventaire** | `patterns/` | Boutons de décoration / mise en page partagés entre inventaires | `patterns: ["nom"]` dans l'inventaire |
| **Pattern de bouton** | `patterns/` | Modèle d'un seul bouton, avec des variables | section `pattern:` dans un item |
| **Pattern d'actions** | `actions_patterns/` | Actions par défaut ajoutées aux boutons d'un inventaire | `action-patterns: ["nom"]` dans l'inventaire |

Les deux premiers sont dans le même dossier et se distinguent par la clé `type` du fichier.

## Emplacement des fichiers

```
plugins/zMenu/
├── patterns/               # Patterns d'inventaire et patterns de bouton
│   ├── my_decoration.yml   # type: INVENTORY (défaut)
│   └── my_button.yml       # type: BUTTON
└── actions_patterns/       # Patterns d'actions
    └── default-actions.yml
```

Les sous-dossiers sont supportés : `patterns/borders/simple.yml` fonctionne. Les patterns d'inventaire et d'actions sont nommés par leur clé `name`, jamais par leur fichier ou leur dossier. Les noms sont lus sans tenir compte de la casse, et `-` et `_` sont équivalents.

---

## Patterns d'inventaire

Un pattern d'inventaire définit un ensemble de boutons (décorations, navigation, etc.) que l'on peut ajouter à n'importe quel inventaire. Voyez-le comme une couche réutilisable.

### Structure

```yaml
name: "pattern_example"        # Nom unique utilisé pour référencer ce pattern
size: 54                       # Taille de l'inventaire (multiple de 9)
# type: INVENTORY              # Optionnel - INVENTORY est la valeur par défaut
# enable-multi-page: false     # Placer les boutons par page, comme ceux de l'inventaire
# matrix:                      # Matrice optionnelle (même syntaxe que les inventaires)
# settings:                    # Réglages optionnels donnés à chaque inventaire qui utilise le pattern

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

| Clé | Obligatoire | Description |
|---|---|---|
| `name` | Oui | Identifiant unique. Les inventaires utilisent ce nom. |
| `size` | Non | `54` par défaut. Doit être un multiple de 9. |
| `type` | Non | `INVENTORY` (défaut) ou `BUTTON`. Avec `BUTTON`, le fichier est chargé comme pattern de bouton. |
| `enable-multi-page` | Non | Alias `enableMultiPage`. `false` (défaut) : chaque bouton du pattern est affiché sur chaque page de l'inventaire. `true` : les boutons du pattern sont placés par page (`page`, cases au-delà de la taille de l'inventaire), comme ceux de l'inventaire. |
| `matrix` | Non | Matrice optionnelle, même format que dans les inventaires. |
| `settings` | Non | Réglages donnés à chaque inventaire qui utilise le pattern (voir [settings](#settings)). |
| `items` | Oui | Les boutons à placer. Même syntaxe que la section `items` d'un inventaire. Un pattern sans `items` n'est pas chargé. |

### Utilisation dans un inventaire

Référencez un ou plusieurs patterns d'inventaire par leur nom dans la liste `patterns` :

```yaml
name: "&6Shop"
size: 54
patterns:
  - "pattern_example"
  - "pagination"

items:
  # vos boutons propres à l'inventaire ...
```

Les boutons des patterns sont placés en premier, dans l'ordre de la liste, puis ceux de l'inventaire : sur une même case, le bouton de l'inventaire l'emporte. Un inventaire qui utilise un pattern pas encore chargé l'attend, et se charge dès que le pattern est là.

### Exemple : décoration

Fichier `patterns/pattern_example.yml` (fourni avec zMenu) :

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

Utilisation dans un inventaire :

```yaml
name: "&eExample"
size: 54
patterns:
  - "pattern_example"

items:
  # ...
```

### Exemple : navigation avec pagination

Fichier `patterns/pagination.yml` :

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

Avec `enable-multi-page: true`, les boutons du pattern suivent les pages de l'inventaire.

### settings

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Un pattern d'inventaire peut avoir une section `settings`, comme un [inventaire](./inventories/inventory#settings).
</CalloutDescription>

</CalloutContainer>

Chaque inventaire qui utilise le pattern reprend ses réglages ; la section `settings` de l'inventaire lui-même l'emporte. Utilisez-la pour partager des options entre de nombreux menus :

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

Les clés sont celles qu'un inventaire peut changer (`close-on-move`, `cooldown-click-milliseconds`, `all-clicks-type`...) ; voir [Réglages](./settings). Une valeur incorrecte ou une clé inconnue empêche le chargement du pattern. Un pattern qui utilise les réglages d'un addon (`settings.myaddon.max-claims`) attend l'addon, comme un inventaire. `/zm settings menu <menu>` affiche `[pattern <nom>]` à côté des valeurs qui viennent d'un pattern.

---

## Patterns de bouton

Un pattern de bouton est un modèle pour **un seul bouton**. L'inventaire qui l'utilise donne des variables (placeholders `%clé%`) qui sont remplacées avant le chargement du bouton. C'est le type de pattern le plus puissant.

### Structure

```yaml
name: "pattern_cookies"       # Nom unique
type: BUTTON                  # Doit être BUTTON

button:                       # Tout ce qui est ici devient la définition du bouton
  slot: '%slot%'
  item:
    material: '%material%'
    name: "&a%name%"
    lore:
      - "&7Click to buy"
  # click-requirement, actions, view_requirement, else ... vont ici
```

| Clé | Obligatoire | Description |
|---|---|---|
| `name` | Oui | Identifiant unique. |
| `type` | Oui | Doit être `BUTTON`. Sans cette clé, le fichier est traité comme un pattern d'inventaire et `button:` est ignoré. |
| `button` | Oui | La définition du bouton. Accepte toutes les propriétés d'un bouton normal (slot, item, actions, click-requirement, view_requirement, else, etc.). |
| `default-values` | Non | Valeurs de repli des variables (voir [plus bas](#default-values)). |
| `local-placeholders` | Non | Valeurs supplémentaires définies dans le fichier du pattern (voir [plus bas](#local-placeholders)). |

### Utilisation dans un inventaire

Dans la section `items` d'un inventaire, ajoutez une clé `pattern` au bouton :

```yaml
items:
  grandma:
    pattern:
      file-name: "pattern_cookies"   # Le fichier du pattern
      slot: 20                       # Donné comme %slot%
      material: CAKE                 # Donné comme %material%
      name: "Grand Ma"              # Donné comme %name%
      key: "grandma"                # Donné comme %key%
      price: 10                      # Donné comme %price%
```

Chaque clé sous `pattern:` (sauf `file-name`, `plugin-name` et leurs alias) devient une variable. zMenu récupère toutes les clés, puis remplace les placeholders `%clé%` de la section `button` du pattern avant de la charger.

### Remplacement des variables

Toute valeur entourée de `%...%` dans le fichier du pattern est remplacée par la valeur donnée par l'inventaire. Par exemple :

**Fichier du pattern :**
```yaml
button:
  slot: '%slot%'
  item:
    material: '%material%'
    name: "&a%name%"
```

**Utilisation dans l'inventaire :**
```yaml
pattern:
  file-name: "my_pattern"
  slot: 13
  material: DIAMOND
  name: "Shiny"
```

**Résultat :** case `13`, matériau `DIAMOND`, nom `&aShiny`.

### Modificateurs de variables

Un modificateur transforme la valeur d'une variable. Écrivez-le après le nom de la variable, avec un point : `%key.upper%`. Les modificateurs s'enchaînent (`%name.lower.capitalize%`) et certains prennent un argument après deux-points (`%price.add:10%`).

| Modificateur | Exemple (`key = hello`) | Résultat |
|---|---|---|
| `upper` | `%key.upper%` | `HELLO` |
| `lower` | `%key.lower%` | `hello` |
| `capitalize` | `%key.capitalize%` | `Hello` |
| `add_one` | `%key.add_one%` (key = `5`) | `6` |
| `remove_one` | `%key.remove_one%` (key = `5`) | `4` |
| `add:<n>` / `sub:<n>` | `%key.add:10%` (key = `5`) | `15` |

Les modificateurs numériques donnent un texte vide quand la valeur n'est pas un nombre. D'autres modificateurs existent aussi, comme `comma`, `round`, `trim` ou `default:<texte>`.

L'ancienne forme en préfixe fonctionne toujours pour `upper_`, `lower_`, `capitalize_`, `add_one_` et `remove_one_` : si l'inventaire donne `level: 3`, `%remove_one_level%` et `%level.remove_one%` donnent tous deux `2`.

### Clés spéciales

Ces clés ne sont **pas** des variables : elles contrôlent le chargement du pattern.

| Clé | Alias | Description |
|---|---|---|
| `file-name` | `fileName`, `file` | Chemin du fichier du pattern dans le dossier `patterns/`, sans `.yml` (`my_template`, `shop/item_template`) |
| `plugin-name` | `pluginName`, `plugin` | Charge le pattern depuis le dossier `patterns/` d'un autre plugin |

### default-values

Vous pouvez définir des valeurs de repli directement dans le fichier du pattern. Si l'inventaire ne donne pas une variable, la valeur par défaut est utilisée :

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

Si l'inventaire ne donne que `slot: 5`, le bouton utilisera le matériau `STONE` et le nom `Default Name`.

**Priorité :** les valeurs de l'inventaire passent avant les valeurs par défaut.

### local-placeholders

Des valeurs supplémentaires peuvent être définies dans le fichier du pattern sous `local-placeholders`. Elles sont chargées **en dernier** et remplacent une valeur de même nom donnée par l'inventaire (voir [Ordre de résolution des variables](#ordre-de-résolution-des-variables)) :

```yaml
name: "my_template"
type: BUTTON

local-placeholders:
  prefix: "&7[Shop] "

button:
  item:
    name: "%prefix%%name%"
```

### Variables de type liste

Quand la valeur d'une variable est une liste YAML, zMenu développe chaque entrée sur une ligne séparée, par exemple dans un `lore`. C'est utile pour décrire des récompenses :

**Inventaire :**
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

**Fichier du pattern (section lore) :**
```yaml
lore:
  - '&eRewards:'
  - '%rewards%'
  - ''
```

**Résultat :** la ligne `%rewards%` devient deux lignes (`&f50$` et `&fx4 Iron Ingots`), le lore affiche donc :
```
&eRewards:
&f50$
&fx4 Iron Ingots

```

Le même développement s'applique aux listes `commands` des actions : un placeholder `%commands%` dans la liste `commands` d'une action `console_command` devient plusieurs commandes.

### view-requirement et else au niveau de l'item

Vous pouvez ajouter `view-requirement` et `else` **côté inventaire**, en dehors de la section `button` du pattern. Ils sont chargés à part et appliqués par-dessus le bouton du pattern :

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

Vous réutilisez ainsi le même pattern avec des conditions d'affichage différentes selon l'inventaire, sans modifier le fichier du pattern.

Note : le fichier du pattern peut aussi contenir `view-requirement` et `else` dans sa section `button` ; les deux sources sont supportées.

### Exemple : Cookie Clicker

**Fichier du pattern** `patterns/pattern_cookies.yml` :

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

**Fichier d'inventaire** `inventories/examples/cookies.yml` :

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

Le même modèle `pattern_cookies` est utilisé trois fois avec des variables différentes : trois boutons d'amélioration à partir d'un seul pattern.

### Exemple : récompenses de temps de jeu

Cet exemple montre des chaînes de `else` imbriquées et le modificateur `%remove_one_level%`. Le pattern affiche un item différent selon l'état du joueur (déjà récupéré, pas assez de temps de jeu, niveau précédent à récupérer, ou prêt à récupérer).

**Fichier du pattern** `patterns/playtime_reward.yml` (simplifié) :

```yaml
name: "playtime_reward"
type: BUTTON
button:
  updateOnClick: true
  page: '%page%'
  slot: '%slot%'

  # État 1 : déjà récupéré (niveau >= actuel)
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
      - '%rewards%'          # Variable liste - devient plusieurs lignes
      - '&cAlready claimed'

  else:
    # État 2 : pas assez de temps de jeu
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
      # État 3 : il faut d'abord récupérer le niveau précédent
      view-requirement:
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_playtime_level%"
            value: '%remove_one_level%'    # niveau moins 1
            action: LOWER
      item:
        url: '%head%'
        name: '%color%Level %level%'
        lore:
          - '%rewards%'
          - '&cClaim the previous reward first'

      else:
        # État 4 : prêt à récupérer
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
                  - '%commands%'       # Variable liste - devient plusieurs commandes
              - type: sound
                sound: ENTITY_PLAYER_LEVELUP
        item:
          url: '%head%'
          name: '%color%Level %level%'
          lore:
            - '%rewards%'
            - '&aClick to claim'
```

**Utilisation dans l'inventaire** (un bouton montré) :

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

Points clés :
- `%remove_one_level%` applique le modificateur `remove_one` à la variable `level` : si `level` vaut `3`, cela donne `2`
- `%rewards%` est une variable liste : elle devient deux lignes de lore
- `%commands%` est une variable liste : elle devient deux commandes console
- La chaîne de `else` imbriqués crée quatre états visuels

---

## Patterns d'actions

Les patterns d'actions ajoutent des actions par défaut aux boutons d'un inventaire. Leurs fichiers sont dans le dossier `plugins/zMenu/actions_patterns/`.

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

| Clé | Description |
|---|---|
| `name` | Identifiant unique de ce pattern d'actions |
| `actions` | Ajoutées aux `actions` des boutons et aux actions `success` de leurs click requirements |
| `deny-actions` | Ajoutées aux actions `deny` des click requirements des boutons |

Une action du pattern n'est ajoutée que si la liste du bouton n'a aucune action du même `type` : un bouton remplace donc une action du pattern en écrivant sa propre action de ce type. Un bouton dont la liste `actions` est vide ne reçoit pas les actions du pattern, sauf s'il définit `stop-on-empty: false`.

### Utilisation dans un inventaire

Référencez les patterns d'actions par leur nom dans la liste `action-patterns` :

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
Comme `patterns`, la liste `action-patterns` n'accepte que des **chaînes de caractères**. Les objets ne sont pas supportés.
</CalloutDescription>

</CalloutContainer>

### Exemple

Fichier `actions_patterns/default-actions.yml` (fourni avec zMenu) :

```yaml
name: default-actions
actions:
  - type: sound
    sound: ENTITY_VILLAGER_YES
deny-actions:
  - type: sound
    sound: ENTITY_VILLAGER_NO
```

Avec ce pattern, chaque bouton qui a des actions joue `ENTITY_VILLAGER_YES` au clic, et chaque click requirement refusé joue `ENTITY_VILLAGER_NO`, sauf si le bouton a déjà sa propre action `sound` à cet endroit.

---

## Ordre de résolution des variables

Pour les patterns de bouton, les valeurs sont rassemblées dans cet ordre, chaque étape remplaçant une valeur de même nom des étapes précédentes :

1. **Valeurs de l'inventaire** : les clés sous `pattern:` dans le fichier d'inventaire
2. **default-values** : seulement pour les clés que l'inventaire n'a pas données
3. **Placeholders globaux** : les valeurs de [`global-placeholders.yml`](./global-placeholders)
4. **local-placeholders** : les valeurs du fichier du pattern

Donc, de la priorité la plus haute à la plus basse : `local-placeholders`, placeholders globaux, valeurs de l'inventaire, `default-values`. Évitez de donner à une variable de pattern le nom d'un placeholder global.

---

## Patterns d'autres plugins

Pour charger un pattern depuis le dossier `patterns/` d'un autre plugin, utilisez `plugin-name` :

```yaml
items:
  my_button:
    pattern:
      file-name: "shared_template"
      plugin-name: "OtherPlugin"
      slot: 13
```

Cela cherche le fichier `plugins/OtherPlugin/patterns/shared_template.yml`.

Alias acceptés : `plugin-name`, `pluginName`, `plugin`.

---

## Synchronisation depuis l'Inventory Builder

Les patterns de bouton gérés, créés dans l'Inventory Builder, peuvent être téléchargés en YAML ou appliqués directement à un serveur lié. Le serveur les écrit dans `plugins/<plugin-name>/patterns/<file-name>.yml`, vérifie le hash téléchargé et recharge le pattern à chaud.

Quand un inventaire utilise un ou plusieurs patterns de bouton gérés, la confirmation de synchronisation permet aussi d'installer ces dépendances avant que l'inventaire lui-même soit téléchargé et rechargé. Cela évite de recharger l'inventaire alors qu'un de ses fichiers de pattern manque ou n'est pas à jour.

Seules les révisions enregistrées des patterns sont synchronisées. Liez le serveur avec les commandes du site avant d'utiliser cette action dans le builder.

---

## Rechargement

```
/zm reload
```

Tous les patterns (d'inventaire, de bouton et d'actions) sont chargés au démarrage du serveur puis à nouveau avec `/zm reload`. Un fichier de pattern illisible affiche une erreur. Les patterns de bouton sont relus depuis leur fichier à chaque chargement d'un inventaire qui les utilise.

---

## Erreurs fréquentes

### Des objets dans la liste `patterns`

```yaml
# FAUX - ignoré sans message
patterns:
  - pattern:
      file-name: "my_decoration"

# CORRECT
patterns:
  - "my_decoration"
```

La liste `patterns` n'accepte que des chaînes de caractères. Pour utiliser un pattern de bouton avec des variables, placez la clé `pattern:` dans la section `items`, sur un bouton précis, et non dans la liste `patterns` de premier niveau.

### Oublier `type: BUTTON`

```yaml
# FAUX - traité comme un pattern d'inventaire, la section "button:" est ignorée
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

Sans `type: BUTTON`, le fichier est chargé comme un pattern d'inventaire. Comme il n'a pas de section `items`, son chargement échoue.

### Confondre patterns d'inventaire et patterns de bouton

- Les **patterns d'inventaire** sont référencés dans la liste `patterns: ["nom"]` de premier niveau. Ils définissent un ensemble de boutons. Ils ne remplacent **pas** de variables.
- Les **patterns de bouton** sont référencés via `pattern:` dans la définition d'un item. Ils définissent un bouton avec des placeholders `%variable%`.

### Attendre des variables dans un pattern d'inventaire

Les patterns d'inventaire ne remplacent pas de variables. Si vous avez besoin de `%placeholders%`, utilisez un pattern de bouton (`type: BUTTON`).
