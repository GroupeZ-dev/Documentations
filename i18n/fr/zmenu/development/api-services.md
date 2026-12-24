---
title: Services
description: Chaque service de l'API zMenu, son utilité et comment le récupérer
---

# Services

zMenu découpe son API en services. Vous accédez à chacun depuis le `MenuPlugin` (voir [Introduction à l'API](./api-introduction#récupérer-le-menuplugin)), et la plupart sont aussi des services Bukkit.

Dans les exemples, `menuPlugin` est le `MenuPlugin` et `player` un `Player` connecté.

## Services Bukkit

zMenu enregistre ces services dans le `ServicesManager` de Bukkit lorsqu'il s'active :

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
| `DialogService`, `CanvasManager` | `fr.maxlego08.menu.api.dialog`, `fr.maxlego08.menu.api.dialog.canvas` (uniquement si le serveur peut afficher des dialogues) |
| `BedrockService` | `fr.maxlego08.menu.api.bedrock` (uniquement avec Floodgate) |

```java
MenuService menuService = Bukkit.getServicesManager().load(MenuService.class);
```

`MenuPlugin#getProvider(Class)` fait la même recherche.

## Menus

### `MenuService`

`getInventoryManager()`. Charge, trouve et ouvre les menus, conserve la session de chaque joueur (menu actuel, page, historique), et contient les registres et le service de placeholders. Voir [Inventaires](./api-inventory).

```java
menuPlugin.getInventoryManager().findInventory("shop")
        .ifPresent(menu -> menuPlugin.getInventoryManager().open(player, menu));
```

Il donne aussi accès à :

- `getRegistries()` : tous les registres de zMenu (voir [Étendre zMenu](./api-extensions)).
- `getPlaceholderService()` : les placeholders `%zmenu_…%` (voir plus bas).
- `getPaginationManager()` : l'état des pages des boutons paginés (voir [Boutons paginés](./api-paginate-button)).
- `getAnimationManager()` : les animations de slots.

### `PatternManager`

`getPatternManager()`. Les patterns et patterns d'actions : des parties réutilisables des fichiers de menus.

```java
Optional<Pattern> pattern = menuPlugin.getPatternManager().getPattern("decoration");
```

### `ClearedInventoryService`

`getClearedInventoryService()`. Vide l'inventaire du joueur pour les menus `clear-inventory` et le lui rend. Quand votre addon remplace un item du joueur depuis un menu, mettez-le d'abord de côté pour qu'il soit rendu avec l'inventaire :

```java
ClearedInventoryService cleared = menuPlugin.getClearedInventoryService();
cleared.stash(player, slot, player.getInventory().getItem(slot));
boolean emptied = cleared.state(player).isPresent();
```

### `DialogService` et `CanvasManager`

`getDialogManager()` et `getCanvasManager()`. Les dialogues Paper et leurs canvas. Les deux sont null si le serveur ne peut pas afficher de dialogues. Voir [Dialogues](./api-dialogs).

```java
DialogService dialogs = menuPlugin.getDialogManager();
if (dialogs != null) {
    dialogs.getDialog(this, "rules").ifPresent(dialog -> dialogs.openDialog(player, dialog));
}
```

### `BedrockService`

`getBedrockManager()`. Les formulaires Bedrock, pour les joueurs connectés via Geyser. Null si Floodgate n'est pas installé. `open(MenuOpenRequest)` ouvre un formulaire et indique s'il a été envoyé.

```java
BedrockService bedrock = menuPlugin.getBedrockManager();
boolean bedrockPlayer = bedrock != null && bedrock.isBedrockPlayer(player);
```

## Boutons, actions et commandes

### `ButtonService`

`getButtonManager()`. Trouve les loaders de boutons, d'actions et de conditions, et lit des actions et des conditions depuis un fichier. Enregistrez de nouveaux types via les registres (voir [Étendre zMenu](./api-extensions)).

```java
List<Action> actions = menuPlugin.getButtonManager().loadActions(configuration, "reward.actions", file);
```

### `CommandManager`

`getCommandManager()`. Les commandes zMenu : en enregistrer une depuis le code, charger un fichier de commandes, lire les arguments saisis par un joueur. Voir [Commandes](./api-commands).

```java
Optional<String> target = menuPlugin.getCommandManager().getPlayerArgument(player, "target");
```

## Items

### `ItemStackService`

`getItemStackService()`. Construit des items de menu, les lit depuis le YAML, et sérialise et compare des item stacks. Voir [Items de menu](./api-menu-item-stack).

```java
MenuItem item = menuPlugin.getItemStackService().newItem()
        .material("DIAMOND")
        .displayName("<aqua>Shop")
        .build();
ItemStack stack = item.build(player);
```

### `CustomItemService`

`getItemManager()`. Les items personnalisés de zMenu. Jamais null : quand la fonctionnalité des items personnalisés est désactivée, il ne connaît aucun item.

```java
if (menuPlugin.getItemManager().isCustomItem("magic_wand")) {
    menuPlugin.getItemManager().giveItem(player, "magic_wand");
}
```

### `ClickItemService`

`getClickItemService()`. Les items qui ouvrent un menu (`open-with-item`) : `create(Player, Menu)` construit l'item, `give(Player, Menu)` le donne, `give(Player, Menu, int amount, int uses)` en donne plusieurs, `find(ItemStack)` renvoie le menu pour lequel un item a été fait. `usesLeft(ItemStack)` donne le nombre d'utilisations restantes, et `withUses(Player, ItemStack, int)` une copie avec un autre nombre. À appeler sur le thread du joueur.

```java
import fr.maxlego08.menu.api.item.click.ClickItemService;

ClickItemService clickItems = menuPlugin.getClickItemService();
clickItems.give(player, menu);
Optional<Menu> opened = clickItems.find(player.getInventory().getItemInMainHand());
```

`Menu#openItem()` renvoie le `ClickItem` d'un inventaire, d'un dialogue ou d'un formulaire Bedrock. Pour en donner un à un menu construit par le code :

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

`getComponentsManager()`. Les loaders de composants d'items (`getLoader(name)`, `getLoaders()`). Les nouveaux composants vont dans `Registries.ITEM_COMPONENT`.

### `DupeManager`

`getDupeManager()`. Marque les items affichés par zMenu et les distingue des vrais items.

```java
boolean menuItem = menuPlugin.getDupeManager().isDupeItem(itemStack);
```

### `Enchantments`

`getEnchantments()`. Les enchantements, par le nom utilisé dans les menus.

```java
Optional<MenuEnchantment> sharpness = menuPlugin.getEnchantments().getEnchantments("sharpness");
```

### `AttributApplier`

`getAttributApplier()`. Applique des modificateurs d'attributs à un item stack (`applyAttributesModern`), comme le font les items de menu.

## Texte

### `TextService`

`TextService.get()`, aussi un service Bukkit. Le moteur de texte de zMenu (MiniMessageFlow) : compile une seule fois le texte configuré et l'affiche avec les placeholders. Voir [Texte et placeholders](./api-text).

### `MetaUpdater`

`getMetaUpdater()`. Transforme du texte en composants et modifie le nom et la lore des items.

```java
Component title = menuPlugin.getMetaUpdater().render("<gold>Hello %player%", placeholders, player);
```

### `PlaceholderService`

`getInventoryManager().getPlaceholderService()`. Résout les placeholders `%zmenu_…%`. Enregistrez les vôtres dans `Registries.PLACEHOLDER` (voir [Texte et placeholders](./api-text)).

```java
String page = menuPlugin.getInventoryManager().getPlaceholderService()
        .resolve("player_page", player).asText();
```

### `ToastHelper`

`getToastHelper()`. Envoie des toasts de progrès.

```java
menuPlugin.getToastHelper().showToast("diamond", "<green>Purchase done", ToastType.GOAL, null, false, player);
```

### `FontImage`

`getFontImage()`. Remplace les codes d'images de police dans un texte (`replace(text)`).

## Données et paramètres

### `SettingsService`

`getSettingsService()`. Enregistre les paramètres de votre plugin et lit ceux de zMenu. Voir [Paramètres](./api-settings).

```java
Settings zMenuSettings = menuPlugin.getSettingsService().get(menuPlugin, "zmenu").orElseThrow();
boolean debug = zMenuSettings.get(ZMenuSettings.DEBUG);
```

### `VariableService`

`getVariableService()`, expérimental. Les variables d'un joueur, de ce serveur, ou partagées par tous les serveurs. Voir [Données des joueurs et variables](./api-player-data).

```java
VariableRef coins = VariableRef.player(player.getUniqueId(), "coins");
menuPlugin.getVariableService().increment(coins, BigDecimal.TEN, null);
```

### `StorageManager`

`getStorageManager()`. La base de données de zMenu : mondes visités et animations jouées. Une lecture qui échoue lève une `StorageReadException`.

```java
try {
    Set<String> worlds = menuPlugin.getStorageManager().getVisitedWorlds(player.getUniqueId());
} catch (StorageReadException exception) {
    return;
}
```

## Serveur et exécution

### `MenuScheduler`

`getScheduler()`. Lance des tâches sur les schedulers de Paper : le même code fonctionne sur Folia. Les tâches sont des `MenuTask`.

```java
MenuTask task = menuPlugin.getScheduler().runAtEntityTimer(player, () -> tick(player), 20, 20);
task.cancel();
```

### `SoundService`

`getSoundService()`. Crée des sons et les lit depuis le YAML. Un nom inconnu de Minecraft est joué comme un son personnalisé.

```java
menuPlugin.getSoundService().create("ENTITY_EXPERIENCE_ORB_PICKUP", "MASTER", 1f, 1f).play(player);
```

### `TitleAnimationService`

`getTitleAnimationManager()`. Les animations de titre ; `getFirstLoader()` retourne le loader utilisé. Les nouveaux loaders vont dans `Registries.TITLE_ANIMATION`.

### `ClientVersionManager`

`getClientVersionManager()`. La version Minecraft du client d'un joueur, lue par Paper ou par un plugin de traduction (ViaVersion, ProtocolSupport). Ajoutez votre propre source avec `registerProvider(ClientVersionProvider)`.

```java
boolean dialogs = menuPlugin.getClientVersionManager().supportsDialogs(player);
```

### `PacketManager`

`getPacketManager()` retourne un `Optional` : vide tant qu'aucun hook de paquets n'est prêt.

```java
menuPlugin.getPacketManager().ifPresent(packets -> packets.editInventoryTitleName(player, Component.text("Shop")));
```

### `WebsiteManager`

Uniquement un service Bukkit. Le lien entre le serveur et le site de zMenu (`isLinked()`), utilisé par les commandes `/zm`.
