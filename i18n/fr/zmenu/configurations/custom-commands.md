---
title: Commandes personnalisées
description: Créer des commandes personnalisées pour ouvrir vos inventaires
---

# Commandes personnalisées

zMenu vous permet de créer vos propres commandes qui ouvrent des inventaires et exécutent des actions. Au lieu de `/zm open shop`, les joueurs tapent simplement `/shop`.

Les commandes personnalisées sont de vraies commandes Brigadier, comme les commandes vanilla : le client vérifie et complète chaque argument pendant la saisie, et affiche l'erreur vanilla pour une valeur incorrecte.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les fichiers de commandes ont un nouveau format. Les fichiers de l'ancien format continuent de fonctionner : zMenu les convertit au chargement, réécrit le fichier dans le nouveau format et garde l'original à côté sous le nom `<nom>.yml.old`. La console liste ce qui n'a pas pu être gardé à l'identique. Voir [Conversion des anciens fichiers](#conversion-des-anciens-fichiers).
</CalloutDescription>

</CalloutContainer>

## Fichiers de commandes

Les commandes sont définies dans `plugins/zMenu/commands/`, dans `commands.yml` et dans tout autre fichier `.yml` du dossier ou de ses sous-dossiers. zMenu génère `commands.yml` et l'exemple `commands/punish/punish.yml`.

```
plugins/zMenu/commands/
├── commands.yml
├── punish/
│   └── punish.yml
└── shop/
    └── shop_commands.yml
```

Chaque fichier a une section `commands` :

```yaml
commands:
  shop:
    executes:
      inventory: shop_menu
```

Cela crée `/shop`, qui ouvre l'inventaire `shop_menu`.

## Options des commandes

Chaque commande, et chaque sous-commande, a les mêmes clés. Les clés inconnues sont des erreurs, donc une faute de frappe comme `permision` est signalée dans la console.

| Clé | Description |
|-----|-------------|
| `name` | La commande (par défaut : le nom de la section). En minuscules |
| `aliases` | Autres noms |
| `description` | Affichée dans `/help` |
| `permission` | Nécessaire pour voir et exécuter la commande |
| `deny-message` | Garde la commande visible pour les joueurs sans la permission et leur envoie ce message |
| `sender` | Qui peut l'exécuter : `any` (par défaut), `player` ou `console` |
| `arguments` | Arguments typés, voir [Arguments](#arguments) |
| `flags` | Options `--nom`, voir [Flags](#flags) |
| `executes` | Ce que fait la commande : `inventory`, `actions`, `requirements` |
| `sub-commands` | Commandes tapées après celle-ci |
| `usage` | Le message d'utilisation, à la place de celui généré |

### permission et deny-message

```yaml
commands:
  shop:
    permission: "server.shop"
    deny-message: "<red>You need to be a member to access the shop!"
    executes:
      inventory: shop
```

Un joueur sans la permission d'une commande qui n'a pas de `deny-message` reçoit « Unknown or incomplete command » et ne voit pas la commande. Avec un `deny-message`, la commande reste visible et le message est envoyé, pour ses sous-commandes aussi.

### sender

| Valeur | Qui peut exécuter la commande |
|--------|-------------------------------|
| `any` | Les joueurs et la console (par défaut) |
| `player` | Les joueurs uniquement |
| `console` | La console uniquement |

Quand la console exécute une commande, les actions s'exécutent pour le premier joueur donné en argument, et l'inventaire s'ouvre pour lui. Sans joueur, la commande échoue.

### executes

```yaml
executes:
  inventory: shop_main           # an inventory, or plugin:inventory
  requirements:                  # each runs its success or deny actions
    member:
      requirements:
        - type: permission
          permission: "server.member"
      deny:
        - type: message
          messages:
            - "<gray>Become a member to unlock more items."
  actions:
    - type: sound
      sound: BLOCK_CHEST_OPEN
```

Les `requirements` s'exécutent d'abord (chacune exécute ses actions `success` ou `deny`, et la commande continue dans tous les cas), puis les `actions`, puis l'inventaire s'ouvre. Voir [Conditions](./requirements) et [Actions](./buttons/actions).

### aliases

```yaml
aliases:
  - store
  - market
```

Les noms de commandes, les alias et les sous-commandes sont en minuscules et respectent la casse : `/shop BUY` n'exécute pas `buy`.

### sub-commands

Une sous-commande accepte les mêmes clés qu'une commande. Une commande qui n'a que des `sub-commands` envoie leur utilisation.

```yaml
commands:
  shop:
    executes:
      inventory: shop_main
    sub-commands:
      weapons:
        executes:
          inventory: shop_weapons
      armor:
        permission: "server.shop.armor"
        executes:
          inventory: shop_armor
```

Cela donne `/shop`, `/shop weapons` et `/shop armor`.

## Arguments

Les arguments sont typés. Ils sont obligatoires sauf avec `optional: true`. Placez les arguments facultatifs à la fin : un argument ne peut être tapé qu'après ceux qui le précèdent.

```yaml
arguments:
  - name: target
    type: player
  - name: amount
    type: integer
    min: 1
    max: 64
    optional: true
    default: "1"
  - name: reason
    type: word
    optional: true
    default: other
    suggestions:
      cheat: "Hacked client"
      chat: "Chat abuse"
      other: ""
```

| Clé | Description |
|-----|-------------|
| `name` | Le nom, aussi le placeholder `%<nom>%` |
| `type` | Le type d'argument (par défaut `word`), voir ci-dessous |
| `optional` | `true` pour le rendre facultatif (les arguments sont obligatoires par défaut) |
| `default` | La valeur utilisée quand un argument facultatif n'est pas donné |
| `suggestions` | Complétions : une liste, ou `valeur: infobulle` |
| `executes` | S'exécute quand c'est le dernier argument donné ; son `inventory` remplace celui de la commande |
| `main-executes` | `false` pour ne pas exécuter le `executes` de la commande quand c'est le dernier argument donné (par défaut `true`) |
| `min`, `max`, `values`, `registry`, `center-integers` | Options de certains types, voir ci-dessous |

### Types d'arguments

| Type | Valeur | Options |
|------|--------|---------|
| `word` | Un mot | |
| `string` | Un mot, ou un texte entre guillemets | |
| `greedy` | Le reste de la ligne (dernier argument uniquement) | |
| `message` | Le reste de la ligne (dernier argument uniquement) | |
| `integer`, `long` | Un nombre entier | `min`, `max` |
| `double`, `float` | Un nombre décimal | `min`, `max` |
| `bool` | `true` ou `false` | |
| `choice` | Une valeur d'une liste | `values` |
| `player` | Un joueur en ligne | |
| `players` | Un ou plusieurs joueurs en ligne (sélecteurs acceptés) | |
| `offline-player` | Un joueur déjà venu sur le serveur | |
| `bedrock-player` | Un joueur Bedrock en ligne (Geyser/Floodgate), seuls eux sont proposés | |
| `entity`, `entities` | Une ou plusieurs entités (sélecteurs) | |
| `world` | Un monde | |
| `location` | Trois nombres, `~` accepté | `center-integers` |
| `block-position` | Une position de bloc | |
| `item` | Un item | |
| `resource` | Une entrée d'un registre du jeu | `registry` : `enchantment`, `entity-type`, `effect`, `sound`, `biome`, `item`, `block`, `attribute` |
| `component` | Un composant de texte JSON | |
| `time` | Une durée (`1d`, `20t`…) | `min` |
| `uuid` | Un UUID | |

```yaml
arguments:
  - name: mode
    type: choice
    values: [survival, creative, adventure]
  - name: mob
    type: resource
    registry: entity-type
```

Les addons peuvent ajouter des types d'arguments : ils sont listés dans leur propre documentation.

### Arguments comme placeholders

Chaque argument et chaque flag est un placeholder portant son nom : `%target%`, `%amount%`. La valeur est aussi enregistrée comme argument du joueur pour les menus, lue avec `%zmenu_argument_<nom>%` dans l'inventaire que la commande ouvre. Une valeur tapée par un joueur est affichée exactement comme tapée : ses codes couleur, balises MiniMessage et placeholders ne sont jamais lus.

### Arguments avec leurs propres actions

```yaml
commands:
  teleport:
    permission: "server.teleport"
    sender: player
    arguments:
      - name: target
        type: player
        main-executes: false
        executes:
          actions:
            - type: player-command
              commands:
                - "tp %target%"
    executes:
      inventory: teleport_menu
```

`/teleport` ouvre `teleport_menu` ; `/teleport Steve` exécute seulement les actions de l'argument.

## Flags

Les flags sont des options `--nom` facultatives tapées après les arguments, dans n'importe quel ordre. Quand le dernier argument est `greedy` ou `message`, ils sont tapés avant les arguments.

```yaml
flags:
  - name: silent
    aliases: [s]          # -s works too
  - name: days
    type: integer
    min: 1
    default: "7"
```

Un flag sans `type` est un interrupteur : `%silent%` vaut `true` quand il est tapé, `false` sinon. Un flag avec un type prend une valeur, avec `default` et `suggestions` comme un argument.

```
/punish Steve                    -> %reason% = other, %silent% = false, %days% = 7
/punish Steve cheat --silent     -> %silent% = true
/punish Steve chat -s --days 30  -> %silent% = true, %days% = 30
```

## Exemple complet

Le fichier fourni `commands/punish/punish.yml` :

```yaml
commands:
  punish:
    permission: "admin.punish"
    aliases:
      - sanction
    sender: player
    arguments:
      - name: target
        type: player
      - name: reason
        type: word
        optional: true
        default: other
        suggestions:
          cheat: "Hacked client"
          chat: "Chat abuse"
          skin: "Inappropriate skin"
          other: ""
    flags:
      - name: silent
        aliases: [s]
      - name: days
        type: integer
        min: 1
        default: "7"
    executes:
      inventory: example_punish
      requirements:
        announce:
          requirements:
            - type: placeholder
              placeholder: "%silent%"
              value: "false"
              action: EQUALS_STRING
          success:
            - type: broadcast
              messages:
                - "&c%target% &7is being punished for &f%reason% &7(%days% days)."
      actions:
        - type: message
          messages:
            - "&7You will put a punishment to the player &f&n%target%&r &7with the reason&8: &f%reason% &7for &f%days% &7days."
```

Un ensemble de menus pour un serveur :

```yaml
commands:
  menu:
    aliases: [gui, server]
    executes:
      inventory: main_menu
      actions:
        - type: sound
          sound: BLOCK_CHEST_OPEN
  shop:
    permission: "server.shop"
    aliases: [store, market]
    executes:
      inventory: shop_main
    sub-commands:
      vip:
        permission: "server.vip.shop"
        executes:
          inventory: vip_shop
  warps:
    permission: "server.warps"
    aliases: [warp]
    executes:
      inventory: warps_menu
```

## Conversion des anciens fichiers

zMenu convertit un fichier de l'ancien format au chargement. Le tableau montre ce qui a changé, pour les fichiers écrits à la main :

| Avant | Maintenant |
|---|---|
| `command` | `name` (par défaut : le nom de la section) |
| `console-can-use: true` | `sender: any` (la valeur par défaut) |
| `console-can-use` absent (joueurs uniquement) | `sender: player` |
| `inventory`, `actions`, `actions-requirements` | `executes.inventory`, `executes.actions`, `executes.requirements` |
| argument `is-required: false` | `optional: true` (les arguments sont obligatoires par défaut) |
| argument `default-value` | `default` |
| argument `auto-completion` | `suggestions` |
| argument `inventory`, `actions` | `executes.inventory`, `executes.actions` de l'argument |
| argument `perform-main-action: false` | `main-executes: false` |
| arguments `"nom,requis,inventaire"` | sections `- name: <nom>` |
| un argument facultatif suivi d'un obligatoire | obligatoire |
| type `online-player` | `player` |
| type `player` (n'importe quel nom) | `offline-player` ou `word` |
| `int`, `boolean`, `material` | `integer`, `bool`, `item` |
| `entity-type`, `block` | `resource` avec `registry: entity-type` / `registry: block` |
| `location` (`x,y,z` en un mot) | `location` (trois nombres) |
| `string`, pas de type, ou un type inconnu | `word`, ou `greedy` pour le dernier argument |

```yaml
# Before
commands:
  punish:
    command: punish
    permission: admin.punish
    inventory: example_punish
    arguments:
      - name: target
        type: online-player
      - name: reason
        auto-completion: [cheat, chat]
        actions:
          - type: message
            messages: ["%target% for %reason%"]

# After
commands:
  punish:
    permission: admin.punish
    sender: player
    arguments:
      - name: target
        type: player
      - name: reason
        suggestions: [cheat, chat]
    executes:
      inventory: example_punish
      actions:
        - type: message
          messages: ["%target% for %reason%"]
```

Les commentaires à l'intérieur d'une commande convertie ne sont pas gardés. Dans un fichier du nouveau format, une ancienne clé est une erreur qui nomme la clé qui la remplace.

<CalloutContainer type="warning">

<CalloutTitle>Messages d'arguments supprimés</CalloutTitle>

<CalloutDescription>
Une valeur incorrecte est refusée par le client avec l'erreur vanilla, donc les anciens messages d'arguments de `messages.yml` (`COMMAND_ARGUMENT_INTEGER`, `COMMAND_ARGUMENT_PLAYER`…) n'existent plus.
</CalloutDescription>

</CalloutContainer>

## Commandes en conflit

Une commande nommée `zm` ou `zmenu` est refusée. Avec deux commandes zMenu du même nom, la dernière chargée l'emporte. Si un autre plugin utilise déjà un nom, choisissez un nom unique et ajoutez le nom court en alias.

## Recharger les commandes

```
/zm reload command           # Reload all commands
/zm reload command shop      # Reload one command
```

`/zm reload` met aussi à jour les commandes des joueurs en ligne : leurs complétions changent immédiatement.

## Bonnes pratiques

1. **Des noms intuitifs** : `/shop`, pas `/spm`.
2. **Typez vos arguments** pour que les joueurs aient des complétions et des erreurs pendant la saisie.
3. **Mettez des permissions** sur les commandes sensibles.
4. **Restez organisé** avec des sous-dossiers et des sous-commandes.

## Prochaines étapes

- Configurer le [config.yml](./config-yml) principal
- Découvrir les [Données joueur](./player-data)
- Mettre en place les [Placeholders globaux](./global-placeholders)
