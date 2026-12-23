---
title: Items (MenuItem)
description: Lire, construire et créer des items zMenu depuis le code, et ajouter vos propres composants d'item, chargeurs de matériaux et comparaisons d'items
---

# Items (MenuItem)

Un item écrit dans un fichier de menu (`material`, `name`, `lore`, `components`...) est chargé dans un `MenuItem`. Un `MenuItem` est la description de l'item : il construit un `ItemStack` Bukkit pour un joueur, avec les placeholders de ce joueur.

Cette page explique comment lire et construire un `MenuItem`, comment en créer un dans le code, et comment étendre les items avec vos propres composants, chargeurs de matériaux et comparaisons.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`MenuItemStack` s'appelle maintenant `fr.maxlego08.menu.api.item.MenuItem`, et il est en lecture seule : ses setters sont supprimés, construisez les items avec `MenuItemBuilder`. `InventoryManager#loadItemStack` est remplacé par `ItemStackService#load`. Voir la [migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Le `ItemStackService`

`ItemStackService` (`fr.maxlego08.menu.api.item.ItemStackService`) lit, convertit et compare les items de zMenu. Récupérez-le depuis le plugin :

```java
ItemStackService itemStackService = menuPlugin.getItemStackService();
```

| Méthode | Rôle |
|---|---|
| `load(YamlConfiguration configuration, String path, File file)` | Charge l'item situé à `path` (qui finit par un point) ; `file` est cité dans les erreurs |
| `load(File file, Map<String, Object> map)` | Charge un item depuis une map de ses paramètres, comme l'item d'une action |
| `newItem()` | Démarre un `MenuItemBuilder` pour créer un item dans le code |
| `fromItemStack(ItemStack)` | Transforme un item Bukkit en `MenuItem` (voir [Convertir un ItemStack](#convertir-un-itemstack)) |
| `serialize(ItemStack)` / `deserialize(String)` | Écrit un item en base64 et le relit |
| `applyPlayerHead(ItemStack, Button, Player, Placeholders)` | Donne à une tête le skin indiqué par le `player-head` d'un bouton |
| `getVerification(String name)` | Trouve une comparaison d'items (`ItemStackSimilar`) par son nom |

Charger un item depuis votre propre fichier :

```java
import fr.maxlego08.menu.api.item.MenuItem;
import org.bukkit.configuration.file.YamlConfiguration;

import java.io.File;

File file = new File(getDataFolder(), "rewards.yml");
YamlConfiguration configuration = YamlConfiguration.loadConfiguration(file);
MenuItem reward = menuPlugin.getItemStackService().load(configuration, "daily-reward.item.", file);
```

La section utilise les mêmes clés que les items des menus, voir [Items](../configurations/items/item).

## Lire un `MenuItem`

Dans un bouton, l'item configuré en YAML est renvoyé par `Button#getItemStack()` (nullable). Chaque paramètre a son getter : `getMaterial()`, `getAmount()`, `isGlowing()`, `getModelID()`, `getFlags()`, `getEnchantments()`, `getItemComponents()`, `getItemRarity()`, `getItemModel()`...

Un `MenuItem` ne change jamais une fois construit. Pour modifier un item, faites-en une copie :

| Méthode | Résultat |
|---|---|
| `toBuilder()` | Un `MenuItemBuilder` contenant une copie de l'item ; l'item lui-même ne change pas |
| `with(ItemComponent component)` | Une copie de l'item avec le composant ajouté |

```java
MenuItem renamed = item.toBuilder().displayName("<gold>Daily reward").build();
MenuItem singleStack = item.with(new MaxStackSizeComponent(ResolvableInt.of(1)));
```

### Nom et lore tels qu'écrits

Le nom et le lore sont compilés une seule fois en templates MiniMessageFlow. Lisez le texte tel qu'il est écrit depuis le template :

```java
import fr.maxlego08.menu.api.text.TextService;
import fr.maxlego08.menu.hooks.minimessageflow.Template;

import java.util.List;

Template name = item.getDisplayNameTemplate(null);
String nameAsWritten = name == null ? null : name.source();
List<String> loreAsWritten = TextService.sources(item.getLoreTemplate(null));
```

- `getDisplayNameTemplate(String locale)` renvoie le nom d'une langue (`player.getLocale()`), ou le nom par défaut quand la langue n'a pas de traduction. Il renvoie `null` quand l'item n'a pas de nom ; passez `null` pour le nom par défaut.
- `getLoreTemplate(String locale)` renvoie une `TemplateList`, vide quand l'item n'a pas de lore.
- `getDurability()` renvoie la durabilité sous forme de `TextTemplate` (nullable) ; `parseDurability(player)` et `parseAmount(player)` donnent les valeurs pour un joueur.

Pour afficher vous-même des templates, voir [Texte et placeholders](./api-text).

### Items statiques

`isStatic()` vaut true quand l'item construit est le même pour tous les joueurs et à chaque construction : aucun placeholder, aucune traduction, aucun joueur cible, et uniquement des composants statiques. zMenu construit un item statique une seule fois puis en donne une copie (quand le cache des items est activé dans `config.yml`). `getCacheItemStack()` renvoie cet item en cache, ou `null`.

## Construire un `ItemStack`

| Méthode | Usage |
|---|---|
| `build(Player player)` | Construit l'item pour un joueur |
| `build(Player player, boolean useCache)` | `useCache` permet à zMenu de réutiliser les valeurs de placeholders en cache et l'item en cache d'un item statique |
| `build(Player player, boolean useCache, Placeholders placeholders)` | Pareil, avec vos propres placeholders |
| `build(BuildContext context)` | Construit depuis un contexte (joueur, cache, placeholders, item de base) |

Les placeholders enregistrés dans un `Placeholders` s'écrivent `%nom%` dans l'item :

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

Pour une saisie du joueur (un nom tapé dans le chat, un panneau...), utilisez `placeholders.registerRaw(key, value)` : la valeur est affichée telle quelle et n'est pas lue comme du MiniMessage. Plus de détails dans [Texte et placeholders](./api-text).

## Créer un item dans le code : `MenuItemBuilder`

`ItemStackService#newItem()` renvoie un `MenuItemBuilder`. Il a une méthode par paramètre d'item, nommée comme le paramètre :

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

Méthodes principales : `material(String)`, `material(Material)`, `amount(String)`, `displayName(String)`, `lore(List<String>)`, `loreWrap(int)`, `translatedDisplayName(Map<String, String>)`, `translatedLore(Map<String, List<String>>)`, `glowing(boolean)`, `modelId(int)`, `modelId(String)`, `itemModel(String)`, `itemModel(NamespacedKey)`, `tooltipStyle(String)`, `enchantments(Map<Enchantment, Integer>)`, `flags(List<ItemFlag>)`, `attributes(List<AttributeWrapper>)`, `itemRarity(MenuItemRarity)`, `centerName(boolean)`, `centerLore(boolean)`, `loreType(LoreType)`, `url(String)`, `targetPlayer(String)`, `durability(int)`, `component(ItemComponent)`. `material` accepte les mêmes valeurs qu'un fichier de menu, y compris `<loader>:<value>` (voir [Chargeurs de matériaux](#chargeurs-de-matériaux)).

<CalloutContainer type="warning">

<CalloutTitle>Un builder ne construit qu'une fois</CalloutTitle>

<CalloutDescription>
Après `build()`, le builder lève une `IllegalStateException` si vous le réutilisez. Appelez `newItem()` ou `toBuilder()` pour chaque nouvel item.
</CalloutDescription>

</CalloutContainer>

## Convertir un `ItemStack`

`fromItemStack(ItemStack)` transforme un item Bukkit en `MenuItem`, avec un composant d'item pour chaque paramètre que l'item modifie. Il renvoie un record `MenuItemStackConversion` :

- `menuItemStack()` : l'item de menu.
- `unsupportedComponents()` : les composants qui n'ont pas pu être exprimés ; l'item est alors gardé entier en `base64:` pour ne rien perdre.
- `isReadable()` : true quand aucun composant n'a forcé le repli en `base64:`.

Écrivez le résultat dans un fichier avec `MenuItem#serialize(ConfigurationSection)` :

```java
import fr.maxlego08.menu.api.item.MenuItemStackConversion;

MenuItemStackConversion conversion = menuPlugin.getItemStackService().fromItemStack(player.getInventory().getItemInMainHand());
if (!conversion.isReadable()) {
    getLogger().warning("Saved as base64, unsupported: " + conversion.unsupportedComponents());
}
conversion.menuItemStack().serialize(configuration.createSection("item"));
configuration.save(file);
```

## Composants d'item

Les composants d'item sont les entrées de la section `components` d'un item (voir [Composants d'item](../configurations/items/components)). Chaque entrée est lue par un `ItemComponentLoader`, qui renvoie un `ItemComponent` ; le composant est appliqué à l'`ItemStack` à chaque construction.

- `ItemComponent` (`api.item.ItemComponent`) : classe abstraite avec `apply(BuildContext, ItemStack, Player)`, `isStatic()`, `serialize()` et `getParentLoader()` (`null` pour un composant créé dans le code).
- `ItemComponentLoader` (`api.item.component.ItemComponentLoader`) : lit un composant depuis le YAML ; `fromItemStack(ItemStack)` le relit depuis un item pour `ItemStackService#fromItemStack`.
- Les composants intégrés sont dans `fr.maxlego08.menu.api.item.component.builtin` (`MaxStackSizeComponent`, `ItemNameComponent`, `LoreComponent`, `EnchantmentGlintOverrideComponent`, `ToolComponent`...), avec les variantes de mobs dans `builtin.variant.*`. Vous pouvez les créer dans le code et les ajouter avec `MenuItemBuilder#component` ou `MenuItem#with`.
- Les loaders sont enregistrés dans `Registries.ITEM_COMPONENT`. `menuPlugin.getComponentsManager()` renvoie l'`ItemComponentService` : `getLoader(String name)` et `getLoaders()`.

### Exemple : un composant personnalisé

Ce composant écrit un identifiant de boutique et un prix dans les données persistantes de l'item. Son YAML :

```yaml
item:
  material: EMERALD
  components:
    "myaddon:shop-tag":
      id: "%shop_id%"
      price: 250
```

Le composant contient des résolvables, donc `%shop_id%` est résolu pour chaque joueur :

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

Le loader appartient à votre plugin, son nom dans le YAML est donc `<nom de votre plugin en minuscules>:shop-tag` :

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

Enregistrez le loader depuis le `onLoad` de votre plugin :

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

<CalloutTitle>Statique ou dynamique</CalloutTitle>

<CalloutDescription>
Un composant d'un autre plugin est dynamique par défaut : l'item est alors reconstruit à chaque affichage. Redéfinissez `isStatic()` quand le composant donne le même résultat pour tous les joueurs, pour que l'item puisse être mis en cache.
</CalloutDescription>

</CalloutContainer>

Un loader construit avec seulement `super(name)` (sans plugin) est un composant Minecraft : il est connu sous `name` et `minecraft:name`. Les loaders peuvent aussi être enregistrés avec `@AutoComponentLoader`, voir [Extensions](./api-extensions) et [Services et registres](./api-services).

## Chargeurs de matériaux

Un matériau écrit `<prefix>:<value>` (`itemsadder:ruby`, `hdb:1234`, `base64:...`) est construit par le `MaterialLoader` enregistré sous ce préfixe dans `Registries.MATERIAL_LOADER`. `load(...)` reçoit la partie située après le préfixe :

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

`GemRegistry` représente le code de votre propre plugin. Avec ce loader, `material: "gems:ruby"` fonctionne dans tous les menus. Ne renvoyez `true` dans `isCacheable()` que si `load` ignore le joueur et donne toujours le même item pour la même valeur ; renvoyez `null` quand l'item n'existe pas (encore). Enregistrez-le avec `context.registry(Registries.MATERIAL_LOADER).register(...)` ou `@AutoMaterialLoader`.

## Comparaisons d'items

Un `ItemStackSimilar` (`api.item.ItemStackSimilar`) compare deux items. Ils sont enregistrés dans `Registries.ITEM_VERIFICATION` par nom : `full`, `material`, `name`, `lore`, `modelId`, `itemModel`. Un fichier désigne une comparaison, par exemple le `verification` de la condition `check-inventory`. Trouvez-en une avec `ItemStackService#getVerification(name)`.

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

Enregistrez-la avec `context.registry(Registries.ITEM_VERIFICATION).register(...)` ou `@AutoItemStackSimilar`.

L'enum `ItemVerification` (`MODELID`, `SIMILAR`, `MATERIAL`) est un autre paramètre : le `verification` de l'action `take-item` et de la condition `item`.

## Items personnalisés et mécaniques

Les items personnalisés de zMenu (voir [Items personnalisés](../configurations/items/custom-items) et [Mécaniques](../configurations/items/mechanics)) s'obtiennent avec `menuPlugin.getItemManager()`, un `CustomItemService` (`api.item.custom`) : `isCustomItem(ItemStack)`, `getItemId(ItemStack)`, `getItemIds()`, `giveItem(Player, String)`, `getMechanicFactory(String)`.

Une mécanique est une `MechanicFactory<T extends Mechanic<?>>` (`api.item.custom.mechanic`) enregistrée dans `Registries.MECHANIC` sous son identifiant. Sa méthode `parse(MenuPlugin, String itemId, ConfigurationSection mechanicSection, YamlConfiguration, File, String path)` renvoie la `Mechanic` d'un item, que vous conservez avec `addToImplemented(mechanic)`. Les listeners Bukkit de la mécanique étendent `MechanicListener` et s'enregistrent avec `CustomItemService#registerListeners(plugin, mechanicId, listener)`.

## Résolvables

Les valeurs des composants et des conditions qui peuvent contenir des placeholders sont des résolvables (`fr.maxlego08.menu.api.resolvable`) : `ResolvableInt`, `ResolvableString`, `ResolvableBoolean`, `ResolvableDouble`... (dans `resolvable.lang`) et les types Bukkit dans `resolvable.bukkit`.

```java
import fr.maxlego08.menu.api.resolvable.Resolvable;
import fr.maxlego08.menu.api.resolvable.lang.ResolvableInt;

ResolvableInt fixed = ResolvableInt.of(5);
ResolvableInt fromPlaceholder = ResolvableInt.of("%player_level%");
ResolvableInt fromConfig = ResolvableInt.auto(configuration.getString("amount", "1"));

int amount = Resolvable.resolveOrDefault(buildContext, fromPlaceholder, 1);
```

- `resolve(BuildContext)` renvoie la valeur pour le contexte, ou `null` quand elle ne peut pas être lue.
- `Resolvable.resolveOrDefault(context, resolvable, default)` renvoie la valeur par défaut pour un résolvable ou une valeur `null`.
- `isDynamic()` vaut true quand le résolvable contient une expression ; sinon `getResolvedValue()` renvoie la valeur fixe sans contexte.
- `isStatic()` vaut true pour une valeur fixe ou une expression sans placeholder.
- `serialize()` renvoie la valeur telle qu'écrite, pour la sauvegarder.

Par exemple, `ItemPermissible#getAmount()` (la condition `item`) renvoie un `ResolvableInt`.

## Javadoc

Tous les types de cette page : [Javadoc de zmenu-api 1.2.0.0](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).
