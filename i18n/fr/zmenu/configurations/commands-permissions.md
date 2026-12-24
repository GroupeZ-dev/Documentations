---
title: Commandes et permissions
description: Toutes les commandes et permissions de zMenu
---

# Commandes et permissions

Cette page liste toutes les commandes `/zm` de zMenu et la permission que chacune demande.

## Commande principale

La commande principale est `/zmenu` (alias : `/zm`). Chaque sous-commande demande `zmenu.use` en plus de sa propre permission.

Les commandes de zMenu sont des commandes Brigadier : le client vérifie et complète chaque argument pendant que vous tapez. Les arguments entre `<chevrons>` sont obligatoires, ceux entre `[crochets]` sont facultatifs.

<CalloutContainer type="info">

<CalloutTitle>Accès par défaut</CalloutTitle>

<CalloutDescription>
zMenu ne donne aucune permission aux joueurs par défaut : toutes les permissions de cette page sont réservées aux opérateurs tant que vous ne les donnez pas avec votre plugin de permissions.
</CalloutDescription>

</CalloutContainer>

## Liste des commandes

### Commandes générales

| Commande | Permission | Description |
|---|---|---|
| `/zm` | `zmenu.use` | Affiche la liste des commandes |
| `/zm version` (alias `v`, `ver`) | `zmenu.version` | Affiche la version du plugin |
| `/zm list` (alias `l`) | `zmenu.list` | Liste les inventaires chargés |
| `/zm documentation` (alias `doc`) | `zmenu.documentation` | Envoie le lien de cette documentation |
| `/zm addons` | `zmenu.addons` | Liste les addons officiels |
| `/zm contributors` (alias `contrib`) | `zmenu.contributors` | Affiche les contributeurs du plugin |
| `/zm editor` | `zmenu.editor` | Envoie le lien de l'éditeur d'inventaires en ligne |
| `/zm create <file-name> <inventory-size> <inventory-name>` | `zmenu.create` | Crée un fichier d'inventaire dans `inventories/` (un nom avec des dossiers, comme `shop/weapons`, les crée) |
| `/zm dumplog` | `zmenu.dumplog` | Envoie `logs/latest.log` sur mclo.gs et donne le lien dans un message cliquable |

### Commandes d'inventaires

| Commande | Permission | Description |
|---|---|---|
| `/zm open <inventory-name> [player] [display-message] [args]` (alias `o`) | `zmenu.open` | Ouvre un inventaire pour vous ou pour un autre joueur, avec des arguments facultatifs |
| `/zm openMainMenu [player] [display-message]` (alias `omm`) | `zmenu.open.main.menu` | Ouvre le menu principal (`main-menu` dans `config.yml`) |
| `/zm resetanimation <player> [menu]` | `zmenu.animation.reset` | Permet à une animation de slots jouée une seule fois, ou avec un cooldown, de se rejouer pour un joueur (tous les menus, ou un seul) |

`display-message` vaut `true` ou `false` : indique si vous recevez un message de confirmation quand vous ouvrez un menu pour un autre joueur.

**Exemples :**
```
/zm open shop
/zm open shop Notch
/zm open shop Notch false
/zm resetanimation Notch shop
```

### Commandes de rechargement

| Commande | Permission | Description |
|---|---|---|
| `/zm reload` (alias `rl`) | `zmenu.reload` | Recharge tout : `config.yml`, messages, placeholders globaux, patterns, inventaires, commandes, items personnalisés |
| `/zm reload config` (alias `cfg`) | `zmenu.reload.config` | Recharge `config.yml`, les messages, les patterns et les animations |
| `/zm reload inventory [menu]` (alias `inv`) | `zmenu.reload.inventory` | Recharge tous les inventaires, ou un seul |
| `/zm reload command [command]` (alias `cmd`) | `zmenu.reload.command` | Recharge toutes les commandes de `commands/`, ou une seule |

Un fichier illisible au rechargement est signalé dans la console et garde sa version précédente ; les autres fichiers sont quand même mis à jour.

**Exemples :**
```
/zm reload
/zm reload inventory shop
/zm reload command warp
```

### Commandes des paramètres

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les options de `config.yml` (et les paramètres des addons) se lisent et se modifient en jeu ou depuis la console. Une modification est vérifiée, puis écrite aussitôt dans le fichier ; la plupart des options s'appliquent sans `/zm reload`.
</CalloutDescription>

</CalloutContainer>

| Commande | Permission | Description |
|---|---|---|
| `/zm settings [settings] [category]` (alias `/zm config`) | `zmenu.settings` | Ouvre l'éditeur de paramètres en jeu (Paper 1.21.7+, utilise les dialogues) |
| `/zm settings get <settings> [setting]` | `zmenu.settings.get` | Affiche toutes les valeurs, ou un paramètre avec sa valeur par défaut et ses problèmes |
| `/zm settings set <settings> <setting> <value>` | `zmenu.settings.set` | Modifie un paramètre (entrées d'une liste séparées par `\n`) |
| `/zm settings add <settings> <setting> <value>` | `zmenu.settings.set` | Ajoute une entrée à un paramètre de type liste |
| `/zm settings remove <settings> <setting> <value>` | `zmenu.settings.set` | Retire une entrée d'un paramètre de type liste |
| `/zm settings reset <settings> <setting>` | `zmenu.settings.set` | Remet un paramètre à sa valeur par défaut |
| `/zm settings reload [settings]` | `zmenu.settings.reload` | Relit le fichier des paramètres, sans recharger les menus |
| `/zm settings menu [menu]` | `zmenu.settings.get` | Liste les paramètres qu'un menu peut changer, la valeur qui s'y applique et sa provenance (sans menu : celui que vous avez ouvert) |
| `/zm settings texts export [settings]` | `zmenu.settings.texts` | Écrit les textes des paramètres (libellés, descriptions) dans `settings-texts.yml`, pour les traduire |

Les paramètres se nomment `<plugin>:<schema>` (`zmenu:zmenu` pour le `config.yml` de zMenu) ou par le nom du plugin ; un paramètre se nomme par son id ou son chemin dans le fichier. Chaque argument a des suggestions.

```
/zm settings get zmenu enable-debug
/zm settings set zmenu enable-debug true
/zm settings reset zmenu enable-debug
```

Dans l'éditeur, un joueur ne voit que les catégories auxquelles il a accès :

| Permission | Accès |
|---|---|
| `zmenu.settings.zmenu.zmenu` | Toutes les catégories des paramètres de zMenu |
| `zmenu.settings.zmenu.zmenu.<category>` | Une catégorie |
| `zmenu.settings.zmenu.zmenu.sensitive` | Paramètres sensibles (demande aussi `settings.allow-sensitive-in-game: true` dans `config.yml`) |

### Commandes d'items

| Commande | Permission | Description |
|---|---|---|
| `/zm giveitem <item-id> [player]` | `zmenu.give.item` | Donne un [item personnalisé](./items/custom-items) du dossier `items/` (absente quand la fonctionnalité `custom-items` est désactivée) |
| `/zm giveopenitem <inventory-name> [player] [amount] [uses]` (alias `goi`) | `zmenu.give.open.item` | Donne l'item qui ouvre un inventaire, un dialogue ou un formulaire Bedrock (son `open-with-item`). `dialog/<nom>` et `bedrock/<nom>` choisissent lequel si plusieurs ont le même nom |
| `/zm save <item-name> [type]` | `zmenu.save` | Enregistre l'item en main dans `save_items.yml` ; `type` vaut `BASE64` (par défaut) ou `YML` |

### Commandes des données joueur

| Commande | Permission | Description |
|---|---|---|
| `/zm players set <player> <key> <expire-after> <value>` | `zmenu.players.set` | Définit une valeur ; `expire-after` en secondes, `0` n'expire jamais |
| `/zm players get <player> <key>` | `zmenu.players.get` | Affiche une valeur |
| `/zm players add <player> <key> <number>` | `zmenu.players.add` | Ajoute un nombre à une valeur |
| `/zm players subtract <player> <key> <number>` (alias `sub`) | `zmenu.players.subtract` | Soustrait un nombre d'une valeur |
| `/zm players remove <player> <key>` (alias `r`) | `zmenu.players.remove` | Supprime une clé d'un joueur |
| `/zm players removeall <key>` | `zmenu.players.remove.all` | Supprime une clé de tous les joueurs |
| `/zm players clear <player>` | `zmenu.players.clear.player` | Supprime toutes les clés d'un joueur |
| `/zm players clearall` (alias `ca`) | `zmenu.players.clear.all` | Supprime toutes les clés de tous les joueurs |
| `/zm players keys <player>` | `zmenu.players.keys` | Liste les clés d'un joueur |
| `/zm players convert` (alias `c`) | `zmenu.players.convert` | Convertit les données joueur de l'ancien format (à lancer deux fois en 30 secondes pour confirmer) |

`/zm players` (alias `p`) demande `zmenu.players`. Les commandes fonctionnent aussi pour les joueurs hors ligne : leurs données sont lues d'abord, puis la commande répond.

**Exemples :**
```
/zm players set Notch coins 0 100
/zm players add Notch coins 50
/zm players subtract Notch coins 10
/zm players get Notch coins
/zm players keys Notch
/zm players clear Notch
```

### Commandes des variables serveur et globales

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Une variable serveur a une valeur par serveur (nommé par `server-id` dans `config.yml`), une variable globale une valeur partagée par tous les serveurs qui utilisent la même base de données. Voir [Données joueur](./player-data).
</CalloutDescription>

</CalloutContainer>

| Commande | Permission | Description |
|---|---|---|
| `/zm variables get <server\|global> <key>` | `zmenu.variables.get` | Affiche une valeur |
| `/zm variables set <server\|global> <key> <expire-after> <value>` | `zmenu.variables.set` | Définit une valeur ; `expire-after` en secondes, `0` n'expire jamais |
| `/zm variables add <server\|global> <key> <number>` | `zmenu.variables.add` | Ajoute un nombre à une valeur |
| `/zm variables subtract <server\|global> <key> <number>` | `zmenu.variables.subtract` | Soustrait un nombre d'une valeur |
| `/zm variables remove <server\|global> <key>` | `zmenu.variables.remove` | Supprime une clé |
| `/zm variables keys <server\|global>` | `zmenu.variables.keys` | Liste les clés |

`/zm variables` (alias `vars`) demande `zmenu.variables`.

```
/zm variables set global event_running 0 true
/zm variables add server votes 1
```

### Commandes du stockage

| Commande | Permission | Description |
|---|---|---|
| `/zm storage status` | `zmenu.storage.status` | Affiche le stockage utilisé, l'id du serveur, comment les changements atteignent les autres serveurs, et ce qui est en mémoire |
| `/zm storage migrate <target>` | `zmenu.storage.migrate` | Copie toutes les données de zMenu vers un autre stockage : `SQLITE`, `MYSQL`, `MARIADB`, `POSTGRESQL`, `REDIS` ou `MONGODB` |

`/zm storage` demande `zmenu.storage`.

`/zm storage migrate` copie les variables joueur, serveur et globales, les inventaires sauvegardés de ce serveur, les mondes visités et les animations jouées. Lancez-la sans aucun joueur en ligne, deux fois en 30 secondes pour confirmer. Ensuite, mettez le nouveau stockage dans `storage-type` de `config.yml` et redémarrez.

### Commandes des inventaires sauvegardés

Ces commandes affichent et rendent ce que zMenu garde pour un joueur dont l'inventaire a été vidé par un menu `clear-inventory`.

| Commande | Permission | Description |
|---|---|---|
| `/zm inventory inspect <player>` | `zmenu.inventory.inspect` | Affiche l'inventaire vidé, les items qui attendent de la place, les items illisibles et les copies mises de côté |
| `/zm inventory restore <player> <aside\|quarantine\|pending>` | `zmenu.inventory.restore` | `aside` : rend les copies mises de côté comme doublons suspects après un crash (à lancer deux fois pour confirmer) ; `quarantine` : réessaie les items illisibles ; `pending` : donne les items qui attendent de la place |
| `/zm inventory claim` | `zmenu.inventory.claim` | Récupère vos propres items qui attendent de la place (ils reviennent aussi à la connexion et à la fermeture d'un menu) |

`/zm inventory` demande `zmenu.inventory`.

### Commandes des dialogues

Les dialogues demandent Paper 1.21.7 ou plus récent. Voir [Dialogues](./dialogues).

| Commande | Permission | Description |
|---|---|---|
| `/zm dialogs open <dialog-name> [player] [display-message]` | `zmenu.open.dialog` | Ouvre un dialogue pour vous ou pour un autre joueur |
| `/zm dialogs reload` | `zmenu.reload.dialog` | Recharge les fichiers de dialogues |
| `/zm dialogs canvas [player]` | `zmenu.dialog.canvas` | Affiche l'état des canvas de dialogues (dialogues, canvas, problèmes), ou d'un joueur |
| `/zm dialogs config <plugin-name> [player]` | `zmenu.open.dialog.config` | Ouvre l'éditeur de paramètres d'un plugin. Remplacée par `/zm settings`, sera supprimée |

`/zm dialogs` (alias `dialog`, `d`) demande `zmenu.dialog`. Alias : `open` → `o`, `reload` → `rl`.

### Commandes Bedrock

Les formulaires Bedrock demandent Floodgate. Voir [Formulaires Bedrock](./bedrock).

| Commande | Permission | Description |
|---|---|---|
| `/zm bedrock open <bedrock-name> [player] [display-message]` | `zmenu.open.bedrock` | Ouvre un formulaire Bedrock |
| `/zm bedrock reload` | `zmenu.reload.bedrock` | Recharge les fichiers de formulaires Bedrock |

`/zm bedrock` (alias `b`) demande `zmenu.bedrock`. Alias : `open` → `o`, `reload` → `rl`.

### Commandes de synchronisation en direct

Ces commandes relient votre serveur au site [Minecraft Inventory Builder](https://minecraft-inventory-builder.com) pour mettre à jour vos inventaires en direct. `/zm website` (alias `w`) demande `zmenu.website`.

| Commande | Permission | Description |
|---|---|---|
| `/zm website login` | `zmenu.login` | Lance l'autorisation par code pour relier le serveur au site |
| `/zm website connect` (alias `sync`) | `zmenu.connect` | Ouvre la connexion WebSocket de synchronisation |
| `/zm website unlink` (alias `ul`) | `zmenu.unlink` | Détache le serveur du site et efface ses identifiants |
| `/zm website download <link> [force]` (alias `dl`) | `zmenu.download` | Télécharge un inventaire depuis une URL (désactivée par défaut, voir plus bas) |

**Déroulement :**
```
/zm website login     # Validez le code affiché sur le site
/zm website connect   # Ouvre la connexion WebSocket
# "Sync to Server" sur l'éditeur web recharge maintenant l'inventaire en direct
/zm website unlink    # Détache le serveur du site quand vous n'en avez plus besoin
```

<CalloutContainer type="warning">

<CalloutTitle>Commande de téléchargement désactivée par défaut</CalloutTitle>

<CalloutDescription>
`/zm website download` ne fonctionne que si `enable-download-command: true` est défini dans `config.yml` (par défaut : `false`). Tant qu'elle est désactivée, la commande est refusée avec un message qui indique comment l'activer, et la tentative est notée comme avertissement dans la console. Mettez `force` à `true` pour remplacer un fichier d'inventaire existant. Un téléchargement de plus de 8 Mio est refusé.
</CalloutDescription>

</CalloutContainer>

### Commandes utilitaires

| Commande | Permission | Description |
|---|---|---|
| `/zm testdupe <INVENTORY\|ITEM>` | `zmenu.test.dupe` | Teste le système anti-dupe |

### Commandes de conversion

Vous venez de DeluxeMenus ? Convertissez tous vos menus en inventaires zMenu en une commande. Voir [Migrer depuis DeluxeMenus](../convert-deluxemenus).

| Commande | Permission | Description |
|---|---|---|
| `/zm convert deluxemenus` | `zmenu.convert` | Convertit tous les menus de `plugins/DeluxeMenus/gui_menus/` en inventaires zMenu |
| `/zm convert deluxemenus <menu>` | `zmenu.convert` | Convertit un seul menu DeluxeMenus (nom du fichier, avec ou sans `.yml`) |
| `/zm convert dm [menu]` | `zmenu.convert` | Alias de `/zm convert deluxemenus` |

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`/zm inventories` et `/zm description` n'existent plus : utilisez `/zm list`. `/zm players clearplayer` s'appelle maintenant `/zm players clear`, et `/zm players set` prend un `expire-after` avant la valeur. Les sous-commandes de `/zm reload` ont leurs propres permissions (`zmenu.reload.config`, `zmenu.reload.inventory`, `zmenu.reload.command`), et `/zm testdupe` demande `zmenu.test.dupe`.
</CalloutDescription>

</CalloutContainer>

## Autres permissions

| Permission | Description |
|---|---|
| `zmenu.antidupe.bypass` | Les `anti-dupe-actions` de `config.yml` ne s'exécutent pas pour ce joueur (l'item est quand même retiré). Non donnée aux opérateurs par défaut |
| `zmenu.prevent-close.bypass` | Ce joueur peut fermer les menus avec [`prevent-close`](./inventories/inventory#prevent-close). Non donnée aux opérateurs par défaut |
| `zmenu.paper.warning` | Reçoit à la connexion l'avertissement « zMenu demande Paper », sur un serveur qui n'est pas Paper |

## Permissions des commandes personnalisées

Les commandes que vous écrivez dans le dossier `commands/` ont leur propre permission :

```yaml
commands:
  shop:
    permission: myserver.shop
    aliases:
      - store
      - market
    executes:
      inventory: shop_menu
```

Les joueurs ont besoin de `myserver.shop` pour voir et utiliser `/shop`. Voir [Commandes personnalisées](./custom-commands).

## Permissions propres à un inventaire

Pour demander une permission à l'ouverture d'un inventaire, utilisez une condition d'ouverture :

```yaml
# Dans votre fichier d'inventaire
open-requirement:
  requirements:
    - type: permission
      permission: "myserver.vip.menu"
  deny:
    - type: message
      messages:
        - "<red>You need VIP to open this menu!"
```

Voir [Conditions](./requirements).

## Permission administrateur

Pour donner toutes les permissions de zMenu aux administrateurs, utilisez le joker de votre plugin de permissions :

```
zmenu.*
```

## Exemples LuckPerms

Permettre aux joueurs d'utiliser `/zm open` :
```
/lp group default permission set zmenu.use true
/lp group default permission set zmenu.open true
```

Donner toutes les permissions de zMenu aux admins :
```
/lp group admin permission set zmenu.* true
```

Donner l'accès à un menu :
```
/lp group vip permission set myserver.vip.menu true
```

## Prochaines étapes

- Découvrez les [placeholders](./placeholders)
- Créez des [commandes personnalisées](./custom-commands)
- Configurez les [données joueur](./player-data) pour un stockage persistant
