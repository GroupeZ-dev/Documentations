---
title: Actions
description: Write your own action types, replace zMenu's, run actions from code, and use the MenuContext they run in
---

# Actions

An action is one entry of an `actions` list in a menu, a dialog, a command or an item: send a message, play a sound, run a command. zMenu ships many action types (see [Actions](../configurations/buttons/actions) for the YAML side). An addon can add its own types, replace or wrap zMenu's, and run actions from code.

Every action runs in a [`MenuContext`](#the-menucontext): the player, the menu, the open view when there is one, the button, the placeholders and the reason it runs.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`Action#execute` takes one `MenuContext` instead of `(Player, Button, InventoryEngine, Placeholders)`, and action loaders are registered in `Registries.ACTION` instead of `ButtonManager#registerAction`. See [Migrating to 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## How an action is read

Each entry of an `actions` list is a map. Its `type` names the action type, the other keys belong to that type:

```yaml
actions:
  - type: add-levels
    levels: 5
    delay: 20
    chance: 50
    deny-chance-actions:
      - type: message
        messages:
          - "<red>No luck this time."
```

zMenu finds the loader registered under `type`, gives it the map, then sets the keys shared by every action on the action it got back:

| Key | Default | Meaning |
|---|---|---|
| `delay` | `0` | ticks to wait before running |
| `chance` | `100` | percentage of runs that actually run the action |
| `deny-chance-actions` | none | actions run instead when the chance roll fails |
| `debug` | `false` | debug flag of the action |

Your loader only reads its own keys. An unknown `type` is logged and the entry is skipped; a loader that returns `null` skips the entry too.

## Writing an action

Extend `fr.maxlego08.menu.api.action.Action` and implement `execute(MenuContext)`:

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.menu.context.MenuContext;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public class AddLevelsAction extends Action {

    private final int levels;

    public AddLevelsAction(int levels) {
        this.levels = levels;
    }

    @Override
    protected void execute(@NotNull MenuContext context) {
        Player player = context.player();
        player.giveExpLevels(this.levels);
    }
}
```

`context.placeholders()` holds the values of the run, shared by every action of the list; `player` is always registered. `context.placeholders().parse("%player%")` replaces zMenu's values in a string. For MiniMessage text with placeholders and PlaceholderAPI, compile your text once in the loader with the text engine: see [Text](./api-text).

### Stopping the rest of the list

An action can stop the actions after it, for example when a payment fails. Override `executeChain` and return an `ActionResult`, and return `true` from `canStop()`:

| Value | Effect |
|---|---|
| `ActionResult.CONTINUE` | the next actions of the list run |
| `ActionResult.STOP` | none of the remaining actions of the list run |

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionResult;
import fr.maxlego08.menu.api.menu.context.MenuContext;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.entity.Player;
import org.jetbrains.annotations.NotNull;

public class TakeLevelsAction extends Action {

    private final int levels;

    public TakeLevelsAction(int levels) {
        this.levels = levels;
    }

    @Override
    protected void execute(@NotNull MenuContext context) {
        this.executeChain(context);
    }

    @Override
    public boolean canStop() {
        return true;
    }

    @Override
    protected ActionResult executeChain(@NotNull MenuContext context) {
        Player player = context.player();
        if (player.getLevel() < this.levels) {
            player.sendMessage(Component.text("You need " + this.levels + " levels.", NamedTextColor.RED));
            return ActionResult.STOP;
        }
        player.setLevel(player.getLevel() - this.levels);
        return ActionResult.CONTINUE;
    }
}
```

With this list, the diamond is only given when the levels were taken:

```yaml
actions:
  - type: take-levels
    levels: 10
  - type: console_command
    commands:
      - "give %player% diamond 1"
```

<CalloutContainer type="warning">

<CalloutTitle>Delayed actions and canStop()</CalloutTitle>

<CalloutDescription>
With a `delay`, an action whose `canStop()` is `true` holds back the rest of the list until it has run, and the rest runs only if it did not stop. Without `canStop()`, a delayed action always lets the list go on. Only `Action.runAll` holds the list back: do not loop over `preExecuteChain` yourself.
</CalloutDescription>

</CalloutContainer>

### How an action runs

| Method | What it does |
|---|---|
| `preExecuteChain(MenuContext)` | registers `player`, rolls the `chance` (runs `deny-chance-actions` on a miss), waits for the `delay`, then calls `executeChain`; returns the `ActionResult` |
| `executeChain(MenuContext)` | calls `execute` and returns `CONTINUE`; override it to report `STOP` |
| `execute(MenuContext)` | what the action does |
| `canStop()` | `false` by default; return `true` when `executeChain` may return `STOP` |
| `preExecute(MenuContext)` | runs the action and ignores its result |
| `Action.runAll(List<Action>, MenuContext)` | runs a list in order until an action returns `STOP`; returns `STOP` if one did |
| `Action.runAll(List<Action>, MenuContext, Predicate<Action>, BiConsumer<Action, RuntimeException>)` | the same for the actions that pass the filter; the last argument receives the exception of an action that throws, then the list goes on (`null`: the exception is thrown) |

Prefer `Action.runAll` whenever you run a list yourself, so that an action like `TakeLevelsAction` can stop the rest. When a delayed action holds the list back, `runAll` returns `CONTINUE` before the rest has run.

### Writing an action back to YAML

`Action#serialize()` writes an action as a map, for converters and editors. It writes `delay`, `chance`, `debug` and `deny-chance-actions`, and calls `serializeProperties(Map)` for the rest. Override it, starting with your `type`:

```java
@Override
protected void serializeProperties(@NotNull Map<String, Object> map) {
    map.put("type", "add-levels");
    map.put("levels", this.levels);
}
```

Without this override, `serialize()` throws `UnsupportedOperationException`.

## Writing the loader

`fr.maxlego08.menu.api.action.ActionLoader` turns one entry of the list into an `Action`. Its constructor takes the names of the type, the first one being its key:

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionLoader;
import fr.maxlego08.menu.api.annotation.AutoActionLoader;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;

@AutoActionLoader
public class AddLevelsLoader extends ActionLoader {

    public AddLevelsLoader() {
        super("add-levels", "add-level", "give-levels");
    }

    @Override
    public @Nullable Action load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        int levels = accessor.getInt("levels", 1);
        if (levels <= 0) return null;
        return new AddLevelsAction(levels);
    }
}
```

| Parameter | Content |
|---|---|
| `path` | where the list is in the file, for your error messages |
| `accessor` | the entry's map: `getString`, `getInt`, `getDouble`, `getBoolean`, `getStringList`, `getMapList`, `contains`, `getObject`… most with an optional default |
| `file` | the file being read |

An action that holds other actions reads them with `ButtonService#loadActions`:

```java
List<Action> then = plugin.getButtonManager().loadActions(accessor.getMapList("then"), path + ".then", file);
```

### Names and keys

The loader is `Keyed`: `key()` is its first name, `aliases()` the others. Names are read with `ZMenuKeys.parse`, the same way as the `type` written in a file:

- the case is ignored, and `-` and spaces are read as `_`: `Add Levels`, `add-levels` and `add_levels` are the same key;
- without a namespace, the key belongs to `zmenu`: `add-levels` is `zmenu:add_levels`;
- `myplugin:add-levels` keeps its namespace, and a menu names it `type: myplugin:add-levels`.

A namespace of your own avoids clashes with zMenu's types and with other addons.

## Registering the loader

Action loaders live in `Registries.ACTION`. A key, or an alias, that is already taken throws `RegistrationException`.

### From `registerAddon` (recommended)

Call `MenuPlugin#registerAddon` from your `onLoad`. Everything registered in the callback is owned by your plugin and removed when it disables. The callback runs once zMenu has registered its own types and before it reads menus, so your action works in menus from their first load.

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.registry.Registries;
import net.kyori.adventure.key.Key;
import org.bukkit.plugin.java.JavaPlugin;

public class MyAddon extends JavaPlugin {

    @Override
    public void onLoad() {
        MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
        zMenu.registerAddon(this, context -> {
            AddLevelsLoader loader = new AddLevelsLoader();
            context.registry(Registries.ACTION).register(loader, loader.aliases().toArray(Key[]::new));
        });
    }
}
```

`OwnedRegistry#register` only adds the aliases you pass: give it `loader.aliases()` so the other names work.

### With `@AutoActionLoader`

Annotate the loader with `@AutoActionLoader` (as above) and call `context.registerAutoClasses()` in the callback, or `MenuPlugin#registerAutoClasses(Plugin)`. The loader is registered with its aliases. It needs a public constructor taking the `MenuPlugin`, your plugin class, a `Plugin`, or nothing. The annotation processor setup is described in [Extensions](./api-extensions).

### From the `RegistryManager`

From `onEnable`, the registries of `MenuService#getRegistries()` also work:

```java
RegistryManager registries = zMenu.getInventoryManager().getRegistries();
AddLevelsLoader loader = new AddLevelsLoader();
registries.writable(Registries.ACTION).register(this, loader, loader.aliases());
```

Menus loaded before this call do not know the type until they are reloaded.

### Looking a loader up

```java
Optional<ActionLoader> byName = zMenu.getButtonManager().getActionLoader("add-levels");
Optional<ActionLoader> byKey = zMenu.getInventoryManager().getRegistries()
        .registry(Registries.ACTION).get(ZMenuKeys.key("message"));
```

`getActionLoader(String)` reads the name like a `type` in a file.

## Replacing or wrapping a built-in action

Every entry of `Registries.ACTION`, zMenu's included, can be replaced or wrapped. When your plugin disables, the previous entry comes back.

| Method (`WritableRegistry` / `OwnedRegistry`) | What it does |
|---|---|
| `replace(value)` | replaces the entry with the same key, keeps its aliases, returns the previous one |
| `registerOrReplace(value)` | registers, or replaces when the key exists |
| `compose(key, wrapper)` | replaces the entry with `wrapper.apply(current)`; the key may be an alias |

A loader that replaces `message` keeps its key by using the same first name:

```java
context.registry(Registries.ACTION).replace(new MyMessageLoader());
```

To wrap one, build a loader around the current one. This one logs every `console_command` action before it runs:

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionLoader;
import fr.maxlego08.menu.api.action.ActionResult;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import fr.maxlego08.menu.api.menu.context.MenuContext;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;
import java.util.logging.Logger;

public class LoggingActionLoader extends ActionLoader {

    private final ActionLoader delegate;
    private final Logger logger;

    public LoggingActionLoader(ActionLoader delegate, Logger logger) {
        super(delegate.getKeys());
        this.delegate = delegate;
        this.logger = logger;
    }

    @Override
    public @Nullable Action load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        Action action = this.delegate.load(path, accessor, file);
        return action == null ? null : new LoggingAction(action, this.logger);
    }

    private static final class LoggingAction extends Action {

        private final Action delegate;
        private final Logger logger;

        private LoggingAction(Action delegate, Logger logger) {
            this.delegate = delegate;
            this.logger = logger;
        }

        @Override
        protected void execute(@NotNull MenuContext context) {
            this.executeChain(context);
        }

        @Override
        protected ActionResult executeChain(@NotNull MenuContext context) {
            this.logger.info(context.player().getName() + " runs a console command");
            return this.delegate.preExecuteChain(context);
        }
    }
}
```

```java
context.registry(Registries.ACTION).compose(ZMenuKeys.key("console_command"),
        current -> new LoggingActionLoader(current, getLogger()));
```

zMenu applies `delay` and `chance` to the action your loader returns, the wrapper here. The wrapped action never gets them: it keeps the defaults of an action, no delay and a `chance` of 100, so the roll happens once, on the wrapper. A wrapper must keep the key of the entry it wraps: `super(delegate.getKeys())` does.

## Running actions from code

Load the actions with `ButtonService#loadActions`, build a context, and run them with `Action.runAll`:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.menu.context.MenuContext;
import fr.maxlego08.menu.api.menu.context.MenuTrigger;
import fr.maxlego08.menu.api.text.Placeholders;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.entity.Player;

import java.io.File;
import java.util.List;

public class RewardService {

    private final MenuPlugin zMenu;
    private final List<Action> rewardActions;

    public RewardService(MenuPlugin zMenu, File file) {
        this.zMenu = zMenu;
        YamlConfiguration configuration = YamlConfiguration.loadConfiguration(file);
        this.rewardActions = zMenu.getButtonManager().loadActions(configuration, "reward-actions", file);
    }

    public void reward(Player player, int day) {
        Placeholders placeholders = new Placeholders();
        placeholders.register("day", String.valueOf(day));
        MenuContext context = this.zMenu.getInventoryManager().context(player, null, placeholders, MenuTrigger.OTHER);
        Action.runAll(this.rewardActions, context);
    }
}
```

`loadActions` reads the list like a menu does, `delay`, `chance` and `deny-chance-actions` included. It also takes a `List<Map<String, Object>>` instead of a configuration and a path.

An action you create with `new` always runs: its `chance` is 100 and it has no delay until you call `setChance` or `setDelay`.

```java
Action action = new AddLevelsAction(5);
action.preExecute(context);
```

### Without a view

A context built with `MenuService#context` or `MenuContext.builder` has no view, like the actions of a dialog, a Bedrock form, a command or an item. The built-in `close`, `back`, `inventory`, `dialog` and `bedrock` actions work there. `refresh`, `refresh-slot` and `set-item` do nothing without a view, and `check-inventory` fails. Your own actions should go through `context.view()` (an `Optional`) and never assume a chest menu is open.

## The MenuContext

`fr.maxlego08.menu.api.menu.context.MenuContext` is what actions, requirements and conditional names receive. zMenu builds one for every run.

| Method | Returns |
|---|---|
| `player()` | the `Player` |
| `plugin()` | zMenu, as `MenuPlugin` |
| `placeholders()` | the `Placeholders` of the run, shared by the actions of a list |
| `menu()` | the `Menu` the run belongs to: a chest menu, a dialog or a Bedrock form; `null` for a command or an item |
| `view()` | `Optional<MenuView>`: the open chest view when the run comes from one, empty otherwise |
| `history()` | the `MenuHistory`: the menus the player came through |
| `button()` | the `Button` the run comes from, `null` when none |
| `trigger()` | the `MenuTrigger`: why it runs |

Use the view only through `view()`:

```java
@Override
protected void execute(@NotNull MenuContext context) {
    Button button = context.button();
    if (button != null) {
        context.view().ifPresent(view -> view.cancel(button.getSlot()));
    }
}
```

`MenuHistory` is immutable: `entries()`, `first()` and `last()` (an `Optional<MenuHistory.Entry>`), `contains(Menu)`. Open views and the player's session are covered in [Inventories](./api-inventory).

### Triggers

| `MenuTrigger` | The run comes from |
|---|---|
| `CLICK` | a click on a button |
| `OPEN` | a menu opening (open requirement, open actions) |
| `CLOSE` | a menu closing (close actions) |
| `RENDER` | a button shown or refreshed (view requirements, refresh requirements, conditional names) |
| `DIALOG` | a dialog: its buttons, inputs or canvas |
| `BEDROCK` | a Bedrock form |
| `COMMAND` | a YAML command |
| `ITEM` | an item: open-with-item, item mechanics |
| `ANIMATION` | a slot animation step |
| `ANVIL_TEXT` | the text typed in an anvil menu changed |
| `ANTI_DUPE` | a menu item used outside its menu was removed (`anti-dupe-actions`) |
| `OTHER` | anything else, such as an addon running actions |

### Changing a context

A context is immutable. Each `with*` method returns a copy with one value changed:

| Method | Copy with |
|---|---|
| `withPlayer(Player)` | another player, for example to run actions for someone else with the same values |
| `withButton(Button)` | another button, or `null` |
| `withPlaceholders(Placeholders)` | other placeholders |
| `withTrigger(MenuTrigger)` | another trigger |

```java
Action.runAll(actions, context.withPlayer(target));
```

### Building a context

| Way | Result |
|---|---|
| `MenuService#context(player, menu, placeholders, trigger)` | no view, the player's current history; `menu` may be `null` |
| `MenuContext.of(view, player, button, placeholders, trigger)` | in an open view: its menu, history and plugin |
| `MenuContext.builder(player, plugin)` | anything else |

The builder defaults to no menu, no view, an empty history, no button, new placeholders and `MenuTrigger.OTHER`:

```java
MenuContext context = MenuContext.builder(player, zMenu)
        .menu(menu)
        .placeholders(placeholders)
        .trigger(MenuTrigger.OTHER)
        .build();
```

It also has `view(MenuView)`, `history(MenuHistory)` and `button(Button)`.

## See also

- [Requirements](./api-requirements): conditions, their deny and success actions, item rules
- [Text](./api-text): compiling and rendering text with placeholders
- [Extensions](./api-extensions): `@Auto*` classes and the annotation processor
- [Actions (configuration)](../configurations/buttons/actions): every built-in action type
- [Javadoc](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0)
