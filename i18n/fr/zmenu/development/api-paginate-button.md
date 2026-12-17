---
title: Boutons paginés
description: Affichez une liste sur plusieurs pages d'un menu zMenu 1.2.0.0 avec PaginateButton, ou avec une pagination propre avec GenericPaginationButton.
---

# Boutons paginés

Un bouton paginé dessine une liste (joueurs, warps, quêtes…) dans ses slots, une page à la fois. zMenu propose deux façons de faire :

| Classe | Pages | Navigation |
|---|---|---|
| `PaginateButton` | les pages du menu : la page 2 du menu affiche la deuxième partie de la liste | boutons `next`, `previous`, `jump` |
| `GenericPaginationButton<T>` | sa propre page, gardée par joueur et par identifiant de contexte, pendant que le menu reste sur la même page | boutons `pagination_next`, `pagination_previous` |

Lisez d'abord [Boutons personnalisés](./api-buttons) : un bouton paginé est un `Button` avec un `ButtonLoader`, enregistré dans `Registries.BUTTON`.

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`onRender` et `paginate` prennent un `MenuView` (`fr.maxlego08.menu.api.menu.view`) au lieu d'un `InventoryEngine`, `Pagination` a été déplacée dans `api.menu.view`, et `PaginationManager#getMenuPage`/`getMenuMaxPage` sont remplacées par la `MenuSession` du joueur. Voir [Migrer vers 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## `PaginateButton` : les pages du menu

`fr.maxlego08.menu.api.button.PaginateButton` étend `Button`. Il est permanent (`isPermanent()` renvoie `true`) et a un affichage spécial (`hasSpecialRender()` renvoie `true`) : zMenu appelle donc `onRender` sur chaque page au lieu de dessiner un seul item. Vous écrivez deux méthodes :

| Méthode | Ce qu'elle fait |
|---|---|
| `getPaginationSize(Player)` | le nombre d'éléments de la liste pour ce joueur |
| `onRender(Player, MenuView)` | dessine les éléments de la page courante |

Dans `onRender`, la méthode utilitaire `paginate` de `Button` fait le découpage :

```java
protected <T> void paginate(List<T> elements, MenuView inventory, BiConsumer<Integer, T> consumer)
```

Elle prend la page de la vue (`inventory.getPage()`, qui commence à 1), découpe la liste en pages aussi longues que le nombre de slots du bouton, et appelle le consumer avec chaque slot du bouton et l'élément à y dessiner. Dessinez-le avec `inventory.addItem(slot, item)`, qui renvoie un `PlacedItem` pour gérer les clics (`setClick`, `setLeftClick`, `setRightClick`, `setMiddleClick`…). Les clics dans le menu sont déjà annulés.

### Calcul des pages et de la page maximale

À l'ouverture du menu, zMenu calcule sa page maximale :

1. chaque bouton donne sa page (d'après sa `page` ou son slot) ;
2. le `PaginateButton` qui a le plus grand `getPaginationSize(player)` donne `ceil(taille / nombre de ses slots)` ;
3. la page maximale est la plus grande de ces valeurs, au moins 1.

Avec 45 joueurs et 21 slots, le menu a 3 pages : la page 1 affiche les éléments 1 à 21, la page 2 les éléments 22 à 42, la page 3 les éléments 43 à 45.

La page maximale est recalculée à chaque ouverture, donc aussi quand le joueur change de page (`next`, `previous`, `jump`, `MenuService#openPage`) ou quand le menu est rouvert (`MenuService#reopen`). Lisez-la avec `inventory.getMaxPage()`, ou `%maxPage%` / `%max-page%` dans le menu ; la page courante est `%page%`. `getPaginationSize` est appelée à chaque ouverture : gardez-la rapide.

<CalloutContainer type="tip">

<CalloutTitle>Afficher quelque chose quand la liste est vide</CalloutTitle>

<CalloutDescription>
Une liste vide ne dessine rien. Renvoyez `true` dans `hasPermission()` et `false` dans `checkPermission(...)` quand la liste est vide : zMenu dessine alors le bouton `else` de la section.
</CalloutDescription>

</CalloutContainer>

### La classe `Pagination`

`fr.maxlego08.menu.api.menu.view.Pagination<T>` découpe vous-même une liste ou les valeurs d'une map, avec des pages qui commencent à 1 : `paginate(list, size, page)` et `paginateReverse(list, size, page)` (les derniers éléments d'abord), avec les deux mêmes méthodes pour une `Map`. Utilisez-la quand `paginate` ne convient pas, par exemple pour afficher les éléments les plus récents d'abord :

```java
List<Entry> page = new Pagination<Entry>().paginateReverse(entries, this.getSlots().size(), inventory.getPage());
```

## Exemple complet : joueurs en ligne

Une liste des autres joueurs en ligne, sous forme de têtes. Un clic téléporte vers le joueur.

```java
package com.example.players;

import fr.maxlego08.menu.api.button.PaginateButton;
import fr.maxlego08.menu.api.menu.view.MenuView;
import fr.maxlego08.menu.api.text.Placeholders;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

import java.util.Comparator;
import java.util.List;

public class OnlinePlayersButton extends PaginateButton {

    private List<Player> players(Player viewer) {
        return Bukkit.getOnlinePlayers().stream()
                .map(Player.class::cast)
                .filter(other -> !other.equals(viewer) && viewer.canSee(other))
                .sorted(Comparator.comparing(Player::getName))
                .toList();
    }

    @Override
    public int getPaginationSize(@NotNull Player player) {
        return this.players(player).size();
    }

    @Override
    public boolean hasPermission() {
        return true;
    }

    @Override
    public boolean checkPermission(@NotNull Player player, @NotNull MenuView inventory, @NotNull Placeholders placeholders) {
        return super.checkPermission(player, inventory, placeholders) && this.getPaginationSize(player) > 0;
    }

    @Override
    public void onRender(@NotNull Player player, @NotNull MenuView inventory) {
        this.paginate(this.players(player), inventory, (slot, target) -> {
            Placeholders placeholders = new Placeholders();
            placeholders.registerRaw("target_name", target.getName());
            placeholders.register("target_world", target.getWorld().getName());

            ItemStack item = this.buildAsOwner(player, target, placeholders);
            inventory.addItem(this.isPlayerInventory(), slot, item).setClick(event -> {
                if (!target.isOnline()) return;
                player.closeInventory();
                player.teleportAsync(target.getLocation());
            });
        });
    }
}
```

`buildAsOwner` construit l'item de la section avec les placeholders et définit le propriétaire de la tête : l'item de la section doit être une `PLAYER_HEAD`. Pour le construire sans tête, utilisez `this.getItemStack().build(player, false, placeholders)`. Un nom de joueur est enregistré avec `registerRaw`, il est donc affiché tel quel.

Le bouton n'a pas de clé à lui, `NoneLoader` suffit (il utilise le constructeur sans argument) :

```java
zMenu.registerAddon(this, context ->
        context.registry(Registries.BUTTON).register(new NoneLoader(this, OnlinePlayersButton.class, "example_online_players")));
```

Dans un fichier de menu :

```yaml
size: 54
name: "<gold>Players <gray>(%page%/%max-page%)"
items:
  players:
    type: example_online_players
    slots:
      - 10-16
      - 19-25
      - 28-34
    item:
      material: PLAYER_HEAD
      name: "<yellow>%target_name%"
      lore:
        - "<gray>World: %target_world%"
        - ""
        - "<yellow>Click to teleport"
    else:
      slot: 22
      item:
        material: BARRIER
        name: "<red>Nobody else is online"
  previous:
    type: previous
    slot: 48
    item:
      material: ARROW
      name: "<yellow>Previous page"
  next:
    type: next
    slot: 50
    item:
      material: ARROW
      name: "<yellow>Next page"
```

`next` et `previous` sont permanents par défaut, et ne sont dessinés que lorsqu'il existe une page où aller.

## `GenericPaginationButton` : une pagination propre

`fr.maxlego08.menu.api.button.GenericPaginationButton<T>` pagine une liste sans changer la page du menu : un menu peut ainsi contenir plusieurs listes, chacune avec sa propre page. La page est stockée par le `PaginationManager` (`MenuService#getPaginationManager()`) par joueur et par identifiant de contexte : elle est conservée quand le menu est fermé puis rouvert, jusqu'à ce qu'elle soit réinitialisée ou que le joueur se déconnecte.

Vous écrivez :

| Méthode | Ce qu'elle fait |
|---|---|
| `getContextId(Player)` | l'identifiant de cette pagination, partagé avec ses boutons `pagination_next` et `pagination_previous` |
| `getPaginationManager()` | le `PaginationManager` de zMenu |
| `getElements(Player)` | la liste |
| `getPaginationSize(Player)` | le nombre d'éléments |
| `renderElement(Player, MenuView, int slot, T element, Placeholders)` | dessine un élément dans un slot |

`onRender` est déjà écrite (elle est `final`) : elle lit la page, enregistre la page maximale dans le `PaginationManager`, et appelle `renderElement` pour chaque élément de la page avec des placeholders contenant `page` (qui commence à 1) et `max_page`.

`GenericPaginateButton`, sa classe parente, donne aussi `getCurrentPage(Player)` (qui commence à 0), `getCurrentPageOneIndexed(Player)`, `setCurrentPage`, `nextPage`, `previousPage`, `resetPagination`, `getMaxPage(Player)` (qui commence à 0), `hasNextPage` et `hasPreviousPage`. La page maximale vaut `(taille - 1) / nombre de slots`, en commençant à 0.

<CalloutContainer type="warning">

<CalloutTitle>C'est toujours un PaginateButton</CalloutTitle>

<CalloutDescription>
`GenericPaginationButton` étend `PaginateButton` : son `getPaginationSize` compte donc aussi dans la page maximale du menu. Ne mettez pas de boutons `next` et `previous` dans un menu qui n'utilise que sa propre pagination.
</CalloutDescription>

</CalloutContainer>

### Exemple : une palette de blocs

```java
package com.example.palette;

import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.button.GenericPaginationButton;
import fr.maxlego08.menu.api.menu.pagination.PaginationManager;
import fr.maxlego08.menu.api.menu.view.MenuView;
import fr.maxlego08.menu.api.text.Placeholders;
import org.bukkit.Material;
import org.bukkit.entity.Player;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

import java.util.List;

public class PaletteButton extends GenericPaginationButton<Material> {

    private final PaginationManager paginationManager;
    private final String contextId;
    private final List<Material> materials;

    public PaletteButton(MenuPlugin menuPlugin, String contextId, List<Material> materials) {
        this.paginationManager = menuPlugin.getInventoryManager().getPaginationManager();
        this.contextId = contextId;
        this.materials = materials;
    }

    @Override
    public @NotNull String getContextId(@NotNull Player player) {
        return this.contextId;
    }

    @Override
    public @NotNull PaginationManager getPaginationManager() {
        return this.paginationManager;
    }

    @Override
    protected @NotNull List<Material> getElements(@NotNull Player player) {
        return this.materials;
    }

    @Override
    public int getPaginationSize(@NotNull Player player) {
        return this.materials.size();
    }

    @Override
    protected void renderElement(@NotNull Player player, @NotNull MenuView inventory, int slot, @NotNull Material element, @NotNull Placeholders placeholders) {
        placeholders.register("material", element.name());
        ItemStack item = this.getCustomItemStack(player, false, placeholders).withType(element);
        inventory.addItem(slot, item).setClick(event -> player.getInventory().addItem(new ItemStack(element, 64)));
    }
}
```

```java
package com.example.palette;

import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.button.Button;
import fr.maxlego08.menu.api.button.ButtonLoader;
import fr.maxlego08.menu.api.button.DefaultButtonValue;
import org.bukkit.Material;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.plugin.Plugin;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.util.List;
import java.util.Objects;

public class PaletteButtonLoader extends ButtonLoader {

    private final MenuPlugin menuPlugin;

    public PaletteButtonLoader(Plugin plugin, MenuPlugin menuPlugin) {
        super(plugin, "example_palette");
        this.menuPlugin = menuPlugin;
    }

    @Override
    public @Nullable Button load(@NotNull YamlConfiguration configuration, @NotNull String path, @NotNull DefaultButtonValue defaultButtonValue) {
        String contextId = configuration.getString(path + "context-id", "palette");
        List<Material> materials = configuration.getStringList(path + "materials").stream()
                .map(Material::matchMaterial)
                .filter(Objects::nonNull)
                .toList();
        return new PaletteButton(this.menuPlugin, contextId, materials);
    }
}
```

Les boutons de navigation sont les boutons `pagination_previous` et `pagination_next` de zMenu. Ils trouvent le bouton paginé du menu qui a le même `context-id`. Avec `only-refresh-button: true`, ils ne redessinent que ce bouton ; sinon ils rouvrent le menu.

```yaml
size: 54
name: "<dark_green>Palette"
items:
  palette:
    type: example_palette
    context-id: palette
    slots:
      - 0-44
    materials:
      - STONE
      - GRANITE
      - DIORITE
      - ANDESITE
    item:
      material: STONE
      name: "<green>%material%"
      lore:
        - "<gray>Page %page%/%max_page%"
  palette-previous:
    type: pagination_previous
    context-id: palette
    only-refresh-button: true
    slot: 48
    item:
      material: ARROW
      name: "<yellow>Previous"
  palette-next:
    type: pagination_next
    context-id: palette
    only-refresh-button: true
    slot: 50
    item:
      material: ARROW
      name: "<yellow>Next"
```

Pour revenir à la première page d'une pagination, appelez `resetPagination(player)`, ou utilisez l'action `reset-pagination` dans un fichier de menu (`context-id`, ou une liste `context-ids` ; `reset-type: all` réinitialise toutes les paginations du joueur) :

```yaml
actions:
  - type: reset-pagination
    context-id: palette
```

La page d'une pagination peut aussi être affichée n'importe où avec `%zmenu_pagination_page_one_indexed_<context-id>%` et `%zmenu_pagination_max_page_<context-id>%`.

## Étapes suivantes

- [Boutons personnalisés](./api-buttons)
- [Inventaires](./api-inventory)
- [Actions personnalisées](./api-actions)
