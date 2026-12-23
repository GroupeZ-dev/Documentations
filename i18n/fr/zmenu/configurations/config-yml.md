---
title: Config.yml
description: Toutes les options du fichier de configuration principal, avec leur valeur par défaut
---

# Config.yml

`plugins/zMenu/config.yml` est le fichier de configuration principal de zMenu. Il contient les options globales : langue, stockage et multi-serveurs, menus, clics, sécurité, caches, dialogues et lien avec le site web.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Le fichier par défaut est réorganisé en 10 sections, avec des commentaires plus complets. Aucune clé n'a été renommée et aucune valeur par défaut n'a changé : un `config.yml` existant continue de fonctionner tel quel.

zMenu ne réécrit plus `config.yml` lors de `/zm reload` ni à l'arrêt. Le fichier n'est écrit que lorsque vous modifiez un paramètre avec `/zm settings`, et seule la clé modifiée est écrite : vos modifications manuelles et vos commentaires sont conservés. Une option absente du fichier prend sa valeur par défaut, et `/zm reload` signale une option illisible ou hors limites, avec son chemin et la raison. Un `config.yml` complètement illisible conserve les paramètres actuels.
</CalloutDescription>

</CalloutContainer>

Vous pouvez modifier ce fichier à la main puis faire `/zm reload`, ou modifier les options en jeu avec l'[éditeur de paramètres](./settings) (`/zm settings`). Certaines options peuvent aussi être modifiées pour un seul menu : voir [paramètres par menu](./settings#paramètres-par-menu).

## Quand une modification s'applique

| Options | S'applique |
|---|---|
| La plupart des options | Immédiatement avec `/zm settings`, ou au `/zm reload` |
| `specify-path-menus`, `enable-inventory-paths`, `all-clicks-type` | Au `/zm reload` |
| `features`, `enable-player-commands-as-op-action`, options de stockage et multi-serveurs | Après un redémarrage du serveur |

L'éditeur de paramètres affiche `[reload]` ou `[restart]` à côté de chaque paramètre qui ne s'applique pas immédiatement.

## Sections

| # | Section | Contenu |
|---|---------|---------|
| | [`config-version`](#config-version) | Version du fichier |
| 1 | [Général](#1-général) | Fonctionnalités, langue, messages console, vérification des mises à jour, fichiers par défaut |
| 2 | [Debug et logs](#2-debug-et-logs) | Modes debug, debug de performance, délai des logs d'erreur |
| 3 | [Stockage](#3-stockage) | Type de stockage, base de données, MongoDB, Redis, sauvegarde, migration |
| 4 | [Multi-serveurs](#4-multi-serveurs) | Identifiant du serveur, messagerie entre serveurs, transfert de session |
| 5 | [Menus](#5-menus) | Menu principal, menus à charger, chemins d'inventaires, actions de fermeture, animations, rechargement à chaud |
| 6 | [Clics](#6-clics) | Types de clic, double-clic, délai entre clics, limiteur de paquets de clic |
| 7 | [Sécurité et anti-dupe](#7-sécurité-et-anti-dupe) | Anti-dupe et ses actions, protection ghost GUI, commandes joueur, paramètres sensibles |
| 8 | [Performance et caches](#8-performance-et-caches) | Cache des ItemStack, cache des composants, format des nombres, caches PlaceholderAPI et OfflinePlayer |
| 9 | [Dialogues](#9-dialogues) | Listes de dialogues imbriquées, resource pack des canvas |
| 10 | [Site web](#10-site-web) | Commande de téléchargement, live-sync, URL de l'API |

## config-version

```yaml
config-version: 2
```

Version du fichier. zMenu l'utilise pour ajouter ses nouvelles options à votre fichier après une mise à jour. Ne la modifiez pas.

## 1. Général

### features

```yaml
features:
  custom-items: true
```

Désactive les parties de zMenu que vous n'utilisez pas. Une fonctionnalité désactivée n'enregistre rien : aucun listener, aucune commande, aucun fichier par défaut.

| Fonctionnalité | Défaut | Ce qu'elle désactive |
|---|---|---|
| `custom-items` | `true` | Les items personnalisés du dossier `items`, leurs mécaniques (`itemjoin`, `on-click`), la mise à jour des items à la connexion et `/zm giveitem` |

<CalloutContainer type="warning">

<CalloutTitle>Redémarrage nécessaire</CalloutTitle>

<CalloutDescription>
Les fonctionnalités sont lues au démarrage du serveur. Redémarrez le serveur après les avoir modifiées : `/zm reload` vous prévient seulement qu'une fonctionnalité a changé.
</CalloutDescription>

</CalloutContainer>

### language

```yaml
language: en
```

Langue des messages de zMenu et de `/zm settings` : `en` ou `fr`. Elle s'applique immédiatement quand elle est modifiée avec `/zm settings`.

Les textes sont dans `plugins/zMenu/lang/<language>/` :

- `messages.yml` : tous les messages de zMenu.
- `settings-texts.yml` : les libellés, descriptions, choix et messages d'erreur de l'[éditeur de paramètres](./settings#traduire-léditeur).

Modifiez les textes dans ces fichiers. Lors d'une mise à jour de zMenu, ses nouvelles clés y sont ajoutées. Un autre code (`de`, `es`, `pt_br`...) crée son dossier à partir des fichiers anglais, prêts à traduire.

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Le `messages.yml` de zMenu 1.1 est déplacé dans `lang/en/messages.yml` au premier démarrage.
</CalloutDescription>

</CalloutContainer>

### Autres options générales

| Option | Défaut | Signification |
|---|---|---|
| `enable-information-message` | `true` | Afficher les messages d'information dans la console, par exemple quand un inventaire ou une commande est chargé. Les erreurs sont toujours affichées |
| `skip-update-check` | `false` | Ne pas vérifier les mises à jour au démarrage |
| `generate-default-file` | `true` | Créer les fichiers par défaut (inventaires, commandes, patterns...) quand ils n'existent pas |
| `enable-mini-message-format` | `true` | Active la prise en charge des dialogues (Paper 1.21.7+). Le formatage MiniMessage est toujours actif |

## 2. Debug et logs

| Option | Défaut | Signification |
|---|---|---|
| `enable-debug` | `false` | Afficher des informations détaillées dans la console. Activez-le quand vous signalez un problème au support |
| `enable-debug-time` | `false` | Mesurer le temps d'exécution du plugin |
| `enable-performance-debug` | `false` | Afficher le temps de chaque étape à l'ouverture d'un inventaire (construction des boutons, rendu des items...) |
| `performance-debug.threshold-ms` | `10` | Temps minimum, en ms, pour qu'une opération soit affichée. `0` affiche tout |
| `performance-debug.filter.mode` | `DISABLED` | `DISABLED` (tout afficher), `WHITELIST` (seulement les opérations listées), `BLACKLIST` (masquer les opérations listées) |
| `performance-debug.filter.operations` | `[]` | Opérations du filtre. Les jokers fonctionnent : `buildButton.*` |
| `enable-log-storage-file` | `false` | Afficher un message dans la console quand des fichiers sont sauvegardés ou chargés |
| `click-error-log-cooldown-seconds` | `30` | Quand les actions d'un bouton échouent, zMenu affiche l'erreur complète une fois, puis ne dit plus rien sur ce bouton pendant ce nombre de secondes. `0` affiche chaque occurrence |

```yaml
enable-performance-debug: true
performance-debug:
  threshold-ms: 5
  filter:
    mode: WHITELIST
    operations:
      - "buildButton.*"
```

## 3. Stockage

Cette section choisit où zMenu conserve ses données (variables joueur, serveur et globales, inventaires sauvegardés, mondes visités, animations jouées). Tout est expliqué sur la page [Stockage et multi-serveurs](./storage), multi-serveurs compris.

| Option | Défaut | Signification |
|---|---|---|
| `storage-type` | `SQLITE` | `SQLITE`, `MYSQL`, `MARIADB`, `POSTGRESQL`, `MONGODB`, `REDIS` ou `NONE`. MySQL ou MariaDB sont recommandés |
| `database-configuration.table-prefix` | `zmenu_` | Préfixe de chaque table |
| `database-configuration.host` | `192.168.10.10` | Hôte de la base de données |
| `database-configuration.port` | `3306` | Port (MySQL / MariaDB : 3306, PostgreSQL : 5432) |
| `database-configuration.user` | `homestead` | Utilisateur |
| `database-configuration.password` | `secret` | Mot de passe |
| `database-configuration.database` | `zmenu` | Nom de la base de données |
| `database-configuration.debug` | `false` | Mode debug SQL |
| `database-configuration.max-lifetime` | `1800` | Durée de vie maximale d'une connexion MySQL / MariaDB du pool, en secondes (au moins 30, `0` les garde) |
| `database-configuration.properties` | `{}` | Propriétés supplémentaires du driver pour MySQL, MariaDB et PostgreSQL |
| `mongodb.uri` | `mongodb://localhost:27017` | Chaîne de connexion MongoDB |
| `mongodb.database` | `zmenu` | Base de données MongoDB |
| `mongodb.collection-prefix` | `zmenu_` | Début du nom de chaque collection |
| `redis.uri` | `redis://localhost:6379/0` | Connexion Redis (`rediss://` pour TLS) |
| `redis.cluster` | `false` | `true` pour un Redis Cluster |
| `redis.key-prefix` | `zmenu` | Début de chaque clé écrite par zMenu |
| `redis.require-aof` | `false` | Refuser de démarrer quand Redis n'écrit pas ses données sur le disque |
| `batch-task` | `10` | Secondes entre deux sauvegardes groupées, au moins 1 |
| `flush-storage-on-quit` | `true` | Écrire les données en attente d'un joueur dès sa déconnexion |
| `seconds-save-player-data` | `600` | Non utilisé |
| `seconds-save-player-inventories` | `600` | Non utilisé |
| `enable-player-open-inventory-logs` | `true` | Enregistrer en base les inventaires ouverts par les joueurs |
| `migration-target` | `""` | Type de stockage à préparer pour `/zm storage migrate` (son driver est téléchargé au prochain démarrage) |
| `migration-database-configuration` | non défini | Connexion utilisée par `/zm storage migrate` pour la base de destination |

<CalloutContainer type="info">

<CalloutTitle>Vider l'inventaire</CalloutTitle>

<CalloutDescription>
Il n'y a pas d'option `config.yml` pour `clear-inventory` : elle se règle dans chaque menu. Depuis la 1.2.0.0, l'inventaire vidé est conservé dans les données du joueur lui-même, sauvegardées avec son inventaire : cela fonctionne avec tous les `storage-type`, `NONE` compris. Voir [inventaires sauvegardés](./storage#inventaires-sauvegardés).
</CalloutDescription>

</CalloutContainer>

## 4. Multi-serveurs

Utile seulement quand plusieurs serveurs partagent la même base de données. Voir [serveurs partageant une base](./storage#serveurs-partageant-une-base).

| Option | Défaut | Signification |
|---|---|---|
| `server-id` | `""` | Nom de ce serveur, pour la portée `server` des variables. Chaque serveur doit avoir le sien. Vide : un nom généré une fois et conservé dans `plugins/zMenu/server-id.txt` |
| `messaging-type` | `NONE` | Comment les serveurs se préviennent des changements : `AUTO`, `SQL`, `REDIS` ou `NONE` |
| `messaging-poll-interval` | `2` | Secondes entre deux lectures de la base, pour `AUTO` et `SQL`. Décimales acceptées, minimum 0.25 |
| `session-handoff-timeout` | `3000` | Temps maximum, en ms, qu'un serveur attend que le serveur précédent d'un joueur sauvegarde ses données. `0` lit immédiatement |

## 5. Menus

| Option | Défaut | Signification |
|---|---|---|
| `main-menu` | `basic_inventory` | Menu par défaut, ouvert quand aucun menu précis n'est donné. Un avertissement est affiché quand aucun menu ne porte ce nom. Vide (`""`) : pas de menu principal |
| `use-swap-item-off-hand-key-to-open-main-menu` | `false` | Ouvrir le menu principal avec la touche d'échange de main (F) |
| `use-swap-item-off-hand-key-to-open-main-menu-needs-shift` | `false` | Seulement avec shift + la touche d'échange de main |
| `specify-path-menus` | `[]` | Chemins de fichiers de menus supplémentaires à charger au démarrage |
| `enable-inventory-paths` | `false` | Nommer les inventaires par leur chemin dans le dossier `inventories` (voir plus bas) |
| `enable-open-message` | `true` | Envoyer un message au joueur quand `/zm open <inventory> <player>` est utilisé |
| `enable-toast` | `true` | Exécuter les actions `toast` des menus. Un menu peut le modifier |
| `skip-close-actions-on-inventory-switch` | `inventory`, `inv`, `back` | Types d'actions non exécutés comme actions de fermeture quand un joueur passe à un autre inventaire zMenu. Un menu peut le modifier |
| `max-animation-duration` | `10000` | Durée maximale d'une animation d'ouverture ou de fermeture, en ms |
| `shared-idle-timer-threshold` | `8` | À partir de combien de boutons à animation d'attente un menu les anime avec un seul minuteur partagé |
| `hot-reload.enable` | `false` | Recharger les menus quand leurs fichiers changent (nécessite zMenu+) |
| `hot-reload.delay-milliseconds` | `500` | Temps d'attente après la dernière modification d'un fichier avant de le recharger |

### enable-inventory-paths

```yaml
enable-inventory-paths: false
```

Avec `true`, un inventaire est nommé par son chemin dans le dossier `inventories`, sans `.yml` : `inventories/shop.yml` est `shop` et `inventories/admin/shop.yml` est `admin/shop`. Cela s'applique à `/zm open`, `/zm giveopenitem`, `/zm reload inventory`, à l'action et au bouton `inventory`, et aux commandes. Plusieurs fichiers de même nom dans des dossiers différents peuvent alors tous être chargés.

Quand l'option est active, un nom sans plugin ne désigne qu'un inventaire de zMenu : l'inventaire d'un autre plugin s'écrit `plugin:nom` (`zEssentials:baltop`). Les dialogues et inventaires Bedrock suivent la même règle dans les dossiers `dialogs` et `bedrock`. Les patterns sont nommés par leur clé `name`, leur dossier n'a donc jamais d'importance.

`/zm reload` recharge les inventaires quand cette option a changé.

### max-animation-duration

```yaml
max-animation-duration: 10000
```

Durée maximale d'une animation d'ouverture ou de fermeture, en millisecondes. Une animation plus longue est quand même jouée, mais elle est signalée dans la console et ne bloque jamais le menu : un intervalle mal saisi ne peut pas empêcher un joueur d'utiliser son menu.

### shared-idle-timer-threshold

```yaml
shared-idle-timer-threshold: 8
```

En dessous de ce nombre de boutons à animation d'attente, chaque bouton a sa propre tâche, ce qui garde chaque image exacte au tick près. À partir de ce nombre, le menu utilise une seule tâche par joueur pour tous ses boutons, et les images tombent au tick suivant (visible seulement pour des durées qui ne sont pas un multiple de 50 ms). Baissez-le sur un serveur chargé avec beaucoup de boutons animés. `0` partage toujours, une très grande valeur jamais.

### hot-reload

```yaml
hot-reload:
  enable: false
  delay-milliseconds: 500
```

Nécessite [zMenu+](../zmenu-plus). zMenu surveille le dossier `inventories` et ses sous-dossiers : il recharge un inventaire quand son fichier change, charge un nouveau fichier et décharge un fichier supprimé. Les joueurs qui regardent un inventaire rechargé voient la nouvelle version sur la même page. Un fichier contenant une erreur n'est pas appliqué : la version précédente reste chargée. Les fichiers de `specify-path-menus` ne sont pas surveillés. L'activer avec `/zm settings` le démarre immédiatement. Voir [Rechargement à chaud](../hot-reload).

## 6. Clics

| Option | Défaut | Signification |
|---|---|---|
| `enforce-click-types` | `true` | N'exécuter un bouton que pour un type de clic de `all-clicks-type`, ou un type nommé par un click requirement du bouton |
| `all-clicks-type` | `MIDDLE`, `RIGHT`, `LEFT`, `SHIFT_RIGHT`, `SHIFT_LEFT` | Types de clic pris en charge, et liste par défaut d'un requirement qui n'en nomme aucun |
| `disable-double-click-event` | `true` | Ignorer les double-clics |
| `enable-cooldown-click` | `true` | Empêcher les joueurs de cliquer trop vite |
| `cooldown-click-milliseconds` | `250` | Temps en ms entre deux clics dans le même menu |
| `enable-packet-event-click-limiter` | `false` | Limiter les paquets de clic des joueurs dans les inventaires zMenu (nécessite PacketEvents) |
| `packet-event-click-limiter-milliseconds` | `150` | Temps minimum en ms entre deux paquets de clic |

Chaque option de cette section peut être modifiée par un seul menu dans sa section `settings` ([paramètres par menu](./settings#paramètres-par-menu)).

<CalloutContainer type="error">

<CalloutTitle>Gardez enforce-click-types activé</CalloutTitle>

<CalloutDescription>
Désactivé, les types de clic inhabituels atteignent le bouton alors que chaque requirement limité à un clic normal est ignoré : appuyer sur la touche de jet (Q), ctrl + Q ou une touche numérique sur un bouton exécute ses actions sans vérifier aucun requirement. Ne le désactivez que s'il casse un menu que vous ne pouvez pas modifier.
</CalloutDescription>

</CalloutContainer>

### Délai entre clics

Chaque menu a son propre délai : un clic dans un menu ne retarde pas les clics dans un autre. Le délai limite aussi les macros de clic automatiques. En dessous d'environ 150 ms, un client scripté peut acheter plusieurs fois avant qu'une économie asynchrone ait enregistré le premier achat.

### Limiteur de paquets de clic

```yaml
enable-packet-event-click-limiter: false
packet-event-click-limiter-milliseconds: 150
```

Nécessite le plugin PacketEvents, ne fait rien sans lui. C'est la seule limite appliquée avant que le clic n'atteigne le tick du serveur : elle bloque les clients qui injectent des rafales de paquets de clic. Fortement recommandé sur les serveurs publics. La valeur d'un menu est lue à son ouverture.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
La clé de menu `click-limiter-enabled` est remplacée par `settings.enable-packet-event-click-limiter` dans le fichier du menu. L'ancienne clé fonctionne encore, avec un avertissement dans la console.
</CalloutDescription>

</CalloutContainer>

## 7. Sécurité et anti-dupe

| Option | Défaut | Signification |
|---|---|---|
| `enable-anti-dupe` | `true` | Marquer les items des menus, pour qu'une copie sortie d'un menu soit reconnue et supprimée |
| `anti-dupe-actions` | `[]` | Actions exécutées quand un joueur utilise ou déplace un item venant d'un menu |
| `anti-dupe-actions-cooldown` | `10` | Secondes entre deux exécutions de `anti-dupe-actions` pour le même joueur |
| `close-on-move` | `true` | Fermer le menu quand le joueur s'éloigne de l'endroit où il l'a ouvert |
| `max-move-distance` | `2.0` | Distance en blocs autorisée avant la fermeture du menu |
| `close-on-damage` | `true` | Fermer le menu quand le joueur subit ou inflige des dégâts |
| `enable-player-command-in-chat` | `false` | Envoyer les commandes joueur des boutons par le chat, comme si le joueur les tapait |
| `enable-player-commands-as-op-action` | `false` | Autoriser les boutons à exécuter des commandes joueur avec des permissions élevées. Redémarrage nécessaire |
| `op-grant-method` | `ATTACHMENT` | `ATTACHMENT` (permission `*`, recommandé), `SET_OP` ou `BOTH` |
| `settings.allow-sensitive-in-game` | `false` | Autoriser les joueurs à modifier les paramètres sensibles en jeu (voir [paramètres sensibles](./settings#paramètres-sensibles)) |

`close-on-move`, `max-move-distance` et `close-on-damage` peuvent être modifiés par un seul menu.

### anti-dupe-actions

```yaml
anti-dupe-actions:
  - type: discord
    webhook: "https://discord.com/api/webhooks/<your discord webhook url>"
    message: "**%player%** used %amount% %item_name% from the menu %menu% (%source%). It has been removed."
  - type: console_command
    commands:
      - "say %player% used an item from a menu"
anti-dupe-actions-cooldown: 10
```

zMenu supprime d'abord l'item, puis exécute ces actions. Toutes les actions de zMenu fonctionnent : `discord`, `console_command`, `message`, `broadcast`... Elles ne sont pas exécutées pour un clic sur un bouton du menu ouvert (le clic est seulement annulé), ni quand zMenu nettoie ses propres items (fermeture d'un menu, crash). Les joueurs ayant `zmenu.antidupe.bypass` sont ignorés. Les opérateurs n'ont pas cette permission par défaut.

Placeholders : `%player%`, `%uuid%`, `%item_name%`, `%material%`, `%amount%`, `%source%` (`interact`, `interact_entity`, `place`, `consume`, `drop`, `pickup`, `swap`, `click`), `%menu%` (quand il est encore connu), `%world%`, `%x%`, `%y%`, `%z%`, `%count%`.

Les actions sont exécutées au plus une fois toutes les `anti-dupe-actions-cooldown` secondes par joueur. Les suppressions entre-temps sont additionnées et transmises à une exécution supplémentaire, dans `%count%`.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`enable-anti-dupe-discord-notification`, `anti-dupe-discord-webhook-url` et `anti-dupe-message` ne sont plus dans le fichier par défaut. Écrivez plutôt une action `discord` dans `anti-dupe-actions`. Quand zMenu met à jour un `config.yml` de la 1.1.x, une alerte activée est écrite pour vous sous forme d'action `discord`, si `anti-dupe-actions` est vide.

Les boutons que zMenu écrit dans l'inventaire du joueur sont toujours marqués, quelle que soit la valeur de `enable-anti-dupe`.
</CalloutDescription>

</CalloutContainer>

### Protection ghost GUI

Un client modifié peut cacher l'écran d'inventaire sans prévenir le serveur, puis continuer à cliquer dans le menu en courant, en combattant ou en se téléportant. `close-on-move` et `close-on-damage` ferment le menu dans ces cas. Ne mettez `close-on-move: false` que si vos menus doivent rester ouverts pendant la marche ; un seul menu peut le faire :

```yaml
settings:
  close-on-move: false
```

### enable-player-commands-as-op-action

<CalloutContainer type="error">

<CalloutTitle>Avertissement de sécurité</CalloutTitle>

<CalloutDescription>
Cette option permet aux boutons d'exécuter des commandes comme si le joueur était OP. Ne l'activez que si vous en comprenez les risques. Elle nécessite un redémarrage, et c'est un paramètre sensible : les joueurs ne peuvent pas la modifier en jeu, sauf si vous l'autorisez.
</CalloutDescription>

</CalloutContainer>

`op-grant-method` choisit comment les permissions sont accordées pendant la commande : `ATTACHMENT` accorde la permission `*` temporairement (plus sûr), `SET_OP` rend le joueur OP temporairement, `BOTH` fait les deux.

## 8. Performance et caches

| Option | Défaut | Signification |
|---|---|---|
| `enable-cache-item-stack` | `true` | Mettre en cache les items construits, pour créer moins d'objets |
| `component-cache.max-size` | `10000` | Nombre maximum de textures de têtes (depuis une URL de texture) gardées en mémoire. `0` : pas de limite |
| `component-cache.expire-minutes` | `10` | Supprimer un texte ou une texture en cache inutilisé depuis ce nombre de minutes. `0` : jamais |
| `component-cache.fix-key-collisions` | `true` | Séparer dans le cache les noms d'items, les lores et les messages simples. `false` rétablit l'ancien comportement, où un nom d'item pouvait apparaître en italique |
| `number-style` | `auto` | Comment les modificateurs de nombres (`%price.comma%`, `%price.2f%`) lisent et écrivent les séparateurs : `auto`, `english`, `european` |
| `enable-cache-placeholder-api` | `false` | Mettre en cache les valeurs PlaceholderAPI pendant un court instant |
| `cache-placeholder-api` | `20` | Durée de conservation d'une valeur PlaceholderAPI en cache, en millisecondes |
| `cache-offline-player` | `300` | Secondes avant le nettoyage du cache des OfflinePlayer |

### number-style

| Valeur | Lit | Écrit |
|---|---|---|
| `auto` | `1,234` comme 1234 et `1,5` comme 1.5 | `1,234.50` |
| `english` | `1,234.50` | `1,234.50` |
| `european` | `1.234,50` et `1 234,50` | `1.234,50` |

`number-style` et les limites de `component-cache` s'appliquent immédiatement, sans rechargement.

<CalloutContainer type="info">

<CalloutTitle>Supprimé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`enable-fast-event` est supprimé : zMenu déclenche toujours ses événements. Retirez la clé de votre fichier, elle est ignorée.

`component-cache.max-size` ne limite plus que le cache des textures de têtes, puisque les textes sont désormais compilés une seule fois par le nouveau moteur de texte.
</CalloutDescription>

</CalloutContainer>

## 9. Dialogues

Les dialogues nécessitent Paper 1.21.7+ et `enable-mini-message-format: true`. Voir [Dialogues](./dialogues).

| Option | Défaut | Signification |
|---|---|---|
| `dialog-list-max-depth` | `4` | Combien de dialogues `dialog_list` peuvent être imbriqués les uns dans les autres. Les listes plus profondes sont ignorées |
| `dialog-canvas.resource-pack.target` | `auto` | Qui ajoute les fichiers de zMenu au resource pack : `auto`, `nexo`, `itemsadder`, `craftengine`, `standalone`, `none` |
| `dialog-canvas.resource-pack.auto-rebuild` | `false` | Lancer la commande de reconstruction du plugin de pack quand les fichiers de zMenu ont changé après `/zm reload` |
| `dialog-canvas.resource-pack.standalone.url` | `""` | Où vous hébergez `zmenu-pack.zip`, pour `standalone` |
| `dialog-canvas.resource-pack.standalone.required` | `false` | Expulser les joueurs qui refusent le pack |
| `dialog-canvas.resource-pack.standalone.prompt` | `<gray>Interface of the server menus` | Texte affiché quand le pack est proposé (MiniMessage), vide pour aucun |
| `dialog-canvas.resource-pack.width-marker-alpha` | `16` | Alpha (1 à 25) du pixel invisible qui marque la largeur des images des canvas |
| `dialog-canvas.require-pack` | `auto` | Quand les joueurs voient le texte de remplacement d'un canvas : `auto`, `true`, `false` |
| `dialog-canvas.click-lifetime-seconds` | `600` | Durée pendant laquelle les boutons d'un canvas ouvert fonctionnent |
| `dialog-canvas.download-vanilla-assets` | `true` | Télécharger la police et les textures vanilla depuis Mojang une fois par version de Minecraft, quand un canvas en a besoin |
| `dialog-canvas.item-icons` | `model` | Comment les canvas dessinent les icônes d'items (`minecraft-item:<id>`) : `model` les dessine depuis le modèle de l'item, `texture` utilise sa texture plate |
| `dialog-canvas.hide-focus-outline` | `false` | Expérimental : masquer le contour blanc que le client dessine autour d'un canvas cliqué |

Une liste envoie tous les dialogues qu'elle contient, listes imbriquées comprises, dans le paquet qui l'ouvre : une imbrication profonde agrandit ce paquet et peut déconnecter le joueur. `dialog-list-max-depth` ne limite pas le nombre de dialogues d'une liste.

### dialog-canvas.resource-pack.target

| Valeur | Signification |
|---|---|
| `auto` | Le plugin de pack installé sur le serveur (Nexo, ItemsAdder ou CraftEngine). S'il y en a plusieurs, rien n'est fait tant que vous n'en choisissez pas un. S'il n'y en a aucun, `standalone` quand son `url` est définie, sinon `none` |
| `nexo`, `itemsadder`, `craftengine` | Ce plugin |
| `standalone` | zMenu envoie `plugins/zMenu/resource-pack/zmenu-pack.zip` depuis `standalone.url`. zMenu ne l'héberge pas : renvoyez-le à chaque fois que zMenu indique que le pack a changé |
| `none` | Vous ajoutez vous-même `zmenu-pack.zip` (ou le dossier `output`) à votre pack |

### dialog-canvas.resource-pack.width-marker-alpha

zMenu ajoute un pixel dans le coin supérieur droit de ses images, pour que le client mesure toute leur largeur. Il est trop transparent pour être dessiné.

Changez cette valeur seulement si les images des canvas perdent la moitié de leur surface, se déplacent ou disparaissent parce que le shader de texte d'un autre pack utilise le même alpha. Évitez `1`, `2` et `3`, utilisés par ces shaders. Lancez `/zm reload` après un changement, puis reconstruisez le pack.

### dialog-canvas.require-pack

| Valeur | Texte de remplacement affiché |
|---|---|
| `auto` | Avec le pack standalone : tant que le joueur ne l'a pas chargé. Avec Nexo, ItemsAdder, CraftEngine ou le pack de `server.properties` : seulement après que le joueur l'a refusé ou qu'il a échoué |
| `true` | Tant qu'aucun resource pack n'est signalé comme chargé |
| `false` | Jamais |

### dialog-canvas.hide-focus-outline

<CalloutContainer type="warning">

<CalloutTitle>Expérimental</CalloutTitle>

<CalloutDescription>
Ajoute au pack les shaders d'interface du client, modifiés pour ignorer les lignes blanches de 1 pixel exactement aussi longues que le contour d'un de vos canvas. Cela remplace les shaders d'interface de tout autre pack et nécessite `download-vanilla-assets`. La valeur `debug` colore au lieu de masquer : rouge est masqué, vert est une autre ligne blanche, bleu un autre blanc.
</CalloutDescription>

</CalloutContainer>

## 10. Site web

Options pour [minecraft-inventory-builder.com](https://minecraft-inventory-builder.com/).

| Option | Défaut | Signification |
|---|---|---|
| `enable-download-command` | `false` | Autoriser la commande de téléchargement du plugin |
| `allowed-downloadable-website` | `minecraft-inventory-builder.com` | Sites depuis lesquels la commande de téléchargement peut télécharger. Une liste vide n'en autorise aucun |
| `enable-website-auto-connect` | `true` | Rouvrir le lien live-sync quelques secondes après le démarrage, quand le serveur est déjà lié à un compte |
| `api-url` | `https://minecraft-inventory-builder.com/api/v2/` | URL de l'API de l'inventory builder. Ne la modifiez pas |
| `DEV-ONLY-DONT-ENABLE-THIS` | `false` | Développement uniquement. Ne l'activez pas |

`enable-download-command` et `allowed-downloadable-website` sont des paramètres sensibles : seule la console peut les modifier, sauf si vous l'autorisez en jeu.

## Exemples de configuration

### Petit serveur

```yaml
storage-type: SQLITE
enable-anti-dupe: true
enable-cooldown-click: true
cooldown-click-milliseconds: 250
```

### Réseau

```yaml
storage-type: MARIADB
database-configuration:
  host: 10.0.0.5
  port: 3306
  user: zmenu
  password: 'change-me'
  database: zmenu
server-id: "survival-1"
messaging-type: REDIS
redis:
  uri: "redis://10.0.0.6:6379/0"
```

### Serveur public (sécurité avant tout)

```yaml
enforce-click-types: true
enable-cooldown-click: true
cooldown-click-milliseconds: 250
enable-packet-event-click-limiter: true
packet-event-click-limiter-milliseconds: 150
enable-anti-dupe: true
close-on-move: true
close-on-damage: true
enable-player-commands-as-op-action: false
```

## Rechargement

```
/zm reload
```

Recharge `config.yml`, les messages et les menus. `/zm settings reload` relit seulement `config.yml` et `settings-texts.yml`, sans recharger les menus. Les `features`, le stockage et les options marquées `[restart]` nécessitent un redémarrage du serveur.

## Dépannage

### Échec de connexion à la base de données

zMenu affiche `Unable to connect to database !` et se désactive. Vérifiez l'hôte, le port, l'utilisateur et le mot de passe, que la base existe, et que le serveur peut la joindre. Pour MySQL 8 sans TLS, ajoutez `allowPublicKeyRetrieval: "true"` dans `database-configuration.properties`. Voir [Stockage et multi-serveurs](./storage).

### Variables non synchronisées entre serveurs

Vérifiez que tous les serveurs utilisent la même base, ont chacun leur propre `server-id`, et que `messaging-type` n'est pas `NONE`.

### Une option n'a aucun effet

Lancez `/zm settings get zmenu:zmenu <option>` : la commande affiche la valeur actuelle, la valeur par défaut et le problème que `config.yml` a avec elle. Pour un menu, `/zm settings menu <menu>` affiche la valeur qui s'applique et d'où elle vient.

## Étapes suivantes

- [Éditeur de paramètres et paramètres par menu](./settings)
- [Stockage et multi-serveurs](./storage)
- [Commandes et permissions](./commands-permissions)
