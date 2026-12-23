---
title: Migrer depuis DeluxeMenus
description: Convertissez vos menus DeluxeMenus en inventaires zMenu avec une seule commande
---

# Migrer depuis DeluxeMenus

**Vous venez de DeluxeMenus ? Vous n'avez rien à réécrire.** zMenu convertit vos menus DeluxeMenus existants en inventaires zMenu avec une seule commande : items, slots, commandes de clic, conditions, commandes d'ouverture et plus encore sont traduits automatiquement.

```
/zm convert deluxemenus
```

C'est tout. Chaque menu de `plugins/DeluxeMenus/gui_menus/` est converti, et vous gardez toute votre configuration tout en profitant de ce que zMenu apporte en plus : [pagination](./configurations/buttons/types/pagination), [patterns](./configurations/patterns), [données joueur](./configurations/player-data), [dialogues](./configurations/dialogues), [formulaires Bedrock](./configurations/bedrock), [rechargement à chaud](./hot-reload) et bien plus.

<CalloutContainer type="info">

<CalloutTitle>Pourquoi migrer ?</CalloutTitle>

<CalloutDescription>
- **Zéro réécriture** : vos menus sont convertis en quelques secondes, pas réécrits à la main pendant des jours.
- **Rien de caché** : tout ce qui ne peut pas être converti à l'identique est listé en haut du fichier converti et dans la console.
- **Sûr par conception** : une fonctionnalité que zMenu ne peut pas reproduire n'accorde jamais plus que DeluxeMenus. Une condition non supportée refuse toujours, et une action non supportée arrête les actions qui la suivent.
- **DeluxeMenus non requis** : le convertisseur lit directement les fichiers YAML. DeluxeMenus n'a pas besoin d'être installé, ni même activé.
</CalloutDescription>

</CalloutContainer>

## Démarrage rapide

1. Copiez votre dossier DeluxeMenus dans `plugins/` (ou laissez-le en place) pour que les menus soient dans `plugins/DeluxeMenus/gui_menus/`.
2. Lancez `/zm convert deluxemenus` (ou `/zm convert dm`) depuis la console ou en jeu.
3. Lisez le résultat : chaque menu affiche ✔ s'il est converti, ou ✘ avec la raison s'il ne l'est pas.
4. Ouvrez les fichiers convertis et vérifiez la liste **Not converted exactly** en haut de chaque fichier, s'il y en a une.
5. **Désactivez DeluxeMenus** (retirez son jar), sinon ses commandes d'ouverture entrent en conflit avec celles converties.
6. Lancez `/zm reload` pour charger les inventaires convertis et leurs commandes.

<CalloutContainer type="info">

<CalloutTitle>Combinez-le avec le rechargement à chaud</CalloutTitle>

<CalloutDescription>
Avec [zMenu+](./zmenu-plus), activez le [rechargement à chaud](./hot-reload) avant de convertir : les menus convertis sont chargés dès qu'ils sont écrits, et chaque correction que vous faites en les relisant est appliquée aussitôt, sans `/zm reload`.
</CalloutDescription>

</CalloutContainer>

## Commande

| Commande | Permission | Description |
|----------|-----------|-------------|
| `/zm convert deluxemenus` | `zmenu.convert` | Convertit tous les menus de `plugins/DeluxeMenus/gui_menus/` (sous-dossiers compris) |
| `/zm convert deluxemenus <menu>` | `zmenu.convert` | Convertit un seul menu, par nom de fichier, avec ou sans `.yml` |
| `/zm convert dm [menu]` | `zmenu.convert` | Alias court |

Exemple de résultat :

```
✔ shop → inventories/converted/deluxemenu/shop.yml + command
✔ ranks → inventories/converted/deluxemenu/ranks.yml + command (2 not converted exactly, see the top of the file)
✘ broken: this is not a DeluxeMenus menu
Converted 2/3 menus. Review them, then run /zm reload to load them.
```

## Où sont les fichiers convertis ?

| Quoi | Emplacement |
|------|-------------|
| Menus source (lecture seule) | `plugins/DeluxeMenus/gui_menus/**/*.yml` |
| Inventaires convertis | `plugins/zMenu/inventories/converted/deluxemenu/<menu>.yml` |
| Commandes d'ouverture converties | `plugins/zMenu/commands/converted/deluxemenu/<menu>.yml` |

- Vos fichiers DeluxeMenus ne sont **jamais modifiés**.
- Un menu déjà converti n'est **jamais écrasé** : il est ignoré avec `already converted, delete ... to convert it again`. Supprimez le fichier converti pour convertir le menu à nouveau. Les fichiers de commandes ne sont pas écrasés non plus.
- Un fichier qui n'a ni `menu_title` ni `items` est ignoré avec `this is not a DeluxeMenus menu`.

Chaque fichier converti commence par un en-tête comme celui-ci :

```yaml
# Converted from the DeluxeMenus menu shop.yml by zMenu.
# Review it before use: https://docs.groupez.dev/zmenu/getting-started
#
# Not converted exactly:
# - shop.yml: "[broadcastsoundworld] ENTITY_PLAYER_LEVELUP" plays to the whole server in zMenu, not only to the player's world
# - shop.yml: stop_at_success in items.sword.click_requirement is not supported, every requirement is checked
name: '&8Shop'
size: 27
items:
  # ...
```

## La commande d'ouverture

L'`open_command` de DeluxeMenus devient une [commande personnalisée](./configurations/custom-commands) zMenu :

```yaml
# DeluxeMenus
open_command:
  - shop
  - store
```

```yaml
# plugins/zMenu/commands/converted/deluxemenu/shop.yml
commands:
  shop:
    name: shop
    aliases:
      - store
    executes:
      inventory: shop
```

La première commande devient la commande zMenu, les autres deviennent ses alias. La commande n'a pas de permission, comme celle de DeluxeMenus : ajoutez une clé `permission` pour la restreindre.

## Ce qui est converti

### Options du menu

| DeluxeMenus | zMenu | Notes |
|-------------|-------|-------|
| `menu_title` (ou `name` / `title`) | `name` | Pour une liste, la première ligne est conservée |
| `inventory_type` | `type` | Conservé (entonnoir, distributeur...) ; un type invalide devient un coffre (avertissement) |
| `size` | `size` | Arrondi à une taille de coffre valide, de 9 à 54 (avertissement si modifié) |
| `update_interval` (secondes) | `update-interval` | Converti en millisecondes |
| `open_command` | [commande personnalisée](./configurations/custom-commands) | Première entrée = commande, les autres = alias |
| `open_commands` | `open-actions` | Voir [actions](#actions) |
| `close_commands` | `close-actions` | Voir [actions](#actions) |
| `open_requirement` | `open-requirement` | Voir [conditions](#conditions) |
| `items` | `items` | Voir [items](#items) |

### Items

| DeluxeMenus | zMenu | Notes |
|-------------|-------|-------|
| `slot`, `slots`, `page` | `slot`, `slots`, `page` | |
| `priority` | `priority` + `else` | Les items qui partagent un slot sont chaînés par priorité, exactement comme dans DeluxeMenus |
| `update` | `update` | |
| `view_requirement` | `view-requirement` | |
| `click_commands` + `click_requirement` | condition de clic | Tous les types de clic |
| `left_click_commands`, `right_click_commands`, `shift_left_click_commands`, `shift_right_click_commands`, `middle_click_commands` (+ leurs `*_click_requirement`) | conditions de clic | Une condition par type de clic |
| `display_name`, `lore`, `amount`, `model_data`... | mêmes clés | Lues telles quelles par zMenu |
| `dynamic_amount` | `amount` | Les placeholders sont supportés |
| `data` | `damage` | |
| `enchantments` (`SHARPNESS;5`) | `enchantments` (`SHARPNESS,5`) | |
| `item_flags` | `flags` | |
| `hide_tooltip` | `hide-tooltip` | |
| `enchantment_glint_override` | `enchantment-glint` | |
| `rarity` | `item-rarity` | |
| `tooltip_style` | `tooltip-style` | |
| `item_model` | `item-model` | |

### Matériaux

| Matériau DeluxeMenus | Matériau zMenu |
|----------------------|----------------|
| `head-<joueur>` | Tête du joueur `<joueur>` (placeholders supportés) |
| `texture-<hash>` | `basehead-<base64>` |
| `placeholder-<placeholder>` | `<placeholder>` |
| `main_hand`, `off_hand` | `armor:HAND`, `armor:OFF_HAND` |
| `armor_helmet`, `armor_chestplate`, `armor_leggings`, `armor_boots` | `armor:HEAD`, `armor:CHEST`, `armor:LEGS`, `armor:FEET` |
| `water_bottle` | `POTION` avec `potion: WATER` |
| `hdb-<id>` / `headdb-<id>` | `hdb:<id>` |
| `itemsadder-<id>` | `itemsadder:<id>` |
| `oraxen-<id>` | `oraxen:<id>` |
| `nexo-<id>` | `nexo:<id>` |
| `mmoitems-<id>` | `mmoitems:<id>` |
| `craftengine-<id>` | `craftengine:<id>` |
| `executableitems-<id>` | `ei:<id>` |
| `executableblocks-<id>` | `eb:<id>` |
| Tout matériau vanilla | Inchangé |

### Actions

Les commandes de clic, d'ouverture et de fermeture de DeluxeMenus sont converties en [actions](./configurations/buttons/actions) zMenu. Les modificateurs `<delay=ticks>` et `<chance=pourcentage>` sont conservés, où qu'ils soient dans la ligne.

| DeluxeMenus | Action zMenu |
|-------------|--------------|
| `[close]` | `close` |
| `[console]` | `console-command` |
| `[player]` | `player-command` |
| `[commandevent]` | `player-command` (avec événement de commande) |
| `[chat]` | `chat` |
| `[message]` / `[minimessage]` | `message` (couleurs legacy / MiniMessage) |
| `[broadcast]` / `[minibroadcast]` | `broadcast` (couleurs legacy / MiniMessage) |
| `[actionbar]` | `action-bar` |
| `[openguimenu]` / `[openmenu]` | `inventory` (arguments conservés) |
| `[connect]` | `connect` |
| `[refresh]` | `refresh` |
| `[sound]` / `[rawsound]` | `sound` (volume et pitch conservés) |
| `[broadcastsound]` / `[broadcastrawsound]` | `broadcast-sound` |
| `[broadcastsoundworld]` / `[broadcastrawsoundworld]` | `broadcast-sound`, joué à tout le serveur (avertissement) |
| `[takemoney]` / `[givemoney]` | `withdraw` / `deposit` (Vault) |
| `[giveexp]` / `[takeexp]` | Commande console `/xp add` (suffixe `L` = niveaux) |
| `[meta]` | `data` (voir [Meta](#meta)) |

Tout autre tag (`[json]`, `[givepermission]`...) est signalé, et les actions qui le suivent **ne s'exécutent pas** : un menu ne peut donc jamais donner une récompense sans l'étape qui devait la précéder.

### Conditions

`open_requirement`, `view_requirement` et les conditions de clic sont converties en [conditions](./configurations/requirements) zMenu, avec leurs `deny_commands` et `success_commands`.

| Type DeluxeMenus | zMenu | Négation (`!`) |
|------------------|-------|----------------|
| `has permission` | `permission` | Oui |
| `has permissions` | Un `permission` par entrée | Non, et `minimum` doit être égal au nombre de permissions |
| `string equals` | `placeholder` | Oui |
| `string equals ignorecase` | `placeholder` | Oui, avec un `output` littéral |
| `string contains` | `placeholder` | Oui, avec un `output` littéral |
| `string contains ignorecase` | `regex` | Oui, avec un `output` littéral |
| `>`, `>=`, `==`, `<=`, `<` | `placeholder` (numérique) | Non |
| `!=` | `placeholder` (comparé comme du texte, avertissement) | - |
| `regex matches` | `regex` | Oui |
| `string length` | `regex` | Non |
| `has money` | `money` (Vault) | Non |
| `has exp` (avec `level: true`) | `placeholder` sur `%player_level%` | Non |
| `has item` (matériau, `model_data`, `amount`) | `item` | Non |
| `has meta` | `data` (voir [Meta](#meta)) | Oui |

Les noms longs (`has permission`), les noms courts (`hasperm`, `perm`) et les symboles sont tous reconnus, sans tenir compte de la casse.

`minimum_requirements` est supporté quand toutes les conditions sont optionnelles. Quand des conditions obligatoires et optionnelles sont mélangées, zMenu les exige toutes et le signale.

### Meta

DeluxeMenus enregistre les valeurs meta sur le joueur. zMenu utilise ses propres [données joueur](./configurations/player-data) :

| DeluxeMenus | zMenu |
|-------------|-------|
| `[meta] set`, `add`, `subtract`, `remove` | Action `data` avec `SET`, `ADD`, `SUBTRACT`, `REMOVE` |
| `[meta] switch` | Action `data` avec `TOGGLE` |
| `has meta` avec `STRING` ou `BOOLEAN` | Exigence `data`, égale à `value` sans tenir compte de la casse |
| `has meta` avec `INTEGER`, `LONG` ou `DOUBLE` | Exigence `data`, supérieure ou égale à `value` |

- Les valeurs que DeluxeMenus a déjà enregistrées sur vos joueurs ne sont **pas copiées** : chaque joueur repart sans elles. Le fichier converti le signale.
- Remplacez les placeholders `%deluxemenus_meta_...%` par `%zmenu_player_value_<clé>%`.
- Les données zMenu n'ont pas de type : écrire une valeur d'un autre type remplace l'ancienne, là où DeluxeMenus ne faisait rien.
- Une ligne `[meta]` que DeluxeMenus ne peut pas lire est retirée et signalée : DeluxeMenus l'ignore aussi.

## Ce qui n'est pas converti

Tout ce qui suit est listé en haut du fichier converti et affiché dans la console avec le préfixe `[DeluxeMenus]` :

| Fonctionnalité | Comportement |
|----------------|--------------|
| Tags d'action non supportés | Signalés, les actions qui suivent ne s'exécutent pas |
| Types de conditions non supportés (ou négation / options non supportées) | Signalés, la condition refuse toujours |
| `has item` avec `strict`, `name`, `lore`, `data`, `armor`, `offhand`, `name_contains`, `lore_contains`, `model_data_component` | Signalé, refuse toujours |
| `stop_at_success` | Toutes les conditions sont vérifiées |
| `refresh` (option du menu) | Seuls les items avec `update: true` sont rafraîchis |
| `args` (arguments du menu) | Non converti, utilisez les [arguments de commande](./configurations/custom-commands) |
| `enable_open_requirements_bypass_permissions` | Non converti |
| Options d'item `rgb`, `banner_meta`, `base_color`, `potion_effects`, `trim_material`, `trim_pattern`, `model_data_component`, `light_level`, `lore_append_mode` | Non converties, utilisez les [options d'item](./configurations/items/item) ou les [composants](./configurations/items/components) de zMenu |
| Matériaux `stack-...` et `simpleitemgenerator-...` | Non convertis |

<CalloutContainer type="warning">

<CalloutTitle>Relisez toujours le résultat</CalloutTitle>

<CalloutDescription>
Le convertisseur fait le gros du travail, mais votre serveur est unique. Ouvrez chaque inventaire converti une fois, testez ses boutons et corrigez les lignes listées sous **Not converted exactly** avant de passer en production.
</CalloutDescription>

</CalloutContainer>

## FAQ

**Puis-je reconvertir après avoir modifié un menu DeluxeMenus ?**
Oui. Supprimez le fichier converti dans `inventories/converted/deluxemenu/` (et sa commande dans `commands/converted/deluxemenu/` si vous voulez la régénérer), puis relancez la commande.

**Puis-je déplacer les fichiers convertis ?**
Oui. Ce sont des inventaires zMenu classiques : déplacez-les ou renommez-les où vous voulez dans `inventories/`. N'oubliez pas que le nom d'inventaire utilisé par `/zm open` et par le fichier de commande est le nom du fichier. Avec `enable-inventory-paths: true` dans `config.yml`, un inventaire est nommé par son chemin (`converted/deluxemenu/shop`) : modifiez `executes.inventory` dans le fichier de commande en conséquence.

**Dois-je garder DeluxeMenus installé ?**
Non. Le convertisseur lit seulement les fichiers de `plugins/DeluxeMenus/gui_menus/`. Une fois la conversion faite, retirez DeluxeMenus : s'il reste activé, zMenu vous prévient que ses commandes d'ouverture entrent en conflit avec celles converties.

**Mon menu utilise des placeholders. Fonctionnent-ils toujours ?**
Oui. Les placeholders de PlaceholderAPI sont conservés tels quels et résolus par zMenu.

## Prochaines étapes

- Avec zMenu+, activez le [rechargement à chaud](./hot-reload) pour peaufiner vos menus convertis en temps réel
- Découvrez ce que zMenu ajoute : [types de boutons](./configurations/buttons/button), [actions](./configurations/buttons/actions), [patterns](./configurations/patterns)
- Apprenez le [format des inventaires](./configurations/inventories/inventory) pour aller plus loin
