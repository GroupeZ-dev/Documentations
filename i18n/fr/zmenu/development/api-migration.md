---
title: Migrer vers la 1.2.0.0
description: Mettre à jour un addon écrit pour l'API zMenu 1.1.x vers la 1.2.0.0
---

# Migrer vers la 1.2.0.0

zMenu 1.2.0.0 est une version majeure. Elle supprime tout ce qui était déprécié en 1.1.x et réorganise l'API autour de ce qu'est zMenu aujourd'hui : un plugin exclusivement Paper. Cette page liste les changements qui cassent un addon, avec un court avant/après pour chacun, et renvoie vers la page qui documente la nouvelle API.

Propriétaires de serveurs : les menus, dialogues et autres fichiers YAML continuent de fonctionner. Les fichiers de commandes à l'ancien format sont convertis au chargement par zMenu.

## Prérequis

| | 1.1.x | 1.2.0.0 |
|---|---|---|
| Serveur | Paper 1.20.6+ / Folia | Paper 1.21.4+ / Folia |
| Java | 21 (25 pour Paper 26.1+) | 21 (25 pour Paper 26.1+), inchangé |
| Artefact de l'API | `fr.maxlego08.menu:zmenu-api:1.1.x` | `fr.maxlego08.menu:zmenu-api:1.2.0.0` |

Le jar de l'API n'embarque plus les bibliothèques que zMenu utilise en interne : FoliaLib, XSeries, Currencies, Sarah, paper-dispatch, exp4j et faststats. Si votre addon les utilisait via zMenu, ajoutez-les vous-même comme dépendances. MiniMessageFlow est toujours embarqué et relocalisé : importez ses types (`Template`, `TextTemplate`…) depuis `fr.maxlego08.menu.hooks.minimessageflow`.

## Migrer automatiquement avec OpenRewrite

L'essentiel du travail consiste en des types renommés et des packages déplacés. zMenu fournit une recette [OpenRewrite](https://docs.openrewrite.org) qui les réécrit pour vous : `rewrite.yml` à la racine du [dépôt zMenu](https://github.com/Maxlego08/zMenu), recette `fr.maxlego08.menu.migrate.ZMenu1_2`.

<CalloutContainer type="warning">

<CalloutTitle>Lancez-la tant que vous êtes en 1.1.x</CalloutTitle>

<CalloutDescription>
La recette a besoin que votre projet compile. Lancez-la tant que votre build dépend encore de `zmenu-api` 1.1.x, puis passez la dépendance en 1.2.0.0 et corrigez le reste à la main à l'aide des sections ci-dessous.
</CalloutDescription>

</CalloutContainer>

Copiez `rewrite.yml` à côté de votre fichier de build, puis avec Gradle :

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

Avec Maven :

```bash
mvn org.openrewrite.maven:rewrite-maven-plugin:run "-Drewrite.activeRecipes=fr.maxlego08.menu.migrate.ZMenu1_2" "-Drewrite.configLocation=rewrite.yml"
```

La recette ne modifie que les types et les imports. Les noms de méthodes ne changent pas : `getInventoryManager()` existe toujours et retourne désormais un `MenuService`.

## Principaux renommages

L'API est organisée par fonctionnalité et non plus par nature (`utils`, `enums`, `loader`…). Tous les noms sont relatifs à `fr.maxlego08.menu.api`.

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
| `PlatformScheduler`, `WrappedTask` de FoliaLib | `scheduler.MenuScheduler`, `scheduler.MenuTask` |

La liste complète des déplacements se trouve dans le fichier `MIGRATION.md` du dépôt zMenu.

## Méthodes supprimées de `MenuService`

Les menus sont désignés par une `Key` d'Adventure (`plugin:fichier`). Les surcharges prenant un nom ou un plugin sont supprimées.

```java
// 1.1.x
inventoryManager.openInventory(player, plugin, "shop");

// 1.2.0.0
menuService.findInventory("myplugin:shop").ifPresent(menu -> menuService.open(player, menu));
```

| Supprimé | À utiliser |
|---|---|
| `getInventory(String)`, `getInventory(Plugin, String)` | `getInventory(Key)`, ou `findInventory(String)` pour un nom écrit par un utilisateur |
| `getInventoryNames()` | `getInventoryKeys()` |
| `openInventory(...)` | `open(...)`, voir la section sur l'ouverture des menus plus bas |
| `registerMaterialLoader`, `registerOption`, `registerInventoryOption`… | les registres, voir [Registres](#registres) |
| `loadItemStack(...)`, `serializeItemStack`, `deserializeItemStack` | `ItemStackService#load`, `#serialize`, `#deserialize` |
| `getScheduler()`, `getMeta()`, `getEnchantments()`, `getFontImage()` | les getters de `MenuPlugin` (`getMetaUpdater()`…) |

`MenuPlugin#isPaper()`, `isPaperOrFolia()` et `isSpigot()` sont supprimés : zMenu ne fonctionne que sur Paper (`isFolia()` reste).

## Registres

Les méthodes `register` des managers sont supprimées. Les addons s'enregistrent dans des registres, depuis `onLoad` via `registerAddon`. Ce que vous enregistrez appartient à votre plugin et est retiré quand il se désactive. Un nom déjà pris lève désormais une `RegistrationException`.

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

| 1.1.x | Registre |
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

`MenuService#getRegistries()` donne accès aux mêmes registres pour le code exécuté plus tard. Vos classes `@Auto*` peuvent aussi être enregistrées, avec le processeur d'annotations `zmenu-processor` et `registerAutoClasses()`. Voir [Étendre zMenu](./api-extensions).

## Les loaders reçoivent un `LoadContext`

`Loader<T>#load(YamlConfiguration, String, Object...)` devient `load(LoadContext)`. Le contexte (`config.load`) donne ce que les arguments `Object...` transmettaient par position : le fichier, la configuration, le chemin, le plugin propriétaire, les registres, le menu en cours de chargement et un `LoadReporter`.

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

`ButtonLoader` conserve `load(YamlConfiguration, String, DefaultButtonValue)` ; zMenu appelle `load(LoadContext)`, qui l'appelle. Un type de bouton qui modifie les valeurs par défaut (slot, page, permanent…) redéfinit `buttonDefaults(ButtonDefaults)` au lieu de modifier le `DefaultButtonValue`. Voir [Boutons personnalisés](./api-buttons).

## Les actions et conditions s'exécutent dans un `MenuContext`

Les actions, permissibles et conditions reçoivent un seul `MenuContext` (`menu.context`) au lieu de `(Player, Button, InventoryEngine, Placeholders)`. Le contexte contient le joueur, zMenu, les placeholders, le menu, le bouton, le déclencheur (`MenuTrigger`) et la vue ouverte s'il y en a une. En dehors d'un menu coffre (dialogues, formulaires Bedrock, commandes, items), il n'y a pas de vue.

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

`Permissible#hasPermission(MenuContext)`, `Requirement#execute(MenuContext)` et `Menu#getName(MenuContext)` changent de la même façon. Créez un contexte avec `MenuContext.builder(player, plugin)` ou `MenuService#context(player, menu, placeholders, trigger)`. Voir [Actions personnalisées](./api-actions) et [Conditions personnalisées](./api-requirements).

## Ouvrir des menus : `MenuOpenRequest` et `MenuSession`

Les menus s'ouvrent avec `MenuService#open`, qui retourne un `OpenResult`. Chaque joueur a une `MenuSession` (`menu.session`) qui contient le menu qu'il voit, sa page et son historique. Vous ne copiez plus de listes de menus précédents.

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
| revenir en arrière à la main | `back(Player)` ; `home(Player)` pour le premier menu |
| `updateInventory(Player)` | `reopen(Player)` |
| `getCurrentPlayerInventory(Player)` | `session(player).currentMenu()` (un `Optional`) |
| `getPage`, `getMaxPage` | `session(player).page()`, `maxPage()` |

Une requête peut transporter des `OpenData` propres à cette ouverture (`MenuOpenRequest.Builder#data(key, value)`), affichées avec `%open_<key>%` dans le menu. Voir [Inventaires](./api-inventory).

## Menus immuables : `ContainerMenu`, `MenuType`, `MenuOption`

Les menus de type coffre (`ContainerMenu`) sont immuables. Les setters ont disparu : construisez un menu avec `MenuService#newContainerMenu`, modifiez-le avec `toBuilder()`, qui donne une copie. Les getters propres aux menus coffre (`getButtons()`, `size()`, `getPatterns()`…) passent de `Menu` à `ContainerMenu`.

```java
// 1.1.x
int size = inventory.size();

// 1.2.0.0
if (menu instanceof ContainerMenu container) {
    int size = container.size();
}
```

Les classes de menus personnalisées sont remplacées par un `MenuType` enregistré dans `Registries.MENU_TYPE`, choisi dans un fichier de menu avec `menu-type: <key>`. `loadInventory(Plugin, String, Class)` est supprimé.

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

Une `MenuOption` est désormais `Keyed` et enregistrée comme instance dans `Registries.MENU_OPTION`. Elle lit un `LoadContext` dans un `MenuOptionTarget` (le `ContainerMenu.Builder` pour un menu coffre) au lieu d'appeler des setters sur le menu. Les données supplémentaires vont dans un `MenuAttribute`, relu avec `Menu#attribute(attribute)`. Voir [Inventaires](./api-inventory).

## Le menu ouvert : `MenuView`

`InventoryEngine` et `BaseInventory` sont fusionnés dans `MenuView` (`menu.view`). Toutes les méthodes qui prenaient un `InventoryEngine` (`Button#checkPermission`, `Button#onRender`…) prennent un `MenuView`.

| 1.1.x | 1.2.0.0 |
|---|---|
| `BaseInventory#isClose()` | `MenuView#isClosed()` ou `state()` |
| `getOldInventories()` | `getHistory()` |
| `getArgs()` | `getOpenRequest()` |
| `getClearInvType()` | `getClearInventoryMode()` |
| lire un champ de `Configuration` pour un menu ouvert | `view.setting(ZMenuSettings.CLOSE_ON_MOVE)`, qui applique la valeur propre au menu |

Une vue ne se ferme qu'une fois, avec `close(CloseReason)`. Voir [Inventaires](./api-inventory).

## Items : `MenuItem` et `MenuItemBuilder`

`MenuItemStack` devient `MenuItem`, en lecture seule : les setters sont supprimés. Construisez un item avec `ItemStackService#newItem()`, modifiez-en un avec `toBuilder()`. Les deux donnent un nouvel item.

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

Les méthodes du builder portent le nom des setters supprimés sans `set` (`setModelID` devient `modelId`). `getDurability()` et `parseDurability(...)` restent. Voir [Items de menu](./api-menu-item-stack).

## Les paramètres remplacent `Configuration` et `@ConfigOption`

Les options de zMenu sont des constantes `Setting` de `ZMenuSettings`. Lire un champ statique de `Configuration` fonctionne toujours, mais `Configuration#getInstance()`, `load` et `save` sont supprimés. `@ConfigOption`, `@ConfigUpdate` et `ConfigDialogBuilder` sont supprimés : déclarez vos options dans un `SettingsSchema`.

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

Modifiez une valeur avec `settings.edit().set(DELAY, 40).commit(null)`. Voir [Paramètres](./api-settings).

## Commandes

Les commandes sont des commandes Brigadier. `Command` et `CommandArgument` sont remplacés par `CommandNodeDefinition` et `CommandArgumentDefinition` (`command.node`), et les validateurs d'arguments par `CommandArgumentType` (`Registries.COMMAND_ARGUMENT_TYPE`).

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

Les fichiers de commandes utilisent de nouvelles clés (`executes`, `sender`, `optional`, `suggestions`…) ; un fichier à l'ancien format est converti au chargement. Voir [Commandes](./api-commands).

## `VariableService` remplace `DataManager`

`DataManager`, `PlayerData`, `Data` et `MenuPlugin#getDataManager()` sont supprimés. Une donnée de joueur est une variable de `VariableService`.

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

Voir [Données des joueurs et variables](./api-player-data).

## `MenuScheduler` remplace FoliaLib

`MenuPlugin#getScheduler()` retourne un `MenuScheduler`, et les tâches sont des `MenuTask`. Les noms de méthodes sont identiques : la plupart des appels ne changent que d'imports. `run`, `runNextTick`, `runAsync`, `runAtEntity` et `runAtLocation` retournent `void`.

```java
// 1.1.x
WrappedTask task = plugin.getScheduler().runAtEntityTimer(player, () -> tick(), 1, 1);

// 1.2.0.0
MenuTask task = plugin.getScheduler().runAtEntityTimer(player, () -> tick(), 1, 1);
```

Voir [Services](./api-services#menuscheduler).

## Moteur de texte et placeholders

`PaperMetaUpdater` est fusionné dans `MetaUpdater` : appelez directement les méthodes à base de Component.

```java
// 1.1.x
if (plugin.getMetaUpdater() instanceof PaperMetaUpdater paper) {
    Component title = paper.getComponent(text);
}

// 1.2.0.0
Component title = plugin.getMetaUpdater().getComponent(text);
```

Les textes configurés sont compilés une seule fois en templates. Les getters qui retournaient le texte tel qu'écrit (`getDisplayName()`, `getLore()` d'un item…) sont supprimés : lisez le template et sa `source()`. Les placeholders `%zmenu_…%` sont des entrées `ZMenuPlaceholder` de `Registries.PLACEHOLDER` :

```java
// 1.1.x
registry.register(new AutoPlaceholder("coins", (player, argument) -> String.valueOf(coins(player))));

// 1.2.0.0, inside registerAddon
context.registry(Registries.PLACEHOLDER).register(ZMenuPlaceholder.exact("coins")
        .withoutPlayer("0")
        .text(placeholder -> String.valueOf(coins(placeholder.player()))));
```

`MenuPlugin#registerPlaceholder(String, BiFunction)` fonctionne toujours. Résolvez un placeholder avec `MenuService#getPlaceholderService()`. Voir [Texte et placeholders](./api-text).

## Événements et `MenuListener`

`FastEvent` est supprimé : écoutez les événements Bukkit. `PlayerOpenInventoryEvent` est remplacé par `MenuOpenEvent`, qui contient la `MenuOpenRequest` (`getRequest()`, `getPage()`, `getHistory()`, `getCause()`, `getMenu()`). `MenuOpenedEvent` est déclenché une fois le menu affiché, `MenuCloseEvent` quand sa vue se ferme.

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

Les méthodes de `MenuListener` reçoivent la vue : `onPreOpen(MenuView, MenuOpenRequest)`, `onOpened(MenuView)`, `onClose(MenuView, CloseReason)`, `onButtonClick(MenuView, PlacedItem)`, `onSwitch(MenuView, MenuView)`. Voir [Événements](./api-events).

## Vider l'inventaire : `ClearInventoryMode` et `ClearedInventoryService`

L'enum `ClearInvType` est remplacée par `ClearInventoryMode`, un registre de modes (`Registries.CLEAR_INVENTORY_MODE`). Les fichiers de menus conservent `clear-inventory-type`. `InventoriesPlayer` est remplacé par `ClearedInventoryService` : l'inventaire vidé est stocké dans les données du joueur lui-même.

| 1.1.x | 1.2.0.0 |
|---|---|
| `ClearInvType.DEFAULT` | `ClearInventoryMode.DEFAULT` |
| `getClearInvType()` | `getClearInventoryMode()` |
| `MenuPlugin#getInventoriesPlayer()` | `getClearedInventoryService()` |
| `storeInventory(Player)` | `enter(Player, ClearInventoryMode)` |
| `giveInventory(Player)` | `leave(Player, LeaveReason)` |
| `hasSavedInventory(UUID)` | `state(Player)`, un `Optional<ClearedInventory>` |

```java
// 1.1.x
plugin.getInventoriesPlayer().giveInventory(player);

// 1.2.0.0
plugin.getClearedInventoryService().leave(player, LeaveReason.CLOSED);
```

Avant de remplacer un item du joueur depuis un menu, appelez `stash(player, slot, item)` pour que l'item lui soit rendu. Voir [Services](./api-services#clearedinventoryservice).
