---
title: Events
description: Listen to zMenu's Bukkit events and follow open menus with a MenuListener
---

# Events

zMenu fires normal Bukkit events. Listen to them with a Bukkit `Listener` registered by your plugin, like any other event.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`FastEvent`, `MenuService#registerFastEvent` and the `enable-fast-event` option are removed: zMenu always fires the Bukkit events. `PlayerOpenInventoryEvent` is now `MenuOpenEvent`. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Overview

Every event is in `fr.maxlego08.menu.api.event`. None of them is asynchronous: they fire on the server thread (on Folia, the thread of the player's region, and the global region thread for `SettingsChangeEvent`).

| Event | When it fires | Cancellable |
|---|---|---|
| `MenuOpenEvent` | Before a menu (chest menu, dialog or Bedrock form) opens, page changes included | Yes |
| `MenuOpenedEvent` | Once a chest-like menu is shown, its items placed | No |
| `MenuCloseEvent` | Once when the view of a chest-like menu closes | No |
| `AnimationStartEvent` | Before a slot animation plays in an open menu | Yes |
| `AnimationEndEvent` | Once a slot animation is over | No |
| `MenuItemRemovedEvent` | zMenu removed a menu item a player used or moved outside its menu | Yes |
| `ClickItemUseEvent` | A player clicked with an item that opens a menu or runs actions | Yes |
| `DialogResponseEvent` | A player clicked a dialog button that runs zMenu actions | Yes |
| `CanvasClickEvent` | A player clicked an element of a dialog canvas | Yes |
| `CanvasStateChangeEvent` | A value of a canvas state is about to change | Yes |
| `SettingsChangeEvent` | Before a settings transaction is applied | Yes |
| `InventoryLoadEvent` | A menu was loaded from its file | No |
| `ButtonLoadEvent` | A button was loaded from a menu file | No |
| `ButtonLoaderRegisterEvent` | zMenu registered its built-in button types, at startup | No |
| `ZMenuItemsLoad` | zMenu's custom items were loaded or reloaded | No |

The cancellable events extend `CancelledMenuEvent` (`isCancelled()`, `setCancelled(boolean)`). Use `@EventHandler(ignoreCancelled = true)` to skip what another plugin already cancelled.

```java
import org.bukkit.plugin.java.JavaPlugin;

public final class MyAddon extends JavaPlugin {

    @Override
    public void onEnable() {
        getServer().getPluginManager().registerEvents(new MenuEventsListener(), this);
    }
}
```

## Opening and closing menus

### MenuOpenEvent

Fires before a menu opens: a chest menu, a dialog or a Bedrock form. A page change, a refresh, `back` and `home` are openings too; `getCause()` tells them apart. Listeners may change the request or cancel it; a cancelled opening returns `OpenResult.CANCELLED` to whoever asked for it.

| Method | Returns |
|---|---|
| `getPlayer()` | the `Player` |
| `getMenu()` | the `Menu` to open |
| `getPage()`, `setPage(int)` | the page |
| `getHistory()`, `setHistory(MenuHistory)` | the history of the player's menus |
| `getCause()` | the `OpenCause`: `OPEN`, `REFRESH`, `PAGE`, `BACK`, `HOME`, `RELOAD`, or an addon's own (`OpenCause.of(key)`) |
| `getRequest()`, `setRequest(MenuOpenRequest)` | the whole request; a new request must be for the same player |

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.event.MenuOpenEvent;
import fr.maxlego08.menu.api.menu.open.OpenCause;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MenuEventsListener implements Listener {

    @EventHandler(ignoreCancelled = true)
    public void onOpen(MenuOpenEvent event) {
        if (!event.getMenu().key().equals(ZMenuKeys.inventoryKey("vip_shop"))) return;
        if (event.getCause().equals(OpenCause.PAGE)) return;

        if (!event.getPlayer().hasPermission("myaddon.vip")) {
            event.setCancelled(true);
            event.getPlayer().sendMessage(Component.text("This shop is for VIPs.", NamedTextColor.RED));
        }
    }
}
```

To open another menu instead, replace the request:

```java
menuService.findInventory("shop_closed").ifPresent(menu -> event.setRequest(event.getRequest().withMenu(menu)));
```

`menuService` is `MenuPlugin#getInventoryManager()`. `MenuOpenRequest` also has `withPage`, `withHistory`, `withCause` and `withData`. Opening menus from code is on the [Inventories](./api-inventory) page.

### MenuOpenedEvent

Fires once a chest-like menu is shown to the player, after its items are placed, for synchronous and asynchronous openings alike. Not for dialogs or Bedrock forms.

| Method | Returns |
|---|---|
| `getView()` | the `MenuView` now open |
| `getPlayer()` | the `Player` |

```java
import fr.maxlego08.menu.api.event.MenuOpenedEvent;
import fr.maxlego08.menu.api.menu.view.MenuView;

@EventHandler
public void onOpened(MenuOpenedEvent event) {
    MenuView view = event.getView();
    logger.info(event.getPlayer().getName() + " opened " + view.getMenuInventory().key().asString() + " on page " + view.getPage());
}
```

### MenuCloseEvent

Fires once when the view of a chest-like menu closes, whatever closed it.

| Method | Returns |
|---|---|
| `getView()` | the `MenuView` that closed |
| `getPlayer()` | the `Player` |
| `getReason()` | the `CloseReason` |

| `CloseReason` | Meaning |
|---|---|
| `CLOSED` | the window was closed: by the player, a close action, another plugin, or an inventory that is not a zMenu one |
| `SWITCH` | another zMenu menu replaced it (another menu, another page, a refresh) |
| `DEATH` | the player died with the menu open |
| `QUIT` | the player left the server with the menu open |
| `OPEN_FAILED` | the view was never shown: the opening was cancelled or failed; the close actions do not run |

`reason.leavesTheMenus()` is true when the player really leaves the menus (neither `SWITCH` nor `OPEN_FAILED`).

```java
import fr.maxlego08.menu.api.event.MenuCloseEvent;

@EventHandler
public void onClose(MenuCloseEvent event) {
    if (!event.getReason().leavesTheMenus()) return;
    sessions.remove(event.getPlayer().getUniqueId());
}
```

### AnimationStartEvent and AnimationEndEvent

`AnimationStartEvent` fires before a slot animation (open, close or idle) plays on an open menu. Cancelled, the animation does not play and the menu is shown complete. `isFreeze()` and `setFreeze(boolean)` control whether the menu ignores clicks while it plays.

`AnimationEndEvent` fires once the animation is over: played to its end, or finished early because another one started, the menu closed or the server stopped. `isCompleted()` is true when every step played in time.

Both give `getPlayer()`, `getInventory()` (the `MenuView`), `getAnimation()` (`api.animation.slot.Animation`) and `getPlayback()` (`AnimationPlayback`).

## Menu items

### MenuItemRemovedEvent

Fires when zMenu removed a menu item that escaped its menu: a player used it, dropped it, placed it, picked it up, clicked it in another inventory… The item is already removed. Cancelling the event only skips the `anti-dupe-actions` of `config.yml`.

It does not fire for zMenu's own clean-up (buttons removed when a menu closes, items left by a crash), nor for a click on a button of the open menu, which is only cancelled.

| Method | Returns |
|---|---|
| `getPlayer()` | the `Player` |
| `getItemStack()` | a copy of the removed item |
| `getSource()` | the `RemovalSource`: `INTERACT`, `INTERACT_ENTITY`, `PLACE`, `CONSUME`, `DROP`, `PICKUP`, `SWAP`, `CLICK` (`id()` gives `interact`, `drop`…) |
| `getLocation()` | where the player was |
| `getMenu()` | the `Key` of the menu the item comes from, or `null` when zMenu no longer knows it |

```java
import fr.maxlego08.menu.api.event.MenuItemRemovedEvent;

@EventHandler
public void onMenuItemRemoved(MenuItemRemovedEvent event) {
    logger.warning(event.getPlayer().getName() + " had a menu item (" + event.getSource().id() + ")");
}
```

### ClickItemUseEvent

Fires when a player clicks with an item that opens a menu (`open-with-item`) or runs actions (the `on-click` mechanic), before its requirements are checked. It does not fire during its cooldown. When cancelled, the item does nothing and no cooldown starts, but an item that opens a menu is still not placed.

| Method | Returns |
|---|---|
| `getPlayer()` | the player |
| `getItemStack()` | a copy of the item in the hand |
| `getHand()` | the hand |
| `getClick()` | `LEFT`, `RIGHT`, `SHIFT_LEFT` or `SHIFT_RIGHT` |
| `getTarget()` | `AIR`, `BLOCK` or `ENTITY` |
| `getMenu()` | the menu to open, or `null` when the item runs actions |
| `getItemId()` | the id of the custom item, or `null` |

```java
import fr.maxlego08.menu.api.event.ClickItemUseEvent;

@EventHandler
public void onClickItemUse(ClickItemUseEvent event) {
    if (event.getMenu() != null && this.isInCombat(event.getPlayer())) event.setCancelled(true);
}
```

## Dialogs and canvases

These three events carry an interaction from `api.dialog.handler`. Each interaction gives `player()`, `dialog()` (the `DialogInventory`), `dialogName()` (`<plugin>:<name>`), `data()` (the `OpenData` the dialog was opened with) and `state(key)` (a value of the canvas state). The events fire before the handlers registered on the dialog; see [Dialogs](./api-dialogs).

### DialogResponseEvent

Fires when a player clicks a button of a zMenu dialog that runs zMenu actions (`custom-click`), once the input values are read and checked. Cancelled, the actions of the button do not run; the dialog's `after-action` still applies.

`getResponse()` returns a `DialogResponse`: `button()` (the button's name: its key under `multi-actions`, `yes` or `no` for a confirmation…) and `inputs()` (the input values by key).

```java
import fr.maxlego08.menu.api.dialog.handler.DialogResponse;
import fr.maxlego08.menu.api.event.DialogResponseEvent;

@EventHandler(ignoreCancelled = true)
public void onResponse(DialogResponseEvent event) {
    DialogResponse response = event.getResponse();
    if (!response.dialogName().equals("zmenu:report")) return;

    String reason = response.inputs().getOrDefault("reason", "");
    if (reason.isBlank()) event.setCancelled(true);
}
```

### CanvasClickEvent

Fires when a player clicks an element of a dialog canvas (a button, an item, the second click of a confirm), before the click handlers and the element's YAML actions. Cancelled, nothing else runs and the dialog is not drawn again.

`getClick()` returns a `CanvasClick`: `element()` (the element's name), `list()` and `entry()` (for an element drawn inside a list), and `refresh()` to draw the dialog again after the click.

### CanvasStateChangeEvent

Fires before a widget or a `canvas-*` action changes a value of the canvas state. Cancelled, the value stays as it was and no `on-change` action runs. A value a plugin sets with `CanvasStateService#set` fires nothing, so a listener that writes the state cannot loop.

`getChange()` returns a `CanvasChange`: `element()` (the widget, empty for an action), `key()`, `previous()` and `value()` (`null` when unset or removed).

```java
import fr.maxlego08.menu.api.event.CanvasStateChangeEvent;

@EventHandler(ignoreCancelled = true)
public void onStateChange(CanvasStateChangeEvent event) {
    if (event.getChange().key().equals("amount") && "0".equals(event.getChange().value())) {
        event.setCancelled(true);
    }
}
```

## Settings

### SettingsChangeEvent

Fires on the global region thread before a `SettingsTransaction` is applied, once its values are valid and its actor allowed. Cancelled, nothing is applied and the commit ends with `SettingsCommitStatus.CANCELLED`. It does not fire for `Settings#reload()`.

| Method | Returns |
|---|---|
| `getSettings()` | the `Settings` being changed |
| `getActor()` | the `CommandSender` making the change, or `null` for plugin code |
| `getBefore()`, `getAfter()` | the `SettingsSnapshot` of the values now and once applied |
| `getChanges()` | the list of `SettingChange` (`setting()`, `oldValue()`, `newValue()`) |
| `cancel(String)`, `getCancelMessage()` | cancels with a reason shown to the actor |

```java
import fr.maxlego08.menu.api.event.SettingsChangeEvent;
import fr.maxlego08.menu.api.settings.SettingChange;
import org.bukkit.entity.Player;

@EventHandler(ignoreCancelled = true)
public void onSettingsChange(SettingsChangeEvent event) {
    if (!(event.getActor() instanceof Player)) return;
    for (SettingChange<?> change : event.getChanges()) {
        if (change.setting().isSensitive()) {
            event.cancel("Change " + change.setting().id() + " from the console.");
            return;
        }
    }
}
```

See [Settings](./api-settings).

## Loading

### InventoryLoadEvent

Fires each time a menu is loaded from its file, zMenu's or an addon's. `getPlugin()` is the plugin that owns the file, `getFile()` the file, `getInventory()` the loaded `Menu`.

```java
import fr.maxlego08.menu.api.event.InventoryLoadEvent;

@EventHandler
public void onInventoryLoad(InventoryLoadEvent event) {
    logger.info("Loaded " + event.getInventory().key().asString() + " from " + event.getFile().getName());
}
```

### ButtonLoadEvent

Fires when a button has been read from a menu file, its options loaded. `getConfiguration()` and `getPath()` give the YAML it was read from, `getButtonLoader()` the `ButtonLoader` of its type, `getButton()` the `Button`, `getButtonManager()` the `ButtonService`.

```java
import fr.maxlego08.menu.api.event.ButtonLoadEvent;

@EventHandler
public void onButtonLoad(ButtonLoadEvent event) {
    if (event.getConfiguration().getBoolean(event.getPath() + ".myaddon-glow")) {
        glowingButtons.add(event.getButton().getName());
    }
}
```

To add a key to every button, prefer a button option (`Registries.BUTTON_OPTION`, see [Extending zMenu](./api-extensions)).

### ButtonLoaderRegisterEvent

Fires once at startup, after zMenu registered its built-in button types. It gives `getButtonManager()`, `getInventoryManager()` and `getPatternManager()`. Register your own button types in `Registries.BUTTON` (see [Buttons](./api-buttons)), not from this event.

### ZMenuItemsLoad

Fires once zMenu's custom items and their mechanics are loaded. `getLoadedItemIds()` gives the item ids, `isReload()` tells a reload from the first load. It extends Bukkit's `Event` directly.

## MenuListener

`fr.maxlego08.menu.api.menu.MenuListener` follows the views of chest-like menus from code, with hooks the events do not have: it can take over how items are written to the inventory (a packet-based inventory, for example). For anything else, prefer the events above.

Every method has a default implementation and runs on the player's thread; the player is `view.getPlayer()`.

| Method | Called |
|---|---|
| `boolean onPlaceItem(MenuView, PlacedItem, boolean antiDupe)` | when an item is placed in a view, before it is written; return `true` if you showed it yourself and the inventory must not be written. `item.isInPlayerInventory()` tells a player inventory slot |
| `boolean onUpdateItem(MenuView, PlacedItem)` | when the item of a placed button is replaced after the view opened (a head texture loaded, for example); same return value |
| `boolean onAnimatePlayerSlot(MenuView, int slot, ItemStack)` | when a slot animation draws in a player inventory slot (0-8 the hotbar, 9-35 the rest; `null` empties it); return `true` if you showed it yourself, and the real item stays in the slot |
| `void onPreOpen(MenuView, MenuOpenRequest)` | before the view is built |
| `void onOpened(MenuView)` | once the view is shown, synchronous and asynchronous openings alike |
| `void onClose(MenuView, CloseReason)` | once when the view closes |
| `void onButtonClick(MenuView, PlacedItem)` | when the player clicks an item of the view, before its handlers run |
| `void onSwitch(MenuView from, MenuView to)` | when another zMenu menu replaces a view, before the old one closes with `CloseReason.SWITCH` |

Register it on the `MenuService`. zMenu removes the listeners of a plugin when it disables; `unregisterInventoryListener` removes one earlier.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.menu.MenuListener;
import fr.maxlego08.menu.api.menu.view.CloseReason;
import fr.maxlego08.menu.api.menu.view.MenuView;
import org.bukkit.plugin.java.JavaPlugin;
import org.jetbrains.annotations.NotNull;

public final class MyAddon extends JavaPlugin {

    @Override
    public void onEnable() {
        MenuPlugin menuPlugin = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
        menuPlugin.getInventoryManager().registerInventoryListener(new MenuListener() {
            @Override
            public void onClose(@NotNull MenuView view, @NotNull CloseReason reason) {
                getLogger().info(view.getPlayer().getName() + " closed a menu: " + reason);
            }
        });
    }
}
```

`getInventoryListeners()` returns the registered listeners.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
The methods take the `MenuView` instead of the player: `addItem` is `onPlaceItem`, `updateItem` is `onUpdateItem`, `onInventoryPreOpen` is `onPreOpen`, `onInventoryPostOpen` is `onOpened`, `onInventoryClose` is `onClose` (now called on every close), `onInventorySwitch` is `onSwitch`. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>
