---
title: Services
description: Every service of the zMenu API, what it is for and how to get it
---

# Services

zMenu splits its API into services. You reach each one from the `MenuPlugin` (see [API Introduction](./api-introduction#get-the-menuplugin)), and most of them are also Bukkit services.

In the examples, `menuPlugin` is the `MenuPlugin` and `player` is an online `Player`.

## Bukkit services

zMenu registers these services with Bukkit's `ServicesManager` when it enables:

| Service | Package |
|---|---|
| `MenuService` | `fr.maxlego08.menu.api.menu` |
| `ButtonService` | `fr.maxlego08.menu.api.button` |
| `CommandManager` | `fr.maxlego08.menu.api.command` |
| `PatternManager` | `fr.maxlego08.menu.api.menu.pattern` |
| `SettingsService` | `fr.maxlego08.menu.api.settings` |
| `ClearedInventoryService` | `fr.maxlego08.menu.api.menu.saved` |
| `ClickItemService` | `fr.maxlego08.menu.api.item.click` |
| `TextService` | `fr.maxlego08.menu.api.text` |
| `DupeManager` | `fr.maxlego08.menu.api.item.dupe` |
| `Enchantments` | `fr.maxlego08.menu.api.item.enchantment` |
| `TitleAnimationService` | `fr.maxlego08.menu.api.animation.title` |
| `ClientVersionManager` | `fr.maxlego08.menu.api.version` |
| `WebsiteManager` | `fr.maxlego08.menu.api.website` |
| `DialogService`, `CanvasManager` | `fr.maxlego08.menu.api.dialog`, `fr.maxlego08.menu.api.dialog.canvas` (only when the server can show dialogs) |
| `BedrockService` | `fr.maxlego08.menu.api.bedrock` (only with Floodgate) |

```java
MenuService menuService = Bukkit.getServicesManager().load(MenuService.class);
```

`MenuPlugin#getProvider(Class)` does the same lookup.

## Menus

### `MenuService`

`getInventoryManager()`. Loads, finds and opens menus, keeps each player's session (current menu, page, history), and holds the registries and the placeholder service. See [Inventories](./api-inventory).

```java
menuPlugin.getInventoryManager().findInventory("shop")
        .ifPresent(menu -> menuPlugin.getInventoryManager().open(player, menu));
```

It also gives:

- `getRegistries()`: every registry of zMenu (see [Extending zMenu](./api-extensions)).
- `getPlaceholderService()`: the `%zmenu_…%` placeholders (see below).
- `getPaginationManager()`: page state of paginated buttons (see [Paginated buttons](./api-paginate-button)).
- `getAnimationManager()`: slot animations.

### `PatternManager`

`getPatternManager()`. Patterns and action patterns: reusable parts of menu files.

```java
Optional<Pattern> pattern = menuPlugin.getPatternManager().getPattern("decoration");
```

### `ClearedInventoryService`

`getClearedInventoryService()`. Empties the player inventory for `clear-inventory` menus and gives it back. When your addon writes over a player item from a menu, stash it first so it is given back with the inventory:

```java
ClearedInventoryService cleared = menuPlugin.getClearedInventoryService();
cleared.stash(player, slot, player.getInventory().getItem(slot));
boolean emptied = cleared.state(player).isPresent();
```

### `DialogService` and `CanvasManager`

`getDialogManager()` and `getCanvasManager()`. Paper dialogs and their canvases. Both are null when the server cannot show dialogs. See [Dialogs](./api-dialogs).

```java
DialogService dialogs = menuPlugin.getDialogManager();
if (dialogs != null) {
    dialogs.getDialog(this, "rules").ifPresent(dialog -> dialogs.openDialog(player, dialog));
}
```

### `BedrockService`

`getBedrockManager()`. Bedrock forms, for players connected through Geyser. Null when Floodgate is not installed. `open(MenuOpenRequest)` opens a form and tells whether it was sent.

```java
BedrockService bedrock = menuPlugin.getBedrockManager();
boolean bedrockPlayer = bedrock != null && bedrock.isBedrockPlayer(player);
```

## Buttons, actions and commands

### `ButtonService`

`getButtonManager()`. Finds button, action and requirement loaders, and reads actions and requirements from a file. Register new types through the registries (see [Extending zMenu](./api-extensions)).

```java
List<Action> actions = menuPlugin.getButtonManager().loadActions(configuration, "reward.actions", file);
```

### `CommandManager`

`getCommandManager()`. zMenu commands: register one from code, load a command file, read the arguments a player typed. See [Commands](./api-commands).

```java
Optional<String> target = menuPlugin.getCommandManager().getPlayerArgument(player, "target");
```

## Items

### `ItemStackService`

`getItemStackService()`. Builds menu items, reads them from YAML, and serializes and compares item stacks. See [Menu items](./api-menu-item-stack).

```java
MenuItem item = menuPlugin.getItemStackService().newItem()
        .material("DIAMOND")
        .displayName("<aqua>Shop")
        .build();
ItemStack stack = item.build(player);
```

### `CustomItemService`

`getItemManager()`. zMenu's custom items. Never null: when the custom items feature is off, it knows no item.

```java
if (menuPlugin.getItemManager().isCustomItem("magic_wand")) {
    menuPlugin.getItemManager().giveItem(player, "magic_wand");
}
```

### `ClickItemService`

`getClickItemService()`. The items that open a menu (`open-with-item`): `create(Player, Menu)` builds the item, `give(Player, Menu)` gives it, `give(Player, Menu, int amount, int uses)` gives several of them, `find(ItemStack)` returns the menu an item was made for, `usesLeft(ItemStack)` how many times it still opens it, and `withUses(Player, ItemStack, int)` a copy with another number of uses. Call it on the thread of the player.

```java
import fr.maxlego08.menu.api.item.click.ClickItemService;

ClickItemService clickItems = menuPlugin.getClickItemService();
clickItems.give(player, menu);
Optional<Menu> opened = clickItems.find(player.getInventory().getItemInMainHand());
```

`Menu#openItem()` returns the `ClickItem` of an inventory, a dialog or a Bedrock form. Set one on a menu built from code:

```java
import fr.maxlego08.menu.api.item.click.ClickFilter;
import fr.maxlego08.menu.api.item.click.ClickHand;
import fr.maxlego08.menu.api.item.click.ClickItem;
import fr.maxlego08.menu.api.item.click.ClickTarget;

ClickItem ticket = ClickItem.builder(menuItem)
        .filter(ClickFilter.of(List.of(ClickType.RIGHT), ClickTarget.ANY, ClickHand.MAIN))
        .page(2)
        .data("from", "ticket")
        .uses(3)
        .cooldown(Duration.ofSeconds(10))
        .showCooldown(true)
        .build();
ContainerMenu menu = menuService.newContainerMenu(chest, plugin, "shop").openItem(ticket).build();
```

### `ItemComponentService`

`getComponentsManager()`. The loaders of item components (`getLoader(name)`, `getLoaders()`). New components go into `Registries.ITEM_COMPONENT`.

### `DupeManager`

`getDupeManager()`. Marks the items zMenu shows and tells them apart from real ones.

```java
boolean menuItem = menuPlugin.getDupeManager().isDupeItem(itemStack);
```

### `Enchantments`

`getEnchantments()`. Enchantments by the name menus use.

```java
Optional<MenuEnchantment> sharpness = menuPlugin.getEnchantments().getEnchantments("sharpness");
```

### `AttributApplier`

`getAttributApplier()`. Applies attribute modifiers to an item stack (`applyAttributesModern`), the way menu items do.

## Text

### `TextService`

`TextService.get()`, also a Bukkit service. zMenu's text engine (MiniMessageFlow): compiles configured text once and renders it with placeholders. See [Text and placeholders](./api-text).

### `MetaUpdater`

`getMetaUpdater()`. Turns text into components and updates item names and lore.

```java
Component title = menuPlugin.getMetaUpdater().render("<gold>Hello %player%", placeholders, player);
```

### `PlaceholderService`

`getInventoryManager().getPlaceholderService()`. Resolves the `%zmenu_…%` placeholders. Register your own in `Registries.PLACEHOLDER` (see [Text and placeholders](./api-text)).

```java
String page = menuPlugin.getInventoryManager().getPlaceholderService()
        .resolve("player_page", player).asText();
```

### `ToastHelper`

`getToastHelper()`. Sends advancement toasts.

```java
menuPlugin.getToastHelper().showToast("diamond", "<green>Purchase done", ToastType.GOAL, null, false, player);
```

### `FontImage`

`getFontImage()`. Replaces font image codes in a text (`replace(text)`).

## Data and settings

### `SettingsService`

`getSettingsService()`. Registers your plugin's settings and reads zMenu's. See [Settings](./api-settings).

```java
Settings zMenuSettings = menuPlugin.getSettingsService().get(menuPlugin, "zmenu").orElseThrow();
boolean debug = zMenuSettings.get(ZMenuSettings.DEBUG);
```

### `VariableService`

`getVariableService()`, experimental. Variables of a player, of this server, or shared by every server. See [Player data and variables](./api-player-data).

```java
VariableRef coins = VariableRef.player(player.getUniqueId(), "coins");
menuPlugin.getVariableService().increment(coins, BigDecimal.TEN, null);
```

### `StorageManager`

`getStorageManager()`. zMenu's own database: visited worlds and played animations. A read that fails throws `StorageReadException`.

```java
try {
    Set<String> worlds = menuPlugin.getStorageManager().getVisitedWorlds(player.getUniqueId());
} catch (StorageReadException exception) {
    return;
}
```

## Server and runtime

### `MenuScheduler`

`getScheduler()`. Runs tasks on Paper's schedulers, so the same code works on Folia. Tasks are `MenuTask`s.

```java
MenuTask task = menuPlugin.getScheduler().runAtEntityTimer(player, () -> tick(player), 20, 20);
task.cancel();
```

### `SoundService`

`getSoundService()`. Creates sounds and reads them from YAML. A name Minecraft does not know is played as a custom sound.

```java
menuPlugin.getSoundService().create("ENTITY_EXPERIENCE_ORB_PICKUP", "MASTER", 1f, 1f).play(player);
```

### `TitleAnimationService`

`getTitleAnimationManager()`. Title animations; `getFirstLoader()` returns the loader in use. New loaders go into `Registries.TITLE_ANIMATION`.

### `ClientVersionManager`

`getClientVersionManager()`. The Minecraft version of a player's client, read by Paper or by a translation plugin (ViaVersion, ProtocolSupport). Add your own source with `registerProvider(ClientVersionProvider)`.

```java
boolean dialogs = menuPlugin.getClientVersionManager().supportsDialogs(player);
```

### `PacketManager`

`getPacketManager()` returns an `Optional`: empty until a packet hook is ready.

```java
menuPlugin.getPacketManager().ifPresent(packets -> packets.editInventoryTitleName(player, Component.text("Shop")));
```

### `WebsiteManager`

Only a Bukkit service. The link between the server and the zMenu website (`isLinked()`), used by `/zm` commands.
