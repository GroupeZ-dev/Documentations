---
title: Custom Buttons
description: Create your own button types for zMenu 1.2.0.0, load them from menu files and register them in the button registry.
---

# Custom Buttons

A button type is what a menu file names with `type:`. zMenu ships `none`, `next`, `previous`, `back`, `home`, `inventory`, `jump`, `switch`… and an addon can add its own. A button type has two parts:

1. a `Button`: what the button does once the menu is open (render, click, open, close);
2. a `ButtonLoader`: reads the button's section of the menu file and creates the `Button`.

The loader is registered in the `Registries.BUTTON` registry.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`ButtonManager#register` is gone: loaders go in `Registries.BUTTON`. `InventoryEngine` is now `MenuView`, `ButtonLoader#load` also exists with a `LoadContext`, and a loader changes the button defaults with `buttonDefaults(ButtonDefaults)`. See [Migrating to 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## The `Button` class

`fr.maxlego08.menu.api.button.Button` is an abstract class. Extend it and override only what your button needs. Everything a menu file sets on any button (item, slots, page, actions, requirements, messages, sound, `else` button…) is read by zMenu after your loader, so your button gets it for free.

The class hierarchy is `SlotButton` (slots and page) → `PerformButton` (commands) → `PermissibleButton` (permissions, `else` button) → `PlaceholderButton` (placeholder conditions) → `Button`.

### Override points

| Method | Called when |
|---|---|
| `onRender(Player, MenuView)` | the button is drawn, if it has a special render (`hasSpecialRender()`, `true` by default for a button with several slots) or `hasCustomRender()` returns `true` |
| `getCustomItemStack(Player, boolean useCache, Placeholders)` | zMenu builds the item of a button drawn the normal way |
| `getDisplayButton(MenuView, Player)` | before each render: return another `Button` to draw instead, or `null` to draw nothing |
| `hasPermission()` / `checkPermission(Player, MenuView, Placeholders)` | before the render: when `hasPermission()` is `true` and `checkPermission` returns `false`, the `else` button is drawn instead |
| `onClick(Player, InventoryClickEvent, MenuView, int slot, Placeholders)` | any click on the button |
| `onLeftClick`, `onRightClick`, `onMiddleClick` `(Player, InventoryClickEvent, MenuView, int slot)` | a click of that type on the button |
| `onInventoryOpen(Player, MenuView, Placeholders)` | the menu opens, before the buttons are drawn |
| `onInventoryClose(Player, MenuView)` | the menu closes |
| `onInventoryClick(InventoryClickEvent, Player, MenuView)` | any click in the open menu, on any slot |
| `onDrag(InventoryDragEvent, Player, MenuView)` | a drag in the open menu |
| `onAnvilTextChange(Player, AnvilMenuView, TextChange, Placeholders)` | the player types in an anvil menu |
| `isClickable()` | `false` draws the item without click handlers |
| `isPermanent()` | `true` shows the button on every page |
| `isDraggable()` | `true` lets players drag items into the button's slots |
| `allowsTemporaryItems()` | `true` lets an opening animation draw over the button |
| `serializeProperties(ConfigurationSection)` | the button is written back to a file; the default throws `UnsupportedOperationException` |

`MenuView` (`fr.maxlego08.menu.api.menu.view`) is the open menu: `getPage()`, `getMaxPage()`, `getButtons()`, `getMenuInventory()`, `addItem(slot, item)`, `displayFinalButton(button, placeholders, slots...)`, `cancel(slot)`, `close(CloseReason)`. See [Inventories](./api-inventory).

<CalloutContainer type="warning">

<CalloutTitle>Call super.onClick</CalloutTitle>

<CalloutDescription>
The default `onClick` runs what the menu file configured: click requirements, `actions`, `messages`, `sound`, `close-inventory`, commands and the button options. If you override it, call `super.onClick(player, event, inventory, slot, placeholders)` first, unless you really want to skip them.
</CalloutDescription>

</CalloutContainer>

### Actions and requirements of a button

A button's actions and requirements run in a `MenuContext` (`fr.maxlego08.menu.api.menu.context`). zMenu builds it for you on a click. To run them yourself, build one from the view:

```java
MenuContext context = MenuContext.of(inventory, player, this, placeholders, MenuTrigger.CLICK);
Action.runAll(this.getActions(), context);
```

See [Actions](./api-actions) and [Requirements](./api-requirements).

## Placeholders given to a button

Every method that takes a `Placeholders` (`fr.maxlego08.menu.api.text.Placeholders`) gives you the values of this menu:

- `onInventoryOpen` gets the placeholders of the opening: `page`, `maxPage` and `max-page`, plus the values of the opening's `OpenData`, read as `%open_<key>%`.
- `getCustomItemStack` and `checkPermission` get the placeholders the button is drawn with.
- `onClick` gets a child of the placeholders the item was drawn with: what you register there is dropped after the click.

Add your own values with `register(key, value)`, or `registerRaw(key, value)` for text a player typed (it is never read as MiniMessage or placeholders). Use `child()` to add values without changing the caller's placeholders:

```java
@Override
public @NotNull ItemStack getCustomItemStack(@NotNull Player player, boolean useCache, @NotNull Placeholders placeholders) {
    Placeholders local = placeholders.child();
    local.register("warp_world", this.location.getWorld().getName());
    return super.getCustomItemStack(player, false, local);
}
```

The item of the menu file can then use `%warp_world%` in its name and lore. See [Text and placeholders](./api-text).

## The `ButtonLoader` class

`fr.maxlego08.menu.api.button.ButtonLoader` is an abstract class. Its constructor takes your plugin, the type name, and optional aliases:

```java
public ButtonLoader(Plugin plugin, String name, String... aliases)
```

The name is what menu files write in `type:`. It is read like a key (`ZMenuKeys.parse`): case is ignored, `-` and spaces are read as `_`, and a name without a namespace belongs to `zmenu`. `example_warp`, `Example-Warp` and `zmenu:example_warp` are the same type. Prefix your names with your plugin's name to avoid clashes. `key()` returns the key of the name and `aliases()` the keys of the aliases.

### Loading the button

zMenu calls `load(LoadContext)`. By default it calls the abstract method `load(YamlConfiguration, String, DefaultButtonValue)` with the file, the path of the section (ending with a dot) and a copy of the button defaults. For most buttons, implementing that method is enough:

```java
@Override
public @Nullable Button load(@NotNull YamlConfiguration configuration, @NotNull String path, @NotNull DefaultButtonValue defaultButtonValue) {
    int amount = configuration.getInt(path + "amount", 1);
    return new MyButton(amount);
}
```

Override `load(LoadContext)` when you need more than the file and the path. `LoadContext` (`fr.maxlego08.menu.api.config.load`) gives:

| Method | What it gives |
|---|---|
| `configuration()`, `path()` | the whole file, and the path of the section (ending with a dot) |
| `section()` | the button's section, or `null` |
| `file()`, `owner()`, `plugin()` | the file, the plugin it belongs to, zMenu |
| `registries()` | the registries, to read other types |
| `menu()`, `buttonDefaults()` | the menu being loaded and the button defaults, when there are |
| `report()` | a `LoadReporter` (`warn`, `error`) that logs with the file and the path |
| `child(key)`, `at(path)` | the context of another section of the same file |

When you override `load(LoadContext)`, zMenu no longer calls the other `load`; you still have to implement it, and it can return `null`.

Return `null` when the section is invalid: the button is not added and the rest of the menu loads. Report why with `context.report().error(...)` first.

The common keys (`slot`, `slots`, `page`, `item`, `actions`, `click-requirement`, `view-requirement`, `else`…) are read by zMenu after your loader: only read your own keys.

A button without keys of its own needs no loader class: `fr.maxlego08.menu.api.loader.NoneLoader` creates it with its public constructor taking your plugin, or else its no-argument constructor.

```java
new NoneLoader(this, OnlinePlayersButton.class, "example_online_players")
```

### Button defaults

The defaults are what a button gets when its section does not set it: slot, page, slots, `is-permanent`, `update-on-click`, `close-inventory`, `refresh-on-click`, `use-cache`, player head… They come from the menu, a pattern or a parent button. A type changes them by overriding `buttonDefaults(ButtonDefaults)`, called before `load`. `ButtonDefaults` is an immutable record; `toValue()` gives a mutable `DefaultButtonValue` and `ButtonDefaults.from(value)` turns it back. zMenu's `next` button is permanent unless its section says otherwise:

```java
@Override
public @NotNull ButtonDefaults buttonDefaults(@NotNull ButtonDefaults defaults) {
    DefaultButtonValue value = defaults.toValue();
    value.setPermanent(true);
    return ButtonDefaults.from(value);
}
```

Changing the `DefaultButtonValue` given to `load` has no effect on what zMenu reads afterwards: use `buttonDefaults`.

## Registering the loader

Register the loader from your plugin's `onLoad` with `MenuPlugin#registerAddon`. Everything registered through the context belongs to your plugin and is removed when it disables. Called from `onLoad`, the callback runs after zMenu registered its own types and before it reads its menus, so zMenu's own menu files can use your type from their first load.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.registry.Registries;
import net.kyori.adventure.key.Key;
import org.bukkit.plugin.java.JavaPlugin;

public final class WarpsPlugin extends JavaPlugin {

    @Override
    public void onLoad() {
        MenuPlugin zMenu = (MenuPlugin) this.getServer().getPluginManager().getPlugin("zMenu");
        if (zMenu == null) return;

        zMenu.registerAddon(this, context -> {
            WarpButtonLoader loader = new WarpButtonLoader(this);
            context.registry(Registries.BUTTON).register(loader, loader.aliases().toArray(Key[]::new));
        });
    }
}
```

Your plugin must depend on zMenu (`depend: [zMenu]`) so that zMenu is loaded first. Pass the aliases to `register`: the registry does not read them from the loader.

You can also register later, from `onEnable`, through the `RegistryManager`. Entries registered with your plugin as owner are removed when it disables:

```java
RegistryManager registries = zMenu.getInventoryManager().getRegistries();
WarpButtonLoader loader = new WarpButtonLoader(this);
registries.writable(Registries.BUTTON).register(this, loader, loader.aliases());
```

A name or alias already taken throws a `RegistrationException`. To change a built-in type, use `replace` or `compose` instead of `register`: the previous type comes back when your plugin disables.

### `@AutoButtonLoader`

Instead of registering each loader, annotate it with `fr.maxlego08.menu.api.annotation.AutoButtonLoader`, add zMenu's annotation processor to your build, and call `context.registerAutoClasses()` in `registerAddon` (or `MenuPlugin#registerAutoClasses(this)` from `onEnable`):

```kotlin
dependencies {
    compileOnly("fr.maxlego08.menu:zmenu-api:1.2.0.0")
    annotationProcessor("fr.maxlego08.menu:zmenu-processor:1.2.0.0")
}
```

```java
@AutoButtonLoader
public class WarpButtonLoader extends ButtonLoader {

    public WarpButtonLoader(Plugin plugin) {
        super(plugin, "example_warp", "example_teleport");
    }

    // load(...) as below
}
```

The class is built with a constructor taking the `MenuPlugin`, your plugin class, a `Plugin`, or nothing. Its name and aliases are registered, owned by your plugin. Failures and name clashes are listed in the returned `AutoRegistration#failures()` instead of being thrown.

## Complete example: a warp button

The loader reads a location from the button's section:

```java
package com.example.warps;

import fr.maxlego08.menu.api.button.Button;
import fr.maxlego08.menu.api.button.ButtonLoader;
import fr.maxlego08.menu.api.button.DefaultButtonValue;
import fr.maxlego08.menu.api.config.load.LoadContext;
import org.bukkit.Bukkit;
import org.bukkit.Location;
import org.bukkit.World;
import org.bukkit.configuration.ConfigurationSection;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.plugin.Plugin;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

public class WarpButtonLoader extends ButtonLoader {

    public WarpButtonLoader(Plugin plugin) {
        super(plugin, "example_warp", "example_teleport");
    }

    @Override
    public @Nullable Button load(@NotNull LoadContext context) {
        ConfigurationSection section = context.section();
        if (section == null) return null;

        String worldName = section.getString("world", "world");
        World world = Bukkit.getWorld(worldName);
        if (world == null) {
            context.report().error("The world " + worldName + " does not exist");
            return null;
        }

        Location location = new Location(world, section.getDouble("x"), section.getDouble("y", 64), section.getDouble("z"),
                (float) section.getDouble("yaw"), (float) section.getDouble("pitch"));
        return new WarpButton(location);
    }

    @Override
    public @Nullable Button load(@NotNull YamlConfiguration configuration, @NotNull String path, @NotNull DefaultButtonValue defaultButtonValue) {
        return null;
    }
}
```

The button teleports the player after the configured actions ran:

```java
package com.example.warps;

import fr.maxlego08.menu.api.button.Button;
import fr.maxlego08.menu.api.menu.view.MenuView;
import fr.maxlego08.menu.api.text.Placeholders;
import org.bukkit.Location;
import org.bukkit.entity.Player;
import org.bukkit.event.inventory.InventoryClickEvent;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

public class WarpButton extends Button {

    private final Location location;

    public WarpButton(Location location) {
        this.location = location;
    }

    @Override
    public @NotNull ItemStack getCustomItemStack(@NotNull Player player, boolean useCache, @NotNull Placeholders placeholders) {
        Placeholders local = placeholders.child();
        local.register("warp_world", this.location.getWorld().getName());
        return super.getCustomItemStack(player, false, local);
    }

    @Override
    public boolean hasPermission() {
        return true;
    }

    @Override
    public boolean checkPermission(@NotNull Player player, @NotNull MenuView inventory, @NotNull Placeholders placeholders) {
        return super.checkPermission(player, inventory, placeholders) && this.location.isWorldLoaded();
    }

    @Override
    public void onClick(@NotNull Player player, @NotNull InventoryClickEvent event, @NotNull MenuView inventory, int slot, @NotNull Placeholders placeholders) {
        super.onClick(player, event, inventory, slot, placeholders);
        player.closeInventory();
        player.teleportAsync(this.location);
    }
}
```

When the world is not loaded, `checkPermission` returns `false` and the `else` button of the section is drawn instead.

In a menu file:

```yaml
items:
  spawn:
    type: example_warp
    slot: 13
    world: world
    x: 0
    y: 100
    z: 0
    item:
      material: ENDER_PEARL
      name: "<light_purple>Spawn"
      lore:
        - "<gray>World: %warp_world%"
    else:
      slot: 13
      item:
        material: BARRIER
        name: "<red>Spawn is not available"
```

## Built-in button types

`fr.maxlego08.menu.api.button.type` holds the abstract classes of zMenu's own buttons. zMenu implements them; use them to recognise a button, for example in `view.getButtons()`:

| Class | Type | What it gives |
|---|---|---|
| `NextButton` | `next` | |
| `PreviousButton` | `previous` | |
| `BackButton` | `back` | |
| `HomeButton` | `home` (extends `BackButton`) | |
| `InventoryButton` | `inventory` | `getInventory()`, `getArguments()`, `getToPage()` |
| `SwitchButton` | `switch` | `getPlaceholder()`, `getButtons()` |
| `ItemDragButton` | `item_drag` | |

For a button showing a list over several pages, extend `PaginateButton`: see [Paginated buttons](./api-paginate-button).

## Finding loaders: `ButtonService`

`MenuPlugin#getButtonManager()` returns the `ButtonService`. It reads the registries and keeps these lookups:

| Method | What it does |
|---|---|
| `getLoaders()` | every registered `ButtonLoader` |
| `getLoader(String)` | the loader of a type name or alias |
| `getActionLoader(String)`, `getPermission(String)` | the loader of an action or a permissible |
| `loadActions(...)`, `loadRequirements(...)`, `loadRequirement(...)`, `loadPermissible(...)` | read actions and requirements from your own files |
| `getLoaderButton(MenuPlugin, File, int size, Map)` | a `Loader<Button>` that reads a whole button section, like a menu does |

To read the registry directly: `zMenu.getInventoryManager().getRegistries().registry(Registries.BUTTON)`.

## Button options

A button option adds behaviour to every button, whatever its type: zMenu creates a new instance of each registered option for each button it loads, calls `loadButton` with the button's section, and `onClick` after each click (from `Button#onClick`).

```java
package com.example.warps;

import fr.maxlego08.menu.api.button.Button;
import fr.maxlego08.menu.api.button.ButtonOption;
import fr.maxlego08.menu.api.button.ButtonService;
import fr.maxlego08.menu.api.config.Loader;
import fr.maxlego08.menu.api.item.MenuItem;
import fr.maxlego08.menu.api.menu.MenuService;
import fr.maxlego08.menu.api.menu.view.MenuView;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.entity.Player;
import org.bukkit.event.inventory.InventoryClickEvent;
import org.bukkit.plugin.Plugin;

import java.io.File;

public class ClickLogOption implements ButtonOption {

    private final Plugin plugin;
    private boolean enabled;

    public ClickLogOption(Plugin plugin) {
        this.plugin = plugin;
    }

    @Override
    public String getName() {
        return "click-log";
    }

    @Override
    public Plugin getPlugin() {
        return this.plugin;
    }

    @Override
    public void loadButton(Button button, YamlConfiguration configuration, String path, MenuService inventoryManager,
                           ButtonService buttonManager, Loader<MenuItem> itemStackLoader, File file) {
        this.enabled = configuration.getBoolean(path + "click-log", false);
    }

    @Override
    public void onClick(Button button, Player player, InventoryClickEvent event, MenuView inventoryEngine, int slot, boolean isSuccess) {
        if (this.enabled) {
            this.plugin.getLogger().info(player.getName() + " clicked " + button.getName());
        }
    }
}
```

Register the class, not an instance, in `Registries.BUTTON_OPTION` with a `ButtonOptionType`:

```java
zMenu.registerAddon(this, context -> {
    context.registry(Registries.BUTTON_OPTION).register(ButtonOptionType.of(this, ClickLogOption.class));
});
```

`ButtonOptionType.of(plugin, class)` keys the option by your plugin's name and the class name. zMenu builds each instance with a public constructor taking a `Plugin` (it gets the plugin of the `ButtonOptionType`), or else a public no-argument constructor. A class with neither is skipped, with one warning per class in the console. Override `serialize(Button, ConfigurationSection)` to write your keys back when a button is saved.

Options are given to the buttons of the menus loaded after the registration: register them from `onLoad`.

## Item rules

Item rules (the `rule` section of an `item_drag` button, the `item-rule` requirement) are registered in `Registries.RULE`: see [Requirements](./api-requirements).

## Next steps

- [Paginated buttons](./api-paginate-button)
- [Custom actions](./api-actions)
- [Requirements](./api-requirements)
- [Events](./api-events)
