---
title: Migrating to 1.2.0.0
description: Update an addon written for the zMenu API 1.1.x to 1.2.0.0
---

# Migrating to 1.2.0.0

zMenu 1.2.0.0 is a major version. It removes everything deprecated in 1.1.x and reorganises the API around what zMenu is now: a Paper-only plugin. This page lists the changes that break an addon, with a short before/after for each, and links to the page that documents the new API.

Server owners: menus, dialogs and other YAML files keep working. Command files of the old format are converted when zMenu loads them.

## Requirements

| | 1.1.x | 1.2.0.0 |
|---|---|---|
| Server | Paper 1.20.6+ / Folia | Paper 1.21.4+ / Folia |
| Java | 21 (25 for Paper 26.1+) | 21 (25 for Paper 26.1+), unchanged |
| API artifact | `fr.maxlego08.menu:zmenu-api:1.1.x` | `fr.maxlego08.menu:zmenu-api:1.2.0.0` |

The API jar no longer bundles the libraries zMenu uses internally: FoliaLib, XSeries, Currencies, Sarah, paper-dispatch, exp4j and faststats. If your addon used them through zMenu, depend on them yourself. MiniMessageFlow is still bundled and relocated: import its types (`Template`, `TextTemplate`…) from `fr.maxlego08.menu.hooks.minimessageflow`.

## Migrate automatically with OpenRewrite

Most of the work is renamed types and moved packages. zMenu ships an [OpenRewrite](https://docs.openrewrite.org) recipe that rewrites them for you: `rewrite.yml` at the root of the [zMenu repository](https://github.com/Maxlego08/zMenu), recipe `fr.maxlego08.menu.migrate.ZMenu1_2`.

<CalloutContainer type="warning">

<CalloutTitle>Run it while still on 1.1.x</CalloutTitle>

<CalloutDescription>
The recipe needs your project to compile. Run it while your build still depends on `zmenu-api` 1.1.x, then switch the dependency to 1.2.0.0 and fix what is left by hand with the sections below.
</CalloutDescription>

</CalloutContainer>

Copy `rewrite.yml` next to your build file, then with Gradle:

```kotlin
plugins {
    id("org.openrewrite.rewrite") version "7.36.0"
}

rewrite {
    activeRecipe("fr.maxlego08.menu.migrate.ZMenu1_2")
    configFile = file("rewrite.yml")
}
```

```bash
./gradlew rewriteRun
```

With Maven:

```bash
mvn org.openrewrite.maven:rewrite-maven-plugin:run "-Drewrite.activeRecipes=fr.maxlego08.menu.migrate.ZMenu1_2" "-Drewrite.configLocation=rewrite.yml"
```

The recipe changes types and imports only. Method names stay as they are: `getInventoryManager()` still exists and now returns a `MenuService`.

## Main renames

The API is grouped by feature instead of by kind (`utils`, `enums`, `loader`…). All names are relative to `fr.maxlego08.menu.api`.

| 1.1.x | 1.2.0.0 |
|---|---|
| `Inventory` | `menu.Menu` |
| `InventoryManager` | `menu.MenuService` |
| `InventoryListener` | `menu.MenuListener` |
| `InventoryOption` | `menu.MenuOption` |
| `ButtonManager` | `button.ButtonService` |
| `MenuItemStack` | `item.MenuItem` |
| `ItemManager` | `item.custom.CustomItemService` |
| `ComponentsManager` | `item.component.ItemComponentService` |
| `DialogManager` | `dialog.DialogService` |
| `BedrockManager` | `bedrock.BedrockService` |
| `TitleAnimationManager` | `animation.title.TitleAnimationService` |
| `loader.ButtonLoader`, `loader.ActionLoader`, `loader.PermissibleLoader`, `loader.MaterialLoader` | `button.ButtonLoader`, `action.ActionLoader`, `requirement.PermissibleLoader`, `item.MaterialLoader` |
| `requirement.Action` | `action.Action` |
| `inventory.ContainerInventory`, `ChestInventory`, `AnvilInventory` | `menu.type.ContainerMenu`, `ChestMenu`, `AnvilMenu` |
| `engine.InventoryEngine`, `engine.BaseInventory` | `menu.view.MenuView` |
| `engine.ItemButton` | `menu.view.PlacedItem` |
| `utils.Placeholders`, `utils.MetaUpdater` | `text.Placeholders`, `text.MetaUpdater` |
| `utils.Loader` | `config.Loader` |
| `utils.ClearInvType` | `menu.option.ClearInventoryMode` |
| `event.events.*` | `event.*` |
| `exceptions.*`, `annotations.*` | `exception.*`, `annotation.*` |
| `players.DataManager` | `variable.VariableService` |
| FoliaLib `PlatformScheduler`, `WrappedTask` | `scheduler.MenuScheduler`, `scheduler.MenuTask` |

The full list of moves is in `MIGRATION.md` of the zMenu repository.

## Removed methods of `MenuService`

Menus are named by an Adventure `Key` (`plugin:file`). The overloads taking a name or a plugin are removed.

```java
// 1.1.x
inventoryManager.openInventory(player, plugin, "shop");

// 1.2.0.0
menuService.findInventory("myplugin:shop").ifPresent(menu -> menuService.open(player, menu));
```

| Removed | Use instead |
|---|---|
| `getInventory(String)`, `getInventory(Plugin, String)` | `getInventory(Key)`, or `findInventory(String)` for a name written by a user |
| `getInventoryNames()` | `getInventoryKeys()` |
| `openInventory(...)` | `open(...)`, see [Opening menus](#opening-menus-menuopenrequest-and-menusession) |
| `registerMaterialLoader`, `registerOption`, `registerInventoryOption`… | the registries, see [Registries](#registries) |
| `loadItemStack(...)`, `serializeItemStack`, `deserializeItemStack` | `ItemStackService#load`, `#serialize`, `#deserialize` |
| `getScheduler()`, `getMeta()`, `getEnchantments()`, `getFontImage()` | the getters of `MenuPlugin` (`getMetaUpdater()`…) |

`MenuPlugin#isPaper()`, `isPaperOrFolia()` and `isSpigot()` are removed: zMenu only runs on Paper (`isFolia()` stays).

## Registries

The `register` methods of the managers are removed. Addons register in registries, from `onLoad` through `registerAddon`. What you register belongs to your plugin and is removed when it disables. A name already taken now throws `RegistrationException`.

```java
// 1.1.x
plugin.getButtonManager().register(new MyButtonLoader(this));
plugin.getButtonManager().registerAction(new MyActionLoader());

// 1.2.0.0, in onLoad
zMenu.registerAddon(this, context -> {
    context.registry(Registries.BUTTON).register(new MyButtonLoader(this));
    context.registry(Registries.ACTION).register(new MyActionLoader());
});
```

| 1.1.x | Registry |
|---|---|
| `ButtonManager#register` | `Registries.BUTTON` |
| `ButtonManager#registerAction` | `Registries.ACTION` |
| `ButtonManager#registerPermissible` | `Registries.PERMISSIBLE` |
| `ButtonManager#registerRuleLoader` | `Registries.RULE` |
| `ComponentsManager#registerComponent` | `Registries.ITEM_COMPONENT` |
| `ItemManager#registerMechanicFactory` | `Registries.MECHANIC` |
| `InventoryManager#registerMaterialLoader` | `Registries.MATERIAL_LOADER` |
| `InventoryManager#registerOption` | `Registries.BUTTON_OPTION` |
| `InventoryManager#registerInventoryOption` | `Registries.MENU_OPTION` |
| `TitleAnimationService#registerLoader` | `Registries.TITLE_ANIMATION` |
| `LocalPlaceholder`, `AutoPlaceholder` | `Registries.PLACEHOLDER` |

`MenuService#getRegistries()` gives the same registries to code that runs later. Your `@Auto*` classes can be registered too, with the `zmenu-processor` annotation processor and `registerAutoClasses()`. See [Extending zMenu](./api-extensions).

## Loaders take a `LoadContext`

`Loader<T>#load(YamlConfiguration, String, Object...)` is now `load(LoadContext)`. The context (`config.load`) gives what the `Object...` arguments carried by position: the file, the configuration, the path, the owner plugin, the registries, the menu being loaded and a `LoadReporter`.

```java
// 1.1.x
public TitleAnimation load(YamlConfiguration configuration, String path, Object... objects) {
    File file = (File) objects[0];
}

// 1.2.0.0
public TitleAnimation load(LoadContext context) {
    YamlConfiguration configuration = context.configuration();
    String path = context.path();
    File file = context.file();
}
```

`ButtonLoader` keeps `load(YamlConfiguration, String, DefaultButtonValue)`; zMenu calls `load(LoadContext)`, which calls it. A button type that changes the defaults (slot, page, permanent…) overrides `buttonDefaults(ButtonDefaults)` instead of changing the `DefaultButtonValue`. See [Custom buttons](./api-buttons).

## Actions and requirements run in a `MenuContext`

Actions, permissibles and requirements take one `MenuContext` (`menu.context`) instead of `(Player, Button, InventoryEngine, Placeholders)`. The context holds the player, zMenu, the placeholders, the menu, the button, the trigger (`MenuTrigger`), and the open view when there is one. Outside a chest menu (dialogs, Bedrock forms, commands, items) there is no view.

```java
// 1.1.x
@Override
protected void execute(Player player, Button button, InventoryEngine inventory, Placeholders placeholders) {
    player.sendMessage(placeholders.parse("%name%"));
    inventory.cancel(button.getSlot());
}

// 1.2.0.0
@Override
protected void execute(MenuContext context) {
    context.player().sendMessage(context.placeholders().parse("%name%"));
    context.view().ifPresent(view -> view.cancel(context.button().getSlot()));
}
```

`Permissible#hasPermission(MenuContext)`, `Requirement#execute(MenuContext)` and `Menu#getName(MenuContext)` change the same way. Build a context with `MenuContext.builder(player, plugin)` or `MenuService#context(player, menu, placeholders, trigger)`. See [Custom actions](./api-actions) and [Custom requirements](./api-requirements).

## Opening menus: `MenuOpenRequest` and `MenuSession`

Menus are opened with `MenuService#open`, which returns an `OpenResult`. Each player has a `MenuSession` (`menu.session`) holding the menu they see, its page and their history. You no longer copy lists of previous menus.

```java
// 1.1.x
List<Inventory> old = inventoryEngine.getOldInventories();
old.add(inventoryEngine.getMenuInventory());
inventoryManager.openInventory(player, target, 1, old);

// 1.2.0.0
menuService.openFromCurrent(player, target, 1);
```

| 1.1.x | 1.2.0.0 |
|---|---|
| `openInventory(Player, Inventory, int, List)` | `open(MenuOpenRequest.builder(player, menu).page(2).history(...).build())` |
| `openInventoryWithOldInventories` | `openFromCurrent(Player, Menu, int)` |
| going back by hand | `back(Player)`; `home(Player)` for the first menu |
| `updateInventory(Player)` | `reopen(Player)` |
| `getCurrentPlayerInventory(Player)` | `session(player).currentMenu()` (an `Optional`) |
| `getPage`, `getMaxPage` | `session(player).page()`, `maxPage()` |

A request can carry `OpenData` for this opening only (`MenuOpenRequest.Builder#data(key, value)`), shown as `%open_<key>%` in the menu. See [Inventories](./api-inventory).

## Immutable menus: `ContainerMenu`, `MenuType`, `MenuOption`

Chest-like menus (`ContainerMenu`) are immutable. The setters are gone: build a menu with `MenuService#newContainerMenu`, change it with `toBuilder()`, which gives a copy. Getters that only chest menus have (`getButtons()`, `size()`, `getPatterns()`…) moved from `Menu` to `ContainerMenu`.

```java
// 1.1.x
int size = inventory.size();

// 1.2.0.0
if (menu instanceof ContainerMenu container) {
    int size = container.size();
}
```

Custom menu classes are replaced by a `MenuType` registered in `Registries.MENU_TYPE`, chosen in a menu file with `menu-type: <key>`. `loadInventory(Plugin, String, Class)` is removed.

```java
public final class ShopType implements MenuType {

    public static final MenuAttribute<Double> DISCOUNT = MenuAttribute.of(Key.key("myaddon", "discount"), Double.class);

    @Override
    public @NotNull Key key() {
        return Key.key("myaddon", "shop");
    }

    @Override
    public @NotNull InventoryType inventoryType() {
        return InventoryType.CHEST;
    }

    @Override
    public void load(@NotNull LoadContext context, @NotNull ContainerMenu.Builder builder) {
        builder.attribute(DISCOUNT, context.configuration().getDouble("discount"));
    }
}
```

A `MenuOption` is now `Keyed` and registered as an instance in `Registries.MENU_OPTION`. It reads a `LoadContext` into a `MenuOptionTarget` (the `ContainerMenu.Builder` for a chest menu) instead of calling setters on the menu. Extra data goes into a `MenuAttribute`, read back with `Menu#attribute(attribute)`. See [Inventories](./api-inventory).

## The open menu: `MenuView`

`InventoryEngine` and `BaseInventory` are merged into `MenuView` (`menu.view`). Every method that took an `InventoryEngine` (`Button#checkPermission`, `Button#onRender`…) takes a `MenuView`.

| 1.1.x | 1.2.0.0 |
|---|---|
| `BaseInventory#isClose()` | `MenuView#isClosed()` or `state()` |
| `getOldInventories()` | `getHistory()` |
| `getArgs()` | `getOpenRequest()` |
| `getClearInvType()` | `getClearInventoryMode()` |
| reading a `Configuration` field for an open menu | `view.setting(ZMenuSettings.CLOSE_ON_MOVE)`, which applies the menu's own value |

A view closes once, with `close(CloseReason)`. See [Inventories](./api-inventory).

## Items: `MenuItem` and `MenuItemBuilder`

`MenuItemStack` is `MenuItem`, and it is read-only: the setters are removed. Build an item with `ItemStackService#newItem()`, change one with `toBuilder()`. Both give a new item.

```java
// 1.1.x
item.setDisplayName("<gold>Shop");

// 1.2.0.0
MenuItem item = menuPlugin.getItemStackService().newItem()
        .material("DIAMOND")
        .displayName("<aqua>Shop")
        .build();
MenuItem renamed = item.toBuilder().displayName("<gold>Shop").build();
```

Builder methods are named after the removed setters without `set` (`setModelID` is `modelId`). `getDurability()` and `parseDurability(...)` stay. See [Menu items](./api-menu-item-stack).

## Settings instead of `Configuration` and `@ConfigOption`

zMenu's options are `Setting` constants of `ZMenuSettings`. Reading a static field of `Configuration` still works, but `Configuration#getInstance()`, `load` and `save` are removed. `@ConfigOption`, `@ConfigUpdate` and `ConfigDialogBuilder` are removed: declare your options in a `SettingsSchema`.

```java
// 1.1.x
@ConfigOption(type = DialogInputType.NUMBER_RANGE, label = "Delay", startRange = 0, endRange = 100)
public static int delay = 20;

// 1.2.0.0
public static final Setting<Integer> DELAY = Setting.integer("delay").defaultValue(20).range(0, 100).build();
public static final SettingsSchema SCHEMA = SettingsSchema.builder("myplugin").settings(DELAY).build();

Settings settings = menuPlugin.getSettingsService().register(this, SCHEMA);
int delay = settings.get(DELAY);
```

Change a value with `settings.edit().set(DELAY, 40).commit(null)`. See [Settings](./api-settings).

## Commands

Commands are Brigadier commands. `Command` and `CommandArgument` are replaced by `CommandNodeDefinition` and `CommandArgumentDefinition` (`command.node`), and argument validators by `CommandArgumentType` (`Registries.COMMAND_ARGUMENT_TYPE`).

```java
// 1.1.x
menuPlugin.getCommandManager().registerCommand(command);

// 1.2.0.0
CommandNodeDefinition shop = CommandNodeDefinition.builder("shop")
        .permission("myaddon.shop")
        .sender(CommandSenderType.PLAYER)
        .opens("shop")
        .build();
menuPlugin.getCommandManager().register(this, shop);
```

Command files use new keys (`executes`, `sender`, `optional`, `suggestions`…); a file of the old format is converted when it is loaded. See [Commands](./api-commands).

## `VariableService` instead of `DataManager`

`DataManager`, `PlayerData`, `Data` and `MenuPlugin#getDataManager()` are removed. Player data is a variable of `VariableService`.

```java
// 1.1.x
plugin.getDataManager().addData(player.getUniqueId(), data);

// 1.2.0.0
VariableService variables = plugin.getVariableService();
VariableRef coins = VariableRef.player(player.getUniqueId(), "coins");
variables.set(coins, "50", null);
variables.increment(coins, BigDecimal.TEN, null);
Optional<Variable> value = variables.getCached(coins);
```

See [Player data and variables](./api-player-data).

## `MenuScheduler` instead of FoliaLib

`MenuPlugin#getScheduler()` returns a `MenuScheduler`, and tasks are `MenuTask`. Method names are the same, so most calls only change their imports. `run`, `runNextTick`, `runAsync`, `runAtEntity` and `runAtLocation` return `void`.

```java
// 1.1.x
WrappedTask task = plugin.getScheduler().runAtEntityTimer(player, () -> tick(), 1, 1);

// 1.2.0.0
MenuTask task = plugin.getScheduler().runAtEntityTimer(player, () -> tick(), 1, 1);
```

See [Services](./api-services#menuscheduler).

## Text engine and placeholders

`PaperMetaUpdater` is merged into `MetaUpdater`: call the Component methods directly.

```java
// 1.1.x
if (plugin.getMetaUpdater() instanceof PaperMetaUpdater paper) {
    Component title = paper.getComponent(text);
}

// 1.2.0.0
Component title = plugin.getMetaUpdater().getComponent(text);
```

Configured texts are compiled once into templates. Getters that returned the text as written (`getDisplayName()`, `getLore()` of an item…) are removed: read the template and its `source()`. The `%zmenu_…%` placeholders are `ZMenuPlaceholder` entries of `Registries.PLACEHOLDER`:

```java
// 1.1.x
registry.register(new AutoPlaceholder("coins", (player, argument) -> String.valueOf(coins(player))));

// 1.2.0.0, inside registerAddon
context.registry(Registries.PLACEHOLDER).register(ZMenuPlaceholder.exact("coins")
        .withoutPlayer("0")
        .text(placeholder -> String.valueOf(coins(placeholder.player()))));
```

`MenuPlugin#registerPlaceholder(String, BiFunction)` still works. Resolve a placeholder with `MenuService#getPlaceholderService()`. See [Text and placeholders](./api-text).

## Events and `MenuListener`

`FastEvent` is removed: listen to the Bukkit events. `PlayerOpenInventoryEvent` is replaced by `MenuOpenEvent`, which holds the `MenuOpenRequest` (`getRequest()`, `getPage()`, `getHistory()`, `getCause()`, `getMenu()`). `MenuOpenedEvent` fires once the menu is shown, `MenuCloseEvent` when its view closes.

```java
// 1.1.x
@EventHandler
public void onOpen(PlayerOpenInventoryEvent event) { }

// 1.2.0.0
@EventHandler
public void onOpen(MenuOpenEvent event) {
    if (OpenCause.BACK.equals(event.getCause())) { }
}
```

`MenuListener` methods take the view: `onPreOpen(MenuView, MenuOpenRequest)`, `onOpened(MenuView)`, `onClose(MenuView, CloseReason)`, `onButtonClick(MenuView, PlacedItem)`, `onSwitch(MenuView, MenuView)`. See [Events](./api-events).

## Clearing the inventory: `ClearInventoryMode` and `ClearedInventoryService`

The `ClearInvType` enum is replaced by `ClearInventoryMode`, a registry of modes (`Registries.CLEAR_INVENTORY_MODE`). Menu files keep `clear-inventory-type`. `InventoriesPlayer` is replaced by `ClearedInventoryService`: the emptied inventory is stored in the player's own data.

| 1.1.x | 1.2.0.0 |
|---|---|
| `ClearInvType.DEFAULT` | `ClearInventoryMode.DEFAULT` |
| `getClearInvType()` | `getClearInventoryMode()` |
| `MenuPlugin#getInventoriesPlayer()` | `getClearedInventoryService()` |
| `storeInventory(Player)` | `enter(Player, ClearInventoryMode)` |
| `giveInventory(Player)` | `leave(Player, LeaveReason)` |
| `hasSavedInventory(UUID)` | `state(Player)`, an `Optional<ClearedInventory>` |

```java
// 1.1.x
plugin.getInventoriesPlayer().giveInventory(player);

// 1.2.0.0
plugin.getClearedInventoryService().leave(player, LeaveReason.CLOSED);
```

Before writing over a player item from a menu, call `stash(player, slot, item)` so the item is given back. See [Services](./api-services#clearedinventoryservice).
