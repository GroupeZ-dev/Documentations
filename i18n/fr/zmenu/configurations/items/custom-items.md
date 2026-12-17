---
title: Items personnalisés
description: Définissez des items personnalisés dans le dossier items et donnez-les aux joueurs
---

# Items personnalisés

En plus des items affichés dans les menus, zMenu peut gérer des **items personnalisés autonomes** : de vrais items qui vivent dans l'inventaire d'un joueur. Ils sont définis dans le dossier `items/`, donnés avec une commande (ou depuis un bouton de menu), et peuvent avoir des [mécaniques](./mechanics), par exemple être donnés à la première connexion.

Comme ils portent un identifiant caché, zMenu peut aussi **les reconnaître plus tard** et **les garder à jour** : modifiez le nom ou la description d'un item, rechargez, et chaque exemplaire déjà présent dans les inventaires est reconstruit.

## Activer ou désactiver les items personnalisés

Les items personnalisés sont une **fonctionnalité** de `config.yml`, activée par défaut :

```yaml
features:
  custom-items: true
```

Avec `custom-items: false`, zMenu n'enregistre rien pour eux : le dossier `items/` n'est pas chargé, les mécaniques (`itemjoin`, `on-click`) ne font rien, les items ne sont pas mis à jour à la connexion ni au rechargement, et `/zm giveitem` n'est pas enregistrée.

<CalloutContainer type="warning">

<CalloutTitle>Redémarrage nécessaire</CalloutTitle>

<CalloutDescription>
Les fonctionnalités sont lues au démarrage du serveur. Redémarrez le serveur après les avoir changées : `/zm reload` indique seulement qu'une fonctionnalité a changé. Voir [config.yml](../config-yml).
</CalloutDescription>

</CalloutContainer>

## Le dossier `items/`

Les items personnalisés sont chargés depuis :

```
plugins/zMenu/items/
```

Il est créé au premier démarrage avec un exemple `default-items.yml`.

- Vous pouvez créer **autant de fichiers `.yml`** que vous voulez (par exemple `weapons.yml`, `tools.yml`, `events.yml`) pour organiser vos items.
- **Les sous-dossiers sont pris en charge** : chaque fichier `.yml` trouvé sous `items/` est chargé.
- Chaque item est identifié par un **id d'item** : la clé YAML de premier niveau. Les ids doivent être uniques dans tous les fichiers.

## Définir un item

Chaque clé de premier niveau est un id d'item, et son contenu utilise **le même format que les items de menu** (voir [Configuration d'item](./item)) : matériaux des plugins compatibles, [composants](./components), enchantements, placeholders, et tout ce que le chargeur d'items prend en charge.

```yaml
# plugins/zMenu/items/weapons.yml

legendary-sword:
  material: DIAMOND_SWORD
  name: "<aqua><bold>Legendary Sword"
  lore:
    - "<gray>A blade of pure power."
  enchantments:
    - SHARPNESS,5
  flags:
    - HIDE_ENCHANTS
  glow: true
```

Le fichier par défaut fourni avec le plugin montre la structure minimale :

```yaml
# plugins/zMenu/items/default-items.yml
#<item-id>:
#  name: ... # Same format use for items in menu
#  mechanics:
#    <mechanic-id>:
#      ... # Depending on the mechanic

first-item:
  name: "&aFirst Item"
  lore:
    - "&7This is the first item"
    - "&7in the default items file."
```

### Options d'item

Les items personnalisés acceptent deux options en plus, placées directement sous l'id de l'item.

| Option              | Type    | Défaut  | Description |
|---------------------|---------|---------|-------------|
| `save-owner-in-pdc` | Booléen | `true`  | Enregistre le joueur qui reçoit l'item comme **propriétaire**. Les placeholders du nom et de la description sont alors toujours rendus pour ce propriétaire (voir [Propriétaire et placeholders](#propriétaire-et-placeholders)). |
| `skip-item-update`  | Booléen | `false` | Avec `true`, les exemplaires déjà dans les inventaires ne sont **jamais reconstruits** à la connexion ou au rechargement. Utile pour des items que les joueurs peuvent personnaliser et garder tels quels. |

```yaml
legendary-sword:
  material: DIAMOND_SWORD
  name: "<aqua><bold>Legendary Sword"
  save-owner-in-pdc: true
  skip-item-update: false
```

## Donner des items

### `/zm giveitem`

```
/zm giveitem <item-id> [player]
```

- `<item-id>` : l'id défini dans vos fichiers `items/` (auto-complété).
- `[player]` : joueur connecté visé, facultatif ; vous-même par défaut en jeu.

| | |
|-|-|
| **Permission** | `zmenu.give.item` |
| **Se donner l'item** | `/zm giveitem legendary-sword` |
| **Donner à un autre joueur** | `/zm giveitem legendary-sword Notch` |

### Depuis un bouton de menu

Il n'existe pas d'action dédiée pour donner un item personnalisé : lancez `zm giveitem` avec une [action](../buttons/actions) `console_command`.

```yaml
buttons:
  claim-reward:
    material: CHEST
    name: "<green>Claim your sword"
    slot: 13
    actions:
      - type: console_command
        commands:
          - "zm giveitem legendary-sword %player%"
```

La commande est lancée par la console : le joueur qui clique n'a pas besoin de la permission `zmenu.give.item`.

## Garder les items à jour

Les items personnalisés portent un id caché. zMenu vérifie les exemplaires de l'inventaire d'un joueur **quand il se connecte** et **quand vous lancez `/zm reload`** (pour chaque joueur connecté) :

- **L'id de l'item est chargé** : l'exemplaire est reconstruit depuis la configuration actuelle (en gardant sa quantité). Les changements de nom, de description, d'enchantements, etc. arrivent donc sur les exemplaires existants, sauf avec `skip-item-update: true`.
- **L'id de l'item n'est pas chargé** (supprimé, ou erreur dans son fichier) : l'exemplaire reste tel quel et garde son id, il sera de nouveau mis à jour quand l'item reviendra.

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Un exemplaire dont l'id n'est pas chargé n'est plus transformé en item normal : une erreur dans `items/*.yml` n'enlève plus l'id de tous les exemplaires. Corrigez le fichier et rechargez.
</CalloutDescription>

</CalloutContainer>

### Propriétaire et placeholders

Les placeholders du nom et de la description dépendent de `save-owner-in-pdc` :

- **`save-owner-in-pdc: true`** (défaut) : l'item est lié au joueur qui l'a reçu. Les placeholders sont rendus pour ce **propriétaire**, et l'exemplaire n'est mis à jour que lorsque le propriétaire est connecté.
- **`save-owner-in-pdc: false`** : l'item est générique. Les placeholders sont rendus pour le joueur dont l'inventaire le contient.

## Mécaniques

Un item peut avoir des **mécaniques** : des comportements ajoutés dans une section `mechanics:`. zMenu fournit `itemjoin` (donner à la connexion, bloquer dans un slot) et `on-click` (lancer des actions quand l'item est utilisé) :

```yaml
starter-map:
  material: FILLED_MAP
  name: "<yellow>Server Guide"
  mechanics:
    itemjoin:
      give-first-join: true
      fixed-slot: 8
      prevent-inventory-modification: true
```

Voir [Mécaniques d'item](./mechanics) pour chaque mécanique et ses options.

## Étapes suivantes

- Configurez l'item lui-même avec [Configuration d'item](./item)
- Donnez un comportement aux items avec [Mécaniques d'item](./mechanics)
- Ajoutez des [Actions](../buttons/actions) à un bouton pour donner des items au clic
