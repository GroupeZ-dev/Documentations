---
title: Éditeur de paramètres et paramètres par menu
description: Modifier les paramètres de zMenu en jeu ou depuis la console, traduire l'éditeur, et modifier certains paramètres pour un seul menu
---

# Éditeur de paramètres et paramètres par menu

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
L'éditeur de paramètres remplace l'ancien dialogue de configuration. Les menus, patterns, dialogues et formulaires Bedrock peuvent désormais modifier certains paramètres de `config.yml` pour eux-mêmes, dans une section `settings`.
</CalloutDescription>

</CalloutContainer>

Les paramètres de zMenu sont les options de [`config.yml`](./config-yml). Vous pouvez les modifier de trois façons :

- à la main dans `config.yml`, puis `/zm reload` ;
- en jeu, avec l'éditeur de paramètres (`/zm settings`) ;
- depuis le chat ou la console, avec `/zm settings get|set|add|remove|reset`.

Les addons qui enregistrent leurs propres paramètres apparaissent dans le même éditeur et les mêmes commandes. Pour les développeurs, voir [API des paramètres](../development/api-settings).

## L'éditeur de paramètres

```
/zm settings [settings] [category]
```

Alias : `/zm config`. `/zm dialog config zMenu` l'ouvre aussi. Permission : `zmenu.settings`.

L'éditeur est un dialogue : il nécessite Paper 1.21.7+ et un client qui prend en charge les dialogues. Sans dialogues, zMenu vous indique de modifier le fichier à la place.

- Sans argument, il ouvre les paramètres de zMenu. `[settings]` désigne d'autres paramètres : `<plugin>:<schema>` (ceux de zMenu sont `zmenu:zmenu`), ou le nom d'un plugin quand celui-ci n'en a enregistré qu'un. L'autocomplétion les liste.
- `[category]` ouvre directement une catégorie : `features`, `general`, `debug`, `storage`, `menus`, `clicks`, `security`, `performance`, `dialogs`, `website`.

Fonctionnement :

- La page d'accueil liste les catégories. Chaque catégorie a ses pages (8 paramètres par page).
- Chaque paramètre affiche sa description, `[reload]` ou `[restart]` quand la modification ne s'applique pas immédiatement, et le problème que `config.yml` a avec lui, s'il y en a un.
- Les booléens sont des interrupteurs, les choix des boutons, les nombres bornés des curseurs, les listes prennent une entrée par ligne, les autres valeurs sont du texte vérifié pendant la saisie. Une valeur invalide revient avec sa raison et ce que vous avez tapé.
- Vos modifications restent en attente pendant que vous changez de page (et si vous fermez l'éditeur, jusqu'à ce que vous quittiez le serveur). Elles sont appliquées ensemble depuis une page de vérification qui affiche chaque `ancien → nouveau`.
- Seules les clés modifiées sont écrites dans le fichier, immédiatement. Quand une modification nécessite un rechargement, un bouton « Reload now » est proposé.

Ouvrir l'éditeur pour un autre joueur utilise les permissions de ce joueur.

## Commandes

Toutes fonctionnent en jeu et dans la console. Les valeurs sont vérifiées comme dans l'éditeur, et écrites immédiatement dans le fichier.

| Commande | Permission | Ce qu'elle fait |
|---|---|---|
| `/zm settings [settings] [category]` | `zmenu.settings` | Ouvre l'éditeur |
| `/zm settings get <settings> [setting]` | `zmenu.settings.get` | Affiche toutes les valeurs, ou un paramètre avec sa valeur par défaut et ses problèmes |
| `/zm settings set <settings> <setting> <value>` | `zmenu.settings.set` | Modifie un paramètre. Pour une liste, séparez les entrées par `\n` |
| `/zm settings add <settings> <setting> <entry>` | `zmenu.settings.set` | Ajoute une entrée à un paramètre de type liste |
| `/zm settings remove <settings> <setting> <entry>` | `zmenu.settings.set` | Retire une entrée d'un paramètre de type liste |
| `/zm settings reset <settings> <setting>` | `zmenu.settings.set` | Remet un paramètre à sa valeur par défaut |
| `/zm settings reload [settings]` | `zmenu.settings.reload` | Relit le fichier de paramètres (celui de zMenu par défaut) et `settings-texts.yml`, sans recharger les menus |
| `/zm settings menu [menu]` | `zmenu.settings.get` | Affiche les paramètres qu'un menu peut modifier, la valeur qui s'applique et d'où elle vient |
| `/zm settings texts export [settings]` | `zmenu.settings.texts` | Écrit tous les textes des paramètres dans `settings-texts.yml`, pour les traducteurs |

Un paramètre se désigne par son identifiant ou son chemin (`cooldown-click-milliseconds`, `hot-reload.enable`). Exemples :

```
/zm settings set zmenu:zmenu cooldown-click-milliseconds 300
/zm settings add zmenu:zmenu all-clicks-type DROP
/zm settings set zmenu:zmenu skip-close-actions-on-inventory-switch inventory\nback
/zm settings reset zmenu:zmenu close-on-move
/zm settings get zmenu:zmenu enable-toast
```

## Permissions

Les permissions de commande ci-dessus permettent d'utiliser les commandes. Pour voir et modifier les paramètres eux-mêmes, un joueur a aussi besoin de la permission des paramètres :

| Permission | Donne accès à |
|---|---|
| `zmenu.settings.zmenu.zmenu` | Toutes les catégories des paramètres de zMenu |
| `zmenu.settings.zmenu.zmenu.<category>` | Une catégorie, par exemple `zmenu.settings.zmenu.zmenu.clicks` |
| `zmenu.settings.zmenu.zmenu.sensitive` | Les paramètres sensibles, seulement quand `settings.allow-sensitive-in-game` vaut `true` |

Les paramètres d'un addon suivent la même règle : `zmenu.settings.<plugin>.<schema>`. La console a toujours toutes les permissions.

### Paramètres sensibles

Certains paramètres sont dangereux entre de mauvaises mains. Ils sont affichés verrouillés dans l'éditeur :

- `enable-player-commands-as-op-action`
- `op-grant-method`
- `enable-download-command`
- `allowed-downloadable-website`
- `settings.allow-sensitive-in-game`

La console peut toujours les modifier. Les joueurs ne peuvent les modifier que si `config.yml` contient :

```yaml
settings:
  allow-sensitive-in-game: false
```

réglé sur `true`, et qu'ils ont `zmenu.settings.zmenu.zmenu.sensitive`.

## Traduire l'éditeur

Les textes de l'éditeur suivent [`language`](./config-yml#language) dans `config.yml` (`en` ou `fr`) :

- Les messages de l'éditeur et de `/zm settings` sont dans `plugins/zMenu/lang/<language>/messages.yml` (`settings-editor-*`, `settings-command-*`).
- Les titres, les libellés et descriptions des catégories et des paramètres, les choix et les messages de problème sont dans `plugins/zMenu/lang/<language>/settings-texts.yml`, avec une section par jeu de paramètres (`zmenu:zmenu`) et une section `problems`.

```yaml
zmenu:zmenu:
  title: <gold>zMenu settings
  categories:
    clicks:
      label: <gold>Clicks
```

Une clé manquante garde le texte anglais. Une clé inconnue (une faute dans un identifiant) est signalée dans la console. `/zm settings texts export [settings]` écrit tous les textes actuels dans le fichier, en gardant ce qui est déjà traduit : utilisez-la pour traduire les paramètres d'un addon. `/zm reload` et `/zm settings reload` relisent le fichier.

## Paramètres par menu

Un menu peut modifier certains paramètres de `config.yml` pour lui-même, dans une section `settings` de son fichier, avec les mêmes chemins que `config.yml`. Un paramètre que le menu ne modifie pas garde la valeur de `config.yml` (et `/zm reload` la modifie toujours).

```yaml
size: 54
title: "<gold>Shop"
settings:
  close-on-move: false
  cooldown-click-milliseconds: 500
  enable-packet-event-click-limiter: true
items:
  # ...
```

Les paramètres qu'un menu peut modifier :

| Paramètre | Défaut dans `config.yml` |
|---|---|
| `close-on-move` | `true` |
| `max-move-distance` | `2.0` |
| `close-on-damage` | `true` |
| `enable-cooldown-click` | `true` |
| `cooldown-click-milliseconds` | `250` |
| `disable-double-click-event` | `true` |
| `enforce-click-types` | `true` |
| `skip-close-actions-on-inventory-switch` | `inventory`, `inv`, `back` |
| `enable-toast` | `true` |
| `enable-packet-event-click-limiter` | `false` |
| `packet-event-click-limiter-milliseconds` | `150` |
| `all-clicks-type` | `MIDDLE`, `RIGHT`, `LEFT`, `SHIFT_RIGHT`, `SHIFT_LEFT` |

Une valeur incorrecte, ou une clé qui n'est pas l'un de ces paramètres, empêche le menu de se charger, avec une erreur dans la console.

- **Délai entre clics** : chaque menu a déjà son propre délai (un clic dans un menu ne retarde jamais un autre). Avec `cooldown-click-milliseconds`, un menu choisit sa propre durée, par exemple une durée plus longue pour une boutique.
- **Types de clic** : le `all-clicks-type` du menu est aussi la liste que `ALL` désigne dans les click requirements de ses boutons.
- **Limiteur de paquets de clic** : un menu peut le désactiver, ou l'activer quand `config.yml` l'a désactivé. Sa valeur est lue à l'ouverture du menu.

### click-limiter-enabled est remplacé

<CalloutContainer type="warning">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
La clé de menu `click-limiter-enabled: false` est remplacée par `settings.enable-packet-event-click-limiter: false`. L'ancienne clé fonctionne encore, avec un avertissement dans la console.
</CalloutDescription>

</CalloutContainer>

Avant :

```yaml
click-limiter-enabled: false
```

Après :

```yaml
settings:
  enable-packet-event-click-limiter: false
```

### Paramètres d'un pattern

Un [pattern](./patterns) peut avoir la même section `settings`. Un menu reprend les paramètres de ses patterns, dans l'ordre de sa liste `patterns`, puis applique ses propres `settings` par-dessus :

```yaml
# patterns/no-move.yml
name: no-move
size: 54
settings:
  close-on-move: false
```

```yaml
# inventories/warps.yml
size: 54
patterns:
  - no-move
settings:
  cooldown-click-milliseconds: 500
```

`warps` utilise `close-on-move: false` du pattern et son propre `cooldown-click-milliseconds`.

### Dialogues et formulaires Bedrock

Les [dialogues](./dialogues) et les [formulaires Bedrock](./bedrock) ont aussi une section `settings`, qui n'accepte que `enable-toast` :

```yaml
settings:
  enable-toast: false
```

### Paramètres des addons

Un addon peut déclarer des paramètres qu'un menu peut modifier. Ils se placent sous le nom du plugin de l'addon, en minuscules :

```yaml
settings:
  close-on-move: false
  myaddon:
    max-claims: 3
```

Un menu qui utilise la section d'un addon attend que cet addon ait enregistré ses paramètres avant de se charger.

### Voir ce qui s'applique à un menu

```
/zm settings menu [menu]
```

Liste chaque paramètre que le menu peut modifier, avec la valeur qui s'applique et d'où elle vient : `[menu]` pour sa propre section `settings`, `[pattern <name>]` pour l'un de ses patterns, sinon le fichier du plugin (`zMenu/config.yml`). Sans menu, elle affiche le menu que vous avez ouvert. Permission : `zmenu.settings.get`.
