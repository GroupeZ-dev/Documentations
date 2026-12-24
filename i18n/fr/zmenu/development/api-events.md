---
title: Événements
description: Écouter les événements Bukkit de zMenu et suivre les menus ouverts avec un MenuListener
---

# Événements

zMenu déclenche des événements Bukkit classiques. Écoutez-les avec un `Listener` Bukkit enregistré par votre plugin, comme n'importe quel autre événement.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`FastEvent`, `MenuService#registerFastEvent` et l'option `enable-fast-event` sont supprimés : zMenu déclenche toujours les événements Bukkit. `PlayerOpenInventoryEvent` s'appelle désormais `MenuOpenEvent`. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Vue d'ensemble

Tous les événements sont dans `fr.maxlego08.menu.api.event`. Aucun n'est asynchrone : ils sont déclenchés sur le thread du serveur (sur Folia, le thread de la région du joueur, et le thread de la région globale pour `SettingsChangeEvent`).

| Événement | Quand il est déclenché | Annulable |
|---|---|---|
| `MenuOpenEvent` | Avant l'ouverture d'un menu (menu coffre, dialogue ou formulaire Bedrock), changements de page compris | Oui |
| `MenuOpenedEvent` | Une fois un menu de type coffre affiché, ses items placés | Non |
| `MenuCloseEvent` | Une seule fois, à la fermeture de la vue d'un menu de type coffre | Non |
| `AnimationStartEvent` | Avant qu'une animation de slots ne joue dans un menu ouvert | Oui |
| `AnimationEndEvent` | Une fois une animation de slots terminée | Non |
| `MenuItemRemovedEvent` | zMenu a retiré un item de menu qu'un joueur a utilisé ou déplacé hors de son menu | Oui |
| `ClickItemUseEvent` | Un joueur a cliqué avec un item qui ouvre un menu ou lance des actions | Oui |
| `DialogResponseEvent` | Un joueur a cliqué sur un bouton de dialogue qui exécute des actions zMenu | Oui |
| `CanvasClickEvent` | Un joueur a cliqué sur un élément d'un canvas de dialogue | Oui |
| `CanvasStateChangeEvent` | Une valeur de l'état d'un canvas va changer | Oui |
| `SettingsChangeEvent` | Avant l'application d'une transaction de paramètres | Oui |
| `InventoryLoadEvent` | Un menu a été chargé depuis son fichier | Non |
| `ButtonLoadEvent` | Un bouton a été chargé depuis un fichier de menu | Non |
| `ButtonLoaderRegisterEvent` | zMenu a enregistré ses types de boutons intégrés, au démarrage | Non |
| `ZMenuItemsLoad` | Les items personnalisés de zMenu ont été chargés ou rechargés | Non |

Les événements annulables étendent `CancelledMenuEvent` (`isCancelled()`, `setCancelled(boolean)`). Utilisez `@EventHandler(ignoreCancelled = true)` pour ignorer ce qu'un autre plugin a déjà annulé.

```java
import org.bukkit.plugin.java.JavaPlugin;

public final class MyAddon extends JavaPlugin {

    @Override
    public void onEnable() {
        getServer().getPluginManager().registerEvents(new MenuEventsListener(), this);
    }
}
```

## Ouverture et fermeture des menus

### MenuOpenEvent

Déclenché avant l'ouverture d'un menu : menu coffre, dialogue ou formulaire Bedrock. Un changement de page, un rafraîchissement, `back` et `home` sont aussi des ouvertures ; `getCause()` permet de les distinguer. Les listeners peuvent modifier la requête ou l'annuler ; une ouverture annulée renvoie `OpenResult.CANCELLED` à celui qui l'a demandée.

| Méthode | Renvoie |
|---|---|
| `getPlayer()` | le `Player` |
| `getMenu()` | le `Menu` à ouvrir |
| `getPage()`, `setPage(int)` | la page |
| `getHistory()`, `setHistory(MenuHistory)` | l'historique des menus du joueur |
| `getCause()` | l'`OpenCause` : `OPEN`, `REFRESH`, `PAGE`, `BACK`, `HOME`, `RELOAD`, ou celle d'un addon (`OpenCause.of(key)`) |
| `getRequest()`, `setRequest(MenuOpenRequest)` | la requête complète ; une nouvelle requête doit concerner le même joueur |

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

Pour ouvrir un autre menu à la place, remplacez la requête :

```java
menuService.findInventory("shop_closed").ifPresent(menu -> event.setRequest(event.getRequest().withMenu(menu)));
```

`menuService` est `MenuPlugin#getInventoryManager()`. `MenuOpenRequest` propose aussi `withPage`, `withHistory`, `withCause` et `withData`. L'ouverture de menus depuis le code est décrite sur la page [Inventaires](./api-inventory).

### MenuOpenedEvent

Déclenché une fois qu'un menu de type coffre est affiché au joueur, après le placement de ses items, pour les ouvertures synchrones comme asynchrones. Pas pour les dialogues ni les formulaires Bedrock.

| Méthode | Renvoie |
|---|---|
| `getView()` | la `MenuView` désormais ouverte |
| `getPlayer()` | le `Player` |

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

Déclenché une seule fois à la fermeture de la vue d'un menu de type coffre, quelle qu'en soit la cause.

| Méthode | Renvoie |
|---|---|
| `getView()` | la `MenuView` fermée |
| `getPlayer()` | le `Player` |
| `getReason()` | la `CloseReason` |

| `CloseReason` | Signification |
|---|---|
| `CLOSED` | la fenêtre a été fermée : par le joueur, une action de fermeture, un autre plugin, ou un inventaire qui n'est pas un inventaire zMenu |
| `SWITCH` | un autre menu zMenu l'a remplacée (autre menu, autre page, rafraîchissement) |
| `DEATH` | le joueur est mort avec le menu ouvert |
| `QUIT` | le joueur a quitté le serveur avec le menu ouvert |
| `OPEN_FAILED` | la vue n'a jamais été affichée : l'ouverture a été annulée ou a échoué ; les actions de fermeture ne s'exécutent pas |

`reason.leavesTheMenus()` vaut true quand le joueur quitte réellement les menus (ni `SWITCH`, ni `OPEN_FAILED`).

```java
import fr.maxlego08.menu.api.event.MenuCloseEvent;

@EventHandler
public void onClose(MenuCloseEvent event) {
    if (!event.getReason().leavesTheMenus()) return;
    sessions.remove(event.getPlayer().getUniqueId());
}
```

### AnimationStartEvent et AnimationEndEvent

`AnimationStartEvent` est déclenché avant qu'une animation de slots (ouverture, fermeture ou inactivité) ne joue dans un menu ouvert. S'il est annulé, l'animation ne joue pas et le menu s'affiche complet. `isFreeze()` et `setFreeze(boolean)` indiquent si le menu ignore les clics pendant l'animation.

`AnimationEndEvent` est déclenché à la fin de l'animation : jouée jusqu'au bout, ou terminée plus tôt parce qu'une autre a commencé, que le menu s'est fermé ou que le serveur s'arrête. `isCompleted()` vaut true quand chaque étape a été jouée à temps.

Les deux fournissent `getPlayer()`, `getInventory()` (la `MenuView`), `getAnimation()` (`api.animation.slot.Animation`) et `getPlayback()` (`AnimationPlayback`).

## Items de menu

### MenuItemRemovedEvent

Déclenché quand zMenu a retiré un item de menu sorti de son menu : un joueur l'a utilisé, jeté, posé, ramassé, cliqué dans un autre inventaire… L'item est déjà retiré. Annuler l'événement ne fait qu'ignorer les `anti-dupe-actions` de `config.yml`.

Il n'est pas déclenché pour le nettoyage interne de zMenu (boutons retirés à la fermeture d'un menu, items laissés par un crash), ni pour un clic sur un bouton du menu ouvert, qui est seulement annulé.

| Méthode | Renvoie |
|---|---|
| `getPlayer()` | le `Player` |
| `getItemStack()` | une copie de l'item retiré |
| `getSource()` | la `RemovalSource` : `INTERACT`, `INTERACT_ENTITY`, `PLACE`, `CONSUME`, `DROP`, `PICKUP`, `SWAP`, `CLICK` (`id()` donne `interact`, `drop`…) |
| `getLocation()` | la position du joueur |
| `getMenu()` | la `Key` du menu d'où vient l'item, ou `null` quand zMenu ne le connaît plus |

```java
import fr.maxlego08.menu.api.event.MenuItemRemovedEvent;

@EventHandler
public void onMenuItemRemoved(MenuItemRemovedEvent event) {
    logger.warning(event.getPlayer().getName() + " had a menu item (" + event.getSource().id() + ")");
}
```

### ClickItemUseEvent

Se déclenche quand un joueur clique avec un item qui ouvre un menu (`open-with-item`) ou lance des actions (la mécanique `on-click`), avant la vérification de ses conditions. Il ne se déclenche pas pendant son délai. Annulé, l'item ne fait rien et aucun délai ne démarre, mais un item qui ouvre un menu n'est toujours pas posé.

| Méthode | Renvoie |
|---|---|
| `getPlayer()` | le joueur |
| `getItemStack()` | une copie de l'item en main |
| `getHand()` | la main |
| `getClick()` | `LEFT`, `RIGHT`, `SHIFT_LEFT` ou `SHIFT_RIGHT` |
| `getTarget()` | `AIR`, `BLOCK` ou `ENTITY` |
| `getMenu()` | le menu à ouvrir, ou `null` quand l'item lance des actions |
| `getItemId()` | l'identifiant de l'item personnalisé, ou `null` |

```java
import fr.maxlego08.menu.api.event.ClickItemUseEvent;

@EventHandler
public void onClickItemUse(ClickItemUseEvent event) {
    if (event.getMenu() != null && this.isInCombat(event.getPlayer())) event.setCancelled(true);
}
```

## Dialogues et canvas

Ces trois événements transportent une interaction de `api.dialog.handler`. Chaque interaction fournit `player()`, `dialog()` (le `DialogInventory`), `dialogName()` (`<plugin>:<name>`), `data()` (les `OpenData` avec lesquelles le dialogue a été ouvert) et `state(key)` (une valeur de l'état du canvas). Les événements sont déclenchés avant les handlers enregistrés sur le dialogue ; voir [Dialogues](./api-dialogs).

### DialogResponseEvent

Déclenché quand un joueur clique sur un bouton d'un dialogue zMenu qui exécute des actions zMenu (`custom-click`), une fois les valeurs des champs lues et vérifiées. S'il est annulé, les actions du bouton ne s'exécutent pas ; l'`after-action` du dialogue s'applique quand même.

`getResponse()` renvoie une `DialogResponse` : `button()` (le nom du bouton : sa clé sous `multi-actions`, `yes` ou `no` pour une confirmation…) et `inputs()` (les valeurs des champs par clé).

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

Déclenché quand un joueur clique sur un élément d'un canvas de dialogue (un bouton, un item, le second clic d'une confirmation), avant les handlers de clic et les actions YAML de l'élément. S'il est annulé, rien d'autre ne s'exécute et le dialogue n'est pas redessiné.

`getClick()` renvoie un `CanvasClick` : `element()` (le nom de l'élément), `list()` et `entry()` (pour un élément dessiné dans une liste), et `refresh()` pour redessiner le dialogue après le clic.

### CanvasStateChangeEvent

Déclenché avant qu'un widget ou une action `canvas-*` ne modifie une valeur de l'état du canvas. S'il est annulé, la valeur reste inchangée et aucune action `on-change` ne s'exécute. Une valeur qu'un plugin écrit avec `CanvasStateService#set` ne déclenche rien : un listener qui écrit l'état ne peut donc pas boucler.

`getChange()` renvoie un `CanvasChange` : `element()` (le widget, vide pour une action), `key()`, `previous()` et `value()` (`null` si la valeur n'existe pas ou est supprimée).

```java
import fr.maxlego08.menu.api.event.CanvasStateChangeEvent;

@EventHandler(ignoreCancelled = true)
public void onStateChange(CanvasStateChangeEvent event) {
    if (event.getChange().key().equals("amount") && "0".equals(event.getChange().value())) {
        event.setCancelled(true);
    }
}
```

## Paramètres

### SettingsChangeEvent

Déclenché sur le thread de la région globale avant l'application d'une `SettingsTransaction`, une fois ses valeurs validées et son auteur autorisé. S'il est annulé, rien n'est appliqué et le commit se termine avec `SettingsCommitStatus.CANCELLED`. Il n'est pas déclenché par `Settings#reload()`.

| Méthode | Renvoie |
|---|---|
| `getSettings()` | les `Settings` modifiés |
| `getActor()` | le `CommandSender` qui fait la modification, ou `null` pour du code |
| `getBefore()`, `getAfter()` | le `SettingsSnapshot` des valeurs actuelles et une fois appliquées |
| `getChanges()` | la liste des `SettingChange` (`setting()`, `oldValue()`, `newValue()`) |
| `cancel(String)`, `getCancelMessage()` | annule avec une raison affichée à l'auteur |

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

Voir [Paramètres](./api-settings).

## Chargement

### InventoryLoadEvent

Déclenché chaque fois qu'un menu est chargé depuis son fichier, celui de zMenu ou celui d'un addon. `getPlugin()` est le plugin propriétaire du fichier, `getFile()` le fichier, `getInventory()` le `Menu` chargé.

```java
import fr.maxlego08.menu.api.event.InventoryLoadEvent;

@EventHandler
public void onInventoryLoad(InventoryLoadEvent event) {
    logger.info("Loaded " + event.getInventory().key().asString() + " from " + event.getFile().getName());
}
```

### ButtonLoadEvent

Déclenché quand un bouton a été lu depuis un fichier de menu, ses options chargées. `getConfiguration()` et `getPath()` donnent le YAML lu, `getButtonLoader()` le `ButtonLoader` de son type, `getButton()` le `Button`, `getButtonManager()` le `ButtonService`.

```java
import fr.maxlego08.menu.api.event.ButtonLoadEvent;

@EventHandler
public void onButtonLoad(ButtonLoadEvent event) {
    if (event.getConfiguration().getBoolean(event.getPath() + ".myaddon-glow")) {
        glowingButtons.add(event.getButton().getName());
    }
}
```

Pour ajouter une clé à tous les boutons, préférez une option de bouton (`Registries.BUTTON_OPTION`, voir [Étendre zMenu](./api-extensions)).

### ButtonLoaderRegisterEvent

Déclenché une seule fois au démarrage, après l'enregistrement des types de boutons intégrés de zMenu. Il fournit `getButtonManager()`, `getInventoryManager()` et `getPatternManager()`. Enregistrez vos propres types de boutons dans `Registries.BUTTON` (voir [Boutons](./api-buttons)), pas depuis cet événement.

### ZMenuItemsLoad

Déclenché une fois les items personnalisés de zMenu et leurs mécaniques chargés. `getLoadedItemIds()` donne les identifiants des items, `isReload()` distingue un rechargement du premier chargement. Il étend directement l'`Event` de Bukkit.

## MenuListener

`fr.maxlego08.menu.api.menu.MenuListener` suit les vues des menus de type coffre depuis le code, avec des points d'accroche que les événements n'ont pas : il peut prendre en charge l'écriture des items dans l'inventaire (un inventaire en paquets, par exemple). Pour tout le reste, préférez les événements ci-dessus.

Chaque méthode a une implémentation par défaut et s'exécute sur le thread du joueur ; le joueur est `view.getPlayer()`.

| Méthode | Appelée |
|---|---|
| `boolean onPlaceItem(MenuView, PlacedItem, boolean antiDupe)` | quand un item est placé dans une vue, avant son écriture ; renvoyez `true` si vous l'avez affiché vous-même et que l'inventaire ne doit pas être écrit. `item.isInPlayerInventory()` indique un slot de l'inventaire du joueur |
| `boolean onUpdateItem(MenuView, PlacedItem)` | quand l'item d'un bouton déjà placé est remplacé après l'ouverture (une texture de tête chargée, par exemple) ; même valeur de retour |
| `boolean onAnimatePlayerSlot(MenuView, int slot, ItemStack)` | quand une animation de slots dessine dans un slot de l'inventaire du joueur (0-8 la barre d'action, 9-35 le reste ; `null` le vide) ; renvoyez `true` si vous l'avez affiché vous-même, et le vrai item reste dans le slot |
| `void onPreOpen(MenuView, MenuOpenRequest)` | avant la construction de la vue |
| `void onOpened(MenuView)` | une fois la vue affichée, ouvertures synchrones comme asynchrones |
| `void onClose(MenuView, CloseReason)` | une seule fois, à la fermeture de la vue |
| `void onButtonClick(MenuView, PlacedItem)` | quand le joueur clique sur un item de la vue, avant ses handlers |
| `void onSwitch(MenuView from, MenuView to)` | quand un autre menu zMenu remplace une vue, avant que l'ancienne ne se ferme avec `CloseReason.SWITCH` |

Enregistrez-le sur le `MenuService`. zMenu retire les listeners d'un plugin quand celui-ci se désactive ; `unregisterInventoryListener` en retire un plus tôt.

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

`getInventoryListeners()` renvoie les listeners enregistrés.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les méthodes reçoivent la `MenuView` au lieu du joueur : `addItem` devient `onPlaceItem`, `updateItem` devient `onUpdateItem`, `onInventoryPreOpen` devient `onPreOpen`, `onInventoryPostOpen` devient `onOpened`, `onInventoryClose` devient `onClose` (désormais appelée à chaque fermeture), `onInventorySwitch` devient `onSwitch`. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>
