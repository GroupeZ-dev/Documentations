---
title: Introduction à l'API
description: Ajoutez l'API zMenu à votre plugin, récupérez zMenu et enregistrez votre addon
---

# Introduction à l'API

L'API de zMenu permet à votre plugin d'ouvrir des menus, de les lire et d'ajouter ses propres boutons, actions, conditions, placeholders, commandes et paramètres. Cette page configure votre projet et vous montre où trouver chaque chose.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`InventoryManager` est devenu `MenuService`, `ButtonManager` est devenu `ButtonService`, `DataManager` est remplacé par `VariableService`, et les addons s'enregistrent via les registres. Vous venez de la 1.1.x ? Lisez [Migrer vers la 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Prérequis

| | |
|---|---|
| Serveur | Paper 1.21.4 ou plus récent, ou Folia |
| Java | 21 (25 pour Paper 26.1 et plus récent) |
| Artefact de l'API | `fr.maxlego08.menu:zmenu-api:1.2.0.0` |

zMenu fonctionne uniquement sur Paper. Vous pouvez utiliser les types de Paper et d'Adventure partout dans votre addon.

## Javadoc

La Javadoc complète est disponible sur [repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).

## Ajouter la dépendance

zMenu est présent sur le serveur à l'exécution : déclarez l'API en `compileOnly` (Gradle) ou `provided` (Maven), et ne l'incluez jamais dans votre jar.

### Gradle (Kotlin DSL)

```kotlin
repositories {
    maven("https://repo.groupez.dev/releases")
}

dependencies {
    compileOnly("fr.maxlego08.menu:zmenu-api:1.2.0.0")
}
```

### Gradle (Groovy)

```groovy
repositories {
    maven { url 'https://repo.groupez.dev/releases' }
}

dependencies {
    compileOnly 'fr.maxlego08.menu:zmenu-api:1.2.0.0'
}
```

### Maven

```xml
<repositories>
    <repository>
        <id>groupez</id>
        <url>https://repo.groupez.dev/releases</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>fr.maxlego08.menu</groupId>
        <artifactId>zmenu-api</artifactId>
        <version>1.2.0.0</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

### Optionnel : le processeur d'annotations

zMenu enregistre ses propres classes avec les annotations `@Auto*` (`@AutoActionLoader`, `@AutoButtonLoader`, `@AutoListener`…). Votre addon peut faire de même : ajoutez le processeur d'annotations de zMenu, qui écrit dans votre jar un index de vos classes annotées.

```kotlin
dependencies {
    compileOnly("fr.maxlego08.menu:zmenu-api:1.2.0.0")
    annotationProcessor("fr.maxlego08.menu:zmenu-processor:1.2.0.0")
}
```

Avec Maven, ajoutez le même artefact aux `annotationProcessorPaths` du `maven-compiler-plugin`. Appelez ensuite `registerAutoClasses()` lorsque vous enregistrez votre addon (voir plus bas et [Étendre zMenu](./api-extensions)).

## Déclarer zMenu comme dépendance

zMenu doit être chargé avant votre plugin.

Avec `plugin.yml` :

```yaml
depend: [zMenu]
```

Avec `paper-plugin.yml` :

```yaml
dependencies:
  server:
    zMenu:
      load: BEFORE
      required: true
      join-classpath: true
```

Utilisez `softdepend: [zMenu]` (ou `required: false`) si votre plugin fonctionne aussi sans zMenu. Vérifiez alors que zMenu est présent avant d'utiliser la moindre classe de zMenu, et placez le code qui utilise l'API dans des classes chargées uniquement dans ce cas.

## Récupérer le `MenuPlugin`

`MenuPlugin` est le point d'entrée de l'API. L'instance du plugin zMenu l'implémente :

```java
import fr.maxlego08.menu.api.MenuPlugin;
import org.bukkit.plugin.Plugin;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyAddon extends JavaPlugin {

    private MenuPlugin menuPlugin;

    @Override
    public void onEnable() {
        Plugin plugin = getServer().getPluginManager().getPlugin("zMenu");
        if (!(plugin instanceof MenuPlugin zMenu)) {
            getLogger().severe("zMenu is required.");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        this.menuPlugin = zMenu;
    }
}
```

La plupart des services sont aussi enregistrés comme services Bukkit : vous pouvez donc en récupérer un sans l'instance du plugin (voir [Services](./api-services#services-bukkit)) :

```java
MenuService menuService = getServer().getServicesManager().load(MenuService.class);
```

## Principaux points d'entrée

Tout ce qui suit est un getter de `MenuPlugin`. Chaque service est décrit sur la page [Services](./api-services).

| Getter | Retourne | Utilité |
|---|---|---|
| `getInventoryManager()` | `MenuService` | Charger, trouver et ouvrir des menus ; sessions ; registres (`getRegistries()`) ; placeholders (`getPlaceholderService()`) |
| `getButtonManager()` | `ButtonService` | Loaders de boutons, d'actions et de conditions ; lire des actions et des conditions depuis un fichier |
| `getCommandManager()` | `CommandManager` | Commandes zMenu : enregistrer depuis le code, charger des fichiers de commandes |
| `getPatternManager()` | `PatternManager` | Patterns et patterns d'actions |
| `getDialogManager()` | `DialogService` | Dialogues Paper (null si le serveur ne peut pas afficher de dialogues) |
| `getCanvasManager()` | `CanvasManager` | Canvas de dialogues (null si le serveur ne peut pas afficher de dialogues) |
| `getBedrockManager()` | `BedrockService` | Formulaires Bedrock (null sans Floodgate) |
| `getSettingsService()` | `SettingsService` | Enregistrer vos propres paramètres, lire ceux de zMenu |
| `getVariableService()` | `VariableService` | Variables de joueur, de serveur et globales (expérimental) |
| `getStorageManager()` | `StorageManager` | La base de données de zMenu |
| `getClearedInventoryService()` | `ClearedInventoryService` | L'inventaire du joueur vidé par les menus `clear-inventory` |
| `getItemStackService()` | `ItemStackService` | Lire, construire, sérialiser et comparer des items de menu |
| `getItemManager()` | `CustomItemService` | Items personnalisés |
| `getClickItemService()` | `ClickItemService` | Les items qui ouvrent un menu |
| `getComponentsManager()` | `ItemComponentService` | Loaders de composants d'items |
| `getSoundService()` | `SoundService` | Créer et lire des sons |
| `getScheduler()` | `MenuScheduler` | Lancer des tâches sur Paper et Folia |
| `getMetaUpdater()` | `MetaUpdater` | Transformer du texte en composants, modifier le nom et la lore des items |
| `getToastHelper()` | `ToastHelper` | Envoyer des toasts |
| `getTitleAnimationManager()` | `TitleAnimationService` | Animations de titre |
| `getClientVersionManager()` | `ClientVersionManager` | La version Minecraft du client d'un joueur |
| `getDupeManager()` | `DupeManager` | Marquer et détecter les items de menu |
| `getEnchantments()` | `Enchantments` | Enchantements par nom |
| `getPacketManager()` | `Optional<PacketManager>` | Fonctions basées sur les paquets, si disponibles |
| `getFontImage()` | `FontImage` | Remplacements d'images de police |
| `getAttributApplier()` | `AttributApplier` | Appliquer des modificateurs d'attributs aux items |

`MenuPlugin` propose aussi quelques utilitaires : `parse(player, text)` remplace les placeholders de PlaceholderAPI, `getGlobalPlaceholders()` retourne les placeholders globaux (en lecture seule), `readYamlFile(path)` lit un fichier YAML via le cache de zMenu, `isFeatureEnabled(feature)` et `isFolia()` décrivent le serveur, et `getProvider(Class)` retourne un service Bukkit.

## Enregistrer votre addon

Appelez `registerAddon` depuis votre `onLoad`. Le callback s'exécute une fois que zMenu a enregistré ses propres types et avant qu'il lise ses menus, patterns, dialogues et commandes : ces fichiers peuvent donc utiliser ce que vous ajoutez dès leur premier chargement. Tout ce que vous enregistrez via le contexte appartient à votre plugin et est retiré quand il se désactive.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.registry.Registries;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyAddon extends JavaPlugin {

    @Override
    public void onLoad() {
        MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
        zMenu.registerAddon(this, context -> {
            context.registry(Registries.ACTION).register(new MyActionLoader());
            context.registry(Registries.BUTTON).register(new MyButtonLoader(this));
            context.registerAutoClasses();
        });
    }
}
```

Appelé plus tard (depuis `onEnable`), le callback s'exécute immédiatement. Les registres, le contexte et l'enregistrement automatique sont expliqués sur [Étendre zMenu](./api-extensions).

## Packages de l'API

L'API est organisée par fonctionnalité. Tous les packages se trouvent sous `fr.maxlego08.menu.api`.

| Package | Contenu |
|---|---|
| (racine) | `MenuPlugin`, `ZMenuKeys` (clés des menus et des entrées de registre) |
| `menu` | `Menu`, `MenuService`, `MenuListener`, `MenuOption` ; sous-packages `type` (`ContainerMenu`, `MenuType`), `view` (`MenuView`), `open` (`MenuOpenRequest`, `OpenResult`), `session`, `context` (`MenuContext`), `option`, `pattern`, `pagination`, `saved` |
| `button` | `Button`, `ButtonLoader`, `ButtonService` ; boutons intégrés dans `button.type` |
| `item` | `MenuItem`, `MenuItemBuilder`, `ItemStackService` ; `component`, `custom`, `meta`, `attribute`, `dupe`, `enchantment` |
| `action` | `Action`, `ActionLoader` |
| `requirement` | `Requirement`, `Permissible`, `PermissibleLoader` ; permissibles intégrés dans `requirement.type` |
| `rule` | Règles d'items et `MaterialTag` |
| `text` | `TextService`, `Placeholders`, `MetaUpdater` ; `placeholder` (`ZMenuPlaceholder`, `PlaceholderService`), `toast`, `font` |
| `dialog` | `DialogService`, inventaires, boutons et canvas de dialogues |
| `bedrock` | `BedrockService` et formulaires Bedrock |
| `command` | `CommandManager`, `RegisteredCommand` ; `node` (`CommandNodeDefinition`), `argument` (`CommandArgumentType`) |
| `registry` | `Registries`, `RegistryManager`, `RegistrationContext`, `OwnedRegistry` |
| `annotation` | Annotations `@Auto*`, `@RequiresPlugin`, `@SinceVersion`, `@UntilVersion` |
| `settings` | `Setting`, `SettingsSchema`, `Settings`, `SettingsService` |
| `configuration` | Les paramètres de zMenu (`ZMenuSettings`), `Feature` |
| `config` | `Loader` ; `LoadContext` dans `config.load` |
| `event` | Événements Bukkit : `MenuOpenEvent`, `MenuOpenedEvent`, `MenuCloseEvent`, `ButtonLoadEvent`… |
| `scheduler` | `MenuScheduler`, `MenuTask` |
| `variable` | `VariableService`, `VariableRef`, `Variable` |
| `storage` | `StorageManager` |
| `animation` | Animations de slots (`animation.slot`) et de titre (`animation.title`) |
| `sound` | `SoundService`, `SoundOption` |
| `resolvable` | Valeurs lues comme une constante ou une expression de placeholders |
| `version` | `ClientVersionManager`, `MinecraftVersion` |
| `packet` | `PacketManager` |
| `exception` | `InventoryException` et les autres exceptions |

## Pour aller plus loin

- [Migrer vers la 1.2.0.0](./api-migration) : mettre à jour un addon écrit pour la 1.1.x
- [Services](./api-services) : chaque service et son utilité
- [Étendre zMenu](./api-extensions) : registres, `registerAddon`, classes `@Auto*`
- [Inventaires](./api-inventory) : charger, trouver et ouvrir des menus
- [Boutons personnalisés](./api-buttons)
- [Boutons paginés](./api-paginate-button)
- [Items de menu](./api-menu-item-stack)
- [Actions personnalisées](./api-actions)
- [Conditions personnalisées](./api-requirements)
- [Données des joueurs et variables](./api-player-data)
- [Paramètres](./api-settings)
- [Texte et placeholders](./api-text)
- [Dialogues](./api-dialogs)
- [Commandes](./api-commands)
- [Événements](./api-events)

## Support

- **Discord** : [https://discord.groupez.dev](https://discord.groupez.dev)
- **GitHub Issues** : [https://github.com/Maxlego08/zMenu/issues](https://github.com/Maxlego08/zMenu/issues)
