---
title: Paginated Buttons
description: Show a list over several pages of a zMenu 1.2.0.0 menu with PaginateButton, or with a pagination of its own with GenericPaginationButton.
---

# Paginated Buttons

A paginated button draws a list (players, warps, quests…) in its slots, one page at a time. zMenu offers two ways:

| Class | Pages | Navigation |
|---|---|---|
| `PaginateButton` | the pages of the menu: page 2 of the menu shows the second part of the list | `next`, `previous`, `jump` buttons |
| `GenericPaginationButton<T>` | its own page, kept per player and per context id, while the menu stays on the same page | `pagination_next`, `pagination_previous` buttons |

Read [Custom Buttons](./api-buttons) first: a paginated button is a `Button` with a `ButtonLoader`, registered in `Registries.BUTTON`.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`onRender` and `paginate` take a `MenuView` (`fr.maxlego08.menu.api.menu.view`) instead of an `InventoryEngine`, `Pagination` moved to `api.menu.view`, and `PaginationManager#getMenuPage`/`getMenuMaxPage` are replaced by the player's `MenuSession`. See [Migrating to 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## `PaginateButton`: the pages of the menu

`fr.maxlego08.menu.api.button.PaginateButton` extends `Button`. It is permanent (`isPermanent()` returns `true`) and has a special render (`hasSpecialRender()` returns `true`), so zMenu calls `onRender` on every page instead of drawing one item. You write two methods:

| Method | What it does |
|---|---|
| `getPaginationSize(Player)` | the number of elements in the list for this player |
| `onRender(Player, MenuView)` | draws the elements of the current page |

In `onRender`, the `paginate` helper of `Button` does the slicing:

```java
protected <T> void paginate(List<T> elements, MenuView inventory, BiConsumer<Integer, T> consumer)
```

It takes the page of the view (`inventory.getPage()`, starting at 1), cuts the list into pages as long as the button has slots, and calls the consumer with each slot of the button and the element to draw there. Draw it with `inventory.addItem(slot, item)`, which returns a `PlacedItem` for the click handlers (`setClick`, `setLeftClick`, `setRightClick`, `setMiddleClick`…). Clicks in the menu are already cancelled.

### How pages and the max page are computed

When the menu opens, zMenu computes its max page:

1. each button gives its page (from its `page` or its slot);
2. the `PaginateButton` with the largest `getPaginationSize(player)` gives `ceil(size / number of its slots)`;
3. the max page is the largest of these, at least 1.

With 45 players and 21 slots, the menu has 3 pages: page 1 shows elements 1 to 21, page 2 elements 22 to 42, page 3 elements 43 to 45.

The max page is computed again at each opening, so also when the player changes page (`next`, `previous`, `jump`, `MenuService#openPage`) or when the menu is reopened (`MenuService#reopen`). Read it with `inventory.getMaxPage()`, or `%maxPage%` / `%max-page%` in the menu; the current page is `%page%`. `getPaginationSize` is called at each opening: keep it cheap.

<CalloutContainer type="tip">

<CalloutTitle>Show something when the list is empty</CalloutTitle>

<CalloutDescription>
An empty list draws nothing. Return `true` from `hasPermission()` and `false` from `checkPermission(...)` when the list is empty: zMenu then draws the `else` button of the section.
</CalloutDescription>

</CalloutContainer>

### The `Pagination` class

`fr.maxlego08.menu.api.menu.view.Pagination<T>` cuts a list or the values of a map yourself, pages starting at 1: `paginate(list, size, page)` and `paginateReverse(list, size, page)` (the last elements first), with the same two methods for a `Map`. Use it when `paginate` does not fit, for example to show the newest elements first:

```java
List<Entry> page = new Pagination<Entry>().paginateReverse(entries, this.getSlots().size(), inventory.getPage());
```

## Complete example: online players

A list of the other online players, as heads. A click teleports to the player.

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

`buildAsOwner` builds the item of the section with the placeholders and sets the head's owner: the section's item must be a `PLAYER_HEAD`. To build it without a head, use `this.getItemStack().build(player, false, placeholders)`. A player name is registered with `registerRaw`, so it is shown as written.

The button has no keys of its own, so `NoneLoader` is enough (it uses the no-argument constructor):

```java
zMenu.registerAddon(this, context ->
        context.registry(Registries.BUTTON).register(new NoneLoader(this, OnlinePlayersButton.class, "example_online_players")));
```

In a menu file:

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

`next` and `previous` are permanent by default, and are only drawn when there is a page to go to.

## `GenericPaginationButton`: a pagination of its own

`fr.maxlego08.menu.api.button.GenericPaginationButton<T>` pages a list without changing the page of the menu, so a menu can hold several lists, each with its own page. The page is stored by the `PaginationManager` (`MenuService#getPaginationManager()`) per player and per context id: it is kept when the menu is closed and opened again, until it is reset or the player quits.

You write:

| Method | What it does |
|---|---|
| `getContextId(Player)` | the id of this pagination, shared with its `pagination_next` and `pagination_previous` buttons |
| `getPaginationManager()` | zMenu's `PaginationManager` |
| `getElements(Player)` | the list |
| `getPaginationSize(Player)` | the number of elements |
| `renderElement(Player, MenuView, int slot, T element, Placeholders)` | draws one element in one slot |

`onRender` is written for you (it is `final`): it reads the page, stores the max page in the `PaginationManager`, and calls `renderElement` for each element of the page with placeholders holding `page` (starting at 1) and `max_page`.

`GenericPaginateButton`, its parent, also gives `getCurrentPage(Player)` (starting at 0), `getCurrentPageOneIndexed(Player)`, `setCurrentPage`, `nextPage`, `previousPage`, `resetPagination`, `getMaxPage(Player)` (starting at 0), `hasNextPage` and `hasPreviousPage`. The max page is `(size - 1) / number of slots`, starting at 0.

<CalloutContainer type="warning">

<CalloutTitle>It is still a PaginateButton</CalloutTitle>

<CalloutDescription>
`GenericPaginationButton` extends `PaginateButton`, so its `getPaginationSize` also counts in the max page of the menu. Do not put `next` and `previous` buttons in a menu that only uses its own pagination.
</CalloutDescription>

</CalloutContainer>

### Example: a block palette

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

The navigation buttons are zMenu's `pagination_previous` and `pagination_next`. They find the paginated button of the menu with the same `context-id`. With `only-refresh-button: true` they redraw only that button; otherwise they reopen the menu.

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

To start a pagination again from its first page, call `resetPagination(player)`, or use the `reset-pagination` action in a menu file (`context-id`, or a `context-ids` list; `reset-type: all` resets every pagination of the player):

```yaml
actions:
  - type: reset-pagination
    context-id: palette
```

The page of a pagination can also be shown anywhere with `%zmenu_pagination_page_one_indexed_<context-id>%` and `%zmenu_pagination_max_page_<context-id>%`.

## Next steps

- [Custom Buttons](./api-buttons)
- [Inventories](./api-inventory)
- [Custom actions](./api-actions)
