---
title: API Introduction
description: Add the zMenu API to your plugin, get zMenu and register your addon
---

# API Introduction

The zMenu API lets your plugin open menus, read them, and add its own buttons, actions, requirements, placeholders, commands and settings. This page sets up your project and shows where everything is.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`InventoryManager` is now `MenuService`, `ButtonManager` is `ButtonService`, `DataManager` is replaced by `VariableService`, and addons register through registries. Coming from 1.1.x? Read [Migrating to 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Requirements

| | |
|---|---|
| Server | Paper 1.21.4 or newer, or Folia |
| Java | 21 (25 for Paper 26.1 and newer) |
| API artifact | `fr.maxlego08.menu:zmenu-api:1.2.0.0` |

zMenu runs on Paper only. You can use Paper and Adventure types everywhere in your addon.

## Javadoc

The full Javadoc is at [repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).

## Add the dependency

zMenu is on the server at runtime: declare the API as `compileOnly` (Gradle) or `provided` (Maven), and never shade it.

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

### Optional: the annotation processor

zMenu registers its own classes with `@Auto*` annotations (`@AutoActionLoader`, `@AutoButtonLoader`, `@AutoListener`…). Your addon can do the same: add zMenu's annotation processor, which writes an index of your annotated classes into your jar.

```kotlin
dependencies {
    compileOnly("fr.maxlego08.menu:zmenu-api:1.2.0.0")
    annotationProcessor("fr.maxlego08.menu:zmenu-processor:1.2.0.0")
}
```

With Maven, add the same artifact to the `annotationProcessorPaths` of `maven-compiler-plugin`. Then call `registerAutoClasses()` when you register your addon (see below and [Extending zMenu](./api-extensions)).

## Declare zMenu as a dependency

zMenu must load before your plugin.

With `plugin.yml`:

```yaml
depend: [zMenu]
```

With `paper-plugin.yml`:

```yaml
dependencies:
  server:
    zMenu:
      load: BEFORE
      required: true
      join-classpath: true
```

Use `softdepend: [zMenu]` (or `required: false`) if your plugin also works without zMenu. Then check that zMenu is there before you touch any zMenu class, and keep the code that uses the API in classes that are only loaded when it is.

## Get the `MenuPlugin`

`MenuPlugin` is the entry point of the API. The zMenu plugin instance implements it:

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

Most services are also registered as Bukkit services, so you can get one without the plugin instance (see [Services](./api-services#bukkit-services)):

```java
MenuService menuService = getServer().getServicesManager().load(MenuService.class);
```

## Main entry points

Everything below is a getter of `MenuPlugin`. Each service is described on [Services](./api-services).

| Getter | Returns | What for |
|---|---|---|
| `getInventoryManager()` | `MenuService` | Load, find and open menus; sessions; registries (`getRegistries()`); placeholders (`getPlaceholderService()`) |
| `getButtonManager()` | `ButtonService` | Button, action and requirement loaders; read actions and requirements from a file |
| `getCommandManager()` | `CommandManager` | zMenu commands: register from code, load command files |
| `getPatternManager()` | `PatternManager` | Patterns and action patterns |
| `getDialogManager()` | `DialogService` | Paper dialogs (null when the server cannot show dialogs) |
| `getCanvasManager()` | `CanvasManager` | Dialog canvases (null when the server cannot show dialogs) |
| `getBedrockManager()` | `BedrockService` | Bedrock forms (null without Floodgate) |
| `getSettingsService()` | `SettingsService` | Register your own settings, read zMenu's |
| `getVariableService()` | `VariableService` | Player, server and global variables (experimental) |
| `getStorageManager()` | `StorageManager` | zMenu's database |
| `getClearedInventoryService()` | `ClearedInventoryService` | The player inventory emptied by `clear-inventory` menus |
| `getItemStackService()` | `ItemStackService` | Read, build, serialize and compare menu items |
| `getItemManager()` | `CustomItemService` | Custom items |
| `getClickItemService()` | `ClickItemService` | The items that open a menu |
| `getComponentsManager()` | `ItemComponentService` | Item component loaders |
| `getSoundService()` | `SoundService` | Create and read sounds |
| `getScheduler()` | `MenuScheduler` | Run tasks on Paper and Folia |
| `getMetaUpdater()` | `MetaUpdater` | Render text to components, update item names and lore |
| `getToastHelper()` | `ToastHelper` | Send toasts |
| `getTitleAnimationManager()` | `TitleAnimationService` | Title animations |
| `getClientVersionManager()` | `ClientVersionManager` | The Minecraft version of a player's client |
| `getDupeManager()` | `DupeManager` | Mark and detect menu items |
| `getEnchantments()` | `Enchantments` | Enchantments by name |
| `getPacketManager()` | `Optional<PacketManager>` | Packet features, when available |
| `getFontImage()` | `FontImage` | Font image replacements |
| `getAttributApplier()` | `AttributApplier` | Apply attribute modifiers to items |

`MenuPlugin` also has a few helpers: `parse(player, text)` replaces PlaceholderAPI placeholders, `getGlobalPlaceholders()` returns the global placeholders (read-only), `readYamlFile(path)` reads a YAML file through zMenu's cache, `isFeatureEnabled(feature)` and `isFolia()` describe the server, and `getProvider(Class)` returns a Bukkit service.

## Register your addon

Call `registerAddon` from your `onLoad`. The callback runs once zMenu has registered its own types and before it reads its menus, patterns, dialogs and commands, so those files can use what you add from their first load. Everything you register through the context belongs to your plugin and is removed when it disables.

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

Called later (from `onEnable`), the callback runs at once. Registries, the context and auto-registration are explained on [Extending zMenu](./api-extensions).

## API packages

The API is grouped by feature. Every package is under `fr.maxlego08.menu.api`.

| Package | Content |
|---|---|
| (root) | `MenuPlugin`, `ZMenuKeys` (keys of menus and registry entries) |
| `menu` | `Menu`, `MenuService`, `MenuListener`, `MenuOption`; sub-packages `type` (`ContainerMenu`, `MenuType`), `view` (`MenuView`), `open` (`MenuOpenRequest`, `OpenResult`), `session`, `context` (`MenuContext`), `option`, `pattern`, `pagination`, `saved` |
| `button` | `Button`, `ButtonLoader`, `ButtonService`; built-in buttons in `button.type` |
| `item` | `MenuItem`, `MenuItemBuilder`, `ItemStackService`; `component`, `custom`, `meta`, `attribute`, `dupe`, `enchantment` |
| `action` | `Action`, `ActionLoader` |
| `requirement` | `Requirement`, `Permissible`, `PermissibleLoader`; built-in permissibles in `requirement.type` |
| `rule` | Item rules and `MaterialTag` |
| `text` | `TextService`, `Placeholders`, `MetaUpdater`; `placeholder` (`ZMenuPlaceholder`, `PlaceholderService`), `toast`, `font` |
| `dialog` | `DialogService`, dialog inventories, buttons and canvases |
| `bedrock` | `BedrockService` and Bedrock forms |
| `command` | `CommandManager`, `RegisteredCommand`; `node` (`CommandNodeDefinition`), `argument` (`CommandArgumentType`) |
| `registry` | `Registries`, `RegistryManager`, `RegistrationContext`, `OwnedRegistry` |
| `annotation` | `@Auto*` annotations, `@RequiresPlugin`, `@SinceVersion`, `@UntilVersion` |
| `settings` | `Setting`, `SettingsSchema`, `Settings`, `SettingsService` |
| `configuration` | zMenu's own settings (`ZMenuSettings`), `Feature` |
| `config` | `Loader`; `LoadContext` in `config.load` |
| `event` | Bukkit events: `MenuOpenEvent`, `MenuOpenedEvent`, `MenuCloseEvent`, `ButtonLoadEvent`… |
| `scheduler` | `MenuScheduler`, `MenuTask` |
| `variable` | `VariableService`, `VariableRef`, `Variable` |
| `storage` | `StorageManager` |
| `animation` | Slot animations (`animation.slot`) and title animations (`animation.title`) |
| `sound` | `SoundService`, `SoundOption` |
| `resolvable` | Values read as a constant or a placeholder expression |
| `version` | `ClientVersionManager`, `MinecraftVersion` |
| `packet` | `PacketManager` |
| `exception` | `InventoryException` and the other exceptions |

## Where next

- [Migrating to 1.2.0.0](./api-migration): update an addon written for 1.1.x
- [Services](./api-services): every service and what it is for
- [Extending zMenu](./api-extensions): registries, `registerAddon`, `@Auto*` classes
- [Inventories](./api-inventory): load, find and open menus
- [Custom buttons](./api-buttons)
- [Paginated buttons](./api-paginate-button)
- [Menu items](./api-menu-item-stack)
- [Custom actions](./api-actions)
- [Custom requirements](./api-requirements)
- [Player data and variables](./api-player-data)
- [Settings](./api-settings)
- [Text and placeholders](./api-text)
- [Dialogs](./api-dialogs)
- [Commands](./api-commands)
- [Events](./api-events)

## Support

- **Discord**: [https://discord.groupez.dev](https://discord.groupez.dev)
- **GitHub Issues**: [https://github.com/Maxlego08/zMenu/issues](https://github.com/Maxlego08/zMenu/issues)
