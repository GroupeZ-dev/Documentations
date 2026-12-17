---
title: Commands
description: Register custom commands from code, manage them with the CommandManager and add argument types
---

# Commands

zMenu's custom commands are Brigadier commands with typed arguments: the client parses, checks and completes each argument. They come from the files of `plugins/zMenu/commands/`, or from code. Both are described by the same model, `CommandNodeDefinition`, and managed by the `CommandManager`.

The types are in `fr.maxlego08.menu.api.command` and its `argument` and `node` packages.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`Command`, `CommandArgument`, `CommandArgumentValidator` and `@AutoCommandArgumentValidator` are removed. Commands are `CommandNodeDefinition`s, argument types are `CommandArgumentType`s. Command files of the old format are converted when zMenu loads them. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Command files

A command file has a `commands` section; each entry is a command, and every command and sub-command has the same keys:

| Key | Meaning |
|---|---|
| `name` | the literal typed (default: the section name) |
| `aliases` | other literals |
| `description` | the description of a root command |
| `permission`, `deny-message` | the permission; without `deny-message` the node is hidden from senders without it |
| `sender` | `any` (default), `player` or `console` |
| `arguments` | the positional arguments, required ones first |
| `flags` | the `--name` flags, after the arguments |
| `executes` | `inventory`, `actions` and `requirements` run by the node |
| `usage` | a usage message replacing the generated one |
| `sub-commands` | the sub-commands |

An argument has `name`, `type` (default `word`), `optional`, `default`, `suggestions`, its own `executes` and `main-executes`, plus the options of its type (`min`, `max`…). Built-in types include `word`, `string`, `greedy`, `message`, `integer`, `long`, `double`, `float`, `bool`, `choice`, `player`, `players`, `offline-player`, `entity`, `entities`, `world`, `location`, `block-position`, `item`, `resource`, `component`, `time`, `uuid` and `bedrock-player`.

```yaml
commands:
  punish:
    permission: admin.punish
    sender: player
    arguments:
      - name: target
        type: player
      - name: reason
        suggestions: [cheat, chat]
    flags:
      - name: silent
        aliases: [s]
    executes:
      inventory: example_punish
      actions:
        - type: message
          messages: ["%target% for %reason%"]
```

Each argument and flag is a placeholder with its name (`%target%`, `%silent%`). Its value is also kept for the player and read in menus with `%zmenu_argument_<name>%`. The command needs a player: the sender, or the first player argument when the console runs it.

The user guide is [Custom Commands](../configurations/custom-commands).

## Registering a command from code

Build a `CommandNodeDefinition` with its builder and register it from your `onEnable`:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.command.argument.CommandArgumentType;
import fr.maxlego08.menu.api.command.node.CommandNodeDefinition;
import fr.maxlego08.menu.api.command.node.CommandSenderType;
import fr.maxlego08.menu.api.registry.KeyedRegistry;
import fr.maxlego08.menu.api.registry.Registries;

MenuPlugin menuPlugin = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
KeyedRegistry<CommandArgumentType> types = menuPlugin.getInventoryManager().getRegistries().registry(Registries.COMMAND_ARGUMENT_TYPE);

CommandNodeDefinition shop = CommandNodeDefinition.builder("shop")
        .alias("store")
        .description("Open the shop")
        .permission("myaddon.shop")
        .sender(CommandSenderType.PLAYER)
        .optionalArgument("category", types.getOrThrow(ZMenuKeys.parse("word")), "blocks")
        .switchFlag("silent", "s")
        .opens("shop")
        .subCommand(CommandNodeDefinition.builder("sell").opens("shop_sell").build())
        .build();

menuPlugin.getCommandManager().register(this, shop);
```

| Builder method | What it does |
|---|---|
| `builder(String name)` | starts a node with the literal typed to reach it |
| `alias(String...)` | adds other literals |
| `description(String)` | the description of a root command |
| `permission(String)` | the permission; a sender without it does not see the node |
| `permission(String, String denyMessage)` | the permission, and the message sent to a sender without it; the node stays visible |
| `sender(CommandSenderType)` | `ANY` (default), `PLAYER` or `CONSOLE` |
| `argument(String, CommandArgumentType)` | adds a required argument without options |
| `optionalArgument(String, CommandArgumentType, String defaultValue)` | adds an optional argument; `defaultValue` (or `null`) is its placeholder value when left out |
| `argument(CommandArgumentDefinition)` | adds an argument with every field (options, suggestions, its own `executes`, `mainExecutes`) |
| `switchFlag(String, String... aliases)` | adds a flag without value: `true` when given, `false` otherwise |
| `valueFlag(String, CommandArgumentType, String defaultValue)` | adds a flag taking a value of a type |
| `flag(CommandFlagDefinition)` | adds a flag with every field (aliases, options, suggestions) |
| `opens(String inventory)` | opens a menu when the node runs, keeping the actions and requirements already set |
| `executes(CommandExecution)` | sets what the node does: `new CommandExecution(inventory, actions, requirements)` |
| `usage(String)` | replaces the generated usage message |
| `subCommand(CommandNodeDefinition)` | adds a sub-command |
| `build()` | builds the node; throws `IllegalArgumentException` if a required argument follows an optional one |

`CommandExecution` runs its requirements first (each runs its success or deny actions, without stopping the command), then its actions, then opens its inventory.

## CommandManager

`MenuPlugin#getCommandManager()` returns the `CommandManager`. Every command it holds is a `RegisteredCommand`: a record of the owning `plugin()`, its `definition()` and its `file()` (`null` for a command registered from code), with `name()`.

| Method | What it does |
|---|---|
| `register(Plugin, CommandNodeDefinition)` | registers a command, replacing a command of the same name; returns the `RegisteredCommand` |
| `unregister(RegisteredCommand)` | unregisters a command |
| `unregisterCommands(Plugin)` | unregisters every command of a plugin |
| `getCommands()`, `getCommands(Plugin)` | every command, or a plugin's |
| `getCommand(String)` | the command with this name or alias, as an `Optional` |
| `loadCommand(Plugin, File)` | loads a command file for your plugin and returns the commands registered; an invalid command is logged and skipped. A file of the old format is converted |
| `loadCommands()` | loads zMenu's `commands` folder again |
| `reload(RegisteredCommand)` | reads a command again from its file; `false` if it has no file or the file no longer holds it |
| `setPlayerArgument(Player, String, String)` | stores an argument value for a player |
| `getPlayerArgument(Player, String)`, `getPlayerArgument(UUID, String)` | the last value a player gave to an argument |

The commands of a plugin are removed when it disables.

```java
import fr.maxlego08.menu.api.command.RegisteredCommand;

import java.io.File;
import java.util.Collection;

Collection<RegisteredCommand> commands = menuPlugin.getCommandManager().loadCommand(this, new File(getDataFolder(), "commands.yml"));
getLogger().info("Registered " + commands.size() + " command(s)");
```

## Custom argument types

An argument type builds the Brigadier `ArgumentType` of one argument from its options, then reads the parsed value back as a `CommandArgumentValue(Object value, String text)`: the typed value and the text used as placeholder (`CommandArgumentValue.of(text)` when both are the text). Types live in `Registries.COMMAND_ARGUMENT_TYPE`, keyed by `ZMenuKeys.parse(getType())`, and serve arguments and typed flags (`type: myaddon:level`).

Without a class, with `CommandArgumentType.of(type, factory, reader)`:

```java
import com.mojang.brigadier.arguments.IntegerArgumentType;
import fr.maxlego08.menu.api.command.argument.CommandArgumentType;
import fr.maxlego08.menu.api.command.argument.CommandArgumentValue;
import fr.maxlego08.menu.api.registry.Registries;

zMenu.registerAddon(this, context -> context.registry(Registries.COMMAND_ARGUMENT_TYPE).register(
        CommandArgumentType.of("myaddon:level", options -> IntegerArgumentType.integer(1, options.getInt("max", 100)),
                (commandContext, name) -> {
                    int level = commandContext.getArgument(name, Integer.class);
                    return new CommandArgumentValue(level, String.valueOf(level));
                })));
```

As a class, registered by `@AutoCommandArgumentType` (see [Extending zMenu](./api-extensions#auto-registration)):

```java
import com.mojang.brigadier.arguments.ArgumentType;
import com.mojang.brigadier.arguments.IntegerArgumentType;
import com.mojang.brigadier.context.CommandContext;
import fr.maxlego08.menu.api.annotation.AutoCommandArgumentType;
import fr.maxlego08.menu.api.command.argument.CommandArgumentType;
import fr.maxlego08.menu.api.command.argument.CommandArgumentValue;
import io.papermc.paper.command.brigadier.CommandSourceStack;
import org.bukkit.configuration.ConfigurationSection;
import org.jetbrains.annotations.NotNull;

@AutoCommandArgumentType
public class LevelArgumentType implements CommandArgumentType {

    @Override
    public @NotNull String getType() {
        return "myaddon:level";
    }

    @Override
    public @NotNull ArgumentType<?> createArgumentType(@NotNull ConfigurationSection options) {
        return IntegerArgumentType.integer(1, options.getInt("max", 100));
    }

    @Override
    public @NotNull CommandArgumentValue read(@NotNull CommandContext<CommandSourceStack> context, @NotNull String name) {
        int level = IntegerArgumentType.getInteger(context, name);
        return new CommandArgumentValue(level, String.valueOf(level));
    }
}
```

Always read the value with the `name` given to `read`: a flag's value is stored under another name than the flag's. `createArgumentType` may throw `IllegalArgumentException` for an invalid option, and `read` a `CommandSyntaxException` when the value cannot be resolved for this sender; the message is shown.

```yaml
arguments:
  - name: level
    type: myaddon:level
    max: 50
```
