---
title: Placeholders
description: Tous les placeholders disponibles dans zMenu
---

# Placeholders

zMenu possède ses propres placeholders et prend en charge PlaceholderAPI pour afficher du contenu dynamique dans vos menus, dialogues, commandes et messages.

Il existe deux sortes de placeholders zMenu :

- **Les valeurs du menu**, écrites `%clé%` : `%player%`, `%page%`, les arguments d'une commande personnalisée, les valeurs d'une ouverture (`%open_<clé>%`), les saisies de dialogue, les placeholders locaux et globaux. Elles n'existent que là où zMenu les fournit (dans un menu, un dialogue, une action...).
- **Les placeholders `%zmenu_…%`** : ils fonctionnent partout dans zMenu, et dans les autres plugins via PlaceholderAPI.

<CalloutContainer type="info">

<CalloutTitle>Pas besoin de PlaceholderAPI dans zMenu</CalloutTitle>

<CalloutDescription>
zMenu lit directement ses propres placeholders `%zmenu_…%`, avec ou sans PlaceholderAPI. PlaceholderAPI n'est nécessaire que pour les placeholders des autres plugins (`%vault_eco_balance%`...) et pour utiliser les placeholders `%zmenu_…%` hors de zMenu (scoreboards, hologrammes...).
</CalloutDescription>

</CalloutContainer>

## Valeurs du menu

### Joueur

| Placeholder | Description      | Exemple |
|-------------|------------------|---------|
| `%player%`  | Nom du joueur    | `Notch` |

### Pages

| Placeholder  | Description                  | Exemple |
|--------------|------------------------------|---------|
| `%page%`     | Numéro de la page actuelle   | `1`     |
| `%maxPage%`  | Numéro de la dernière page   | `5`     |
| `%max-page%` | Numéro de la dernière page (alias) | `5` |

### Valeurs d'une ouverture

Les actions `inventory` et `dialog` peuvent transmettre des valeurs au menu qu'elles ouvrent avec `data`. Le menu les lit avec `%open_<clé>%` dans son titre, ses items et ses actions (dans un dialogue : son canvas, ses corps, ses saisies et ses boutons) :

```yaml
actions:
  - type: inventory
    inventory: home_edit
    data:
      home: "%home_name%"
      target: "%player_name%"
```

```yaml
# inventories/home_edit.yml
name: "Home %open_home%"
```

Ces valeurs appartiennent à cette ouverture uniquement : elles sont conservées entre les pages et les rafraîchissements, et `back` et `home` redonnent à un menu les valeurs avec lesquelles il a été ouvert. Contrairement aux arguments de commande, elles ne sont pas gardées pour les autres menus du joueur. Hors du menu (un scoreboard, un autre plugin), lisez-les pour le menu affiché au joueur avec `%zmenu_open_<clé>%`.

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les valeurs d'ouverture (`data` et `%open_<clé>%`) sont nouvelles en 1.2.0.0.
</CalloutDescription>

</CalloutContainer>

### Ce que tapent les joueurs est affiché tel quel

Le texte tapé par un joueur est affiché exactement comme il l'a tapé : ses codes couleur, balises MiniMessage et placeholders ne sont jamais lus. Cela concerne :

- les arguments des commandes personnalisées (`%<argument>%` et `%zmenu_argument_<argument>%`),
- les valeurs d'ouverture (`%open_<clé>%`),
- les `%old_text%`, `%new_text%` et `%char%` de l'enclume,
- les saisies de dialogue (sauf si la saisie a `enable-placeholders`), les valeurs des widgets de canvas (`%value%`, `%previous%`, `%zmenu_canvas_<dialog>:<clé>%`),
- les saisies de texte Bedrock.

Un joueur ne peut donc pas colorer un menu, y ajouter un événement de clic ou lui faire résoudre un placeholder. Dans les commandes lancées par les actions, le `%` d'une valeur tapée est aussi caché à PlaceholderAPI.

## Placeholders zMenu

### Pagination

| Placeholder                    | Description                                    | Exemple |
|--------------------------------|------------------------------------------------|---------|
| `%zmenu_player_page%`          | Page actuelle du menu ouvert                   | `1`     |
| `%zmenu_player_next_page%`     | Numéro de la page suivante                     | `2`     |
| `%zmenu_player_previous_page%` | Numéro de la page précédente (jamais sous `0`) | `0`     |
| `%zmenu_player_max_page%`      | Dernière page du menu ouvert                   | `5`     |

Les boutons de pagination avec un `context-id` gardent leur propre page pour chaque joueur, lue avec :

| Placeholder                                     | Description                                    |
|-------------------------------------------------|------------------------------------------------|
| `%zmenu_pagination_page_<context>%`             | Page actuelle, à partir de `0`                 |
| `%zmenu_pagination_page_one_indexed_<context>%` | Page actuelle, à partir de `1`                 |
| `%zmenu_pagination_next_page_<context>%`        | Page suivante (à partir de `1`)                |
| `%zmenu_pagination_previous_page_<context>%`    | Page précédente (jamais sous `0`)              |
| `%zmenu_pagination_max_page_<context>%`         | Dernière page (à partir de `1`) ; écrivez `<context>:<défaut>` pour donner un minimum |

### Historique des inventaires

| Placeholder                           | Description                                  | Exemple |
|---------------------------------------|----------------------------------------------|---------|
| `%zmenu_player_previous_inventories%` | Nombre d'inventaires précédents dans l'historique | `3` |

### Calculs

| Placeholder                           | Description                    | Exemple                                     |
|---------------------------------------|--------------------------------|---------------------------------------------|
| `%zmenu_math_<expression>%`           | Calcule une expression         | `%zmenu_math_5+5%` → `10`                   |
| `%zmenu_formatted_math_<expression>%` | Résultat formaté               | `%zmenu_formatted_math_1000+500%` → `1,500` |

Opérations prises en charge : `+`, `-`, `*`, `/` et les parenthèses. Écrivez un autre placeholder dans l'expression avec `{}` au lieu de `%` :

```yaml
lore:
  - "<gray>Result: %zmenu_math_10*5%"
  - "<gray>Balance x2: %zmenu_formatted_math_{vault_eco_balance}*2%"
```

### Variables

Les variables sont définies avec l'action `data` (voir [Données joueur](./player-data)). Chaque portée a les mêmes cinq placeholders :

| Placeholder | Description |
|-------------|-------------|
| `%zmenu_player_value_<clé>%` | Valeur d'une variable joueur (sa valeur par défaut si elle n'est pas définie) |
| `%zmenu_player_key_exist_<clé>%` | `true` si la variable est définie |
| `%zmenu_player_is_expired_<clé>%` | `true` si la variable n'est pas définie (ou a expiré) |
| `%zmenu_player_expire_<clé>%` | Date d'expiration (temps Unix en millisecondes, `0` si elle n'expire jamais) |
| `%zmenu_player_expire_format_<clé>%` | Temps restant avant l'expiration |

Remplacez `player_` par `server_` pour les variables de ce serveur, ou par `global_` pour les variables partagées par tous les serveurs : `%zmenu_server_value_<clé>%`, `%zmenu_global_value_<clé>%`, `%zmenu_global_key_exist_<clé>%`...

```yaml
lore:
  - "<gray>Coins: <gold>%zmenu_player_value_coins%"
  - "<gray>Event: %zmenu_global_value_event_name%"
```

### Arguments de commande

| Placeholder              | Description                      |
|--------------------------|----------------------------------|
| `%zmenu_argument_<clé>%` | Valeur d'un argument de commande |

Quand une [commande personnalisée](./custom-commands) ouvre un menu, le menu lit ses arguments avec `%<argument>%` ou `%zmenu_argument_<argument>%`. Quand un joueur exécute `/punish Notch`, `%zmenu_argument_player%` donne `Notch`, affiché tel quel :

```yaml
items:
  player-info:
    item:
      material: PLAYER_HEAD
      player-head: "%zmenu_argument_player%"
      name: "<red>Punish %zmenu_argument_player%"
```

### Placeholders globaux

| Placeholder                         | Description                       |
|-------------------------------------|-----------------------------------|
| `%zmenu_global_placeholders_<clé>%` | Valeur d'un placeholder global    |

Dans les fichiers de menu, un placeholder global peut aussi s'écrire `%<clé>%` : il est remplacé au chargement du menu. Voir [Placeholders globaux](./global-placeholders).

### Temps

| Placeholder                               | Description                               | Exemple      |
|-------------------------------------------|-------------------------------------------|--------------|
| `%zmenu_time_unix_timestamp%`             | Timestamp Unix actuel (en secondes)       | `1704067200` |
| `%zmenu_time_next_day_unix_timestamp%`    | Début de demain (en secondes)             | `1704153600` |
| `%zmenu_time_today_start_unix_timestamp%` | Début d'aujourd'hui (en secondes)         | `1704067200` |

### Inspection d'items

Inspectez n'importe quel item du menu ou de l'inventaire du joueur.

**Syntaxe :** `%zmenu_item_<source>:<slot>_<propriété>%`

| Source | Description |
|--------|-------------|
| `inventory` | Un slot du menu ouvert |
| `player` | Un slot de l'inventaire du joueur (0–35) |
| `armor` | Un slot d'armure (`helmet`, `chestplate`, `leggings`, `boots`) |

| Propriété | Description |
|-----------|-------------|
| `is_player_item` | `true` si l'item a été placé par le joueur |
| `is_zmenu_item` | `true` si l'item appartient à l'interface zMenu |
| `material` | Nom du matériau (ex. `DIAMOND`) |
| `amount` | Taille de la pile |
| `dura` | Durabilité actuelle |
| `max_dura` | Durabilité maximale |
| `name` | Nom affiché, tel qu'il est sur l'item |
| `lore` | Lore, telle qu'elle est sur l'item |
| `custommodeldata` | Valeur du custom model data |
| `enchantments` | Liste des enchantements séparés par des virgules |
| `flags` | Flags de l'item séparés par des virgules |
| `unbreakable` | `true` si incassable |
| `potion_type` | Type de potion |
| `potion_extended` | `true` si prolongée |
| `potion_upgraded` | `true` si améliorée |
| `custom_potion_effects` | Liste des effets de potion personnalisés |
| `banner_patterns` | Liste des motifs de bannière |
| `firework_power` | Puissance du feu d'artifice |
| `firework_effects` | Liste des effets du feu d'artifice |
| `skull_owner` | Propriétaire de la tête |
| `leather_color` | Couleur de l'armure en cuir |
| `book_title` | Titre du livre |
| `book_author` | Auteur du livre |
| `book_pages` | Nombre de pages du livre |
| `stored_enchantments` | Enchantements stockés dans un livre |
| `armor_trim` | Matériau/motif de l'ornement d'armure |

```yaml
lore:
  - "<gray>Slot 13: %zmenu_item_inventory:13_material%"
  - "<gray>Helmet: %zmenu_item_armor:helmet_material%"

click-requirement:
  check:
    clicks:
      - ALL
    requirements:
      - type: placeholder
        placeholder: "%zmenu_item_inventory:13_material%"
        action: EQUALS_STRING
        value: "DIAMOND"
        deny:
          - type: message
            messages:
              - "<red>Place a diamond in the slot!"
```

### Inventaire du joueur

Utile quand l'inventaire du joueur est caché avec `clear-inventory: true`, par exemple pour vérifier la place libre avant de donner des items dans une boutique.

| Placeholder                            | Description                                         | Exemple |
|----------------------------------------|-----------------------------------------------------|---------|
| `%zmenu_player_empty_slots%`           | Nombre de slots libres dans l'inventaire du joueur  | `12`    |
| `%zmenu_player_item_count_<MATERIAL>%` | Quantité totale d'un matériau dans l'inventaire     | `64`    |

```yaml
click-requirement:
  requirement:
    clicks:
      - ALL
    requirements:
      - type: placeholder
        placeholder: "%zmenu_player_empty_slots%"
        action: SUPERIOR_OR_EQUAL
        value: 1
        deny:
          - type: message
            messages:
              - "<red>Your inventory is full!"
```

### Position du joueur

Nouveau en 1.2.0.0. Les coordonnées sont celles du bloc où se trouve le joueur, arrondies en dessous.

| Placeholder               | Description                      | Exemple |
|---------------------------|----------------------------------|---------|
| `%zmenu_player_x%`        | Coordonnée X                     | `-120`  |
| `%zmenu_player_y%`        | Coordonnée Y                     | `64`    |
| `%zmenu_player_z%`        | Coordonnée Z                     | `35`    |
| `%zmenu_player_chunk_x%`  | Coordonnée X du chunk du joueur  | `-8`    |
| `%zmenu_player_chunk_z%`  | Coordonnée Z du chunk du joueur  | `2`     |
| `%zmenu_player_world%`    | Nom du monde du joueur           | `world` |

Un joueur hors ligne donne `0`, et un texte vide pour le monde.

### Statistiques

| Placeholder                      | Description                       | Exemple      |
|----------------------------------|-----------------------------------|--------------|
| `%zmenu_statistic_hours_played%` | Heures de jeu (arrondies en dessous) | `42`      |
| `%zmenu_statistic_time_played%`  | Temps de jeu formaté              | `1d 18h 30m` |

### Canvas de dialogue

| Placeholder                     | Description |
|---------------------------------|-------------|
| `%zmenu_canvas_<dialog>:<clé>%` | Valeur d'un widget de canvas d'un dialogue, pour le joueur (affichée telle quelle) |

### Sans joueur

PlaceholderAPI demande parfois des placeholders sans joueur (console, scoreboards, hologrammes). Les placeholders zMenu donnent alors une valeur neutre (`0`, `1` ou un texte vide) au lieu d'une erreur ; `%zmenu_argument_<clé>%` reste tel qu'il est écrit.

## PlaceholderAPI

Quand PlaceholderAPI est installé, tous ses placeholders fonctionnent dans les titres, les noms et lores d'items, les composants d'items, les messages, les conditions et les actions. Installez les expansions avec `/papi ecloud download <nom>`.

| Expansion | Placeholders                                           |
|-----------|--------------------------------------------------------|
| Player    | `%player_name%`, `%player_health%`, `%player_level%`   |
| Vault     | `%vault_eco_balance%`, `%vault_eco_balance_formatted%` |
| Statistic | `%statistic_deaths%`, `%statistic_player_kills%`       |
| Server    | `%server_online%`, `%server_max_players%`              |
| LuckPerms | `%luckperms_prefix%`, `%luckperms_primary_group_name%` |

```yaml
items:
  profile:
    slot: 4
    item:
      material: PLAYER_HEAD
      player-head: "%player_name%"
      name: "<gold>%player_name%'s Profile"
      lore:
        - "<gray>Health: <red>%player_health%"
        - "<gray>Level: <green>%player_level%"
        - "<gray>Balance: <gold>$%vault_eco_balance_formatted%"
```

Une valeur zMenu peut être écrite dans un placeholder PlaceholderAPI : zMenu écrit d'abord ses valeurs, puis PlaceholderAPI lit le placeholder complété, comme dans `%math_0_%amount%+1%`.

## Placeholders locaux

Définissez des valeurs pour un seul fichier de menu, lues avec `%clé%` :

```yaml
local-placeholders:
  price: "100"
  item-name: "Special Sword"

items:
  shop-item:
    item:
      name: "<gold>%item-name%"
      lore:
        - "<gray>Price: <green>$%price%"
```

## Modificateurs de placeholders

Les valeurs du menu de zMenu (arguments de commande, `%page%`, `%player%`, saisies de formulaires Bedrock, saisies de dialogue...) peuvent être transformées dans le placeholder lui-même, en ajoutant un ou plusieurs modificateurs après un point :

```yaml
- "<gray>Category: <white>%category.capitalize%"     # weapons -> Weapons
- "<gray>Page <white>%page.pad:2%"                   # 3 -> 03
- "<gray>Name: <white>%name.trim.max:16%"            # modifiers can be chained
- "<gray>Amount: <white>%amount.default:1%"          # 1 when the argument is empty
- "console-command: give %player% diamond %amount.int.safe%"
```

| Modificateur | Exemple | Résultat |
|--------------|---------|----------|
| `upper` / `lower` | `%name.upper%` | Majuscules / minuscules |
| `capitalize` | `%name.capitalize%` | Première lettre en majuscule, le reste en minuscules |
| `trim` | `%name.trim%` | Retire les espaces autour |
| `length` | `%name.length%` | Nombre de caractères |
| `empty` | `%name.empty%` | `true` si vide |
| `isnumber` | `%amount.isnumber%` | `true` si la valeur est un nombre |
| `safe` | `%name.safe%` | Retire `;`, `&`, `§` et les retours à la ligne (sûr dans une commande) |
| `default:<valeur>` | `%amount.default:1%` | `<valeur>` si vide |
| `max:<n>` | `%name.max:16%` | Coupé à `<n>` caractères |
| `pad:<n>` | `%page.pad:3%` | Complété à gauche par des zéros jusqu'à `<n>` caractères |
| `int`, `round`, `floor`, `ceil` | `%price.round%` | Nombre entier |
| `abs` | `%value.abs%` | Valeur absolue |
| `negative`, `even` | `%value.even%` | `true` / `false` |
| `0f`, `1f`, `2f`, `3f` | `%price.2f%` | Nombre avec 0 à 3 décimales |
| `comma` | `%price.comma%` | Séparateur de milliers (`1,234,567`) |
| `add_one`, `remove_one` | `%page.add_one%` | Valeur + 1 / - 1 |
| `add:<n>`, `sub:<n>` | `%page.add:10%` | Valeur + n / - n |

Un modificateur inconnu, un argument manquant ou un modificateur numérique appliqué à une valeur non numérique donne un résultat vide. Les anciens préfixes (`%upper_key%`, `%lower_key%`, `%capitalize_key%`, `%add_one_key%`, `%remove_one_key%`) fonctionnent toujours. La façon dont les modificateurs numériques lisent et écrivent les séparateurs est réglée par `number-style` dans `config.yml` (`auto`, `english` ou `european`).

<CalloutContainer type="info">

<CalloutDescription>
Les modificateurs s'appliquent aux valeurs du menu de zMenu, pas aux placeholders PlaceholderAPI. Pour PlaceholderAPI, utilisez les options de formatage de l'expansion.
</CalloutDescription>

</CalloutContainer>

## Cache PlaceholderAPI

Pour appeler PlaceholderAPI moins souvent, vous pouvez mettre ses valeurs en cache dans `config.yml` :

```yaml
enable-cache-placeholder-api: false

# How long a value is kept, in milliseconds (1000 = 1 second)
cache-placeholder-api: 20
```

<CalloutContainer type="warning">

<CalloutDescription>
Avec le cache, les valeurs de PlaceholderAPI ne se mettent pas à jour instantanément. Ne l'activez qu'en cas de problèmes de performance.
</CalloutDescription>

</CalloutContainer>

## Déboguer les placeholders

Si un placeholder PlaceholderAPI ne fonctionne pas :

1. Vérifiez que PlaceholderAPI est installé : `/papi info`
2. Testez le placeholder : `/papi parse me %placeholder_name%`
3. Vérifiez que l'expansion est installée : `/papi list`
4. Installez-la : `/papi ecloud download <expansion>`, puis `/papi reload`

Un placeholder `%zmenu_…%` qui échoue reste tel qu'il est écrit et son erreur est affichée une seule fois dans la console.

## Référence rapide

| Catégorie  | Placeholder                                                | Description               |
|------------|------------------------------------------------------------|---------------------------|
| Joueur     | `%player%`                                                 | Nom du joueur             |
| Page       | `%page%`, `%maxPage%`                                      | Page actuelle / dernière  |
| Ouverture  | `%open_<key>%`, `%zmenu_open_<key>%`                       | Valeur d'ouverture        |
| Calcul     | `%zmenu_math_<expr>%`                                      | Calcule une expression    |
| Variable   | `%zmenu_player_value_<key>%`                               | Variable joueur           |
| Variable   | `%zmenu_server_value_<key>%`, `%zmenu_global_value_<key>%` | Variable serveur / globale |
| Argument   | `%zmenu_argument_<key>%`                                   | Argument de commande      |
| Global     | `%zmenu_global_placeholders_<key>%`                        | Valeur globale            |
| Temps      | `%zmenu_time_unix_timestamp%`                              | Temps Unix                |
| Item       | `%zmenu_item_<source>:<slot>_<property>%`                  | Propriété d'un item       |
| Inventaire | `%zmenu_player_empty_slots%`                               | Slots libres              |
| Inventaire | `%zmenu_player_item_count_<MAT>%`                          | Nombre d'items            |
| Position   | `%zmenu_player_x%`, `_y%`, `_z%`, `_world%`                | Bloc et monde             |
| Position   | `%zmenu_player_chunk_x%`, `_chunk_z%`                      | Chunk                     |
| Stats      | `%zmenu_statistic_hours_played%`                           | Heures de jeu             |

## Étapes suivantes

- Découvrez les [Placeholders globaux](./global-placeholders)
- Configurez les [Données joueur](./player-data) pour les variables
- Créez des [Conditions](./buttons/button#requirements) dynamiques
