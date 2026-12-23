---
title: Menus
description: Find, load, open and build zMenu menus from code, read the player session and the open view
---

# Menus

Everything about menus goes through `MenuService` (`fr.maxlego08.menu.api.menu.MenuService`): finding a menu, loading the menu files of your plugin, opening a menu for a player and reading where the player is in the menus.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.menu.MenuService;

MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
MenuService menuService = zMenu.getInventoryManager();
```

See [Introduction](./api-introduction) to add the `fr.maxlego08.menu:zmenu-api` dependency (`1.2.0.0`). The full Javadoc is at [repo.groupez.dev](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`InventoryManager` is now `MenuService`, `openInventory(...)` is `open(...)`, `InventoryEngine` and `BaseInventory` are `MenuView`, `ContainerInventory` is `ContainerMenu`, and menus are found by `Key` instead of by name. See [Migrating to 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Finding a menu

Every menu has a `Key` (Adventure `net.kyori.adventure.key.Key`): the name of its plugin and its file name, lowercased, with every character a key cannot hold replaced by `_`. `shop.yml` of zMenu is `zmenu:shop`; `shop.yml` loaded by the plugin `MyAddon` is `myaddon:shop`.

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.menu.Menu;
import net.kyori.adventure.key.Key;

Key key = ZMenuKeys.fileKey("MyAddon", "shop");
Optional<Menu> shop = menuService.getInventory(key);

Optional<Menu> fromConfig = menuService.findInventory("myaddon:shop");
Optional<Menu> zMenuShop = menuService.findInventory("shop");
```

| Method | Use it for |
|---|---|
| `getInventory(Key)` | an exact key |
| `findInventory(String)` | a reference written by a user in a file or a command: `plugin:file` is looked up exactly, a plain `file` in zMenu first, then in the other plugins |
| `getInventoryKeys()` | the keys of every loaded menu |
| `getInventories()`, `getInventories(Plugin)` | every loaded menu, or those of one plugin |

Build keys with the right helper of `ZMenuKeys`:

- `ZMenuKeys.fileKey(namespace, fileName)`: the key of a menu file. `-` stays `-`, so `my-shop` and `my_shop` are different menus.
- `ZMenuKeys.key(value)`: a key in the `zmenu` namespace, used as is.
- `ZMenuKeys.parse(text)`: a registry key written in a file (menu types, options, modes). The case is ignored, `-` and spaces become `_`, and a key without namespace belongs to `zmenu`. Do not use it for menu files.

With `enable-inventory-paths`, a menu of zMenu in a sub folder is keyed by its path, such as `zmenu:admin/shop` (`ZMenuKeys.inventoryPathKey("admin/shop")`).

Use `Menu#getFileName()` to display a menu, and `Menu#key()` to compare or store it.

## Loading your plugin's menu files

An addon can ship menu files in its jar and load them from its own data folder:

```java
import fr.maxlego08.menu.api.exception.InventoryException;

@Override
public void onEnable() {
    try {
        menuService.loadInventoryOrSaveResource(this, "inventories/shop.yml");
    } catch (InventoryException exception) {
        getLogger().severe("Cannot load shop.yml: " + exception.getMessage());
    }
}

@Override
public void onDisable() {
    menuService.deleteInventories(this);
}
```

| Method | What it does |
|---|---|
| `loadInventoryOrSaveResource(Plugin, String)` | saves the resource from your jar when the file does not exist, then loads it |
| `loadInventory(Plugin, String)` | loads a file of your data folder; throws when it does not exist |
| `loadInventory(Plugin, File)` | loads any file |
| `reloadInventory(Menu)` | reads the menu's file again |
| `deleteInventory(Menu)`, `deleteInventory(Key)`, `deleteInventories(Plugin)` | removes one menu, or every menu of a plugin |

The loading methods return `null` when the file has `enable: false`. The key of the loaded menu is `ZMenuKeys.fileKey(yourPlugin.getName(), fileNameWithoutExtension)`.

## Opening a menu

Every `open` method returns an `OpenResult`:

```java
import fr.maxlego08.menu.api.menu.open.OpenResult;

OpenResult result = menuService.open(player, menu);
menuService.open(player, menu, 3);
menuService.open(player, ZMenuKeys.fileKey("MyAddon", "shop"));
menuService.open(player, ZMenuKeys.fileKey("MyAddon", "shop"), 2);

if (!result.isSuccess()) {
    player.sendMessage("The shop is not available.");
}
```

| `OpenResult` | Meaning |
|---|---|
| `OPENED` | the menu is open |
| `OPENING` | the menu is built off the main thread and opens a little later |
| `DENIED` | the open requirement of the menu refused the player |
| `CANCELLED` | a listener of `MenuOpenEvent` cancelled it |
| `FAILED` | error, unknown menu, nothing to go back to, or player offline |

`isSuccess()` is true for `OPENED` and `OPENING`. `open(player, menu)` opens page 1 with an empty history. Opening an unknown key closes the player's inventory and tells them so.

### Navigation

zMenu keeps the menus a player came through, so you never manage a list of previous menus yourself:

| Method | What it opens |
|---|---|
| `openFromCurrent(Player, Menu, int)` | a menu from the one the player sees: the current menu and page go into the history, so "back" returns to them |
| `back(Player)` | the previous menu of the history, on the page the player left it |
| `home(Player)` | the first menu of the history, on page 1, and clears the history |
| `openPage(Player, int)` | another page of the menu the player sees, keeping the history |
| `reopen(Player)` | the menu the player sees again, same page and history |
| `reopen(Player, Plugin)` | the same, only when the menu belongs to that plugin |

```java
menuService.openFromCurrent(player, detailsMenu, 1);
menuService.back(player);
```

### `MenuOpenRequest`

Every `open` method builds a `MenuOpenRequest` (`api.menu.open`) and calls `open(MenuOpenRequest)`. Build one yourself for full control:

```java
import fr.maxlego08.menu.api.menu.open.MenuOpenRequest;
import fr.maxlego08.menu.api.menu.open.OpenCause;

menuService.open(MenuOpenRequest.builder(player, menu)
        .page(2)
        .history(menuService.session(player).historyForNextMenu())
        .cause(OpenCause.OPEN)
        .data("target", target.getName())
        .build());
```

The builder starts from page 1, an empty history, `OpenCause.OPEN` and no data. `MenuOpenRequest.of(player, menu)` is that default request; the record also has `withMenu`, `withPage`, `withHistory`, `withCause`, `withData` and `toBuilder()`.

### `OpenCause`

`OpenCause` says why a menu is opened: `OPEN`, `REFRESH`, `PAGE`, `BACK`, `HOME`, `RELOAD`. It is an open set: create your own with `OpenCause.of(Key)`.

```java
OpenCause fromNpc = OpenCause.of(new NamespacedKey(plugin, "npc"));
menuService.open(MenuOpenRequest.builder(player, menu).cause(fromNpc).build());
```

`keepsTheMenu()` is true for `REFRESH`, `PAGE` and `RELOAD`: the opening animations are not played again. Listeners of `MenuOpenEvent` read the cause, for example to react to a "back" (see [Events](./api-events)).

### `OpenData` and `%open_<key>%`

`OpenData` holds values for one opening, such as the target player. Inside the menu, a value is the placeholder `%open_<key>%`; anywhere else, for the menu the player sees, `%zmenu_open_<key>%`. Values are shown as written, never read as colors, MiniMessage tags or placeholders, so they are safe for text a player typed.

```java
import fr.maxlego08.menu.api.menu.open.OpenData;

OpenData data = OpenData.builder()
        .value("target", target.getName())
        .value("home", "base")
        .build();
menuService.open(MenuOpenRequest.builder(player, menu).data(data).build());
```

The values are kept while the menu is drawn again (pages, refreshes, canvas clicks) and in the history, so `back` and `home` give them back. For a dialog, `OpenData.Builder#state(key, value)` sets the initial canvas state (see [Dialogs](./api-dialogs)). In menu files, the `inventory` and `dialog` actions take a `data:` section for the same values.

## The player session

Each online player has one `MenuSession` (`api.menu.session`): the single source of truth for the menu they see.

```java
import fr.maxlego08.menu.api.menu.session.MenuSession;

MenuSession session = menuService.session(player);
session.currentMenu().ifPresent(current -> player.sendMessage("You are in " + current.getFileName()));
int page = session.page();
int maxPage = session.maxPage();
String target = session.data().value("target");
```

| Method | Returns |
|---|---|
| `currentMenu()` | the menu the player sees: chest menu, dialog or Bedrock form |
| `currentView()` | the open `MenuView`, when the current menu is a chest menu |
| `page()`, `maxPage()` | the page and number of pages, 1 when no menu is open |
| `data()` | the `OpenData` of the current menu |
| `history()` | the menus before the current one |
| `historyForNextMenu()` | the history with the current menu and page added, for a menu opened from it |

`session(Player)` creates the session when needed; `findSession(UUID)` only returns an existing one. The session is emptied when the player leaves the menus (closes the last one, dies, opens an inventory that is not a zMenu one) and removed when they quit.

`MenuHistory` is immutable: `push`, `pop` and `replace` return a new history. `entries()` lists the `MenuHistory.Entry` records (`menu()`, `page()`, `data()`), oldest first; `last()` is where "back" goes, `first()` where "home" goes.

## Menus are immutable

`Menu` (`api.menu`) holds what every menu has, whatever shows it: key, name, file, plugin, open requirement, open and close actions, settings. Chest-like menus are `ContainerMenu` (`api.menu.type`), with `ChestMenu` and `AnvilMenu`; dialogs and Bedrock forms are other kinds of `Menu`.

```java
import fr.maxlego08.menu.api.menu.type.ContainerMenu;

if (menu instanceof ContainerMenu container) {
    int size = container.size();
    Collection<Button> buttons = container.getButtons();
    int pages = container.maxPage(player);
    List<Button> onPage = container.buttonsOn(2);
}
```

A `ContainerMenu` has no setters. `toBuilder()` gives a builder holding every value, to build a changed copy. The copy is not registered: open it directly.

```java
ContainerMenu sale = container.toBuilder()
        .name("<gold>Shop - Sale")
        .build();
menuService.open(player, sale);
```

### Building a menu from code

`newContainerMenu(MenuType, Plugin, String)` starts a builder with the defaults of a menu file. Its key is built from the plugin and the name.

```java
import fr.maxlego08.menu.api.menu.type.MenuType;
import fr.maxlego08.menu.api.registry.Registries;

MenuType chest = menuService.getRegistries().registry(Registries.MENU_TYPE)
        .getOrThrow(ZMenuKeys.key("chest"));

ContainerMenu menu = menuService.newContainerMenu(chest, plugin, "shop")
        .name("<gold>Shop")
        .size(27)
        .buttons(buttons)
        .fillItem(ContainerMenu.fill(fillItem))
        .build();
menuService.open(player, menu);
```

A builder builds once. Besides `name`, `size`, `buttons` and `patterns`, it takes `fillItem(FillItem)`, `updateInterval`, `clearInventory`, `clearInventoryMode`, `cancelItemPickup`, `centerName(boolean)`, `preventClose(boolean)`, `settings(MenuSettings)`, `openRequirement`, `openActions`, `closeActions`, `openWithItem`, `replacement`, `titleAnimation`, `openAnimation`, `closeAnimation` and `attribute(...)`. `FillItem(MenuItem item, boolean useCache)` is the item put in every slot before the buttons; `ContainerMenu.fill(item)` uses the cache. Buttons and items are built as shown in [Buttons](./api-buttons) and [Menu items](./api-menu-item-stack).

### `MenuAttribute`

Data without a dedicated field travels with the menu as a `MenuAttribute<T>`, set while the menu is built or loaded and read with `Menu#attribute`:

```java
import fr.maxlego08.menu.api.menu.MenuAttribute;

MenuAttribute<Integer> cooldown = MenuAttribute.of(new NamespacedKey(plugin, "cooldown"), Integer.class);

int seconds = menu.attribute(cooldown).orElse(0);
```

Keep one instance per attribute (a field of your plugin). `AnvilMenu#getRenameRequirements()` reads the `AnvilMenu.RENAME_REQUIREMENTS` attribute this way.

## Custom menu types

A `MenuType` (registry `Registries.MENU_TYPE`) is a kind of chest-like menu. zMenu reads the keys every menu has, then the type reads its own keys into the builder. A menu file picks a type with `menu-type: <key>`; without it, the file uses `zmenu:<inventory type>` (`zmenu:chest`, `zmenu:anvil`). The `type:` of the file must match the type's `inventoryType()`.

```java
import fr.maxlego08.menu.api.config.load.LoadContext;
import fr.maxlego08.menu.api.menu.MenuAttribute;
import fr.maxlego08.menu.api.menu.type.ContainerMenu;
import fr.maxlego08.menu.api.menu.type.MenuType;
import net.kyori.adventure.key.Key;
import org.bukkit.NamespacedKey;
import org.bukkit.event.inventory.InventoryType;
import org.bukkit.plugin.Plugin;
import org.jetbrains.annotations.NotNull;

public final class ShopMenuType implements MenuType {

    private final Plugin plugin;
    private final MenuAttribute<Double> discount;

    public ShopMenuType(Plugin plugin, MenuAttribute<Double> discount) {
        this.plugin = plugin;
        this.discount = discount;
    }

    @Override
    public @NotNull Key key() {
        return new NamespacedKey(this.plugin, "shop");
    }

    @Override
    public @NotNull InventoryType inventoryType() {
        return InventoryType.CHEST;
    }

    @Override
    public void load(@NotNull LoadContext context, @NotNull ContainerMenu.Builder builder) {
        builder.attribute(this.discount, context.configuration().getDouble("discount", 0));
    }
}
```

```yaml
menu-type: myaddon:shop
type: CHEST
size: 54
discount: 0.1
```

## Menu options

A `MenuOption` (registry `Registries.MENU_OPTION`) reads extra keys of every menu file: chest menus, dialogs and Bedrock forms. One instance is shared by every menu, so it keeps no state: it writes what it reads into a `MenuOptionTarget` (`conditionalName(...)`, `attribute(...)`). For a chest menu, the target is the `ContainerMenu.Builder`.

```java
import fr.maxlego08.menu.api.config.load.LoadContext;
import fr.maxlego08.menu.api.menu.Menu;
import fr.maxlego08.menu.api.menu.MenuAttribute;
import fr.maxlego08.menu.api.menu.MenuOption;
import fr.maxlego08.menu.api.menu.MenuOptionTarget;
import net.kyori.adventure.key.Key;
import org.bukkit.NamespacedKey;
import org.bukkit.configuration.ConfigurationSection;
import org.bukkit.plugin.Plugin;
import org.jetbrains.annotations.NotNull;

public final class CooldownOption implements MenuOption {

    private final Plugin plugin;
    private final MenuAttribute<Integer> cooldown;

    public CooldownOption(Plugin plugin, MenuAttribute<Integer> cooldown) {
        this.plugin = plugin;
        this.cooldown = cooldown;
    }

    @Override
    public @NotNull Key key() {
        return new NamespacedKey(this.plugin, "cooldown");
    }

    @Override
    public void load(@NotNull LoadContext context, @NotNull MenuOptionTarget target) {
        if (context.configuration().contains("cooldown")) {
            target.attribute(this.cooldown, context.configuration().getInt("cooldown"));
        }
    }

    @Override
    public void serialize(@NotNull Menu menu, @NotNull ConfigurationSection section) {
        menu.attribute(this.cooldown).ifPresent(value -> section.set("cooldown", value));
    }
}
```

`LoadContext` (`api.config.load`) gives the file (`file()`, `configuration()`, `section()`), its `owner()`, the `registries()`, and `report()` to log warnings and errors with the file and path. `load` may throw `InventoryException`: the menu is then not loaded.

### Registering types and options

Register them from your `onLoad`, so menu files can use them from their first load:

```java
private final MenuAttribute<Double> discount = MenuAttribute.of(new NamespacedKey(this, "discount"), Double.class);
private final MenuAttribute<Integer> cooldown = MenuAttribute.of(new NamespacedKey(this, "cooldown"), Integer.class);

@Override
public void onLoad() {
    MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
    zMenu.registerAddon(this, context -> {
        context.registry(Registries.MENU_TYPE).register(new ShopMenuType(this, this.discount));
        context.registry(Registries.MENU_OPTION).register(new CooldownOption(this, this.cooldown));
    });
}
```

Everything registered through the context is removed when your plugin disables. See [Introduction](./api-introduction) for the other ways to register.

## The open view: `MenuView`

A `MenuView` (`api.menu.view`) is a chest menu shown to one player: the window, the items placed in it and in the player inventory, the state of the buttons. Each opening builds a new view, another page or a refresh included. Get the current one from the session:

```java
import fr.maxlego08.menu.api.menu.view.MenuView;

menuService.session(player).currentView().ifPresent(view -> {
    Menu current = view.getMenuInventory();
    int page = view.getPage();
    OpenCause cause = view.getOpenCause();
});
```

| Method | Returns |
|---|---|
| `state()`, `isClosed()` | `ViewState.OPENING`, `OPEN` or `CLOSED` |
| `getOpenRequest()`, `getHistory()`, `getOpenCause()` | how the view was opened |
| `getMenuInventory()`, `getPage()`, `getMaxPage()`, `getTitle()`, `getInventory()` | what it shows |
| `getItems()`, `getPlayerInventoryItems()` | the `PlacedItem`s by slot |
| `getClearInventoryMode()` | how the player inventory is emptied |
| `setting(Setting)` | the value of a setting for this menu |

`addItem(slot, itemStack)` places an item and returns a `PlacedItem`, or `null` when the view is closed. A `PlacedItem` runs code on click:

```java
import fr.maxlego08.menu.api.menu.view.PlacedItem;

PlacedItem placed = view.addItem(13, new ItemStack(Material.EMERALD));
if (placed != null) {
    placed.setLeftClick(event -> player.sendMessage("Left click"))
          .setRightClick(event -> player.sendMessage("Right click"));
}
```

### Closing a view

A view closes once, through `close(CloseReason)`: it stops its tasks, gives the player inventory back when they leave the menus, and runs the close actions. A second call does nothing and returns `false`. It does not close the window: use `player.closeInventory()` for that.

| `CloseReason` | When |
|---|---|
| `CLOSED` | the window was closed: by the player, an action, another plugin, or an inventory that is not a zMenu one |
| `SWITCH` | another zMenu menu replaced it (another menu, page or refresh) |
| `DEATH` | the player died with the menu open |
| `QUIT` | the player left the server |
| `OPEN_FAILED` | the view was never shown (opening cancelled or building failed); the close actions do not run |

`leavesTheMenus()` is true when the player leaves the menus (history dropped, inventory given back): every reason except `SWITCH` and `OPEN_FAILED`. A `switch` over `CloseReason` must handle `OPEN_FAILED`.

## Settings per menu

A menu file may change some settings of `config.yml` for itself in its `settings:` section, and an addon's own settings under the addon's name in lower case:

```yaml
settings:
  close-on-move: false
  cooldown-click-milliseconds: 100
  myaddon:
    max-claims: 3
```

`Menu#getSettings()` returns the menu's own `MenuSettings`; `getEffectiveSettings()` merges those of its patterns, in order, then its own. For an open menu, read a setting through the view, so the menu's value applies:

```java
import fr.maxlego08.menu.api.configuration.ZMenuSettings;

boolean closeOnMove = view.setting(ZMenuSettings.CLOSE_ON_MOVE);
int maxClaims = view.setting(MAX_CLAIMS);
```

`view.setting(...)` also reads your addon's settings declared overridable by menus. Declaring them is explained in [Settings](./api-settings).

## Clearing the player inventory

A menu with `clear-inventory: true` empties the player inventory while it is open. How the slots look is a `ClearInventoryMode` (`api.menu.option`, registry `Registries.CLEAR_INVENTORY_MODE`), chosen by `clear-inventory-type` in the menu file:

| Mode | Behaviour |
|---|---|
| `zmenu:default` (`ClearInventoryMode.DEFAULT`) | takes the items out until the menu closes |
| `zmenu:nms` | leaves the items on the server and hides them from the client with zMenu's packet handler (recommended) |
| `zmenu:packet_event` | the same through PacketEvents, registered by the PacketEvents hook |

`clear-inventory-type: PACKET_EVENT` is read as `zmenu:packet_event` (case ignored, `-` read as `_`, see `ClearInventoryMode.parseKey`). A mode nobody registered falls back to the default. `ContainerMenu#getClearInventoryMode()` and `MenuView#getClearInventoryMode()` return the mode of a menu.

A mode only decides how the slots look: zMenu takes the items out, keeps them and gives them back the same way for every mode. To add your own, implement `key()`, `storesInventory()`, `hideSlot(Player, int)`, `clearButtonSlot(Player, int)` and `reveal(Player)`, then register it:

```java
context.registry(Registries.CLEAR_INVENTORY_MODE).register(new MyClearInventoryMode(this));
```

### `ClearedInventoryService`

`ClearedInventoryService` (`api.menu.saved`, `MenuPlugin#getClearedInventoryService()`, also a Bukkit service) empties and gives back the inventory. The items taken out are written in the player's own persistent data in the same tick, so a crash never keeps one without the other.

| Method | What it does |
|---|---|
| `enter(Player, ClearInventoryMode)` | empties the inventory; nothing happens when the same mode already emptied it |
| `leave(Player, LeaveReason)` | gives the inventory back; what does not fit stays pending and is given back later |
| `state(Player)` | the `ClearedInventory` (mode, stored, slots, stashed, server, time), when emptied |
| `stash(Player, int, ItemStack)` | sets aside a real item before you write over it, to give it back with the inventory |
| `givePending(Player)` | gives back the pending items that fit |

Call these methods on the player's thread. Before an addon writes an item over a player's own item from a menu, it stashes the real one, even in menus without `clear-inventory`:

```java
import fr.maxlego08.menu.api.menu.saved.ClearedInventoryService;

ClearedInventoryService service = zMenu.getClearedInventoryService();
ItemStack current = player.getInventory().getItem(8);
if (current != null && !current.getType().isAir()) {
    service.stash(player, 8, current);
}
player.getInventory().setItem(8, menuItem);
```

## Events

Opening and closing fire `MenuOpenEvent`, `MenuOpenedEvent` and `MenuCloseEvent`, and a `MenuListener` can follow every menu. See [Events](./api-events).

## Next steps

- [Buttons](./api-buttons): create custom buttons
- [Actions](./api-actions): custom actions
- [Settings](./api-settings): settings a menu can override
- [Dialogs](./api-dialogs): dialogs and canvases
- [Events](./api-events): react to opening and closing
