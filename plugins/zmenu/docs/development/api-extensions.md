---
title: Extending zMenu
description: Add, replace and wrap zMenu's types through its registries, registerAddon and auto-registration
---

# Extending zMenu

Everything a menu file can name (buttons, actions, requirements, item components, placeholders, dialog elements…) lives in a **registry**. An addon adds its own entries, and can also replace or wrap zMenu's. What an addon registers is owned by it: when the addon disables, its entries are removed and what it replaced comes back.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The `register…` methods of the managers (`ButtonManager#register`, `registerAction`, `registerPermissible`, `ComponentsManager#registerComponent`…) are removed: register in the matching registry. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Registering an addon

The recommended way is `MenuPlugin#registerAddon(Plugin, Consumer<RegistrationContext>)`, called from your plugin's `onLoad`:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.registry.Registries;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyAddon extends JavaPlugin {

    @Override
    public void onLoad() {
        MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
        zMenu.registerAddon(this, context -> {
            context.registry(Registries.BUTTON).register(new MyButtonLoader(this));
            context.registry(Registries.ACTION).register(new MyActionLoader());
            context.registerAutoClasses();
        });
    }
}
```

Your `plugin.yml` (or `paper-plugin.yml`) must depend on zMenu so it loads first.

**When the callback runs.** Called from `onLoad`, the callback waits until zMenu has registered its own types, and runs before zMenu reads its patterns, inventories, dialogs, Bedrock forms and commands: those files can use what your addon adds from their first load. Called later (from `onEnable`), it runs at once, and the registries you gave a provider or a validator to are reloaded. An exception thrown by the callback is logged and stops the rest of it.

| `RegistrationContext` method | What it does |
|---|---|
| `plugin()` | your plugin |
| `registries()` | every registry, to read (`RegistryAccess`) |
| `registry(type)` | an `OwnedRegistry` of an open registry, writing as your addon: `register(value, Key... aliases)`, `replace(value)`, `registerOrReplace(value)`, `compose(key, wrapper)`, `unregister(key)`, plus every read method of `KeyedRegistry`. Throws `IllegalArgumentException` for a registry that is not open |
| `createRegistry(type)` | creates a registry of your own, with owners, reload and cleanup like zMenu's |
| `reloadable(type, provider)` | adds a `ReloadableProvider` to a reloadable registry: it runs at each reload, with zMenu's |
| `validator(type, validator)` | adds a `ReloadValidator` that checks each new snapshot of a reloadable registry before it goes live |
| `registerAutoClasses()` | registers your `@Auto*` classes (see [Auto-registration](#auto-registration)) and returns the `AutoRegistration` |

When your addon disables, everything done through the context is undone: entries and aliases removed, replacements and wrappers rolled back, providers and validators removed and their registries reloaded without them.

## The registry system

The types are in `fr.maxlego08.menu.api.registry`.

### Registries

`Registries` holds the `RegistryType` of every registry of zMenu. Each key is `zmenu:<name>`.

| Constant | Entries | Kind |
|---|---|---|
| `SLOT_ANIMATION` | `SlotAnimationLoader`: the slot animation types | open |
| `INVENTORY` | `Menu`: the loaded menus | reloadable |
| `ANIMATION` | `Animation`: the slot animations | reloadable |
| `PERMISSIBLE` | `PermissibleLoader`: the requirement types (`permission`, `placeholder`…) | open |
| `ACTION` | `ActionLoader`: the action types (`message`, `console_command`…) | open |
| `BUTTON` | `ButtonLoader`: the button types (`next`, `inventory`…) | open |
| `RULE` | `RuleLoader`: the item rule types (`material`, `tag`, `and`…) | open |
| `ITEM_VERIFICATION` | `ItemStackSimilar`: the ways to compare two items (`full`, `material`, `lore`…) | open |
| `MATERIAL_LOADER` | `MaterialLoader`: items of other plugins, by material prefix (`itemsadder`, `hdb`, `base64`…) | open |
| `ITEM_COMPONENT` | `ItemComponentLoader`: the item components an item can set | open |
| `COMMAND_ARGUMENT_TYPE` | `CommandArgumentType`: the argument types of custom commands (`player`, `integer`…) | open |
| `MECHANIC` | `MechanicFactory`: the mechanics of custom items | open |
| `BUTTON_OPTION` | `ButtonOptionType`: options added to every button | open |
| `MENU_OPTION` | `MenuOption`: options read from every menu file (chest menus, dialogs, Bedrock forms) | open |
| `CLEAR_INVENTORY_MODE` | `ClearInventoryMode`: how `clear-inventory` empties the player inventory (`zmenu:default`…) | open |
| `MENU_TYPE` | `MenuType`: the kinds of chest-like menus (`zmenu:chest`, `zmenu:anvil`) | open |
| `GLYPH_PROVIDER` | `GlyphProvider`: the image sources of dialog canvases (`zmenu`, `minecraft`, `nexo`…) | open |
| `CANVAS_PACK_TARGET` | `CanvasPackTarget`: the ways to deliver the canvas resource pack | open |
| `CANVAS_ELEMENT` | `CanvasElementLoader`: the element types of dialog canvases (`image`, `text`…) | open |
| `CANVAS_SOURCE` | `CanvasSource`: entries plugins give to canvas lists | open |
| `DIALOG_ACTION` | `DialogActionLoader`: the actions of dialog buttons | open |
| `STORAGE_PROVIDER` | `StorageProvider`: the storage backends, by `storage-type` (`zmenu:sql`, `zmenu:memory`…) | open |
| `TITLE_ANIMATION` | `TitleAnimationLoader`: providers of animated inventory titles | open |
| `MATERIAL_TAG` | `MaterialTag`: the material tags the `tag` rule can check | open |
| `TEXT_TAG` | `TextTag`: MiniMessage tags added to zMenu's text engine | open |
| `PLACEHOLDER` | `ZMenuPlaceholder`: the `%zmenu_…%` placeholders | open |
| `PATTERN` | `Pattern`: the patterns menus can use | reloadable |
| `ACTION_PATTERN` | `ActionPattern`: the action patterns | reloadable |
| `DIALOG` | `DialogInventory`: the dialogs of zMenu's `dialogs` folder | reloadable |
| `BEDROCK_INVENTORY` | `BedrockInventory`: the forms of zMenu's `bedrock` folder | reloadable |
| `SETTINGS` | `Settings`: the settings plugins registered, by `<plugin>:<schema id>` | open |

### RegistryType

A `RegistryType<T>` is a record of a `Key`, the class of its entries and a `Kind`. Entries implement Adventure's `Keyed`.

| Kind | Behaviour | Created with |
|---|---|---|
| `OPEN` | accepts entries at any time; the entries of a plugin are removed when it disables | `RegistryType.createOpen(key, type)` |
| `RELOADABLE` | rebuilt from its providers on every reload, swapped at once | `RegistryType.createReloadable(key, type)` |
| `STATIC` | frozen once the server has finished loading (`ServerLoadEvent`); changes then throw `RegistrationException` | `RegistryType.createStatic(key, type)` |

None of zMenu's registries is static.

### Keys

Registry keys are Adventure `Key`s. `fr.maxlego08.menu.api.ZMenuKeys` builds them:

- `ZMenuKeys.key("message")` gives `zmenu:message`.
- `ZMenuKeys.parse(text)` reads a name as menu files do: lower case, spaces and `-` become `_`, no namespace means `zmenu`. `Play-Animation` is `zmenu:play_animation`; `myaddon:spiral` keeps its namespace.
- `ZMenuKeys.inventoryKey(reference)` reads a menu reference (`shop` or `myaddon:shop`), keeping `-`.

A loader's key comes from its names: `ActionLoader#key()` is `ZMenuKeys.parse` of its first name, `aliases()` its other names.

### KeyedRegistry

The read side, from `RegistryAccess#registry(type)`:

| Method | Returns |
|---|---|
| `get(Key)`, `getOrThrow(Key)` | the entry (an `Optional`, or the entry or `NoSuchElementException`) |
| `contains(Key)`, `containsValue(T)` | whether it exists |
| `owner(Key)` | the name of what registered it |
| `aliases()` | the aliases, from alias to entry key |
| `keys()`, `values()`, `stream()`, `size()` | the content; a registry is also `Iterable` |

`RegistryAccess` also has `find(Key registryKey)` and `types()`.

### WritableRegistry

The write side, from `RegistryManager#writable(type)`. Every method takes an owner: a `Plugin` or its name.

| Method | What it does |
|---|---|
| `register(owner, value)`, `register(owner, value, aliases)` | registers under the entry's key and its aliases; all names or none |
| `replace(owner, value)` | replaces the entry with the same key, keeps its aliases, returns the previous entry |
| `registerOrReplace(owner, value[, aliases])` | registers, or replaces when the key exists |
| `compose(owner, key, wrapper)` | replaces the entry with `wrapper.apply(current)`, for example a loader that logs then calls the one it wraps |
| `alias(owner, from, to)`, `isAliasOf(alias, key)` | adds or checks another name |
| `unregister(key)` | removes an entry and its aliases, or one alias |
| `unregisterAll(owner)` | removes everything an owner registered |

A replaced or wrapped entry is kept: when the owner of the replacement is removed, which happens when its plugin disables, the previous entry comes back with its own owner.

`OwnedRegistry` (from `RegistrationContext#registry`) has the same methods without the owner argument.

### RegistryManager

`RegistryManager` extends `RegistryAccess`. Get it with `MenuPlugin#getInventoryManager().getRegistries()`.

| Method | What it does |
|---|---|
| `registry(type)` | the read side |
| `writable(type)` | the write side |
| `create(type)` | creates an empty registry for your own extension point; throws `RegistrationException` if the key exists |
| `listen(type, RegistryListener)` | follows the changes of a registry (`onRegister`, `onReplace`, `onUnregister`, `onReload`); returns a `Runnable` that stops listening |
| `provider(type, owner, ReloadableProvider)` | adds a provider to a reloadable registry, run on the next reload |
| `validator(type, owner, ReloadValidator)` | adds a check run on each new snapshot before it goes live |
| `reload(type)`, `reloadAll()` | rebuilds reloadable registries and returns `ReloadReport`s; a snapshot with an error is rejected and the previous one stays live |

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.registry.Registries;
import fr.maxlego08.menu.api.registry.RegistryManager;

RegistryManager registries = menuPlugin.getInventoryManager().getRegistries();
registries.writable(Registries.BUTTON).register(this, loader, loader.aliases());
boolean hasHeadDatabase = registries.registry(Registries.MATERIAL_LOADER).contains(ZMenuKeys.key("hdb"));
```

### Replacing and wrapping zMenu's entries

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionLoader;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import fr.maxlego08.menu.api.registry.Registries;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;

zMenu.registerAddon(this, context -> context.registry(Registries.ACTION).compose(ZMenuKeys.key("message"), original -> new ActionLoader(original.getKeys()) {
    @Override
    public @Nullable Action load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        getLogger().info("message action at " + path + " in " + file.getName());
        return original.load(path, accessor, file);
    }
}));
```

The wrapper must keep the same key. When your addon disables, the original `message` action comes back.

### Your own registry

```java
import fr.maxlego08.menu.api.registry.RegistryType;
import net.kyori.adventure.key.Key;
import net.kyori.adventure.key.Keyed;
import org.jetbrains.annotations.NotNull;

public record Reward(@NotNull Key key, int coins) implements Keyed {

    public static final RegistryType<Reward> REGISTRY = RegistryType.createOpen(Key.key("myaddon", "reward"), Reward.class);
}
```

```java
zMenu.registerAddon(this, context -> {
    context.createRegistry(Reward.REGISTRY);
    context.registry(Reward.REGISTRY).register(new Reward(Key.key("myaddon", "daily"), 100));
});
```

Use a key in your own namespace. Other addons can then register their rewards in it.

### Reloadable registries

A reloadable registry is rebuilt from its providers. A provider gets a `ReloadContext`: `register(value)`, `previous()` (the live snapshot, to keep an entry whose file cannot be read), `onPublish(Runnable)`, and `error`/`warn` to report problems. An error rejects the whole snapshot.

```java
zMenu.registerAddon(this, context -> context.reloadable(Registries.PATTERN, reload -> reload.register(myPattern)));
```

### RegistrationException

`RegistrationException` (unchecked) is thrown when a value cannot be registered: the registry is frozen, the key is already taken, or the value has the wrong type. A name already taken is an error, never silently ignored.

## Auto-registration

An addon can use zMenu's `@Auto*` annotations (`fr.maxlego08.menu.api.annotation`). zMenu's annotation processor writes the index of your annotated classes into your jar at compile time; no classpath scanning happens at runtime.

```kotlin
dependencies {
    compileOnly("fr.maxlego08.menu:zmenu-api:1.2.0.0")
    annotationProcessor("fr.maxlego08.menu:zmenu-processor:1.2.0.0")
}
```

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionLoader;
import fr.maxlego08.menu.api.annotation.AutoActionLoader;
import fr.maxlego08.menu.api.annotation.RequiresPlugin;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;

@AutoActionLoader
@RequiresPlugin("Vault")
public class PayActionLoader extends ActionLoader {

    private final MyAddon plugin;

    public PayActionLoader(MyAddon plugin) {
        super("myaddon:pay");
        this.plugin = plugin;
    }

    @Override
    public @Nullable Action load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        return new PayAction(this.plugin, accessor.getDouble("amount"));
    }
}
```

`PayAction` is your `Action` (see [Actions](./api-actions)). Then call `context.registerAutoClasses()` in `registerAddon`, or `menuPlugin.registerAutoClasses(this)` from `onEnable`. Only your jar's index is read.

| Annotation | Registers in |
|---|---|
| `@AutoActionLoader` | `Registries.ACTION` |
| `@AutoButtonLoader` | `Registries.BUTTON` |
| `@AutoPermissibleLoader` | `Registries.PERMISSIBLE` |
| `@AutoRuleLoader` | `Registries.RULE` |
| `@AutoComponentLoader` | `Registries.ITEM_COMPONENT` |
| `@AutoMaterialLoader` | `Registries.MATERIAL_LOADER` |
| `@AutoItemStackSimilar` | `Registries.ITEM_VERIFICATION` |
| `@AutoSlotAnimationLoader` | `Registries.SLOT_ANIMATION` |
| `@AutoCommandArgumentType` | `Registries.COMMAND_ARGUMENT_TYPE` |
| `@AutoGlyphProvider` | `Registries.GLYPH_PROVIDER` |
| `@AutoCanvasPackTarget` | `Registries.CANVAS_PACK_TARGET` |
| `@AutoListener` | a Bukkit listener of your plugin |

A class is built with a constructor taking the `MenuPlugin`, your plugin's class, a `Plugin`, or nothing. These filters skip a class without a failure:

- `@RequiresPlugin("Name")`: only when that plugin is installed (`version`, `type` and `checkMode` refine it).
- `@SinceVersion("1.21.5")`, `@UntilVersion("…")`: only on these Minecraft versions.
- `@RequireSupport`: only when the server supports dialogs (`DIALOG`, the default) or Bedrock forms (`BEDROCK_INVENTORY`).

The entries are owned by your plugin and removed when it disables; listeners are registered for your plugin. `@AutoHook` and `@AutoFontImage` are not supported for addons.

`registerAutoClasses` returns an `AutoRegistration`: `registered()` (counts by annotation name), `total()`, `failures()` (one message per class that could not be built, whose name is taken, or whose annotation is not supported) and `isSuccessful()`. Nothing is thrown for a class.

```java
import fr.maxlego08.menu.api.registry.AutoRegistration;

AutoRegistration result = context.registerAutoClasses();
result.failures().forEach(failure -> getLogger().warning(failure));
```

## Extension points

| To add | Registry | Details |
|---|---|---|
| a button type | `BUTTON`, `BUTTON_OPTION` | [Buttons](./api-buttons), [Paginated buttons](./api-paginate-button) |
| an action | `ACTION` | [Actions](./api-actions) |
| a requirement | `PERMISSIBLE` | [Requirements](./api-requirements) |
| an item component, an item source, an item comparison | `ITEM_COMPONENT`, `MATERIAL_LOADER`, `ITEM_VERIFICATION` | [Menu items](./api-menu-item-stack) |
| a menu type or a menu option | `MENU_TYPE`, `MENU_OPTION`, `CLEAR_INVENTORY_MODE` | [Inventories](./api-inventory) |
| a placeholder or a MiniMessage tag | `PLACEHOLDER`, `TEXT_TAG` | [Text](./api-text) |
| a dialog action, a canvas element or source | `DIALOG_ACTION`, `CANVAS_ELEMENT`, `CANVAS_SOURCE`, `GLYPH_PROVIDER` | [Dialogs](./api-dialogs) |
| a command argument type | `COMMAND_ARGUMENT_TYPE` | [Commands](./api-commands) |
| your own settings | `SETTINGS` | [Settings](./api-settings) |
| a storage backend | `STORAGE_PROVIDER` | `api.storage.spi.StorageProvider` |
| reacting to zMenu | Bukkit events | [Events](./api-events) |
| the services zMenu exposes | `ServicesManager` | [Services](./api-services) |
