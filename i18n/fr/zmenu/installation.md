---
title: Installer zMenu
description: Comment télécharger, installer et configurer zMenu sur votre serveur Minecraft
---

# Installer zMenu

Ce guide vous accompagne dans l'installation de zMenu sur votre serveur Minecraft.

## Prérequis

| Prérequis | Version |
|-------------|---------|
| Serveur | **Paper 1.21.4** ou plus récent (Paper 26 compris), un fork de Paper (Purpur...) ou **Folia** |
| Java | **Java 21** (**Java 25** pour Paper 26.1 et plus récent) |

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu 1.2.0.0 demande Paper **1.21.4** ou plus récent. zMenu 1.1.x fonctionne toujours sur Paper 1.20.6 à 1.21.3.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="warning">

<CalloutTitle>Paper est obligatoire</CalloutTitle>

<CalloutDescription>
zMenu est un plugin **uniquement Paper** : il fournit un `paper-plugin.yml`, que seul Paper lit. Utilisez Paper, un fork de Paper (Purpur...) ou Folia.

Sur Spigot, le plugin se charge mais **rien ne fonctionne** : aucun menu, aucune commande, aucune API. Il affiche seulement un avertissement dans la console, et l'envoie à la connexion aux joueurs qui ont `zmenu.paper.warning` (les opérateurs par défaut), pour vous demander d'installer Paper.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Vous venez de DeluxeMenus ?</CalloutTitle>

<CalloutDescription>
Gardez vos menus : une fois zMenu installé, lancez `/zm convert deluxemenus` pour convertir chaque menu DeluxeMenus en inventaire zMenu. Voir [Migrer depuis DeluxeMenus](./convert-deluxemenus).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Le premier démarrage demande internet</CalloutTitle>

<CalloutDescription>
Au démarrage, zMenu télécharge quelques bibliothèques avec le chargeur de bibliothèques de Paper : le pilote MariaDB et BoostedYAML, plus le pilote Redis, MongoDB ou PostgreSQL quand `config.yml` en utilise un. Sur un réseau restreint, vous pouvez indiquer un miroir avec la variable d'environnement `PAPER_DEFAULT_CENTRAL_REPOSITORY` ou l'option JVM `-Dorg.bukkit.plugin.java.LibraryLoader.centralURL`.
</CalloutDescription>

</CalloutContainer>

## Téléchargement

Vous pouvez télécharger zMenu depuis :

- **Modrinth** (principal) : [https://modrinth.com/plugin/zmenu](https://modrinth.com/plugin/zmenu)
- **SpigotMC** : [https://www.spigotmc.org/resources/zmenu.110402/](https://www.spigotmc.org/resources/zmenu.110402/)

<CalloutContainer type="info">

<CalloutTitle>Versions de développement</CalloutTitle>

<CalloutDescription>
Les dernières versions de développement sont dans le salon `#builds` du [Discord](https://discord.groupez.dev).
</CalloutDescription>

</CalloutContainer>

## Étapes d'installation

### Étape 1 : télécharger le plugin

Téléchargez le dernier `zMenu.jar` depuis l'une des sources ci-dessus.

### Étape 2 : installer le plugin

1. Arrêtez votre serveur s'il tourne
2. Placez `zMenu.jar` dans le dossier `plugins/` du serveur
3. Démarrez le serveur

### Étape 3 : vérifier l'installation

1. Regardez la console : zMenu y indique ce qu'il a chargé (inventaires, commandes, patterns...) et les éventuelles erreurs.
2. Lancez `/zm version` en jeu ou dans la console.

### Étape 4 : le dossier de zMenu

Au premier démarrage, zMenu crée ce dossier :

```
plugins/zMenu/
├── config.yml                 # Configuration principale
├── global-placeholders.yml    # Valeurs partagées par tous les menus
├── save_items.yml             # Items enregistrés avec /zm save (créé à la première utilisation)
├── lang/
│   ├── en/
│   │   ├── messages.yml       # Messages de zMenu
│   │   └── settings-texts.yml # Textes de l'éditeur de paramètres
│   └── fr/
├── inventories/               # Vos menus (sous-dossiers acceptés)
│   ├── basic_inventory.yml
│   ├── advanced_inventory.yml
│   ├── pro_inventory.yml
│   ├── animated_title_inventory.yml
│   ├── example_punish.yml
│   └── examples/              # Démonstrations des fonctionnalités
├── commands/                  # Vos commandes personnalisées
│   ├── commands.yml
│   └── punish/punish.yml
├── patterns/                  # Mises en page réutilisables
├── actions_patterns/          # Listes d'actions réutilisables
├── animations/                # Animations de slots (utilisées avec zMenu+)
├── items/                     # Items personnalisés (quand la fonctionnalité custom-items est active)
├── dialogs/                   # Dialogues (Paper 1.21.7+)
└── bedrock/                   # Formulaires Bedrock (avec Floodgate)
```

`dialogs/` n'est créé que sur Paper 1.21.7 ou plus récent, `bedrock/` seulement quand Floodgate est installé. Les fichiers d'exemple ne sont écrits que si `generate-default-file` vaut `true` dans `config.yml`, et un fichier supprimé est réécrit au démarrage suivant tant que l'option reste à `true`.

## Langues

Les messages de zMenu existent en anglais et en français. Choisissez la langue dans `config.yml`, ou avec `/zm settings`, où elle s'applique aussitôt :

```yaml
language: en   # ou fr
```

Les textes sont lus depuis `plugins/zMenu/lang/<langue>/` : modifiez-y `messages.yml` pour changer un message. Une nouvelle version de zMenu ajoute ses nouvelles clés à ces fichiers. Un autre code (`de`, `pt_br`...) démarre comme une copie des fichiers anglais, prête à traduire.

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Le `messages.yml` de zMenu 1.1 est déplacé dans `lang/en/messages.yml` au premier démarrage.
</CalloutDescription>

</CalloutContainer>

## Dépendances facultatives

zMenu fonctionne seul, et utilise de nombreux plugins quand ils sont installés. Voir [Plugins supportés](./supported-plugins) pour la liste complète.

| Plugin | Rôle |
|--------|---------|
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Afficher des valeurs dynamiques dans les items et les messages |
| [Vault](https://www.spigotmc.org/resources/vault.34315/) | Actions et conditions d'économie |
| [LuckPerms](https://luckperms.net/) | Conditions et actions sur les groupes |
| [packetevents](https://modrinth.com/plugin/packetevents) | Titres animés, action `change-title`, `clear-inventory-type: PACKET_EVENT`, limiteur de clics |
| [Floodgate](https://geysermc.org/) | Formulaires Bedrock natifs |
| [zMenu+](./zmenu-plus) | Rechargement à chaud, animations de slots et plus |

## Fichiers de configuration

### config.yml

Le fichier de configuration principal contient les options de zMenu, regroupées en sections. Quelques-unes :

```yaml
# Language of the messages: en or fr
language: en

# Show detailed information in the console
enable-debug: false

# Storage: SQLITE (first start and tests), MYSQL or MARIADB (recommended),
# POSTGRESQL, MONGODB, REDIS or NONE
storage-type: SQLITE

# Built-item cache
enable-cache-item-stack: true

# Anti-dupe protection
enable-anti-dupe: true

# Click cooldown
enable-cooldown-click: true
cooldown-click-milliseconds: 250

# Inventory opened by /zm openMainMenu and the main menu button
main-menu: "basic_inventory"
```

Vous pouvez aussi modifier ces options en jeu avec `/zm settings` (Paper 1.21.7+) ou depuis la console avec `/zm settings set`. Voir [config.yml](./configurations/config-yml) pour toutes les options et [Commandes et permissions](./configurations/commands-permissions#commandes-des-paramètres) pour les commandes des paramètres.

## Dépannage

### Le plugin ne se charge pas

Si zMenu n'apparaît pas dans `/plugins` :

1. Cherchez des erreurs dans la console au démarrage
2. Vérifiez que le serveur est en Paper 1.21.4 ou plus récent, avec la bonne version de Java
3. Retéléchargez le jar s'il est peut-être corrompu

### Erreurs de configuration

Si vous voyez des erreurs YAML :

1. Utilisez un validateur YAML comme [YAML Lint](http://www.yamllint.com/)
2. Vérifiez l'indentation (des espaces, pas de tabulations)
3. Mettez entre guillemets les valeurs avec des caractères spéciaux

Un fichier de menu avec une erreur est signalé et n'est pas chargé ; avec `/zm reload`, il garde sa version précédente.

Un menu qui utilise un type de bouton, d'action ou de condition que personne n'a enregistré (une faute de frappe, ou un plugin manquant) n'est pas chargé non plus. Une fois le serveur démarré, et après `/zm reload`, la console affiche une erreur avec les noms qu'il attend.

### Les placeholders ne fonctionnent pas

Si les placeholders de PlaceholderAPI ne fonctionnent pas :

1. Vérifiez que PlaceholderAPI est installé
2. Installez l'extension : `/papi ecloud download <expansion>`
3. Rechargez PlaceholderAPI : `/papi reload`

## Mettre à jour zMenu

1. Téléchargez la dernière version
2. Arrêtez le serveur
3. Remplacez l'ancien `zMenu.jar` par le nouveau
4. Démarrez le serveur

Les nouvelles options et les nouveaux messages sont ajoutés à `config.yml` et aux fichiers de `lang/` au démarrage ; vos valeurs sont conservées.

<CalloutContainer type="warning">

<CalloutTitle>Sauvegardez d'abord</CalloutTitle>

<CalloutDescription>
Sauvegardez toujours votre dossier `plugins/zMenu/` avant une mise à jour. En passant de 1.1.x à 1.2.0.0, les fichiers de commandes de `commands/` sont convertis au nouveau format et les originaux sont gardés à côté sous le nom `<name>.yml.old`. Voir [Commandes personnalisées](./configurations/custom-commands).
</CalloutDescription>

</CalloutContainer>

## Prochaines étapes

1. [Comprendre le système de configuration](./configurations/informations)
2. [Créer votre premier inventaire](./configurations/inventories/create-inventory)
3. [Utiliser les commandes et permissions](./configurations/commands-permissions)
