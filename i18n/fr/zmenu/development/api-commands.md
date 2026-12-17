---
title: Commandes
description: Enregistrer des commandes personnalisées depuis le code, les gérer avec le CommandManager et ajouter des types d'arguments
---

# Commandes

Les commandes personnalisées de zMenu sont des commandes Brigadier avec des arguments typés : le client analyse, vérifie et complète chaque argument. Elles viennent des fichiers de `plugins/zMenu/commands/`, ou du code. Les deux sont décrits par le même modèle, `CommandNodeDefinition`, et gérés par le `CommandManager`.

Les types sont dans `fr.maxlego08.menu.api.command` et ses packages `argument` et `node`.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`Command`, `CommandArgument`, `CommandArgumentValidator` et `@AutoCommandArgumentValidator` sont supprimés. Les commandes sont des `CommandNodeDefinition`, les types d'arguments des `CommandArgumentType`. Les fichiers de commandes de l'ancien format sont convertis quand zMenu les charge. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Fichiers de commandes

Un fichier de commandes a une section `commands` ; chaque entrée est une commande, et chaque commande et sous-commande a les mêmes clés :

| Clé | Signification |
|---|---|
| `name` | le littéral tapé (par défaut : le nom de la section) |
| `aliases` | d'autres littéraux |
| `description` | la description d'une commande racine |
| `permission`, `deny-message` | la permission ; sans `deny-message`, le nœud est caché aux expéditeurs qui ne l'ont pas |
| `sender` | `any` (par défaut), `player` ou `console` |
| `arguments` | les arguments positionnels, les obligatoires d'abord |
| `flags` | les flags `--name`, après les arguments |
| `executes` | `inventory`, `actions` et `requirements` exécutés par le nœud |
| `usage` | un message d'usage qui remplace celui généré |
| `sub-commands` | les sous-commandes |

Un argument a `name`, `type` (par défaut `word`), `optional`, `default`, `suggestions`, son propre `executes` et `main-executes`, plus les options de son type (`min`, `max`…). Les types intégrés comprennent `word`, `string`, `greedy`, `message`, `integer`, `long`, `double`, `float`, `bool`, `choice`, `player`, `players`, `offline-player`, `entity`, `entities`, `world`, `location`, `block-position`, `item`, `resource`, `component`, `time`, `uuid` et `bedrock-player`.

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

Chaque argument et chaque flag est un placeholder portant son nom (`%target%`, `%silent%`). Sa valeur est aussi conservée pour le joueur et lisible dans les menus avec `%zmenu_argument_<name>%`. La commande a besoin d'un joueur : l'expéditeur, ou le premier argument joueur quand la console l'exécute.

Le guide utilisateur est [Commandes personnalisées](../configurations/custom-commands).

## Enregistrer une commande depuis le code

Construisez une `CommandNodeDefinition` avec son builder et enregistrez-la depuis votre `onEnable` :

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

| Méthode du builder | Rôle |
|---|---|
| `builder(String name)` | démarre un nœud avec le littéral tapé pour l'atteindre |
| `alias(String...)` | ajoute d'autres littéraux |
| `description(String)` | la description d'une commande racine |
| `permission(String)` | la permission ; un expéditeur qui ne l'a pas ne voit pas le nœud |
| `permission(String, String denyMessage)` | la permission, et le message envoyé à un expéditeur qui ne l'a pas ; le nœud reste visible |
| `sender(CommandSenderType)` | `ANY` (par défaut), `PLAYER` ou `CONSOLE` |
| `argument(String, CommandArgumentType)` | ajoute un argument obligatoire sans options |
| `optionalArgument(String, CommandArgumentType, String defaultValue)` | ajoute un argument facultatif ; `defaultValue` (ou `null`) est la valeur de son placeholder quand il est omis |
| `argument(CommandArgumentDefinition)` | ajoute un argument avec tous ses champs (options, suggestions, son propre `executes`, `mainExecutes`) |
| `switchFlag(String, String... aliases)` | ajoute un flag sans valeur : `true` s'il est donné, `false` sinon |
| `valueFlag(String, CommandArgumentType, String defaultValue)` | ajoute un flag qui prend une valeur d'un type |
| `flag(CommandFlagDefinition)` | ajoute un flag avec tous ses champs (alias, options, suggestions) |
| `opens(String inventory)` | ouvre un menu quand le nœud s'exécute, en gardant les actions et conditions déjà définies |
| `executes(CommandExecution)` | définit ce que fait le nœud : `new CommandExecution(inventory, actions, requirements)` |
| `usage(String)` | remplace le message d'usage généré |
| `subCommand(CommandNodeDefinition)` | ajoute une sous-commande |
| `build()` | construit le nœud ; lève `IllegalArgumentException` si un argument obligatoire suit un argument facultatif |

`CommandExecution` exécute d'abord ses conditions (chacune exécute ses actions de succès ou de refus, sans arrêter la commande), puis ses actions, puis ouvre son inventaire.

## CommandManager

`MenuPlugin#getCommandManager()` renvoie le `CommandManager`. Chaque commande qu'il contient est une `RegisteredCommand` : un record du `plugin()` propriétaire, de sa `definition()` et de son `file()` (`null` pour une commande enregistrée depuis le code), avec `name()`.

| Méthode | Rôle |
|---|---|
| `register(Plugin, CommandNodeDefinition)` | enregistre une commande, en remplaçant une commande de même nom ; renvoie la `RegisteredCommand` |
| `unregister(RegisteredCommand)` | désenregistre une commande |
| `unregisterCommands(Plugin)` | désenregistre toutes les commandes d'un plugin |
| `getCommands()`, `getCommands(Plugin)` | toutes les commandes, ou celles d'un plugin |
| `getCommand(String)` | la commande portant ce nom ou cet alias, en `Optional` |
| `loadCommand(Plugin, File)` | charge un fichier de commandes pour votre plugin et renvoie les commandes enregistrées ; une commande invalide est journalisée et ignorée. Un fichier de l'ancien format est converti |
| `loadCommands()` | recharge le dossier `commands` de zMenu |
| `reload(RegisteredCommand)` | relit une commande depuis son fichier ; `false` si elle n'a pas de fichier ou si le fichier ne la contient plus |
| `setPlayerArgument(Player, String, String)` | conserve la valeur d'un argument pour un joueur |
| `getPlayerArgument(Player, String)`, `getPlayerArgument(UUID, String)` | la dernière valeur qu'un joueur a donnée à un argument |

Les commandes d'un plugin sont retirées quand il se désactive.

```java
import fr.maxlego08.menu.api.command.RegisteredCommand;

import java.io.File;
import java.util.Collection;

Collection<RegisteredCommand> commands = menuPlugin.getCommandManager().loadCommand(this, new File(getDataFolder(), "commands.yml"));
getLogger().info("Registered " + commands.size() + " command(s)");
```

## Types d'arguments personnalisés

Un type d'argument construit l'`ArgumentType` Brigadier d'un argument à partir de ses options, puis relit la valeur analysée sous forme de `CommandArgumentValue(Object value, String text)` : la valeur typée et le texte utilisé comme placeholder (`CommandArgumentValue.of(text)` quand les deux sont le texte). Les types vivent dans `Registries.COMMAND_ARGUMENT_TYPE`, avec pour clé `ZMenuKeys.parse(getType())`, et servent aux arguments comme aux flags typés (`type: myaddon:level`).

Sans classe, avec `CommandArgumentType.of(type, factory, reader)` :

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

Sous forme de classe, enregistrée par `@AutoCommandArgumentType` (voir [Étendre zMenu](./api-extensions#enregistrement-automatique)) :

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

Lisez toujours la valeur avec le `name` passé à `read` : la valeur d'un flag est stockée sous un autre nom que celui du flag. `createArgumentType` peut lever `IllegalArgumentException` pour une option invalide, et `read` une `CommandSyntaxException` quand la valeur ne peut pas être résolue pour cet expéditeur ; le message est affiché.

```yaml
arguments:
  - name: level
    type: myaddon:level
    max: 50
```
