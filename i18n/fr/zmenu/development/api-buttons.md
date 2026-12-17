---
title: Boutons personnalisés
description: Créez vos propres types de boutons pour zMenu 1.2.0.0, chargez-les depuis les fichiers de menu et enregistrez-les dans le registre des boutons.
---

# Boutons personnalisés

Un type de bouton est ce qu'un fichier de menu indique avec `type:`. zMenu fournit `none`, `next`, `previous`, `back`, `home`, `inventory`, `jump`, `switch`… et un addon peut ajouter les siens. Un type de bouton a deux parties :

1. un `Button` : ce que fait le bouton une fois le menu ouvert (affichage, clic, ouverture, fermeture) ;
2. un `ButtonLoader` : lit la section du bouton dans le fichier de menu et crée le `Button`.

Le loader est enregistré dans le registre `Registries.BUTTON`.

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`ButtonManager#register` n'existe plus : les loaders vont dans `Registries.BUTTON`. `InventoryEngine` est devenu `MenuView`, `ButtonLoader#load` existe aussi avec un `LoadContext`, et un loader modifie les valeurs par défaut des boutons avec `buttonDefaults(ButtonDefaults)`. Voir [Migrer vers 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## La classe `Button`

`fr.maxlego08.menu.api.button.Button` est une classe abstraite. Étendez-la et redéfinissez seulement ce dont votre bouton a besoin. Tout ce qu'un fichier de menu définit sur n'importe quel bouton (item, slots, page, actions, requirements, messages, son, bouton `else`…) est lu par zMenu après votre loader : votre bouton en profite sans rien faire.

La hiérarchie est `SlotButton` (slots et page) → `PerformButton` (commandes) → `PermissibleButton` (permissions, bouton `else`) → `PlaceholderButton` (conditions sur des placeholders) → `Button`.

### Méthodes à redéfinir

| Méthode | Appelée quand |
|---|---|
| `onRender(Player, MenuView)` | le bouton est dessiné, s'il a un affichage spécial (`hasSpecialRender()`, `true` par défaut pour un bouton à plusieurs slots) ou si `hasCustomRender()` renvoie `true` |
| `getCustomItemStack(Player, boolean useCache, Placeholders)` | zMenu construit l'item d'un bouton dessiné normalement |
| `getDisplayButton(MenuView, Player)` | avant chaque affichage : renvoyez un autre `Button` à dessiner à la place, ou `null` pour ne rien dessiner |
| `hasPermission()` / `checkPermission(Player, MenuView, Placeholders)` | avant l'affichage : quand `hasPermission()` vaut `true` et que `checkPermission` renvoie `false`, le bouton `else` est dessiné à la place |
| `onClick(Player, InventoryClickEvent, MenuView, int slot, Placeholders)` | tout clic sur le bouton |
| `onLeftClick`, `onRightClick`, `onMiddleClick` `(Player, InventoryClickEvent, MenuView, int slot)` | un clic de ce type sur le bouton |
| `onInventoryOpen(Player, MenuView, Placeholders)` | le menu s'ouvre, avant que les boutons soient dessinés |
| `onInventoryClose(Player, MenuView)` | le menu se ferme |
| `onInventoryClick(InventoryClickEvent, Player, MenuView)` | tout clic dans le menu ouvert, sur n'importe quel slot |
| `onDrag(InventoryDragEvent, Player, MenuView)` | un glisser-déposer dans le menu ouvert |
| `onAnvilTextChange(Player, AnvilMenuView, TextChange, Placeholders)` | le joueur écrit dans un menu d'enclume |
| `isClickable()` | `false` dessine l'item sans gestion des clics |
| `isPermanent()` | `true` affiche le bouton sur toutes les pages |
| `isDraggable()` | `true` permet aux joueurs de déposer des items dans les slots du bouton |
| `allowsTemporaryItems()` | `true` permet à une animation d'ouverture de dessiner par-dessus le bouton |
| `serializeProperties(ConfigurationSection)` | le bouton est réécrit dans un fichier ; par défaut, lève `UnsupportedOperationException` |

`MenuView` (`fr.maxlego08.menu.api.menu.view`) est le menu ouvert : `getPage()`, `getMaxPage()`, `getButtons()`, `getMenuInventory()`, `addItem(slot, item)`, `displayFinalButton(button, placeholders, slots...)`, `cancel(slot)`, `close(CloseReason)`. Voir [Inventaires](./api-inventory).

<CalloutContainer type="warning">

<CalloutTitle>Appelez super.onClick</CalloutTitle>

<CalloutDescription>
Le `onClick` par défaut exécute ce que le fichier de menu a configuré : click requirements, `actions`, `messages`, `sound`, `close-inventory`, commandes et options de bouton. Si vous le redéfinissez, appelez d'abord `super.onClick(player, event, inventory, slot, placeholders)`, sauf si vous voulez vraiment les ignorer.
</CalloutDescription>

</CalloutContainer>

### Actions et requirements d'un bouton

Les actions et requirements d'un bouton s'exécutent dans un `MenuContext` (`fr.maxlego08.menu.api.menu.context`). zMenu le construit pour vous lors d'un clic. Pour les exécuter vous-même, construisez-en un depuis la vue :

```java
MenuContext context = MenuContext.of(inventory, player, this, placeholders, MenuTrigger.CLICK);
Action.runAll(this.getActions(), context);
```

Voir [Actions](./api-actions) et [Requirements](./api-requirements).

## Placeholders donnés à un bouton

Chaque méthode qui reçoit des `Placeholders` (`fr.maxlego08.menu.api.text.Placeholders`) vous donne les valeurs de ce menu :

- `onInventoryOpen` reçoit les placeholders de l'ouverture : `page`, `maxPage` et `max-page`, ainsi que les valeurs de l'`OpenData` de l'ouverture, lues avec `%open_<key>%`.
- `getCustomItemStack` et `checkPermission` reçoivent les placeholders avec lesquels le bouton est dessiné.
- `onClick` reçoit un enfant des placeholders avec lesquels l'item a été dessiné : ce que vous y enregistrez disparaît après le clic.

Ajoutez vos propres valeurs avec `register(key, value)`, ou `registerRaw(key, value)` pour un texte tapé par un joueur (il n'est jamais lu comme du MiniMessage ou des placeholders). Utilisez `child()` pour ajouter des valeurs sans modifier les placeholders de l'appelant :

```java
@Override
public @NotNull ItemStack getCustomItemStack(@NotNull Player player, boolean useCache, @NotNull Placeholders placeholders) {
    Placeholders local = placeholders.child();
    local.register("warp_world", this.location.getWorld().getName());
    return super.getCustomItemStack(player, false, local);
}
```

L'item du fichier de menu peut alors utiliser `%warp_world%` dans son nom et sa lore. Voir [Texte et placeholders](./api-text).

## La classe `ButtonLoader`

`fr.maxlego08.menu.api.button.ButtonLoader` est une classe abstraite. Son constructeur prend votre plugin, le nom du type et des alias facultatifs :

```java
public ButtonLoader(Plugin plugin, String name, String... aliases)
```

Le nom est ce que les fichiers de menu écrivent dans `type:`. Il est lu comme une clé (`ZMenuKeys.parse`) : la casse est ignorée, `-` et les espaces sont lus comme `_`, et un nom sans namespace appartient à `zmenu`. `example_warp`, `Example-Warp` et `zmenu:example_warp` sont le même type. Préfixez vos noms avec le nom de votre plugin pour éviter les conflits. `key()` renvoie la clé du nom et `aliases()` les clés des alias.

### Charger le bouton

zMenu appelle `load(LoadContext)`. Par défaut, elle appelle la méthode abstraite `load(YamlConfiguration, String, DefaultButtonValue)` avec le fichier, le chemin de la section (terminé par un point) et une copie des valeurs par défaut du bouton. Pour la plupart des boutons, implémenter cette méthode suffit :

```java
@Override
public @Nullable Button load(@NotNull YamlConfiguration configuration, @NotNull String path, @NotNull DefaultButtonValue defaultButtonValue) {
    int amount = configuration.getInt(path + "amount", 1);
    return new MyButton(amount);
}
```

Redéfinissez `load(LoadContext)` quand il vous faut plus que le fichier et le chemin. `LoadContext` (`fr.maxlego08.menu.api.config.load`) donne :

| Méthode | Ce qu'elle donne |
|---|---|
| `configuration()`, `path()` | le fichier entier, et le chemin de la section (terminé par un point) |
| `section()` | la section du bouton, ou `null` |
| `file()`, `owner()`, `plugin()` | le fichier, le plugin auquel il appartient, zMenu |
| `registries()` | les registres, pour lire d'autres types |
| `menu()`, `buttonDefaults()` | le menu en cours de chargement et les valeurs par défaut des boutons, quand il y en a |
| `report()` | un `LoadReporter` (`warn`, `error`) qui journalise avec le fichier et le chemin |
| `child(key)`, `at(path)` | le contexte d'une autre section du même fichier |

Quand vous redéfinissez `load(LoadContext)`, zMenu n'appelle plus l'autre `load` ; vous devez quand même l'implémenter, et elle peut renvoyer `null`.

Renvoyez `null` quand la section est invalide : le bouton n'est pas ajouté et le reste du menu se charge. Indiquez la raison avec `context.report().error(...)` avant.

Les clés communes (`slot`, `slots`, `page`, `item`, `actions`, `click-requirement`, `view-requirement`, `else`…) sont lues par zMenu après votre loader : ne lisez que vos propres clés.

Un bouton sans clé à lui n'a pas besoin de classe de loader : `fr.maxlego08.menu.api.loader.NoneLoader` le crée avec son constructeur public prenant votre plugin, ou à défaut son constructeur sans argument.

```java
new NoneLoader(this, OnlinePlayersButton.class, "example_online_players")
```

### Valeurs par défaut des boutons

Les valeurs par défaut sont ce qu'un bouton reçoit quand sa section ne le définit pas : slot, page, slots, `is-permanent`, `update-on-click`, `close-inventory`, `refresh-on-click`, `use-cache`, tête de joueur… Elles viennent du menu, d'un pattern ou d'un bouton parent. Un type les modifie en redéfinissant `buttonDefaults(ButtonDefaults)`, appelée avant `load`. `ButtonDefaults` est un record immuable ; `toValue()` donne un `DefaultButtonValue` modifiable et `ButtonDefaults.from(value)` le reconvertit. Le bouton `next` de zMenu est permanent sauf si sa section dit le contraire :

```java
@Override
public @NotNull ButtonDefaults buttonDefaults(@NotNull ButtonDefaults defaults) {
    DefaultButtonValue value = defaults.toValue();
    value.setPermanent(true);
    return ButtonDefaults.from(value);
}
```

Modifier le `DefaultButtonValue` passé à `load` n'a aucun effet sur ce que zMenu lit ensuite : utilisez `buttonDefaults`.

## Enregistrer le loader

Enregistrez le loader depuis le `onLoad` de votre plugin avec `MenuPlugin#registerAddon`. Tout ce qui est enregistré via le contexte appartient à votre plugin et est retiré quand il se désactive. Appelé depuis `onLoad`, le callback s'exécute après que zMenu a enregistré ses propres types et avant qu'il lise ses menus : les fichiers de menu de zMenu peuvent donc utiliser votre type dès leur premier chargement.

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

Votre plugin doit dépendre de zMenu (`depend: [zMenu]`) pour que zMenu soit chargé en premier. Passez les alias à `register` : le registre ne les lit pas depuis le loader.

Vous pouvez aussi enregistrer plus tard, depuis `onEnable`, via le `RegistryManager`. Les entrées enregistrées avec votre plugin comme propriétaire sont retirées quand il se désactive :

```java
RegistryManager registries = zMenu.getInventoryManager().getRegistries();
WarpButtonLoader loader = new WarpButtonLoader(this);
registries.writable(Registries.BUTTON).register(this, loader, loader.aliases());
```

Un nom ou un alias déjà pris lève une `RegistrationException`. Pour modifier un type intégré, utilisez `replace` ou `compose` au lieu de `register` : le type précédent revient quand votre plugin se désactive.

### `@AutoButtonLoader`

Au lieu d'enregistrer chaque loader, annotez-le avec `fr.maxlego08.menu.api.annotation.AutoButtonLoader`, ajoutez l'annotation processor de zMenu à votre build, et appelez `context.registerAutoClasses()` dans `registerAddon` (ou `MenuPlugin#registerAutoClasses(this)` depuis `onEnable`) :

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

La classe est construite avec un constructeur prenant le `MenuPlugin`, la classe de votre plugin, un `Plugin`, ou rien. Son nom et ses alias sont enregistrés, au nom de votre plugin. Les échecs et les conflits de noms sont listés dans `AutoRegistration#failures()` au lieu d'être levés.

## Exemple complet : un bouton de warp

Le loader lit une position dans la section du bouton :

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

Le bouton téléporte le joueur une fois les actions configurées exécutées :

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

Quand le monde n'est pas chargé, `checkPermission` renvoie `false` et le bouton `else` de la section est dessiné à la place.

Dans un fichier de menu :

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

## Types de boutons intégrés

`fr.maxlego08.menu.api.button.type` contient les classes abstraites des boutons de zMenu. zMenu les implémente ; utilisez-les pour reconnaître un bouton, par exemple dans `view.getButtons()` :

| Classe | Type | Ce qu'elle donne |
|---|---|---|
| `NextButton` | `next` | |
| `PreviousButton` | `previous` | |
| `BackButton` | `back` | |
| `HomeButton` | `home` (étend `BackButton`) | |
| `InventoryButton` | `inventory` | `getInventory()`, `getArguments()`, `getToPage()` |
| `SwitchButton` | `switch` | `getPlaceholder()`, `getButtons()` |
| `ItemDragButton` | `item_drag` | |

Pour un bouton qui affiche une liste sur plusieurs pages, étendez `PaginateButton` : voir [Boutons paginés](./api-paginate-button).

## Trouver les loaders : `ButtonService`

`MenuPlugin#getButtonManager()` renvoie le `ButtonService`. Il lit les registres et garde ces recherches :

| Méthode | Ce qu'elle fait |
|---|---|
| `getLoaders()` | tous les `ButtonLoader` enregistrés |
| `getLoader(String)` | le loader d'un nom de type ou d'un alias |
| `getActionLoader(String)`, `getPermission(String)` | le loader d'une action ou d'un permissible |
| `loadActions(...)`, `loadRequirements(...)`, `loadRequirement(...)`, `loadPermissible(...)` | lisent des actions et des requirements depuis vos propres fichiers |
| `getLoaderButton(MenuPlugin, File, int size, Map)` | un `Loader<Button>` qui lit une section de bouton entière, comme un menu |

Pour lire le registre directement : `zMenu.getInventoryManager().getRegistries().registry(Registries.BUTTON)`.

## Options de bouton

Une option de bouton ajoute un comportement à tous les boutons, quel que soit leur type : zMenu crée une nouvelle instance de chaque option enregistrée pour chaque bouton qu'il charge, appelle `loadButton` avec la section du bouton, et `onClick` après chaque clic (depuis `Button#onClick`).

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

Enregistrez la classe, pas une instance, dans `Registries.BUTTON_OPTION` avec un `ButtonOptionType` :

```java
zMenu.registerAddon(this, context -> {
    context.registry(Registries.BUTTON_OPTION).register(ButtonOptionType.of(this, ClickLogOption.class));
});
```

`ButtonOptionType.of(plugin, class)` donne à l'option une clé formée du nom de votre plugin et du nom de la classe. zMenu construit chaque instance avec un constructeur public prenant un `Plugin` (il reçoit le plugin du `ButtonOptionType`), ou à défaut un constructeur public sans argument. Une classe qui n'a ni l'un ni l'autre est ignorée, avec un avertissement par classe dans la console. Redéfinissez `serialize(Button, ConfigurationSection)` pour réécrire vos clés quand un bouton est sauvegardé.

Les options sont données aux boutons des menus chargés après l'enregistrement : enregistrez-les depuis `onLoad`.

## Règles d'items

Les règles d'items (la section `rule` d'un bouton `item_drag`, le requirement `item-rule`) sont enregistrées dans `Registries.RULE` : voir [Requirements](./api-requirements).

## Étapes suivantes

- [Boutons paginés](./api-paginate-button)
- [Actions personnalisées](./api-actions)
- [Requirements](./api-requirements)
- [Événements](./api-events)
