---
title: Dialogs
description: Open, load and write zMenu dialogs from code, react to their clicks and answers, and extend dialog canvases with sources, actions and widgets
---

# Dialogs

zMenu shows Paper dialogs (Minecraft 1.21.7+) written in YAML, with an optional **canvas**: images, text and click areas drawn at pixel positions. This page covers the dialog API for addons: finding and opening dialogs, shipping your own, reacting to what players do, and extending canvases. For the YAML format, see [Dialogues](../configurations/dialogues).

## The dialog service

`MenuPlugin#getDialogManager()` returns the `DialogService`. It is **null** when the server cannot show dialogs (older than 1.21.7), so check it before use. The service is also registered as a Bukkit service (`DialogService.class`).

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.dialog.DialogService;

MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
DialogService dialogs = zMenu.getDialogManager();
if (dialogs == null) {
    getLogger().warning("Dialogs need Paper 1.21.7 or newer");
    return;
}
```

## Dialog names

A dialog is named `<plugin>:<name>`: the plugin that loaded it and its file name without `.yml` (with `enable-inventory-paths`, its path in zMenu's folder). Actions, `/zm dialogs open`, the canvas state and handlers all use this name. Names are read in any case.

- `getDialog(String)` finds a dialog by name (`"myaddon:homes"`); `getDialog(Plugin, String)` and `getDialog(String, String)` by plugin and name.
- `name(DialogInventory)` gives the name of a loaded dialog. Do not build it from `Menu#getPlugin()`: for a dialog it is always zMenu.
- `getDialogs()` and `getDialogNames()` list every loaded dialog.

zMenu's own `dialogs` folder is also the reloadable registry `Registries.DIALOG` (keys `zmenu:<file>`). Dialogs loaded by other plugins are not in it: use `getDialog` for them.

## Opening a dialog

```java
import fr.maxlego08.menu.api.menu.open.MenuOpenRequest;
import fr.maxlego08.menu.api.menu.open.OpenResult;

DialogInventory dialog = dialogs.getDialog("myaddon:homes").orElseThrow();

OpenResult result = dialogs.open(MenuOpenRequest.builder(player, dialog)
        .data("target", target.getName())
        .build());
```

`open(MenuOpenRequest)` returns an `OpenResult` (`OPENED`, `OPENING`, `DENIED`, `CANCELLED`, `FAILED`). The request data is read as `%open_<key>%` everywhere in the dialog, and kept while a canvas draws the dialog again. `OpenData#state()` gives the initial canvas values (see [Canvas state](#canvas-state)). A player whose client cannot show dialogs gets the dialog's fallback inventory. The shortcuts `openDialog(Player, DialogInventory)` and `openDialog(Player, DialogInventory, MenuHistory)` open with no data. See [Inventories](./api-inventory) for `MenuOpenRequest` and the open events.

## Shipping dialogs with your addon

### From files

Save your file, then load it with a path relative to your data folder:

```java
@Override
public void onEnable() {
    saveResource("dialogs/homes.yml", false);
    try {
        dialogs.loadInventory(this, "dialogs/homes.yml");
    } catch (InventoryException exception) {
        getLogger().severe("Cannot load homes.yml: " + exception.getMessage());
    }
}
```

The dialog is named `myaddon:homes`. `loadInventory` also accepts a `File`, and a `DialogInventory` class for a custom implementation. It throws `InventoryException` (checked) and `DialogException` (unchecked). The dialogs a plugin loaded are removed when it disables; `deleteDialog(Plugin)` removes them earlier.

### Written in code

`DialogService#register(Plugin, String, Supplier<? extends ConfigurationSection>)` registers a dialog built from a YAML section, named `<plugin>:<name>` as a file `dialogs/<name>.yml` of your plugin would be. The supplier runs at each dialog load (zMenu's enable, `/zm reload`), so the dialog can follow your configuration. `registerDefault` does the same for a dialog the server owner can edit: the file `plugins/<plugin>/dialogs/<name>.yml` is written from the supplier when it does not exist, then read at each load.

Called inside `registerAddon` in `onLoad`, the dialog is in the first resource pack. Called later, it is loaded at once and the pack is generated again on the next tick. A file loaded under the same name wins, with a warning. The dialog is removed when your plugin disables.

The `api.dialog.builder` package writes those sections with the same keys as the files: `DialogBuilder`, `DialogButtonBuilder`, `CanvasBodyBuilder`, `Canvas` and `CanvasElementBuilder`. `set(path, value)` writes any other key.

```java
import fr.maxlego08.menu.api.dialog.builder.Canvas;
import fr.maxlego08.menu.api.dialog.builder.CanvasBodyBuilder;
import fr.maxlego08.menu.api.dialog.builder.DialogBuilder;
import fr.maxlego08.menu.api.registry.Registries;

@Override
public void onLoad() {
    MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
    zMenu.registerAddon(this, context -> {
        context.registry(Registries.CANVAS_SOURCE).register(new HomesSource(this));

        DialogService dialogs = zMenu.getDialogManager();
        if (dialogs == null) return;
        dialogs.registerDefault(this, "homes", () -> DialogBuilder.multiAction("<gold>Your homes")
                .canvas(CanvasBodyBuilder.builder(220, 120)
                        .fallback("<gray>Load the server pack to see your homes")
                        .add(Canvas.panel("bg").texture("panels/frame").border(4).at(0, 0).size(220, 120))
                        .add(Canvas.list("homes").source("myhomes:homes").perPage(5).at(10, 20).slot(200, 16)
                                .template(Canvas.row("home")
                                        .add(Canvas.item("icon").fromEntry())
                                        .add(Canvas.text("name").text("<white>%entry_name%"))
                                        .add(Canvas.button("go").text("<green>Go").size(30, 12)))
                                .previous(10, 100, 30, 12, "«").next(180, 100, 30, 12, "»")))
                .exitButton(button -> button.label("<gray>Close"))
                .toSection());
    });
}
```

`DialogBuilder.of(type, name)` takes any type (`notice`, `confirmation`, `multi_action`, `server_links`, `dialog_list`); `notice`, `confirmation` and `multiAction` are shortcuts. Buttons are set with `notice(...)`, `yes(...)`, `no(...)`, `action(key, ...)` and `exitButton(...)`, each a `DialogButtonBuilder` (`label`, `tooltip`, `width`, `actions`). Actions are lists of maps written like YAML: `List.of(Map.of("type", "message", "messages", List.of("Bye")))`. `toSection()`, `toMap()` and `toYaml()` give the result.

## Reacting to clicks, changes and answers

### Handlers

`DialogService#handlers(Plugin)` gives your plugin's `DialogHandlers`: Java code bound by dialog name and element, key or button. They work for YAML dialogs and code dialogs alike, survive `/zm reload` and edits that keep the names, and are removed when your plugin disables. A dialog name without a plugin is your own (`homes` is `<plugin>:homes`); write `zmenu:shop` to reach another plugin's dialog.

```java
DialogHandlers handlers = dialogs.handlers(this);

handlers.onClick("homes", "go", click -> click.entry()
        .ifPresent(home -> this.teleport(click.player(), home.id())));

handlers.onChange("homes", "sort", change -> {
    if (!change.player().hasPermission("homes.sort")) change.reject();
});

handlers.onResponse("homes", "close", response -> getLogger().info(response.inputs().toString()));
```

| Handler | Gets | Can |
|---|---|---|
| `onClick(dialog, element, …)` | `CanvasClick`: `element()`, `list()`, `entry()` (the `CanvasEntry` in a list fed by a source) | `cancel()` the element's YAML requirements and actions, `refresh()` the dialog |
| `onChange(dialog, key, …)` | `CanvasChange`: `element()`, `key()`, `previous()`, `value()` | `reject()` the change |
| `onResponse(dialog, button, …)` | `DialogResponse`: `button()`, `inputs()` | `cancel()` the button's actions |

All three extend `DialogInteraction`: `player()`, `dialog()`, `dialogName()`, `data()` (the `OpenData` of the opening) and `state(key)` (a canvas value). Handlers run on the player's thread, in registration order; a handler that throws is logged and the others still run. An element with a click handler is clickable even without YAML actions. `clear()` removes every handler of your plugin.

`DialogResponse#button()` is the key of the button under `multi-actions`, `yes` or `no` for a confirmation, `notice`, `exit-button` or `server-links`.

### Events

Each interaction also fires a cancellable Bukkit event, **before** the handlers:

| Event | Getter | Cancelled |
|---|---|---|
| `CanvasClickEvent` | `getClick()` | Nothing else runs and the dialog is not drawn again |
| `CanvasStateChangeEvent` | `getChange()` | The value stays as it was and no `on-change` action runs |
| `DialogResponseEvent` | `getResponse()` | The button's actions do not run; the dialog's `after-action` still applies |

The order is: event, then handlers, then the YAML actions. A value set with `CanvasStateService#set` fires nothing. See [Events](./api-events).

## Dialog types

Every dialog is a `DialogInventory` (it extends `Menu`), with `getDialogType()` returning a `DialogType`: `NOTICE`, `CONFIRMATION`, `MULTI_ACTION`, `SERVER_LINKS` or `DIALOG_LIST`. The `api.dialog.inventory` package has one interface per type:

| Interface | Reads |
|---|---|
| `NoticeDialogInventory` | The single button: `getLabel()`, `getLabelTooltip()`, `getLabelWidth()` |
| `ConfirmationDialogInventory` | `getYesActionButtonRecord()`, `getNoActionButtonRecord()`, texts and widths |
| `MultiActionDialogInventory` | `getActionButtons()`, `getNumberOfColumns()` |
| `ServerLinksDialogInventory` | `getExitActionButton()` |
| `DialogListDialogInventory` | `getEntries()`, `getBackButton()`, `getExitActionButton()`, `getNumberOfColumns()` |

`DialogInventory` itself gives the bodies and inputs (`getDialogBodies()`, `getDialogInputs()`), `getExternalTitle()`, `canCloseWithEscape()`, `isPause()` and `getAfterAction()`.

## Custom dialog actions

The `type` of a dialog button (`custom-click`, `static`) selects a `DialogActionLoader` from `Registries.DIALOG_ACTION`. The loader reads the button's section once, and returns a `ZDialogAction` that builds the Paper `DialogAction` each time the dialog is shown.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.dialog.DialogActionLoader;
import fr.maxlego08.menu.api.dialog.option.ZDialogAction;
import fr.maxlego08.menu.api.exception.DialogException;
import fr.maxlego08.menu.api.text.TextService;
import fr.maxlego08.menu.hooks.minimessageflow.TextTemplate;
import io.papermc.paper.registry.data.dialog.action.DialogAction;
import net.kyori.adventure.key.Key;
import net.kyori.adventure.text.event.ClickEvent;
import org.bukkit.configuration.file.YamlConfiguration;
import org.jetbrains.annotations.NotNull;

import java.io.File;

public final class ProfileActionLoader implements DialogActionLoader {

    @Override
    public @NotNull Key key() {
        return Key.key("myaddon", "profile");
    }

    @Override
    public @NotNull ZDialogAction load(@NotNull MenuPlugin plugin, @NotNull YamlConfiguration configuration, @NotNull String path, @NotNull File file) {
        String url = configuration.getString(path + ".url");
        if (url == null) throw new DialogException("Missing url in " + file.getName());
        TextTemplate template = TextService.get().flow().compileText(url);
        return (inputs, player, zMenu, view, button, placeholders) ->
                DialogAction.staticAction(ClickEvent.openUrl(TextService.render(template, placeholders, player)));
    }
}
```

Register it with `context.registry(Registries.DIALOG_ACTION).register(new ProfileActionLoader())`, then use it in a dialog:

```yaml
multi-actions:
  profile:
    text: "<aqua>My profile"
    type: myaddon:profile
    url: "https://stats.example.net/%player%"
```

`ZDialogAction#build` receives the dialog inputs, the player, zMenu, the `MenuView`, the button and the `Placeholders`; return null for no action.

## Canvases

`MenuPlugin#getCanvasManager()` returns the `CanvasManager`, or null when the server cannot show dialogs. It resolves glyphs (`resolveGlyph`), generates the resource pack (`regenerate`, `getGeneratedPack`), tells whether a player can see canvases (`canSeeCanvas`), lists the problems found at the last pack generation (`getProblems`) and opens a dialog again (`reopen(player, dialog)`).

### Canvas state

Canvas widgets keep their values in the `CanvasStateService` (`CanvasManager#getStateService()`), in memory only, by player, dialog and key. Inside the dialog a value is `%canvas_<key>%`; elsewhere `%zmenu_canvas_<dialog>:<key>%`.

- `get(uuid, dialog, key)`, `set(uuid, dialog, key, value, keep)`, `remove(...)`, `all(uuid, dialog)`.
- `CanvasStateService.Keep`: `OPEN` (until the dialog is opened again from outside) or `SESSION` (until the player leaves or zMenu reloads).
- `CanvasStateService.isValidKey(key)`: a key without spaces, dots or placeholders, and not `dialog`.

In handlers, `interaction.state(key)` reads a value for you. To start a dialog with values, give them to the opening: `OpenData.builder().state("sort", "name").build()` in `MenuOpenRequest.builder(...).data(...)`.

### List sources

The canvas `list` widget (and the options of a dropdown) can show entries from your plugin: `entries: { source: "myhomes:homes" }` in YAML, `Canvas.list(...).source(...)` in code. A source is a `CanvasSource` registered in `Registries.CANVAS_SOURCE`, from `onLoad` so dialogs find it when they load.

```java
import fr.maxlego08.menu.api.dialog.canvas.source.CanvasEntry;
import fr.maxlego08.menu.api.dialog.canvas.source.CanvasListQuery;
import fr.maxlego08.menu.api.dialog.canvas.source.CanvasListSource;

public final class HomesSource implements CanvasListSource {

    private final HomesPlugin plugin;

    public HomesSource(HomesPlugin plugin) {
        this.plugin = plugin;
    }

    @Override
    public @NotNull Key key() {
        return Key.key("myhomes", "homes");
    }

    @Override
    public @NotNull List<CanvasEntry> entries(@NotNull CanvasListQuery query) {
        return this.plugin.cachedHomes(query.player()).stream()
                .map(home -> CanvasEntry.builder(home.name())
                        .field("name", home.name())
                        .field("world", home.world())
                        .item(home.icon())
                        .build())
                .toList();
    }
}
```

- `CanvasListSource#entries` gives every entry: zMenu filters and pages them. `CanvasPagedSource#page` gives one `CanvasPage` at a time (entries and total), filtering itself with `query.filter()`, for large lists; it cannot feed a dropdown.
- `CanvasListQuery` holds the `player()`, the opening `data()`, the canvas `context()`, the `filter()`, the `page()` (from 1) and `perPage()`.
- A `CanvasEntry` has an `id` (stable across openings: handlers get it back), text fields (`%entry_<field>%`), an optional item (`item: entry` draws it with its tooltip) and an optional icon glyph. Every value is shown as written.
- `icons()` declares the icons the entries can draw, so the resource pack holds them: every vanilla item by default (`CanvasIcons.allItems()`), `CanvasIcons.none()`, or `CanvasIcons.of(...)` / `plus(...)` for custom glyphs.

A source runs on the player's thread each time the canvas is drawn, once per drawing: it must not block. Load slow data before opening the dialog or keep it in a cache.

### Custom canvas widget

A widget is a canvas element that keeps a value in the canvas state and changes it on a click. Build it on `AbstractCanvasWidget` (package `api.dialog.canvas.widget`), which handles the state, the shared keys (`key`, `default`, `keep`, `x`, `y`, `enabled`, `hover`, `escape-placeholders`, `on-change`), the click path (`CanvasStateChangeEvent`, change handlers, `on-change`, redraw) and refused changes.

This counter goes from 1 to `max`; each click adds one:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.dialog.canvas.CanvasBuilder;
import fr.maxlego08.menu.api.dialog.canvas.CanvasElement;
import fr.maxlego08.menu.api.dialog.canvas.CanvasElementLoader;
import fr.maxlego08.menu.api.dialog.canvas.CanvasRenderContext;
import fr.maxlego08.menu.api.dialog.canvas.CanvasSections;
import fr.maxlego08.menu.api.dialog.canvas.CanvasVariants;
import fr.maxlego08.menu.api.dialog.canvas.widget.AbstractCanvasWidget;
import fr.maxlego08.menu.api.dialog.canvas.widget.CanvasWidgetSettings;
import net.kyori.adventure.key.Key;
import net.kyori.adventure.text.event.ClickEvent;
import org.bukkit.configuration.ConfigurationSection;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.util.List;
import java.util.Set;

public final class CounterWidget extends AbstractCanvasWidget {

    private static final int WIDTH = 40;
    private static final int HEIGHT = 12;
    private final int max;

    public CounterWidget(@NotNull CanvasWidgetSettings settings, int max) {
        super(settings);
        this.max = max;
    }

    private @Nullable ClickEvent increment(@NotNull CanvasRenderContext context) {
        int amount = Integer.parseInt(this.value(context));
        return amount >= this.max ? null : this.change(context, String.valueOf(amount + 1));
    }

    @Override
    public void collectVariants(@NotNull CanvasVariants variants) {
        variants.text("default", this.settings.y());
        variants.area(this.settings.y(), WIDTH, HEIGHT);
    }

    @Override
    public void render(@NotNull CanvasRenderContext context, @NotNull CanvasBuilder builder) {
        String value = this.value(context);
        builder.text(this.text(context, "<white>%value%", value), "default", this.settings.x(), this.settings.y());
        builder.area(this.settings.x(), this.settings.y(), WIDTH, HEIGHT, this.increment(context), this.hover(context, value));
    }

    @Override
    public void serialize(@NotNull ConfigurationSection section) {
        this.settings.serialize(section, "myaddon:counter", "1");
        section.set("max", this.max);
    }

    @Override
    public @NotNull List<String> problems(int canvasWidth, int canvasHeight) {
        return outside(this.settings.x() + WIDTH, this.settings.y() + HEIGHT, canvasWidth, canvasHeight, "the counter");
    }

    public static final class Loader implements CanvasElementLoader {

        private static final Set<String> KEYS = CanvasWidgetSettings.keys("max");

        @Override
        public @NotNull Key key() {
            return Key.key("myaddon", "counter");
        }

        @Override
        public @NotNull CanvasElement load(@NotNull MenuPlugin plugin, @NotNull String name, @NotNull ConfigurationSection section, @NotNull String source) {
            CanvasSections.rejectUnknownKeys(section, KEYS, name, source);
            int max = section.contains("max") ? CanvasSections.requireInt(section, "max", name, source) : 10;
            return new CounterWidget(CanvasWidgetSettings.read(plugin, name, section, source, "1"), max);
        }
    }
}
```

Register the loader in `Registries.CANVAS_ELEMENT`, from `onLoad`:

```java
zMenu.registerAddon(this, context -> context.registry(Registries.CANVAS_ELEMENT).register(new CounterWidget.Loader()));
```

Then use the widget in a canvas, by the key of its loader:

```yaml
elements:
  amount:
    type: "myaddon:counter"
    x: 10
    y: 20
    default: "2"
    max: 5
    on-change:
      - type: message
        messages: ["Amount: %previous% > %value%"]
```

In code: `Canvas.element("myaddon:counter", "amount").at(10, 20).set("max", 5)`.

What each part does:

- **Loader**: `CanvasWidgetSettings.read` reads the shared keys and fails like the built-in widgets (bad `key`, bad `keep`…). `CanvasWidgetSettings.keys(...)` adds your own keys to the shared ones, and `CanvasSections.rejectUnknownKeys` rejects any other key, so a typo fails at load. `CanvasSections.requireInt`, `requireString` and `error` give the same error messages as zMenu.
- **`collectVariants`**: declares every font line and click area the widget can draw. The resource pack is generated before any player opens the dialog, so anything not declared here cannot be drawn.
- **`render`**: `value(context)` reads the current value (state, else `default`); `text(...)` formats a text with `%value%`; `hover(...)` builds the `hover` tooltip; `change(context, newValue)` gives the click event that sets the value, or null when the widget is disabled (`enabled`) for the player.
- **`problems`**: the widget's problems, listed with the canvas problems when the pack is generated (`CanvasManager#getProblems`); `outside(...)` checks the canvas edges.
- **`serialize`**: writes the widget back as YAML.

For a widget showing pages of options, extend `AbstractPagedCanvasWidget`. A plain element that is not a widget implements `CanvasElement` and makes its click areas with `context.click(name(), player -> { ...; return refresh; })`: the click then goes through `CanvasClickEvent` and the click handlers, and returning `true` draws the dialog again.
