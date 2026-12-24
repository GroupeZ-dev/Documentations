---
title: Text and placeholders
description: Format text, render templates, pass values and add MiniMessage tags and %zmenu_…% placeholders with the zMenu API
---

# Text and placeholders

zMenu formats every text with **MiniMessageFlow**, a template engine over MiniMessage. A configured text is compiled once into a template, then rendered for each player with a set of values. This page shows how an addon uses the same engine: compile and render text, pass values with `Placeholders`, send messages, add MiniMessage tags and register `%zmenu_…%` placeholders.

<CalloutContainer type="warning">

<CalloutTitle>MiniMessageFlow is relocated</CalloutTitle>

<CalloutDescription>
zMenu and the `zmenu-api` jar both carry MiniMessageFlow relocated under `fr.maxlego08.menu.hooks.minimessageflow`. Import `Template`, `TextTemplate`, `TemplateList`, `Values`, `ValueTag`… from `fr.maxlego08.menu.hooks.minimessageflow`, never from `fr.robie.minimessageflow`, and do not shade MiniMessageFlow yourself: the classes would not be the ones zMenu uses.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`PaperMetaUpdater` is merged into `MetaUpdater`, the old `api.placeholder` classes and `LocalPlaceholder`/`AutoPlaceholder` are removed, and getters returning text as written now go through the compiled template. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## The text service

`TextService.get()` gives zMenu's text service, and `flow()` its `MiniMessageFlow` instance. Use it instead of building your own MiniMessage: it reads legacy colour codes, MiniMessage tags, zMenu's modifiers (`%name.upper%`), PlaceholderAPI, `%player%` and the `%zmenu_…%` placeholders, exactly as in menus.

```java
import fr.maxlego08.menu.api.text.TextService;
import fr.maxlego08.menu.hooks.minimessageflow.MiniMessageFlow;

MiniMessageFlow flow = TextService.get().flow();
```

| Method | Gives | Use it for |
|---|---|---|
| `compile(String)` | `Template` | A text you keep and render many times (a name, a message of your configuration) |
| `compileList(List<String>)` | `TemplateList` | Several lines kept together (a lore, a help page) |
| `compileText(String)` | `TextTemplate` | Text rendered as a `String` (a command, an amount, a URL): only `%key%` placeholders are read, values placed as written |
| `format(String, Values, Pointered)` | `Component` | A one-off text: compiled the first time, then served from a bounded cache |
| `formatText(String, Values, Pointered)` | `String` | A one-off text rendered as a `String`, as `compileText` does |

`format` and `formatText` also have overloads without a viewer, and `format(String)` formats a text without values. `compile`, `compileList` and `compileText` do not cache: keep the template in a field, compile it again when your configuration reloads.

```java
import fr.maxlego08.menu.api.text.Placeholders;
import net.kyori.adventure.text.Component;

Placeholders placeholders = new Placeholders();
placeholders.register("amount", "5");

Component message = TextService.get().flow().format("<green>You got %amount% coins, %player%!", placeholders.values(), player);
player.sendMessage(message);
```

## Templates

A `Template` is a text compiled once. Keep it, and render it as often as you want with the values of the moment:

```java
import fr.maxlego08.menu.hooks.minimessageflow.Template;
import fr.maxlego08.menu.hooks.minimessageflow.TemplateList;
import fr.maxlego08.menu.hooks.minimessageflow.TextTemplate;

public final class RewardMessages {

    private Template received;
    private TemplateList lore;
    private TextTemplate command;

    public void load(FileConfiguration config) {
        this.received = TextService.get().flow().compile(config.getString("messages.received"));
        this.lore = TextService.compileItemLines(config.getStringList("reward.lore"));
        this.command = TextService.text(config.getString("reward.command"));
    }

    public void give(Player player, int amount) {
        Placeholders placeholders = new Placeholders();
        placeholders.registerNumber("amount", amount);

        player.sendMessage(this.received.render(placeholders.values(), player));
        List<Component> lines = this.lore.render(placeholders.values(), player);
        String commandLine = TextService.render(this.command, placeholders, player);
        Bukkit.dispatchCommand(Bukkit.getConsoleSender(), commandLine);
    }
}
```

What a template gives you:

- `source()`: the text as written. Use it to save the text back to a file or to show it in an editor.
- `render(Values, Pointered)`: the `Component` for a viewer (`render()` without values). A `Template` also has `renderLines` (split at line breaks) and `renderPlain`.
- `isStatic()`: true when the text has no placeholder, so every render gives the same result.
- `placeholders()`: the placeholder names the text uses.
- `style(Style)`: the same template with a root style.

A `TextTemplate` has `source()`, `placeholders()`, `isStatic()` and `render(Values, Pointered)`, which returns a `String`. A `TemplateList` renders to a `List<Component>` and exposes its `templates()`.

### Static helpers of `TextService`

| Helper | What it does |
|---|---|
| `TextService.compileItemLine(String)` | Compiles an item name, not italic unless the text asks for italic (as zMenu does for items) |
| `TextService.compileItemLines(List<String>)` | Same for lore lines; a line holding `\n` gives several lines |
| `TextService.itemLineStyle(String)` | The default style used by the two methods above: not italic. Give it to `Template.defaultStyle`, not to `Template.style`, which would also remove the italic the text asks for |
| `TextService.text(String)` | `compileText` that accepts null (gives null) |
| `TextService.texts(List<String>)` | Compiles each line as a `TextTemplate` |
| `TextService.render(TextTemplate, Placeholders, Pointered)` | Renders a `TextTemplate` with zMenu's values; null for a null template |
| `TextService.legacy(Template, Placeholders, Pointered)` | Renders as legacy `§` text, for what only takes text |
| `TextService.sources(TemplateList)`, `sources(List<TextTemplate>)`, `source(TextTemplate)` | The text as written of compiled templates |

The getters of zMenu objects return templates too. For example, the lore of an item as written is `TextService.sources(context.getLoreTemplate(null))`, where `context` is a `MenuItemStackContext` (see [MenuItemStack](./api-menu-item-stack)).

## Passing values: `Placeholders`

`Placeholders` holds the values a template renders with. zMenu gives you one in actions, buttons and requirements; create your own with `new Placeholders()`.

| Method | The value is |
|---|---|
| `register(key, value)` | Formatted text: colour codes and MiniMessage tags in it are read. For text written by the server owner or by you |
| `registerRaw(key, value)` | **Text a player typed**: shown exactly as written, never read as colours, tags or placeholders |
| `registerNumber(key, long)` | A number: number modifiers work on it (`%count.comma%`) |
| `registerComponent(key, ComponentLike)` | A component already rendered, inserted as it is |
| `register(key, value, Scope)` | Formatted text written to the `LOCAL`, `PARENT` or `ROOT` scope |
| `registerLookup(prefix, Function)` / `registerRawLookup(...)` | Every key starting with `prefix`, resolved through a function |

<CalloutContainer type="error">

<CalloutTitle>Always use registerRaw for player input</CalloutTitle>

<CalloutDescription>
A player name chosen by a player, an anvil text, a dialog input, a command argument: register them with `registerRaw`. With `register`, a player could type `<click:run_command:...>` or `%placeholder%` and have it read. A raw value still accepts modifiers (`%new_text.max:16%`).
</CalloutDescription>

</CalloutContainer>

```java
Placeholders placeholders = new Placeholders()
        .withFormatted("rank", "<gold>VIP")
        .withRaw("nickname", typedName)
        .withNumber("level", 12);
```

Other useful methods:

- `values()`: the values as MiniMessageFlow `Values`, to give to `Template#render` or `format`.
- `child()`: a child scope that reads its parent's values and can shadow them; what the child registers stays in it.
- `get(key)`, `has(key)`, `flatten()` (a copy of every visible value as a `Map<String, String>`).
- `parse(String)`, `parse(List<String>)`: replaces `%key%` in a string by the values, without formatting. Prefer templates; use `parse` only for text built as a string.
- `Placeholders.raw(key, value)`: placeholders holding one raw value. `Placeholders.of(Values)`: a scope over `Values` you already hold.

## `MetaUpdater`

`MenuPlugin#getMetaUpdater()` returns the `MetaUpdater`, which formats text and applies it to items, inventories and players.

```java
MetaUpdater meta = zMenu.getMetaUpdater();

Component title = meta.render("<gold>%player%'s chest", placeholders, player);
Inventory inventory = meta.createInventory(title, 27, holder);

ItemMeta itemMeta = item.getItemMeta();
meta.updateDisplayName(itemMeta, "<aqua>Ruby", player);
meta.updateLoreComponents(itemMeta, lines, LoreType.REPLACE);
item.setItemMeta(itemMeta);
```

- `render(String, Placeholders, Player)`: a configured text, compiled once (cached by its text), rendered with your values, then PlaceholderAPI.
- `getComponent(String)`: formats a text without values.
- `updateDisplayName` (from text, or a `Component`), `updateLore(ItemMeta, List<String>, LoreType)`, `updateLoreComponents`.
- `formatLore(List<String>)`: lore lines formatted as `updateLore` does, to change before `updateLoreComponents`.
- `createInventory` with a text or a `Component` title.
- `withValueTag(name, ValueTag)`: a tag computed at each render for the viewer (`<name:args>`, also `%name:args%`). `withTagResolver(TagResolver)` adds tags whose output never changes. For tags that go away with your plugin, prefer the [text tag registry](#custom-minimessage-tags).
- `getLegacyMessage(String)`, `getMiniMessage(Component)`, `openBook(...)`.

### `MessageSender`

`MetaUpdater` extends `MessageSender`, which sends formatted text:

```java
meta.sendMessage(sender, "<green>Saved!");
meta.sendAction(player, "<yellow>+5 coins");
meta.sendTitle(player, "<gold>Welcome", "<gray>to the server", 10, 70, 20);
```

`sendTitle` takes the title, the subtitle and three timings: fade in, stay and fade out.

## PlaceholderAPI: `MenuPlugin#parse`

`MenuPlugin#parse(Player, String)` (also with an `OfflinePlayer`, or a `List<String>`) replaces the placeholders of a string built as text. With PlaceholderAPI it runs one PlaceholderAPI pass, in which zMenu's expansion answers `%zmenu_…%`; without PlaceholderAPI it resolves zMenu's own placeholders. Unknown placeholders are kept as written.

```java
String line = zMenu.parse(player, "Balance: %vault_eco_balance%");
```

For text you show, prefer a template: PlaceholderAPI is already read during the render.

## Custom MiniMessage tags

Register a `TextTag` in `Registries.TEXT_TAG`. Its tags work in every text zMenu formats (menus, dialogs, messages) while it is registered; when your plugin disables, they are removed and the texts already compiled are compiled again on their next use.

```java
import fr.maxlego08.menu.api.registry.Registries;
import fr.maxlego08.menu.api.text.TextTag;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import net.kyori.adventure.text.minimessage.tag.Tag;

@Override
public void onLoad() {
    MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
    zMenu.registerAddon(this, context -> context.registry(Registries.TEXT_TAG).register(
            TextTag.of("server", Tag.selfClosingInserting(Component.text("play.example.net", NamedTextColor.AQUA)))
    ));
}
```

`TextTag.of(String, Tag)` registers one tag, `<server>`, keyed by its name. `TextTag.of(String, TagResolver)` registers several tags under one key. A tag given here may be resolved once, when a text is compiled: for a value that changes with the viewer or with time, use `MetaUpdater#withValueTag`.

## `%zmenu_…%` placeholders

zMenu's own placeholders are `ZMenuPlaceholder` entries of `Registries.PLACEHOLDER`. They work in every zMenu text and, through PlaceholderAPI, in other plugins as `%zmenu_<name>%`.

### Build a placeholder

```java
import fr.maxlego08.menu.api.text.placeholder.ZMenuPlaceholder;

ZMenuPlaceholder coins = ZMenuPlaceholder.exact("coins")
        .withoutPlayer("0")
        .text(context -> String.valueOf(this.economy.coins(context.player())));

ZMenuPlaceholder bank = ZMenuPlaceholder.prefix("bank_")
        .withoutPlayer("0")
        .text(context -> String.valueOf(this.banks.balance(context.player(), context.argument())));
```

- `ZMenuPlaceholder.exact(name)` answers `%zmenu_<name>%` only.
- `ZMenuPlaceholder.prefix(name)` answers every key starting with `name`; the rest is `context.argument()` (`%zmenu_bank_gold%` gives `gold`).
- `withoutPlayer(value)`: the placeholder needs a player. Without one, it gives `value` and your function is not called, so `context.player()` is never null inside it. Without `withoutPlayer`, the player may be null.
- The function receives a `PlaceholderContext`: `player()` (an `OfflinePlayer`), `onlinePlayer()` (null when offline), `argument()` (empty for an exact placeholder).

The value type is chosen by the last call:

| Method | The value is |
|---|---|
| `text(...)` | Formatted text: colours and MiniMessage tags are read |
| `plain(...)` | Shown as written (use it for anything a player typed) |
| `component(...)` | A `Component`, inserted with its own style |
| `resolve(...)` | Any `PlaceholderValue` (`PlaceholderValue.text`, `plain`, `component`, `none`) |

Return null (or `PlaceholderValue.none()`) to leave the placeholder as written. A placeholder is resolved on whatever thread renders the text: keep it fast and thread-safe.

<CalloutContainer type="tip">

<CalloutTitle>Two PlaceholderValue types</CalloutTitle>

<CalloutDescription>
zMenu's `fr.maxlego08.menu.api.text.placeholder.PlaceholderValue` is the one placeholders return. MiniMessageFlow has its own `PlaceholderValue`: check your import.
</CalloutDescription>

</CalloutContainer>

### Register it

Register through `registerAddon`, from `onLoad`: the placeholder is removed when your plugin disables.

```java
zMenu.registerAddon(this, context -> {
    context.registry(Registries.PLACEHOLDER).register(coins);
    context.registry(Registries.PLACEHOLDER).register(bank);
});
```

The shortcut `MenuPlugin#registerPlaceholder(String, BiFunction<OfflinePlayer, String, String>)` registers a prefix whose function gets the player (null when there is none) and the argument, and returns formatted text or null. A placeholder registered this way belongs to zMenu and stays when your plugin disables; a name already registered keeps its first placeholder.

```java
zMenu.registerPlaceholder("kills_", (player, argument) -> player == null ? "0" : String.valueOf(this.stats.kills(player, argument)));
```

### Resolve placeholders from code

`PlaceholderService` resolves the `%zmenu_…%` placeholders. Get it with `MenuPlugin#getInventoryManager().getPlaceholderService()`, or `PlaceholderService.installed()` from code that has no `MenuPlugin` at hand (null before zMenu is enabled).

```java
import fr.maxlego08.menu.api.text.placeholder.PlaceholderService;

PlaceholderService service = zMenu.getInventoryManager().getPlaceholderService();

String page = service.resolve("player_page", player).asText();
String line = service.parse("Coins: %zmenu_coins%", player);
ZMenuPlaceholder found = service.find("bank_gold");
```

- `resolve(key, player)`: the key without `%` and without `zmenu_`; gives a `PlaceholderValue` (`asText()` is null when no placeholder answers).
- `parse(text, player)`: replaces each `%zmenu_<key>%` of a text by its text; the ones without a value are left as written.
- `find(key)`: the placeholder answering a key, or null.

### Precedence and errors

- An exact name wins over a prefix, and the longest prefix wins over a shorter one, whatever the registration order.
- In zMenu's text engine, a `plain` value and a `component` are inserted without being parsed. Through PlaceholderAPI, which only takes text, a component is given as legacy text.
- A placeholder that throws does not break the text: the placeholder is left as written and the error is logged once.
