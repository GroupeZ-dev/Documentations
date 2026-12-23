---
title: Menus
description: Trouver, charger, ouvrir et construire des menus zMenu depuis le code, lire la session du joueur et la vue ouverte
---

# Menus

Tout ce qui concerne les menus passe par `MenuService` (`fr.maxlego08.menu.api.menu.MenuService`) : trouver un menu, charger les fichiers de menu de votre plugin, ouvrir un menu à un joueur et savoir où se trouve le joueur dans les menus.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.menu.MenuService;

MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
MenuService menuService = zMenu.getInventoryManager();
```

Consultez l'[introduction](./api-introduction) pour ajouter la dépendance `fr.maxlego08.menu:zmenu-api` (`1.2.0.0`). La Javadoc complète se trouve sur [repo.groupez.dev](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`InventoryManager` est devenu `MenuService`, `openInventory(...)` est devenu `open(...)`, `InventoryEngine` et `BaseInventory` sont devenus `MenuView`, `ContainerInventory` est devenu `ContainerMenu`, et les menus se trouvent par `Key` au lieu de leur nom. Voir [Migrer vers 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Trouver un menu

Chaque menu a une `Key` (Adventure `net.kyori.adventure.key.Key`) : le nom de son plugin et le nom de son fichier, en minuscules, chaque caractère qu'une clé ne peut pas contenir étant remplacé par `_`. `shop.yml` de zMenu est `zmenu:shop` ; `shop.yml` chargé par le plugin `MyAddon` est `myaddon:shop`.

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.menu.Menu;
import net.kyori.adventure.key.Key;

Key key = ZMenuKeys.fileKey("MyAddon", "shop");
Optional<Menu> shop = menuService.getInventory(key);

Optional<Menu> fromConfig = menuService.findInventory("myaddon:shop");
Optional<Menu> zMenuShop = menuService.findInventory("shop");
```

| Méthode | À utiliser pour |
|---|---|
| `getInventory(Key)` | une clé exacte |
| `findInventory(String)` | une référence écrite par un utilisateur dans un fichier ou une commande : `plugin:fichier` est cherché tel quel, un simple `fichier` d'abord dans zMenu, puis dans les autres plugins |
| `getInventoryKeys()` | les clés de tous les menus chargés |
| `getInventories()`, `getInventories(Plugin)` | tous les menus chargés, ou ceux d'un plugin |

Construisez les clés avec le bon utilitaire de `ZMenuKeys` :

- `ZMenuKeys.fileKey(namespace, fileName)` : la clé d'un fichier de menu. `-` reste `-`, donc `my-shop` et `my_shop` sont deux menus différents.
- `ZMenuKeys.key(value)` : une clé dans l'espace de noms `zmenu`, utilisée telle quelle.
- `ZMenuKeys.parse(text)` : une clé de registre écrite dans un fichier (types de menu, options, modes). La casse est ignorée, `-` et les espaces deviennent `_`, et une clé sans espace de noms appartient à `zmenu`. Ne l'utilisez pas pour les fichiers de menu.

Avec `enable-inventory-paths`, un menu de zMenu placé dans un sous-dossier a pour clé son chemin, par exemple `zmenu:admin/shop` (`ZMenuKeys.inventoryPathKey("admin/shop")`).

Utilisez `Menu#getFileName()` pour afficher un menu, et `Menu#key()` pour le comparer ou le stocker.

## Charger les fichiers de menu de votre plugin

Un addon peut fournir des fichiers de menu dans son jar et les charger depuis son propre dossier de données :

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

| Méthode | Ce qu'elle fait |
|---|---|
| `loadInventoryOrSaveResource(Plugin, String)` | copie la ressource de votre jar si le fichier n'existe pas, puis le charge |
| `loadInventory(Plugin, String)` | charge un fichier de votre dossier de données ; lève une exception s'il n'existe pas |
| `loadInventory(Plugin, File)` | charge n'importe quel fichier |
| `reloadInventory(Menu)` | relit le fichier du menu |
| `deleteInventory(Menu)`, `deleteInventory(Key)`, `deleteInventories(Plugin)` | retire un menu, ou tous les menus d'un plugin |

Les méthodes de chargement renvoient `null` quand le fichier contient `enable: false`. La clé du menu chargé est `ZMenuKeys.fileKey(yourPlugin.getName(), nomDuFichierSansExtension)`.

## Ouvrir un menu

Chaque méthode `open` renvoie un `OpenResult` :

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

| `OpenResult` | Signification |
|---|---|
| `OPENED` | le menu est ouvert |
| `OPENING` | le menu est construit hors du thread principal et s'ouvre un peu plus tard |
| `DENIED` | la condition d'ouverture du menu a refusé le joueur |
| `CANCELLED` | un listener de `MenuOpenEvent` l'a annulée |
| `FAILED` | erreur, menu inconnu, rien vers quoi revenir, ou joueur hors ligne |

`isSuccess()` vaut true pour `OPENED` et `OPENING`. `open(player, menu)` ouvre la page 1 avec un historique vide. Ouvrir une clé inconnue ferme l'inventaire du joueur et l'en informe.

### Navigation

zMenu garde les menus par lesquels le joueur est passé : vous ne gérez jamais vous-même une liste des menus précédents.

| Méthode | Ce qu'elle ouvre |
|---|---|
| `openFromCurrent(Player, Menu, int)` | un menu depuis celui que voit le joueur : le menu et la page actuels entrent dans l'historique, et « retour » y revient |
| `back(Player)` | le menu précédent de l'historique, à la page où le joueur l'a quitté |
| `home(Player)` | le premier menu de l'historique, en page 1, et vide l'historique |
| `openPage(Player, int)` | une autre page du menu que voit le joueur, en gardant l'historique |
| `reopen(Player)` | de nouveau le menu que voit le joueur, même page et même historique |
| `reopen(Player, Plugin)` | la même chose, seulement si le menu appartient à ce plugin |

```java
menuService.openFromCurrent(player, detailsMenu, 1);
menuService.back(player);
```

### `MenuOpenRequest`

Chaque méthode `open` construit une `MenuOpenRequest` (`api.menu.open`) et appelle `open(MenuOpenRequest)`. Construisez-en une vous-même pour tout contrôler :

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

Le builder part de la page 1, d'un historique vide, de `OpenCause.OPEN` et d'aucune donnée. `MenuOpenRequest.of(player, menu)` est cette requête par défaut ; le record offre aussi `withMenu`, `withPage`, `withHistory`, `withCause`, `withData` et `toBuilder()`.

### `OpenCause`

`OpenCause` indique pourquoi un menu est ouvert : `OPEN`, `REFRESH`, `PAGE`, `BACK`, `HOME`, `RELOAD`. C'est un ensemble ouvert : créez les vôtres avec `OpenCause.of(Key)`.

```java
OpenCause fromNpc = OpenCause.of(new NamespacedKey(plugin, "npc"));
menuService.open(MenuOpenRequest.builder(player, menu).cause(fromNpc).build());
```

`keepsTheMenu()` vaut true pour `REFRESH`, `PAGE` et `RELOAD` : les animations d'ouverture ne sont pas rejouées. Les listeners de `MenuOpenEvent` lisent la cause, par exemple pour réagir à un « retour » (voir [Événements](./api-events)).

### `OpenData` et `%open_<key>%`

`OpenData` contient des valeurs propres à une ouverture, comme le joueur ciblé. Dans le menu, une valeur est le placeholder `%open_<key>%` ; ailleurs, pour le menu que voit le joueur, `%zmenu_open_<key>%`. Les valeurs sont affichées telles quelles, jamais lues comme des couleurs, des balises MiniMessage ou des placeholders : elles sont donc sûres pour un texte saisi par un joueur.

```java
import fr.maxlego08.menu.api.menu.open.OpenData;

OpenData data = OpenData.builder()
        .value("target", target.getName())
        .value("home", "base")
        .build();
menuService.open(MenuOpenRequest.builder(player, menu).data(data).build());
```

Les valeurs sont conservées quand le menu est redessiné (pages, rafraîchissements, clics sur un canvas) et dans l'historique : `back` et `home` les restituent. Pour un dialogue, `OpenData.Builder#state(key, value)` définit l'état initial du canvas (voir [Dialogues](./api-dialogs)). Dans les fichiers de menu, les actions `inventory` et `dialog` acceptent une section `data:` pour les mêmes valeurs.

## La session du joueur

Chaque joueur en ligne a une seule `MenuSession` (`api.menu.session`) : la source de vérité unique pour le menu qu'il voit.

```java
import fr.maxlego08.menu.api.menu.session.MenuSession;

MenuSession session = menuService.session(player);
session.currentMenu().ifPresent(current -> player.sendMessage("You are in " + current.getFileName()));
int page = session.page();
int maxPage = session.maxPage();
String target = session.data().value("target");
```

| Méthode | Renvoie |
|---|---|
| `currentMenu()` | le menu que voit le joueur : menu coffre, dialogue ou formulaire Bedrock |
| `currentView()` | la `MenuView` ouverte, quand le menu actuel est un menu coffre |
| `page()`, `maxPage()` | la page et le nombre de pages, 1 quand aucun menu n'est ouvert |
| `data()` | l'`OpenData` du menu actuel |
| `history()` | les menus avant le menu actuel |
| `historyForNextMenu()` | l'historique auquel s'ajoutent le menu et la page actuels, pour un menu ouvert depuis celui-ci |

`session(Player)` crée la session si besoin ; `findSession(UUID)` ne renvoie qu'une session existante. La session est vidée quand le joueur quitte les menus (ferme le dernier, meurt, ouvre un inventaire qui n'est pas de zMenu) et supprimée quand il se déconnecte.

`MenuHistory` est immuable : `push`, `pop` et `replace` renvoient un nouvel historique. `entries()` liste les records `MenuHistory.Entry` (`menu()`, `page()`, `data()`), du plus ancien au plus récent ; `last()` est la destination de « retour », `first()` celle de « accueil ».

## Les menus sont immuables

`Menu` (`api.menu`) contient ce que tout menu possède, quel que soit son affichage : clé, nom, fichier, plugin, condition d'ouverture, actions d'ouverture et de fermeture, paramètres. Les menus de type coffre sont des `ContainerMenu` (`api.menu.type`), avec `ChestMenu` et `AnvilMenu` ; les dialogues et formulaires Bedrock sont d'autres sortes de `Menu`.

```java
import fr.maxlego08.menu.api.menu.type.ContainerMenu;

if (menu instanceof ContainerMenu container) {
    int size = container.size();
    Collection<Button> buttons = container.getButtons();
    int pages = container.maxPage(player);
    List<Button> onPage = container.buttonsOn(2);
}
```

Un `ContainerMenu` n'a pas de setters. `toBuilder()` donne un builder contenant toutes ses valeurs, pour construire une copie modifiée. La copie n'est pas enregistrée : ouvrez-la directement.

```java
ContainerMenu sale = container.toBuilder()
        .name("<gold>Shop - Sale")
        .build();
menuService.open(player, sale);
```

### Construire un menu depuis le code

`newContainerMenu(MenuType, Plugin, String)` démarre un builder avec les valeurs par défaut d'un fichier de menu. Sa clé est construite à partir du plugin et du nom.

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

Un builder ne construit qu'une fois. En plus de `name`, `size`, `buttons` et `patterns`, il accepte `fillItem(FillItem)`, `updateInterval`, `clearInventory`, `clearInventoryMode`, `cancelItemPickup`, `centerName(boolean)`, `preventClose(boolean)`, `settings(MenuSettings)`, `openRequirement`, `openActions`, `closeActions`, `openWithItem`, `replacement`, `titleAnimation`, `openAnimation`, `closeAnimation` et `attribute(...)`. `FillItem(MenuItem item, boolean useCache)` est l'item placé dans chaque slot avant les boutons ; `ContainerMenu.fill(item)` utilise le cache. Les boutons et les items se construisent comme décrit dans [Boutons](./api-buttons) et [Items de menu](./api-menu-item-stack).

### `MenuAttribute`

Les données sans champ dédié voyagent avec le menu sous forme de `MenuAttribute<T>`, défini pendant la construction ou le chargement du menu et lu avec `Menu#attribute` :

```java
import fr.maxlego08.menu.api.menu.MenuAttribute;

MenuAttribute<Integer> cooldown = MenuAttribute.of(new NamespacedKey(plugin, "cooldown"), Integer.class);

int seconds = menu.attribute(cooldown).orElse(0);
```

Gardez une seule instance par attribut (un champ de votre plugin). `AnvilMenu#getRenameRequirements()` lit ainsi l'attribut `AnvilMenu.RENAME_REQUIREMENTS`.

## Types de menu personnalisés

Un `MenuType` (registre `Registries.MENU_TYPE`) est une sorte de menu de type coffre. zMenu lit les clés communes à tous les menus, puis le type lit ses propres clés dans le builder. Un fichier de menu choisit un type avec `menu-type: <key>` ; sans cette clé, il utilise `zmenu:<type d'inventaire>` (`zmenu:chest`, `zmenu:anvil`). Le `type:` du fichier doit correspondre à l'`inventoryType()` du type.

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

## Options de menu

Une `MenuOption` (registre `Registries.MENU_OPTION`) lit des clés supplémentaires de chaque fichier de menu : menus coffre, dialogues et formulaires Bedrock. Une seule instance est partagée par tous les menus, elle ne garde donc aucun état : elle écrit ce qu'elle lit dans une `MenuOptionTarget` (`conditionalName(...)`, `attribute(...)`). Pour un menu coffre, la cible est le `ContainerMenu.Builder`.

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

`LoadContext` (`api.config.load`) donne le fichier (`file()`, `configuration()`, `section()`), son `owner()`, les `registries()`, et `report()` pour signaler avertissements et erreurs avec le fichier et le chemin. `load` peut lever une `InventoryException` : le menu n'est alors pas chargé.

### Enregistrer types et options

Enregistrez-les depuis votre `onLoad`, pour que les fichiers de menu puissent les utiliser dès leur premier chargement :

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

Tout ce qui est enregistré via le contexte est retiré quand votre plugin se désactive. Voir l'[introduction](./api-introduction) pour les autres façons d'enregistrer.

## La vue ouverte : `MenuView`

Une `MenuView` (`api.menu.view`) est un menu coffre affiché à un joueur : la fenêtre, les items placés dedans et dans l'inventaire du joueur, l'état des boutons. Chaque ouverture construit une nouvelle vue, y compris un changement de page ou un rafraîchissement. Récupérez la vue actuelle depuis la session :

```java
import fr.maxlego08.menu.api.menu.view.MenuView;

menuService.session(player).currentView().ifPresent(view -> {
    Menu current = view.getMenuInventory();
    int page = view.getPage();
    OpenCause cause = view.getOpenCause();
});
```

| Méthode | Renvoie |
|---|---|
| `state()`, `isClosed()` | `ViewState.OPENING`, `OPEN` ou `CLOSED` |
| `getOpenRequest()`, `getHistory()`, `getOpenCause()` | comment la vue a été ouverte |
| `getMenuInventory()`, `getPage()`, `getMaxPage()`, `getTitle()`, `getInventory()` | ce qu'elle affiche |
| `getItems()`, `getPlayerInventoryItems()` | les `PlacedItem` par slot |
| `getClearInventoryMode()` | comment l'inventaire du joueur est vidé |
| `setting(Setting)` | la valeur d'un paramètre pour ce menu |

`addItem(slot, itemStack)` place un item et renvoie un `PlacedItem`, ou `null` si la vue est fermée. Un `PlacedItem` exécute du code au clic :

```java
import fr.maxlego08.menu.api.menu.view.PlacedItem;

PlacedItem placed = view.addItem(13, new ItemStack(Material.EMERALD));
if (placed != null) {
    placed.setLeftClick(event -> player.sendMessage("Left click"))
          .setRightClick(event -> player.sendMessage("Right click"));
}
```

### Fermer une vue

Une vue se ferme une seule fois, via `close(CloseReason)` : elle arrête ses tâches, rend l'inventaire du joueur quand il quitte les menus et exécute les actions de fermeture. Un second appel ne fait rien et renvoie `false`. Elle ne ferme pas la fenêtre : utilisez `player.closeInventory()` pour cela.

| `CloseReason` | Quand |
|---|---|
| `CLOSED` | la fenêtre a été fermée : par le joueur, une action, un autre plugin, ou un inventaire qui n'est pas de zMenu |
| `SWITCH` | un autre menu zMenu l'a remplacée (autre menu, autre page ou rafraîchissement) |
| `DEATH` | le joueur est mort avec le menu ouvert |
| `QUIT` | le joueur a quitté le serveur |
| `OPEN_FAILED` | la vue n'a jamais été affichée (ouverture annulée ou construction échouée) ; les actions de fermeture ne s'exécutent pas |

`leavesTheMenus()` vaut true quand le joueur quitte les menus (historique abandonné, inventaire rendu) : toutes les raisons sauf `SWITCH` et `OPEN_FAILED`. Un `switch` sur `CloseReason` doit traiter `OPEN_FAILED`.

## Paramètres par menu

Un fichier de menu peut modifier pour lui-même certains paramètres de `config.yml` dans sa section `settings:`, et les paramètres propres à un addon sous le nom de l'addon en minuscules :

```yaml
settings:
  close-on-move: false
  cooldown-click-milliseconds: 100
  myaddon:
    max-claims: 3
```

`Menu#getSettings()` renvoie les `MenuSettings` propres au menu ; `getEffectiveSettings()` fusionne ceux de ses patterns, dans l'ordre, puis les siens. Pour un menu ouvert, lisez un paramètre via la vue, afin que la valeur du menu s'applique :

```java
import fr.maxlego08.menu.api.configuration.ZMenuSettings;

boolean closeOnMove = view.setting(ZMenuSettings.CLOSE_ON_MOVE);
int maxClaims = view.setting(MAX_CLAIMS);
```

`view.setting(...)` lit aussi les paramètres de votre addon déclarés modifiables par les menus. Leur déclaration est expliquée dans [Paramètres](./api-settings).

## Vider l'inventaire du joueur

Un menu avec `clear-inventory: true` vide l'inventaire du joueur tant qu'il est ouvert. L'apparence des slots est un `ClearInventoryMode` (`api.menu.option`, registre `Registries.CLEAR_INVENTORY_MODE`), choisi par `clear-inventory-type` dans le fichier de menu :

| Mode | Comportement |
|---|---|
| `zmenu:default` (`ClearInventoryMode.DEFAULT`) | retire les items jusqu'à la fermeture du menu |
| `zmenu:nms` | laisse les items sur le serveur et les cache au client avec le gestionnaire de paquets de zMenu (recommandé) |
| `zmenu:packet_event` | la même chose via PacketEvents, enregistré par le hook PacketEvents |

`clear-inventory-type: PACKET_EVENT` est lu comme `zmenu:packet_event` (casse ignorée, `-` lu comme `_`, voir `ClearInventoryMode.parseKey`). Un mode que personne n'a enregistré revient au mode par défaut. `ContainerMenu#getClearInventoryMode()` et `MenuView#getClearInventoryMode()` renvoient le mode d'un menu.

Un mode décide seulement de l'apparence des slots : zMenu retire les items, les garde et les rend de la même façon pour tous les modes. Pour ajouter le vôtre, implémentez `key()`, `storesInventory()`, `hideSlot(Player, int)`, `clearButtonSlot(Player, int)` et `reveal(Player)`, puis enregistrez-le :

```java
context.registry(Registries.CLEAR_INVENTORY_MODE).register(new MyClearInventoryMode(this));
```

### `ClearedInventoryService`

`ClearedInventoryService` (`api.menu.saved`, `MenuPlugin#getClearedInventoryService()`, aussi un service Bukkit) vide et rend l'inventaire. Les items retirés sont écrits dans les données persistantes du joueur dans le même tick : un crash ne garde jamais l'un sans l'autre.

| Méthode | Ce qu'elle fait |
|---|---|
| `enter(Player, ClearInventoryMode)` | vide l'inventaire ; ne fait rien si le même mode l'a déjà vidé |
| `leave(Player, LeaveReason)` | rend l'inventaire ; ce qui ne rentre pas reste en attente et est rendu plus tard |
| `state(Player)` | le `ClearedInventory` (mode, stored, slots, stashed, server, time), s'il est vidé |
| `stash(Player, int, ItemStack)` | met de côté un vrai item avant de l'écraser, pour le rendre avec l'inventaire |
| `givePending(Player)` | rend les items en attente qui rentrent |

Appelez ces méthodes sur le thread du joueur. Avant qu'un addon écrive un item à la place d'un item du joueur depuis un menu, il met de côté le vrai, même dans les menus sans `clear-inventory` :

```java
import fr.maxlego08.menu.api.menu.saved.ClearedInventoryService;

ClearedInventoryService service = zMenu.getClearedInventoryService();
ItemStack current = player.getInventory().getItem(8);
if (current != null && !current.getType().isAir()) {
    service.stash(player, 8, current);
}
player.getInventory().setItem(8, menuItem);
```

## Événements

L'ouverture et la fermeture déclenchent `MenuOpenEvent`, `MenuOpenedEvent` et `MenuCloseEvent`, et un `MenuListener` peut suivre tous les menus. Voir [Événements](./api-events).

## Étapes suivantes

- [Boutons](./api-buttons) : créer des boutons personnalisés
- [Actions](./api-actions) : actions personnalisées
- [Paramètres](./api-settings) : paramètres qu'un menu peut redéfinir
- [Dialogues](./api-dialogs) : dialogues et canvas
- [Événements](./api-events) : réagir à l'ouverture et à la fermeture
