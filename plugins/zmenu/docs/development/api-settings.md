---
title: Settings
description: Declare typed, validated and translatable options for your addon, read and change them, and let menus override them
---

# Settings

The settings API (`fr.maxlego08.menu.api.settings`) lets an addon declare its options once, as typed `Setting<T>` constants. zMenu then reads them from your file, checks them, writes changes back without touching other keys or comments, shows them in the in-game `/zm settings` editor and the settings commands, and lets menus override them. zMenu's own `config.yml` is declared the same way.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`@ConfigOption`, `@ConfigUpdate`, `ConfigDialogBuilder`, `ConfigFieldProcessor`, `ConfigManagerInt` and `DialogService#getConfigManager()` are removed, and `Configuration#getInstance()`/`load`/`save` are gone. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Declaring settings

Declare each option as a `static final` constant with a factory of `Setting`, then group them in a `SettingsSchema`:

```java
import fr.maxlego08.menu.api.settings.ApplyMode;
import fr.maxlego08.menu.api.settings.Setting;
import fr.maxlego08.menu.api.settings.SettingCategory;
import fr.maxlego08.menu.api.settings.SettingsSchema;
import org.bukkit.Material;

import java.time.Duration;
import java.time.temporal.ChronoUnit;
import java.util.List;

public final class ClaimSettings {

    public static final SettingCategory GENERAL = SettingCategory.of("general", "<gold>General");
    public static final SettingCategory LIMITS = SettingCategory.builder("limits")
            .label("<gold>Limits")
            .description("<gray>How many claims players may have.")
            .icon(Material.GOLDEN_SHOVEL)
            .build();

    public static final Setting<Boolean> ENABLED = Setting.bool("enabled").category(GENERAL).defaultValue(true)
            .labels("<green>On", "<red>Off").build();
    public static final Setting<String> PREFIX = Setting.text("prefix").category(GENERAL).defaultValue("<gold>[Claims]")
            .maxLength(64).build();
    public static final Setting<Integer> MAX_CLAIMS = Setting.integer("max-claims").category(LIMITS).defaultValue(5)
            .range(1, 100).step(1).menuOverridable().build();
    public static final Setting<Duration> COOLDOWN = Setting.duration("cooldown", ChronoUnit.SECONDS).category(LIMITS)
            .defaultValue(Duration.ofSeconds(30)).range(Duration.ofSeconds(1), Duration.ofMinutes(10)).build();
    public static final Setting<List<String>> WORLDS = Setting.textList("worlds").path("limits.worlds").category(LIMITS)
            .defaultValue(List.of("world")).size(1, 20).apply(ApplyMode.RELOAD).build();

    public static final SettingsSchema SCHEMA = SettingsSchema.builder("claims")
            .title("<gold>Claim settings")
            .categories(GENERAL, LIMITS)
            .settings(ENABLED, PREFIX, MAX_CLAIMS, COOLDOWN, WORLDS)
            .build();

    private ClaimSettings() {
    }
}
```

The id of a setting is lower case letters, digits, `_`, `-` and `.`, and is also its path in the file unless you set `path(...)`. `build()` throws when there is no default value or when the default value fails the setting's own checks.

### Factories

| Factory | Type | Builder |
|---|---|---|
| `Setting.bool(id)` | `Boolean` | `BooleanSettingBuilder` |
| `Setting.integer(id)`, `longNumber(id)`, `decimal(id)` | `Integer`, `Long`, `Double` | `NumberSettingBuilder` |
| `Setting.text(id)` | `String` | `TextSettingBuilder` |
| `Setting.enumeration(id, Class)` | one enum constant | `EnumSettingBuilder` |
| `Setting.enumList(id, Class)` | `List` of enum constants | `ListSettingBuilder` |
| `Setting.textList(id)` | `List<String>` | `ListSettingBuilder` |
| `Setting.list(id, SettingType)` | `List` of any type | `ListSettingBuilder` |
| `Setting.duration(id, ChronoUnit)` | `Duration` (the unit is used for a bare number; typed as `500ms`, `10s`, `1m30s`) | `DurationSettingBuilder` |
| `Setting.of(id, SettingType)` | any type, including your own | `GenericSettingBuilder` |

### Options of every builder

| Option | Description |
|---|---|
| `defaultValue(value)` | required; used when the file has no value or one that cannot be read |
| `path(path)` | where the value is in the file, with `.` between sections; the id by default |
| `category(category)` | the `SettingCategory` (one page of the editor); it must be added to the schema |
| `label(text)`, `description(text)` | MiniMessage texts shown in editors; the label defaults to the last part of the id made readable |
| `apply(ApplyMode)` | when a new value takes effect: `LIVE` (default), `RELOAD`, `RESTART` |
| `sensitive()` | a change can harm the server; players can only change it when the server allows it |
| `menuOverridable()` | a menu file may change it for itself (see [Per-menu overrides](#per-menu-overrides)) |
| `permission(permission)` | an extra permission needed to edit it |
| `validate(SettingValidator)` | adds a check |
| `attribute(SettingAttribute, value)` | an editor hint (`SettingAttribute.MIN`, `MAX`, `STEP`, `MAX_LENGTH`, `MULTILINE`…; `SettingAttribute.of(name)` for your own) |
| `visibleIf(Predicate<SettingsView>)` | shows the setting in editors only when the other values match |

### Type-specific options

| Builder | Options |
|---|---|
| `BooleanSettingBuilder` | `labels(trueLabel, falseLabel)` |
| `NumberSettingBuilder` | `min(n)`, `max(n)`, `range(min, max)`, `step(n)` (a slider hint) |
| `TextSettingBuilder` | `maxLength(n)`, `notBlank()`, `matches(regex, description)`, `multiline()` |
| `EnumSettingBuilder` | `choiceLabel(Function)`, `allowed(constants...)` |
| `ListSettingBuilder` | `size(min, max)`, `each(SettingValidator)`, `choiceLabel(Function)` |
| `DurationSettingBuilder` | `min(d)`, `max(d)`, `range(min, max)` |

A value from the file outside its bounds is kept and reported in the console, never clamped.

### The schema

`SettingsSchema.builder(id)` takes:

- `title(text)`: the MiniMessage title of the editor.
- `file(path)`: the file, relative to your plugin's data folder; `config.yml` by default.
- `categories(...)` and `settings(...)` (varargs or a `Collection`), in display order.

`build()` throws `IllegalArgumentException` when two settings share an id or a path, when a path is inside another one (`a` and `a.b`), or when a category used by a setting is not in the schema.

## Registering and reading

Register the schema with `SettingsService#register(plugin, schema)`. zMenu copies the file from your jar if it does not exist yet (the jar's file also gives the values the file lacks), reads it and logs the problems found. You get the live `Settings`:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.settings.Settings;

public final class ClaimsPlugin extends JavaPlugin {

    private Settings settings;

    @Override
    public void onEnable() {
        MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
        this.settings = zMenu.getSettingsService().register(this, ClaimSettings.SCHEMA);

        int maxClaims = this.settings.get(ClaimSettings.MAX_CLAIMS);
        Duration cooldown = this.settings.get(ClaimSettings.COOLDOWN);
    }
}
```

- `register` throws `IllegalArgumentException` when your plugin already registered a schema with this id. The settings are kept in `Registries.SETTINGS` and removed when your plugin disables.
- Their key is `<plugin>:<schema id>` in lower case (`claimsplugin:claims`). Find registered settings again with `getSettingsService().get(plugin, "claims")` or `get(Key)`, and list them with `all()`.
- `get(setting)` reads the current values without locking. Keep the `Settings` object, not a `SettingsSnapshot`: a commit or a reload replaces the snapshot.
- `problems()` lists what was wrong in the file at the last read; `reload()` reads the file again and returns a `SettingsLoad`.

## Listening to changes

```java
Runnable stop = this.settings.listen(ClaimSettings.MAX_CLAIMS, (oldValue, newValue) ->
        getLogger().info("max-claims: " + oldValue + " -> " + newValue));

this.settings.listen(update -> {
    if (update.changed(ClaimSettings.WORLDS)) {
        this.reloadWorlds();
    }
});
```

Listeners are called on the global region thread after a commit or a reload changed something. `listen(Setting, SettingListener)` gets the old and new value; `listen(SettingsListener)` gets a `SettingsUpdate` (`cause()` is `EDIT` or `RELOAD`, `actor()`, `before()`, `after()`, `changes()`). Both return a `Runnable` that removes the listener.

## Changing settings

Change values in a transaction and commit it. zMenu checks the values and the actor's permissions, fires `SettingsChangeEvent`, writes only the changed keys to the file (other keys and comments are kept), then applies the values and calls the listeners:

```java
import fr.maxlego08.menu.api.settings.SettingsCommitResult;

this.settings.edit()
        .set(ClaimSettings.MAX_CLAIMS, 10)
        .reset(ClaimSettings.COOLDOWN)
        .commit(null)
        .thenAccept(result -> {
            if (!result.isApplied()) {
                getLogger().warning("Not applied: " + result.status());
            }
        });
```

- `set(setting, value)`, `setText(setting, text)` (parses typed text; returns a `SettingResult` and changes nothing when the text is invalid), `revert(setting)` (back to the value the transaction started from), `reset(setting)` (back to the default).
- `changes()` and `validate()` show what is pending and what is wrong before committing.
- `commit(actor)`: the actor is checked against the permissions; `null` means your plugin itself. The future completes once the file is written, with a `SettingsCommitResult`: `status()` is `APPLIED`, `NO_CHANGES`, `INVALID`, `DENIED`, `CONFLICT` (the settings or the file changed since the transaction started), `CANCELLED` or `FAILED`. `problems()` and `message()` say why; `pendingEffect()` lists the applied changes that need a reload or a restart.

A transaction is not thread-safe: use one per editor.

### `SettingsChangeEvent`

`SettingsChangeEvent` (`api.event`) is fired on the global region thread before a commit is applied, once its values are valid and its actor allowed. It is not fired for `reload()`.

```java
@EventHandler
public void onSettingsChange(SettingsChangeEvent event) {
    if (event.getSettings().schema() != ClaimSettings.SCHEMA) return;
    if (event.getAfter().get(ClaimSettings.MAX_CLAIMS) > 50 && !isPremium()) {
        event.cancel("More than 50 claims needs the premium version.");
    }
}
```

`getActor()`, `getBefore()`, `getAfter()` and `getChanges()` describe the change; `cancel(message)` cancels it with a reason for the actor (the commit ends with `CANCELLED`).

## Validators and messages

A `SettingValidator<T>` returns `null` when the value is valid, or a `SettingMessage` saying what is wrong:

```java
import fr.maxlego08.menu.api.settings.SettingMessage;
import fr.maxlego08.menu.api.settings.SettingMessages;
import fr.maxlego08.menu.api.settings.SettingValidators;

public static final Setting<Integer> RADIUS = Setting.integer("radius").defaultValue(16)
        .validate(SettingValidators.range(4, 128))
        .validate(value -> value % 2 == 0 ? null : SettingMessage.of("claims-even", "must be an even number"))
        .build();
```

- `SettingValidators`: `range(min, max)` (and with a formatter), `maxLength(n)`, `notBlank()`, `matches(regex, description)`, `size(min, max)`, `each(validator)`, `oneOf(collection)`, `all(validators...)`. The builder options such as `range` and `maxLength` add these for you.
- `SettingMessages.message(key, arguments...)` builds a built-in message (`SettingMessages.BETWEEN`, `AT_LEAST`, `TOO_LONG`…) with its English text; `SettingMessages.defaults()` lists them all.
- `SettingMessage.of("text")` is your own text, shown as written; `SettingMessage.of(key, englishText, name, value...)` has a key, so server owners can translate it. Arguments are put in the text where it has `%name%`.

## A custom value type

Implement `SettingType<T>` to store a type zMenu does not know, and declare the setting with `Setting.of(id, type)`:

```java
import fr.maxlego08.menu.api.settings.SettingMessage;
import fr.maxlego08.menu.api.settings.SettingResult;
import fr.maxlego08.menu.api.settings.SettingType;
import org.bukkit.Material;

public final class MaterialSettingType implements SettingType<Material> {

    public static final MaterialSettingType INSTANCE = new MaterialSettingType();

    @Override
    public String id() {
        return "material";
    }

    @Override
    public SettingResult<Material> read(Object raw) {
        return this.parse(String.valueOf(raw));
    }

    @Override
    public Object write(Material value) {
        return value.name();
    }

    @Override
    public SettingResult<Material> parse(String text) {
        Material material = Material.matchMaterial(text.trim());
        return material == null
                ? SettingResult.error(SettingMessage.of("claims-material", "unknown material '%value%'", "value", text))
                : SettingResult.ok(material);
    }

    @Override
    public String format(Material value) {
        return value.name();
    }
}
```

In your settings class:

```java
public static final Setting<Material> BORDER = Setting.of("border-block", MaterialSettingType.INSTANCE)
        .defaultValue(Material.GOLD_BLOCK).build();
```

`read` receives the value as YAML gives it, `write` returns what to put in the file, `parse` reads typed text and `format` writes it back. Keep the type stateless. A type with a finite list of values can implement `ChoiceSettingType<T>` (`choices()`) so editors show a choice instead of a text field. The built-in types are in `SettingTypes`.

## Translations

Server owners translate your titles, labels, descriptions, choices and messages in zMenu's `lang/<language>/settings-texts.yml`, one section per settings key, and a `problems` section for message keys:

```yaml
claimsplugin:claims:
  title: <gold>Réglages des claims
  categories:
    limits:
      label: <gold>Limites
  settings:
    max-claims:
      label: Claims maximum
      description: <gray>Nombre de claims par joueur.
problems:
  claims-even: doit être un nombre pair
```

`/zm settings texts export [settings]` writes the current texts of your settings into that file, ready to translate. When you show texts yourself, read them from `SettingsService#texts()` (`SettingsTexts`: `title`, `label`, `description`, `choice`, `format(message)` for logs, `render(message, viewer)` for a `Component`) so the translations apply.

## The settings editor and commands

Registered settings appear in zMenu's editor and commands:

- `/zm settings [settings] [category]` (alias `/zm config`, permission `zmenu.settings`): the in-game editor (Paper 1.21.7+ with dialogs). One page per category, pending changes applied together from a review page.
- `/zm settings get <settings> [setting]`, `set <settings> <setting> <value>`, `add` / `remove <settings> <setting> <value>` (one list entry), `reset <settings> <setting>`, `reload [settings]`: from the chat or the console. Permissions `zmenu.settings.get`, `zmenu.settings.set`, `zmenu.settings.reload`.
- `/zm settings menu [menu]`: every menu-overridable setting with the value that applies to a menu and where it comes from.

Settings are named `<plugin>:<schema>` or by the plugin name, and a setting by its id or path. A player also needs the permissions of the settings themselves (the console and plugin code may change everything):

- `zmenu.settings.<plugin>.<schema>` for all of them, or `zmenu.settings.<plugin>.<schema>.<category>` for one category (plus the category's own `permission` if set);
- the setting's `permission(...)`, when it has one;
- `zmenu.settings.<plugin>.<schema>.sensitive` for a `sensitive()` setting, which also needs `settings.allow-sensitive-in-game: true` in zMenu's `config.yml`.

`SettingsService#permission(settings)`, `canView(...)`, `canEdit(...)` and `allowsSensitiveInGame()` give the same answers to your code.

## zMenu's own settings

zMenu's `config.yml` is the schema `ZMenuSettings.SCHEMA` (`api.configuration`), registered as `zmenu:zmenu`. Each option is a constant of `ZMenuSettings` (`ZMenuSettings.DEBUG`, `MAIN_MENU`, `CLOSE_ON_MOVE`…, and `ZMenuSettings.feature(Feature)` for the `features` section):

```java
Settings zMenuSettings = zMenu.getSettingsService().get(zMenu, "zmenu").orElseThrow();
boolean debug = zMenuSettings.get(ZMenuSettings.DEBUG);
zMenuSettings.listen(ZMenuSettings.DEBUG, (oldValue, newValue) -> { });
zMenuSettings.edit().set(ZMenuSettings.DEBUG, true).commit(null);
```

The static fields of `Configuration` (`Configuration.enableDebug`…) are read-only mirrors, copied from the settings when `config.yml` is read and after every change. Reading them still works; never assign them, the next reload overwrites them. `Configuration.values()` gives the current values as a `SettingsView`.

## Per-menu overrides

A setting declared `menuOverridable()` can be changed by a menu (or a pattern) in its `settings` section. zMenu's settings sit at the root of the section; an addon's go under its plugin name in lower case:

```yaml
settings:
  close-on-move: false
  claimsplugin:
    max-claims: 3
```

For an open menu, read the value with `MenuView#setting(Setting)`: it returns the menu's value, else the pattern's, else the value of the file. It works for zMenu's settings and your own:

```java
int maxClaims = view.setting(ClaimSettings.MAX_CLAIMS);
boolean closeOnMove = view.setting(ZMenuSettings.CLOSE_ON_MOVE);
```

A menu whose `settings` section names your plugin waits for your settings to be registered before it loads, and waits again while your plugin is disabled. See [Inventories](./api-inventory) for `MenuView`.
