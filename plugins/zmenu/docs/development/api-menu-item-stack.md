---
title: Items (MenuItem)
description: Read, build and create zMenu items from code, and add your own item components, material loaders and item comparisons
---

# Items (MenuItem)

An item written in a menu file (`material`, `name`, `lore`, `components`...) is loaded into a `MenuItem`. A `MenuItem` is the description of the item; it builds a Bukkit `ItemStack` for a player, with the placeholders of that player.

This page shows how to read and build a `MenuItem`, how to create one in code, and how to extend items with your own components, material loaders and comparisons.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`MenuItemStack` is now `fr.maxlego08.menu.api.item.MenuItem`, and it is read-only: its setters are removed, build items with `MenuItemBuilder`. `InventoryManager#loadItemStack` is replaced by `ItemStackService#load`. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## The `ItemStackService`

`ItemStackService` (`fr.maxlego08.menu.api.item.ItemStackService`) reads, converts and compares zMenu items. Get it from the plugin:

```java
ItemStackService itemStackService = menuPlugin.getItemStackService();
```

| Method | What it does |
|---|---|
| `load(YamlConfiguration configuration, String path, File file)` | Loads the item at `path` (ending with a dot); `file` is named in errors |
| `load(File file, Map<String, Object> map)` | Loads an item from a map of its settings, such as the item of an action |
| `newItem()` | Starts a `MenuItemBuilder` to create an item in code |
| `fromItemStack(ItemStack)` | Turns a Bukkit item into a `MenuItem` (see [Converting an ItemStack](#converting-an-itemstack)) |
| `serialize(ItemStack)` / `deserialize(String)` | Writes an item as base64 and reads it back |
| `applyPlayerHead(ItemStack, Button, Player, Placeholders)` | Gives a head the skin named by the `player-head` of a button |
| `getVerification(String name)` | Finds an item comparison (`ItemStackSimilar`) by name |

Load an item from your own file:

```java
import fr.maxlego08.menu.api.item.MenuItem;
import org.bukkit.configuration.file.YamlConfiguration;

import java.io.File;

File file = new File(getDataFolder(), "rewards.yml");
YamlConfiguration configuration = YamlConfiguration.loadConfiguration(file);
MenuItem reward = menuPlugin.getItemStackService().load(configuration, "daily-reward.item.", file);
```

The section uses the same keys as the items of menus, see [Items](../configurations/items/item).

## Reading a `MenuItem`

In a button, the item configured in YAML is returned by `Button#getItemStack()` (nullable). Every setting has a getter: `getMaterial()`, `getAmount()`, `isGlowing()`, `getModelID()`, `getFlags()`, `getEnchantments()`, `getItemComponents()`, `getItemRarity()`, `getItemModel()`...

`MenuItem` never changes once it is built. To change an item, make a copy:

| Method | Result |
|---|---|
| `toBuilder()` | A `MenuItemBuilder` holding a copy of the item; the item itself does not change |
| `with(ItemComponent component)` | A copy of the item with the component added |

```java
MenuItem renamed = item.toBuilder().displayName("<gold>Daily reward").build();
MenuItem singleStack = item.with(new MaxStackSizeComponent(ResolvableInt.of(1)));
```

### Name and lore as written

The name and the lore are compiled once into MiniMessageFlow templates. Read the text as written from the template:

```java
import fr.maxlego08.menu.api.text.TextService;
import fr.maxlego08.menu.hooks.minimessageflow.Template;

import java.util.List;

Template name = item.getDisplayNameTemplate(null);
String nameAsWritten = name == null ? null : name.source();
List<String> loreAsWritten = TextService.sources(item.getLoreTemplate(null));
```

- `getDisplayNameTemplate(String locale)` returns the name of a locale (`player.getLocale()`), or the default name when the locale has no translation. It returns `null` when the item has no name; pass `null` for the default name.
- `getLoreTemplate(String locale)` returns a `TemplateList`, empty when the item has no lore.
- `getDurability()` returns the durability as a `TextTemplate` (nullable); `parseDurability(player)` and `parseAmount(player)` give the values for a player.

To render templates yourself, see [Text and placeholders](./api-text).

### Static items

`isStatic()` is true when the built item is the same for every player and every build: no placeholder, no translation, no target player, and only static components. zMenu builds a static item once and gives a copy of it afterwards (when the item cache is enabled in `config.yml`). `getCacheItemStack()` returns that cached item, or `null`.

## Building an `ItemStack`

| Method | Use |
|---|---|
| `build(Player player)` | Builds the item for a player |
| `build(Player player, boolean useCache)` | `useCache` lets zMenu reuse cached placeholder values and the cached item of a static item |
| `build(Player player, boolean useCache, Placeholders placeholders)` | Same, with your own placeholders |
| `build(BuildContext context)` | Builds from a context (player, cache, placeholders, base item) |

Placeholders registered in a `Placeholders` are written `%name%` in the item:

```java
import fr.maxlego08.menu.api.text.Placeholders;
import org.bukkit.inventory.ItemStack;

Placeholders placeholders = new Placeholders();
placeholders.register("price", "1000");
placeholders.register("stock", "42");

ItemStack itemStack = button.getItemStack().build(player, false, placeholders);
```

```yaml
item:
  material: DIAMOND
  name: "<aqua>Diamond"
  lore:
    - "<gray>Price: <gold>%price%"
    - "<gray>Stock: <white>%stock%"
```

For player input (a name typed in chat, a sign...), use `placeholders.registerRaw(key, value)` so the value is shown as written and not read as MiniMessage. More in [Text and placeholders](./api-text).

## Creating an item in code: `MenuItemBuilder`

`ItemStackService#newItem()` returns a `MenuItemBuilder`. It has one method per item setting, named like the setting:

```java
import fr.maxlego08.menu.api.item.MenuItem;
import fr.maxlego08.menu.api.item.component.builtin.MaxStackSizeComponent;
import fr.maxlego08.menu.api.resolvable.lang.ResolvableInt;
import org.bukkit.Material;
import org.bukkit.inventory.ItemFlag;

import java.util.List;

MenuItem item = menuPlugin.getItemStackService().newItem()
        .material(Material.DIAMOND)
        .amount("%stock%")
        .displayName("<aqua>Shop")
        .lore(List.of("<gray>Price: <gold>%price%", "<yellow>Click to buy"))
        .glowing(true)
        .flags(List.of(ItemFlag.HIDE_ATTRIBUTES))
        .component(new MaxStackSizeComponent(ResolvableInt.of(64)))
        .build();
```

Main methods: `material(String)`, `material(Material)`, `amount(String)`, `displayName(String)`, `lore(List<String>)`, `loreWrap(int)`, `translatedDisplayName(Map<String, String>)`, `translatedLore(Map<String, List<String>>)`, `glowing(boolean)`, `modelId(int)`, `modelId(String)`, `itemModel(String)`, `itemModel(NamespacedKey)`, `tooltipStyle(String)`, `enchantments(Map<Enchantment, Integer>)`, `flags(List<ItemFlag>)`, `attributes(List<AttributeWrapper>)`, `itemRarity(MenuItemRarity)`, `centerName(boolean)`, `centerLore(boolean)`, `loreType(LoreType)`, `url(String)`, `targetPlayer(String)`, `durability(int)`, `component(ItemComponent)`. `material` accepts the same values as a menu file, including `<loader>:<value>` (see [Material loaders](#material-loaders)).

<CalloutContainer type="warning">

<CalloutTitle>A builder builds once</CalloutTitle>

<CalloutDescription>
After `build()`, the builder throws an `IllegalStateException` if you use it again. Call `newItem()` or `toBuilder()` for every new item.
</CalloutDescription>

</CalloutContainer>

## Converting an `ItemStack`

`fromItemStack(ItemStack)` turns a Bukkit item into a `MenuItem`, with one item component for every setting the item changes. It returns a `MenuItemStackConversion` record:

- `menuItemStack()`: the menu item.
- `unsupportedComponents()`: the components that could not be expressed; then the item is kept whole as `base64:` so that nothing is lost.
- `isReadable()`: true when no component forced the `base64:` fallback.

Write the result in a file with `MenuItem#serialize(ConfigurationSection)`:

```java
import fr.maxlego08.menu.api.item.MenuItemStackConversion;

MenuItemStackConversion conversion = menuPlugin.getItemStackService().fromItemStack(player.getInventory().getItemInMainHand());
if (!conversion.isReadable()) {
    getLogger().warning("Saved as base64, unsupported: " + conversion.unsupportedComponents());
}
conversion.menuItemStack().serialize(configuration.createSection("item"));
configuration.save(file);
```

## Item components

Item components are the entries of the `components` section of an item (see [Item components](../configurations/items/components)). Each entry is read by an `ItemComponentLoader`, which returns an `ItemComponent`; the component is applied to the `ItemStack` at every build.

- `ItemComponent` (`api.item.ItemComponent`): abstract class with `apply(BuildContext, ItemStack, Player)`, `isStatic()`, `serialize()` and `getParentLoader()` (`null` for a component created in code).
- `ItemComponentLoader` (`api.item.component.ItemComponentLoader`): reads a component from YAML; `fromItemStack(ItemStack)` reads it back from an item for `ItemStackService#fromItemStack`.
- Built-in components are in `fr.maxlego08.menu.api.item.component.builtin` (`MaxStackSizeComponent`, `ItemNameComponent`, `LoreComponent`, `EnchantmentGlintOverrideComponent`, `ToolComponent`...), with mob variants in `builtin.variant.*`. You can create them in code and add them with `MenuItemBuilder#component` or `MenuItem#with`.
- Loaders are registered in `Registries.ITEM_COMPONENT`. `menuPlugin.getComponentsManager()` returns the `ItemComponentService`: `getLoader(String name)` and `getLoaders()`.

### Example: a custom component

This component writes a shop id and a price in the persistent data of the item. Its YAML:

```yaml
item:
  material: EMERALD
  components:
    "myaddon:shop-tag":
      id: "%shop_id%"
      price: 250
```

The component holds resolvables, so `%shop_id%` is resolved for each player:

```java
package com.example.myaddon.component;

import fr.maxlego08.menu.api.item.BuildContext;
import fr.maxlego08.menu.api.item.ItemComponent;
import fr.maxlego08.menu.api.resolvable.Resolvable;
import fr.maxlego08.menu.api.resolvable.lang.ResolvableInt;
import fr.maxlego08.menu.api.resolvable.lang.ResolvableString;
import org.bukkit.NamespacedKey;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.bukkit.persistence.PersistentDataType;
import org.bukkit.plugin.Plugin;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.util.LinkedHashMap;
import java.util.Map;

public class ShopTagComponent extends ItemComponent {

    private final NamespacedKey idKey;
    private final NamespacedKey priceKey;
    private final ResolvableString id;
    private final ResolvableInt price;

    public ShopTagComponent(Plugin plugin, ResolvableString id, ResolvableInt price) {
        this.idKey = new NamespacedKey(plugin, "shop_id");
        this.priceKey = new NamespacedKey(plugin, "shop_price");
        this.id = id;
        this.price = price;
    }

    @Override
    public void apply(@NotNull BuildContext context, @NotNull ItemStack itemStack, @Nullable Player player) {
        String shopId = Resolvable.resolveOrDefault(context, this.id, "default");
        int shopPrice = Resolvable.resolveOrDefault(context, this.price, 0);
        itemStack.editMeta(meta -> {
            meta.getPersistentDataContainer().set(this.idKey, PersistentDataType.STRING, shopId);
            meta.getPersistentDataContainer().set(this.priceKey, PersistentDataType.INTEGER, shopPrice);
        });
    }

    @Override
    public boolean isStatic() {
        return this.id.isStatic() && this.price.isStatic();
    }

    @Override
    public @Nullable Object serialize() {
        Map<String, Object> map = new LinkedHashMap<>();
        map.put("id", this.id.serialize());
        map.put("price", this.price.serialize());
        return map;
    }
}
```

The loader is owned by your plugin, so its name in YAML is `<your plugin name in lower case>:shop-tag`:

```java
package com.example.myaddon.component;

import fr.maxlego08.menu.api.item.ItemComponent;
import fr.maxlego08.menu.api.item.MenuItemStackContext;
import fr.maxlego08.menu.api.item.component.ItemComponentLoader;
import fr.maxlego08.menu.api.resolvable.lang.ResolvableString;
import org.bukkit.configuration.ConfigurationSection;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.plugin.Plugin;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;

public class ShopTagComponentLoader extends ItemComponentLoader {

    private final Plugin plugin;

    public ShopTagComponentLoader(@NotNull Plugin plugin) {
        super("shop-tag", plugin);
        this.plugin = plugin;
    }

    @Override
    public @Nullable ItemComponent load(@NotNull MenuItemStackContext context, @NotNull File file, @NotNull YamlConfiguration configuration,
                                        @NotNull String path, @Nullable ConfigurationSection componentSection) {
        if (componentSection == null) return null;
        String id = componentSection.getString("id");
        if (id == null) return null;
        return new ShopTagComponent(this.plugin, ResolvableString.auto(id), this.asResolvableInt(componentSection, "price", 0));
    }
}
```

Register the loader from your plugin's `onLoad`:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.registry.Registries;

@Override
public void onLoad() {
    MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
    zMenu.registerAddon(this, context -> context.registry(Registries.ITEM_COMPONENT).register(new ShopTagComponentLoader(this)));
}
```

<CalloutContainer type="tip">

<CalloutTitle>Static or dynamic</CalloutTitle>

<CalloutDescription>
A component of another plugin is dynamic by default: the item is then built again at every render. Override `isStatic()` when the component gives the same result for every player, so the item can be cached.
</CalloutDescription>

</CalloutContainer>

A loader constructed with `super(name)` only (no plugin) is a Minecraft component: it is known as `name` and `minecraft:name`. Loaders can also be registered with `@AutoComponentLoader`, see [Extensions](./api-extensions) and [Services and registries](./api-services).

## Material loaders

A material written `<prefix>:<value>` (`itemsadder:ruby`, `hdb:1234`, `base64:...`) is built by the `MaterialLoader` registered under that prefix in `Registries.MATERIAL_LOADER`. `load(...)` receives the part after the prefix:

```java
import fr.maxlego08.menu.api.item.MaterialLoader;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

public class GemMaterialLoader extends MaterialLoader {

    private final GemRegistry gems;

    public GemMaterialLoader(GemRegistry gems) {
        super("gems");
        this.gems = gems;
    }

    @Override
    public @Nullable ItemStack load(@NotNull Player player, @Nullable YamlConfiguration configuration, @NotNull String path, @NotNull String materialString) {
        return this.gems.createItem(materialString);
    }

    @Override
    public boolean isCacheable() {
        return true;
    }
}
```

`GemRegistry` stands for your own plugin's code. With this loader, `material: "gems:ruby"` works in every menu. Return `true` from `isCacheable()` only when `load` ignores the player and always gives the same item for the same value; return `null` when the item does not exist (yet). Register it with `context.registry(Registries.MATERIAL_LOADER).register(...)` or `@AutoMaterialLoader`.

## Item comparisons

An `ItemStackSimilar` (`api.item.ItemStackSimilar`) compares two items. They are registered in `Registries.ITEM_VERIFICATION` by name: `full`, `material`, `name`, `lore`, `modelId`, `itemModel`. A file names a comparison, for example the `verification` of the `check-inventory` requirement. Find one with `ItemStackService#getVerification(name)`.

```java
import fr.maxlego08.menu.api.item.ItemStackSimilar;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

public class MaterialAndAmountSimilar implements ItemStackSimilar {

    @Override
    public @NotNull String getName() {
        return "material-amount";
    }

    @Override
    public boolean isSimilar(@NotNull ItemStack itemStackA, @NotNull ItemStack itemStackB) {
        return itemStackA.getType() == itemStackB.getType() && itemStackA.getAmount() == itemStackB.getAmount();
    }
}
```

Register it with `context.registry(Registries.ITEM_VERIFICATION).register(...)` or `@AutoItemStackSimilar`.

The `ItemVerification` enum (`MODELID`, `SIMILAR`, `MATERIAL`) is a different setting: the `verification` of the `take-item` action and of the `item` requirement.

## Custom items and mechanics

zMenu custom items (see [Custom items](../configurations/items/custom-items) and [Mechanics](../configurations/items/mechanics)) are reached with `menuPlugin.getItemManager()`, a `CustomItemService` (`api.item.custom`): `isCustomItem(ItemStack)`, `getItemId(ItemStack)`, `getItemIds()`, `giveItem(Player, String)`, `getMechanicFactory(String)`.

A mechanic is a `MechanicFactory<T extends Mechanic<?>>` (`api.item.custom.mechanic`) registered in `Registries.MECHANIC` under its id. Its `parse(MenuPlugin, String itemId, ConfigurationSection mechanicSection, YamlConfiguration, File, String path)` returns the `Mechanic` of one item, which you keep with `addToImplemented(mechanic)`. Bukkit listeners of the mechanic extend `MechanicListener` and are registered with `CustomItemService#registerListeners(plugin, mechanicId, listener)`.

## Resolvables

Values of components and requirements that can hold placeholders are resolvables (`fr.maxlego08.menu.api.resolvable`): `ResolvableInt`, `ResolvableString`, `ResolvableBoolean`, `ResolvableDouble`... (in `resolvable.lang`) and Bukkit types in `resolvable.bukkit`.

```java
import fr.maxlego08.menu.api.resolvable.Resolvable;
import fr.maxlego08.menu.api.resolvable.lang.ResolvableInt;

ResolvableInt fixed = ResolvableInt.of(5);
ResolvableInt fromPlaceholder = ResolvableInt.of("%player_level%");
ResolvableInt fromConfig = ResolvableInt.auto(configuration.getString("amount", "1"));

int amount = Resolvable.resolveOrDefault(buildContext, fromPlaceholder, 1);
```

- `resolve(BuildContext)` returns the value for the context, or `null` when it cannot be read.
- `Resolvable.resolveOrDefault(context, resolvable, default)` returns the default for a `null` resolvable or value.
- `isDynamic()` is true when the resolvable holds an expression; otherwise `getResolvedValue()` returns the fixed value without a context.
- `isStatic()` is true for a fixed value or an expression without placeholders.
- `serialize()` returns the value as written, to save it.

For example, `ItemPermissible#getAmount()` (the `item` requirement) returns a `ResolvableInt`.

## Javadoc

All the types of this page: [zmenu-api 1.2.0.0 Javadoc](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).
