---
title: Dialogues
description: Ouvrir, charger et écrire des dialogues zMenu depuis le code, réagir à leurs clics et réponses, et étendre les canvas avec des sources, des actions et des widgets
---

# Dialogues

zMenu affiche des dialogues Paper (Minecraft 1.21.7+) écrits en YAML, avec un **canvas** optionnel : des images, du texte et des zones cliquables placés au pixel près. Cette page présente l'API des dialogues pour les addons : trouver et ouvrir des dialogues, fournir les vôtres, réagir aux actions des joueurs et étendre les canvas. Pour le format YAML, voir [Dialogues](../configurations/dialogues).

## Le service de dialogues

`MenuPlugin#getDialogManager()` renvoie le `DialogService`. Il vaut **null** quand le serveur ne peut pas afficher de dialogues (versions antérieures à 1.21.7) : vérifiez-le avant de l'utiliser. Le service est aussi enregistré comme service Bukkit (`DialogService.class`).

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

## Noms des dialogues

Un dialogue est nommé `<plugin>:<name>` : le plugin qui l'a chargé et le nom de son fichier sans `.yml` (avec `enable-inventory-paths`, son chemin dans le dossier de zMenu). Les actions, `/zm dialogs open`, l'état du canvas et les handlers utilisent tous ce nom. La casse des noms est ignorée.

- `getDialog(String)` trouve un dialogue par son nom (`"myaddon:homes"`) ; `getDialog(Plugin, String)` et `getDialog(String, String)` par plugin et nom.
- `name(DialogInventory)` donne le nom d'un dialogue chargé. Ne le construisez pas à partir de `Menu#getPlugin()` : pour un dialogue, c'est toujours zMenu.
- `getDialogs()` et `getDialogNames()` listent tous les dialogues chargés.

Le dossier `dialogs` de zMenu est aussi le registre rechargeable `Registries.DIALOG` (clés `zmenu:<file>`). Les dialogues chargés par d'autres plugins n'y sont pas : utilisez `getDialog` pour eux.

## Ouvrir un dialogue

```java
import fr.maxlego08.menu.api.menu.open.MenuOpenRequest;
import fr.maxlego08.menu.api.menu.open.OpenResult;

DialogInventory dialog = dialogs.getDialog("myaddon:homes").orElseThrow();

OpenResult result = dialogs.open(MenuOpenRequest.builder(player, dialog)
        .data("target", target.getName())
        .build());
```

`open(MenuOpenRequest)` renvoie un `OpenResult` (`OPENED`, `OPENING`, `DENIED`, `CANCELLED`, `FAILED`). Les données de la requête se lisent `%open_<key>%` partout dans le dialogue, et sont conservées tant qu'un canvas redessine le dialogue. `OpenData#state()` donne les valeurs initiales du canvas (voir [État du canvas](#état-du-canvas)). Un joueur dont le client ne peut pas afficher de dialogues reçoit l'inventaire de repli du dialogue. Les raccourcis `openDialog(Player, DialogInventory)` et `openDialog(Player, DialogInventory, MenuHistory)` ouvrent sans données. Voir [Inventaires](./api-inventory) pour `MenuOpenRequest` et les événements d'ouverture.

## Fournir des dialogues avec votre addon

### Depuis des fichiers

Sauvegardez votre fichier, puis chargez-le avec un chemin relatif à votre dossier de données :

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

Le dialogue s'appelle `myaddon:homes`. `loadInventory` accepte aussi un `File`, et une classe `DialogInventory` pour une implémentation personnalisée. Elle lève `InventoryException` (vérifiée) et `DialogException` (non vérifiée). Les dialogues chargés par un plugin sont retirés quand il se désactive ; `deleteDialog(Plugin)` les retire plus tôt.

### Écrits en code

`DialogService#register(Plugin, String, Supplier<? extends ConfigurationSection>)` enregistre un dialogue construit à partir d'une section YAML, nommé `<plugin>:<name>` comme le serait un fichier `dialogs/<name>.yml` de votre plugin. Le supplier est appelé à chaque chargement des dialogues (activation de zMenu, `/zm reload`), le dialogue peut donc suivre votre configuration. `registerDefault` fait de même pour un dialogue que l'administrateur peut modifier : le fichier `plugins/<plugin>/dialogs/<name>.yml` est écrit depuis le supplier s'il n'existe pas, puis lu à chaque chargement.

Appelé dans `registerAddon` depuis `onLoad`, le dialogue fait partie du premier resource pack. Appelé plus tard, il est chargé immédiatement et le pack est régénéré au tick suivant. Un fichier chargé sous le même nom l'emporte, avec un avertissement. Le dialogue est retiré quand votre plugin se désactive.

Le package `api.dialog.builder` écrit ces sections avec les mêmes clés que les fichiers : `DialogBuilder`, `DialogButtonBuilder`, `CanvasBodyBuilder`, `Canvas` et `CanvasElementBuilder`. `set(path, value)` écrit n'importe quelle autre clé.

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

`DialogBuilder.of(type, name)` accepte n'importe quel type (`notice`, `confirmation`, `multi_action`, `server_links`, `dialog_list`) ; `notice`, `confirmation` et `multiAction` sont des raccourcis. Les boutons se définissent avec `notice(...)`, `yes(...)`, `no(...)`, `action(key, ...)` et `exitButton(...)`, chacun un `DialogButtonBuilder` (`label`, `tooltip`, `width`, `actions`). Les actions sont des listes de maps écrites comme en YAML : `List.of(Map.of("type", "message", "messages", List.of("Bye")))`. `toSection()`, `toMap()` et `toYaml()` donnent le résultat.

## Réagir aux clics, changements et réponses

### Handlers

`DialogService#handlers(Plugin)` donne les `DialogHandlers` de votre plugin : du code Java lié par le nom du dialogue et de l'élément, de la clé ou du bouton. Ils servent aussi bien les dialogues YAML que ceux écrits en code, survivent à `/zm reload` et aux modifications qui gardent les noms, et sont retirés quand votre plugin se désactive. Un nom de dialogue sans plugin désigne le vôtre (`homes` vaut `<plugin>:homes`) ; écrivez `zmenu:shop` pour atteindre le dialogue d'un autre plugin.

```java
DialogHandlers handlers = dialogs.handlers(this);

handlers.onClick("homes", "go", click -> click.entry()
        .ifPresent(home -> this.teleport(click.player(), home.id())));

handlers.onChange("homes", "sort", change -> {
    if (!change.player().hasPermission("homes.sort")) change.reject();
});

handlers.onResponse("homes", "close", response -> getLogger().info(response.inputs().toString()));
```

| Handler | Reçoit | Peut |
|---|---|---|
| `onClick(dialog, element, …)` | `CanvasClick` : `element()`, `list()`, `entry()` (la `CanvasEntry` dans une liste alimentée par une source) | `cancel()` les requirements et actions YAML de l'élément, `refresh()` le dialogue |
| `onChange(dialog, key, …)` | `CanvasChange` : `element()`, `key()`, `previous()`, `value()` | `reject()` le changement |
| `onResponse(dialog, button, …)` | `DialogResponse` : `button()`, `inputs()` | `cancel()` les actions du bouton |

Les trois étendent `DialogInteraction` : `player()`, `dialog()`, `dialogName()`, `data()` (l'`OpenData` de l'ouverture) et `state(key)` (une valeur du canvas). Les handlers s'exécutent sur le thread du joueur, dans l'ordre d'enregistrement ; un handler qui lève une exception est journalisé et les autres s'exécutent quand même. Un élément qui a un handler de clic est cliquable même sans actions YAML. `clear()` retire tous les handlers de votre plugin.

`DialogResponse#button()` est la clé du bouton sous `multi-actions`, `yes` ou `no` pour une confirmation, `notice`, `exit-button` ou `server-links`.

### Événements

Chaque interaction déclenche aussi un événement Bukkit annulable, **avant** les handlers :

| Événement | Getter | Annulé |
|---|---|---|
| `CanvasClickEvent` | `getClick()` | Rien d'autre ne s'exécute et le dialogue n'est pas redessiné |
| `CanvasStateChangeEvent` | `getChange()` | La valeur reste inchangée et aucune action `on-change` ne s'exécute |
| `DialogResponseEvent` | `getResponse()` | Les actions du bouton ne s'exécutent pas ; l'`after-action` du dialogue s'applique quand même |

L'ordre est : événement, puis handlers, puis actions YAML. Une valeur définie avec `CanvasStateService#set` ne déclenche rien. Voir [Événements](./api-events).

## Types de dialogues

Chaque dialogue est un `DialogInventory` (qui étend `Menu`), dont `getDialogType()` renvoie un `DialogType` : `NOTICE`, `CONFIRMATION`, `MULTI_ACTION`, `SERVER_LINKS` ou `DIALOG_LIST`. Le package `api.dialog.inventory` a une interface par type :

| Interface | Donne accès à |
|---|---|
| `NoticeDialogInventory` | L'unique bouton : `getLabel()`, `getLabelTooltip()`, `getLabelWidth()` |
| `ConfirmationDialogInventory` | `getYesActionButtonRecord()`, `getNoActionButtonRecord()`, textes et largeurs |
| `MultiActionDialogInventory` | `getActionButtons()`, `getNumberOfColumns()` |
| `ServerLinksDialogInventory` | `getExitActionButton()` |
| `DialogListDialogInventory` | `getEntries()`, `getBackButton()`, `getExitActionButton()`, `getNumberOfColumns()` |

`DialogInventory` donne lui-même les corps et les entrées (`getDialogBodies()`, `getDialogInputs()`), `getExternalTitle()`, `canCloseWithEscape()`, `isPause()` et `getAfterAction()`.

## Actions de dialogue personnalisées

Le `type` d'un bouton de dialogue (`custom-click`, `static`) sélectionne un `DialogActionLoader` dans `Registries.DIALOG_ACTION`. Le loader lit une fois la section du bouton et renvoie une `ZDialogAction` qui construit la `DialogAction` Paper à chaque affichage du dialogue.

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

Enregistrez-le avec `context.registry(Registries.DIALOG_ACTION).register(new ProfileActionLoader())`, puis utilisez-le dans un dialogue :

```yaml
multi-actions:
  profile:
    text: "<aqua>My profile"
    type: myaddon:profile
    url: "https://stats.example.net/%player%"
```

`ZDialogAction#build` reçoit les entrées du dialogue, le joueur, zMenu, la `MenuView`, le bouton et les `Placeholders` ; renvoyez null pour ne rien faire.

## Canvas

`MenuPlugin#getCanvasManager()` renvoie le `CanvasManager`, ou null quand le serveur ne peut pas afficher de dialogues. Il résout les glyphes (`resolveGlyph`), génère le resource pack (`regenerate`, `getGeneratedPack`), indique si un joueur peut voir les canvas (`canSeeCanvas`), liste les problèmes trouvés à la dernière génération du pack (`getProblems`) et rouvre un dialogue (`reopen(player, dialog)`).

### État du canvas

Les widgets de canvas gardent leurs valeurs dans le `CanvasStateService` (`CanvasManager#getStateService()`), en mémoire uniquement, par joueur, dialogue et clé. Dans le dialogue, une valeur s'écrit `%canvas_<key>%` ; ailleurs `%zmenu_canvas_<dialog>:<key>%`.

- `get(uuid, dialog, key)`, `set(uuid, dialog, key, value, keep)`, `remove(...)`, `all(uuid, dialog)`.
- `CanvasStateService.Keep` : `OPEN` (jusqu'à ce que le dialogue soit rouvert depuis l'extérieur) ou `SESSION` (jusqu'à ce que le joueur parte ou que zMenu soit rechargé).
- `CanvasStateService.isValidKey(key)` : une clé sans espaces, points ni placeholders, et différente de `dialog`.

Dans les handlers, `interaction.state(key)` lit une valeur pour vous. Pour ouvrir un dialogue avec des valeurs, passez-les à l'ouverture : `OpenData.builder().state("sort", "name").build()` dans `MenuOpenRequest.builder(...).data(...)`.

### Sources de listes

Le widget `list` du canvas (et les options d'un menu déroulant) peut afficher des entrées venant de votre plugin : `entries: { source: "myhomes:homes" }` en YAML, `Canvas.list(...).source(...)` en code. Une source est une `CanvasSource` enregistrée dans `Registries.CANVAS_SOURCE`, depuis `onLoad` pour que les dialogues la trouvent à leur chargement.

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

- `CanvasListSource#entries` donne toutes les entrées : zMenu les filtre et les découpe en pages. `CanvasPagedSource#page` donne une `CanvasPage` à la fois (entrées et total) et filtre elle-même avec `query.filter()`, pour les grandes listes ; elle ne peut pas alimenter un menu déroulant.
- `CanvasListQuery` contient le `player()`, les `data()` de l'ouverture, le `context()` du canvas, le `filter()`, la `page()` (à partir de 1) et `perPage()`.
- Une `CanvasEntry` a un `id` (stable d'une ouverture à l'autre : les handlers le récupèrent), des champs texte (`%entry_<field>%`), un item optionnel (`item: entry` le dessine avec son tooltip) et un glyphe d'icône optionnel. Toutes les valeurs sont affichées telles qu'écrites.
- `icons()` déclare les icônes que les entrées peuvent dessiner, pour que le resource pack les contienne : tous les items vanilla par défaut (`CanvasIcons.allItems()`), `CanvasIcons.none()`, ou `CanvasIcons.of(...)` / `plus(...)` pour des glyphes personnalisés.

Une source s'exécute sur le thread du joueur à chaque dessin du canvas, une fois par dessin : elle ne doit pas bloquer. Chargez les données lentes avant d'ouvrir le dialogue ou gardez-les en cache.

### Widget de canvas personnalisé

Un widget est un élément de canvas qui garde une valeur dans l'état du canvas et la change au clic. Construisez-le sur `AbstractCanvasWidget` (package `api.dialog.canvas.widget`), qui gère l'état, les clés communes (`key`, `default`, `keep`, `x`, `y`, `enabled`, `hover`, `escape-placeholders`, `on-change`), le chemin du clic (`CanvasStateChangeEvent`, handlers de changement, `on-change`, redessin) et les changements refusés.

Ce compteur va de 1 à `max` ; chaque clic ajoute un :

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

Enregistrez le loader dans `Registries.CANVAS_ELEMENT`, depuis `onLoad` :

```java
zMenu.registerAddon(this, context -> context.registry(Registries.CANVAS_ELEMENT).register(new CounterWidget.Loader()));
```

Utilisez ensuite le widget dans un canvas, par la clé de son loader :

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

En code : `Canvas.element("myaddon:counter", "amount").at(10, 20).set("max", 5)`.

Le rôle de chaque partie :

- **Loader** : `CanvasWidgetSettings.read` lit les clés communes et échoue comme les widgets intégrés (`key` ou `keep` invalide…). `CanvasWidgetSettings.keys(...)` ajoute vos propres clés aux clés communes, et `CanvasSections.rejectUnknownKeys` refuse toute autre clé, pour qu'une faute de frappe échoue au chargement. `CanvasSections.requireInt`, `requireString` et `error` produisent les mêmes messages d'erreur que zMenu.
- **`collectVariants`** : déclare chaque ligne de police et zone cliquable que le widget peut dessiner. Le resource pack est généré avant qu'un joueur n'ouvre le dialogue : ce qui n'est pas déclaré ici ne peut pas être dessiné.
- **`render`** : `value(context)` lit la valeur actuelle (l'état, sinon `default`) ; `text(...)` formate un texte avec `%value%` ; `hover(...)` construit le tooltip `hover` ; `change(context, newValue)` donne l'événement de clic qui définit la valeur, ou null quand le widget est désactivé (`enabled`) pour le joueur.
- **`problems`** : les problèmes du widget, listés avec ceux du canvas à la génération du pack (`CanvasManager#getProblems`) ; `outside(...)` vérifie les bords du canvas.
- **`serialize`** : réécrit le widget en YAML.

Pour un widget qui affiche des pages d'options, étendez `AbstractPagedCanvasWidget`. Un élément simple qui n'est pas un widget implémente `CanvasElement` et crée ses zones cliquables avec `context.click(name(), player -> { ...; return refresh; })` : le clic passe alors par `CanvasClickEvent` et les handlers de clic, et renvoyer `true` redessine le dialogue.
