---
title: Requirements
description: Write your own requirement types and item rules, and read zMenu's requirements from code
---

# Requirements

A requirement is a condition checked before something happens: showing a button, accepting a click, opening a menu. In YAML it is one entry of a `requirements` list with a `type`, plus `deny` and `success` actions (see [Requirements](../configurations/requirements) for the YAML side). An addon can add its own requirement types and its own item rules.

In the API, one condition is a `Permissible`, built by a `PermissibleLoader`. A `Requirement` groups permissibles with the actions to run on success or failure.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`Permissible#hasPermission`, `Requirement#execute`, `RefreshRequirement` and `ConditionalName` take a [`MenuContext`](./api-actions#the-menucontext). Permissible loaders go in `Registries.PERMISSIBLE` and rule loaders in `Registries.RULE`, instead of `ButtonManager#registerPermissible` and `registerRuleLoader`. See [Migrating to 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Writing a requirement type

This `level` requirement checks the player's experience level:

```yaml
click-requirement:
  buy:
    clicks:
      - LEFT
    requirements:
      - type: level
        level: 30
        deny:
          - type: message
            messages:
              - "<red>You need level 30."
    success:
      - type: message
        messages:
          - "<green>Bought!"
```

### The permissible

Extend `fr.maxlego08.menu.api.requirement.Permissible`. Its constructor takes the deny and success actions; implement `hasPermission(MenuContext)` and `isValid()`:

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.menu.context.MenuContext;
import fr.maxlego08.menu.api.requirement.Permissible;
import org.jetbrains.annotations.NotNull;

import java.util.List;

public class LevelPermissible extends Permissible {

    private final int level;

    public LevelPermissible(int level, @NotNull List<Action> denyActions, @NotNull List<Action> successActions) {
        super(denyActions, successActions);
        this.level = level;
    }

    @Override
    public boolean hasPermission(@NotNull MenuContext context) {
        return context.player().getLevel() >= this.level;
    }

    @Override
    public boolean isValid() {
        return this.level > 0;
    }
}
```

`hasPermission` only answers. zMenu runs the deny or success actions itself (see [How a requirement runs](#how-a-requirement-runs)). The context may have no view: a requirement can be checked in a dialog, a Bedrock form or a command.

### The loader

Extend `fr.maxlego08.menu.api.requirement.PermissibleLoader`. Its constructor takes the name used as `type`, and `load` reads the entry's map:

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.annotation.AutoPermissibleLoader;
import fr.maxlego08.menu.api.button.ButtonService;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import fr.maxlego08.menu.api.requirement.Permissible;
import fr.maxlego08.menu.api.requirement.PermissibleLoader;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;
import java.util.List;

@AutoPermissibleLoader
public class LevelPermissibleLoader extends PermissibleLoader {

    private final ButtonService buttons;

    public LevelPermissibleLoader(MenuPlugin plugin) {
        super("level");
        this.buttons = plugin.getButtonManager();
    }

    @Override
    public @Nullable Permissible load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        int level = accessor.getInt("level", 0);
        List<Action> deny = this.loadAction(this.buttons, accessor, "deny", path, file);
        List<Action> success = this.loadAction(this.buttons, accessor, "success", path, file);
        return new LevelPermissible(level, deny, success);
    }
}
```

`PermissibleLoader` gives protected helpers that read a list of the map:

| Helper | Reads |
|---|---|
| `loadAction(ButtonService, accessor, key, path, file)` | a list of actions, such as `deny` and `success` |
| `loadAction(…, actionPatterns, useSuccess, stopOnEmpty)` | the same, completed with action patterns |
| `loadPermissible(ButtonService, accessor, key, path, file)` | a nested list of requirements |

A loader that returns `null`, or a permissible whose `isValid()` is false, is logged as an error and replaced by a requirement that always denies.

### Names

`key()` is the name read with `ZMenuKeys.parse`, like a `type` in a file: `level`, `Level` and `zmenu:level` are the same key, and `myplugin:level` keeps its namespace. `getKey()` returns the name as given. A permissible loader has one name, no aliases.

## Registering a requirement type

Permissible loaders live in `Registries.PERMISSIBLE`. A name already taken throws `RegistrationException`.

From your `onLoad`, with `MenuPlugin#registerAddon`:

```java
zMenu.registerAddon(this, context -> {
    context.registry(Registries.PERMISSIBLE).register(new LevelPermissibleLoader(zMenu));
});
```

With `@AutoPermissibleLoader`, call `context.registerAutoClasses()` instead. The class needs a public constructor taking the `MenuPlugin`, the `ButtonService`, your plugin class, a `Plugin`, or nothing. From `onEnable`, `getInventoryManager().getRegistries().writable(Registries.PERMISSIBLE).register(this, loader)` works too.

Like actions, an entry can be replaced or wrapped with `replace`, `registerOrReplace` and `compose`: see [Replacing or wrapping a built-in action](./api-actions#replacing-or-wrapping-a-built-in-action). `ButtonService#getPermission(String)` finds a loader by name.

## How a requirement runs

`fr.maxlego08.menu.api.requirement.Requirement` is a `requirements` list with its own `success` and `deny` actions, its `clicks` and its `minimum-requirement`.

| Method | Returns |
|---|---|
| `getRequirements()` | the permissibles |
| `getMinimumRequirements()` | how many must pass; by default all of them |
| `getSuccessActions()`, `getDenyActions()` | the actions of the whole requirement |
| `getClickTypes()` | the clicks it applies to |
| `execute(MenuContext)` | checks it, runs the actions, returns whether it passed |

`execute` checks each permissible and runs its own `success` or `deny` actions. When every permissible is required, it stops at the first one that fails. It then runs the requirement's `success` or `deny` actions. An action that returns `STOP` ends its own list.

Read and run a requirement from code with `ButtonService`:

```java
Requirement requirement = zMenu.getButtonManager().loadRequirement(configuration, "unlock", file);
MenuContext context = zMenu.getInventoryManager().context(player, null, new Placeholders(), MenuTrigger.OTHER);
if (requirement.execute(context)) {
    unlock(player);
}
```

`loadRequirements(configuration, path, file)` reads a map of named requirements, and `loadPermissible(...)` a bare list of permissibles. `loadRequirement` and `loadRequirements` throw `InventoryException` for an invalid section.

### Where requirements appear

| Getter | YAML |
|---|---|
| `Button#getViewRequirement()` | `view-requirement` of a button |
| `Button#getClickRequirements()` | `click-requirement` of a button |
| `Button#getRefreshRequirement()` | `refresh-requirements` of a button |
| `Menu#getOpenRequirement()` | `open-requirement` of a menu |
| `Menu#getConditionalNames()` | conditional titles of a menu |

`RefreshRequirement` decides when a button is updated: `getRequirements()`, `getEnableRequirements()`, `isTask()`, `isRefreshLore()`, `isRefreshName()`, `isRefreshButton()`, `getUpdateInterval()`, and `needRefresh(MenuContext)` / `canRefresh(MenuContext)`.

`ConditionalName` is a record `(name, permissibles, priority)`. `hasPermission(MenuContext)` is true when every permissible passes; the matching name with the highest priority is used.

## Built-in requirement types

The types zMenu reads have an abstract class in `fr.maxlego08.menu.api.requirement.type`, so you can inspect a loaded requirement with `instanceof`:

| YAML `type` | Class | Getters |
|---|---|---|
| `permission` | `PermissionPermissible` | `getPermission()`, `isReverse()` |
| `placeholder` | `PlaceholderPermissible` | `getPlaceholder()`, `getPlaceholderAction()`, `getValue()` |
| `data` | `DataPermissible` | `getKey()`, `getAction()`, `getValue()`, `getScope()`, `isNegated()` |
| `money` | `CurrencyPermissible` | `getAmount()` (a `String`), `getCurrencyName()` |
| `item` | `ItemPermissible` | `getMenuItemStack()`, `getAmount()` |
| `item-rule` | `RulePermissible` | `getRule()`, `getItemSource()`, `getAmount()` |
| `playername` | `PlayerNamePermissible` | `getPlayerName()` |
| `regex` | `RegexPermissible` | `getPattern()`, `getPlaceholder()` |
| `cuboid` | `CuboidPermissible` | `getRegion()` |
| `luckperm` (LuckPerms) | `LuckpermPermissible` | `getGroupName()` |
| `job` (Jobs) | `JobPermissible` | `getJobName()` |

```java
for (Permissible permissible : button.getViewRequirement().getRequirements()) {
    if (permissible instanceof PermissionPermissible permission) {
        getLogger().info("Needs " + permission.getPermission());
    }
}
```

### PlaceholderAction

`PlaceholderPermissible#getPlaceholderAction()` returns the comparison of a `placeholder` requirement. `PlaceholderAction.from(String)` reads it from its name or its symbol, and `isString()` tells a text comparison from a number comparison.

| Value | Symbol |
|---|---|
| `BOOLEAN` | `b=` |
| `EQUALS_STRING` | `s=` |
| `DIFFERENT_STRING` | `s!=` |
| `EQUALSIGNORECASE_STRING` | `s==` |
| `CONTAINS_STRING` | `sc` |
| `EQUAL_TO` | `==` |
| `SUPERIOR` | `>` |
| `SUPERIOR_OR_EQUAL` | `>=` |
| `LOWER` | `<` |
| `LOWER_OR_EQUAL` | `<=` |

### The amount of an item requirement

`ItemPermissible#getAmount()` returns a `ResolvableInt`: the `amount` key can be a number or a placeholder expression. Resolve it for a player with a `BuildContext`; an amount below 1 requires one item:

```java
int amount = Resolvable.resolveOrDefault(buildContext, permissible.getAmount(), 1);
```

When `getAmount().isDynamic()` is false, `getAmount().getResolvedValue()` gives the number without a context. `Resolvable` is in `fr.maxlego08.menu.api.resolvable`, `BuildContext` in `fr.maxlego08.menu.api.item`; see [Menu item stacks](./api-menu-item-stack).

## Item rules

An item rule says whether an item matches: its material, name, lore, custom model data, a plugin item id. Rules are used by the `item_drag` button and the `item-rule` requirement (see [Item Rules](../configurations/item-rules)):

```yaml
rule:
  type: enchanted
  min-level: 3
```

### Writing a rule

Implement `fr.maxlego08.menu.api.rule.Rule`. `matches` gets an `ItemRuleContext`: `getItemStack()`, `getMaterial()`, `hasDisplayName()`, `getDisplayName()`, `hasLore()`, `getLore()`, `hasCustomModelData()`, `getCustomModelData()`.

```java
import fr.maxlego08.menu.api.rule.ItemRuleContext;
import fr.maxlego08.menu.api.rule.Rule;
import org.bukkit.inventory.ItemStack;
import org.jetbrains.annotations.NotNull;

public class EnchantedRule implements Rule {

    private final int minLevel;

    public EnchantedRule(int minLevel) {
        this.minLevel = minLevel;
    }

    @Override
    public boolean matches(@NotNull ItemRuleContext context) {
        ItemStack itemStack = context.getItemStack();
        if (itemStack == null) return false;
        return itemStack.getEnchantments().values().stream().anyMatch(level -> level >= this.minLevel);
    }
}
```

`isValid()` (true by default) and `serialize()` (throws by default) can be overridden.

### Writing the rule loader

Implement `fr.maxlego08.menu.api.rule.RuleLoader`: `getType()` is the name, `getAliases()` the other names, and `load(Map)` reads the `rule` section. `RuleConfigHelper` reads values from that map:

```java
import fr.maxlego08.menu.api.annotation.AutoRuleLoader;
import fr.maxlego08.menu.api.rule.Rule;
import fr.maxlego08.menu.api.rule.RuleConfigHelper;
import fr.maxlego08.menu.api.rule.RuleLoader;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.util.List;
import java.util.Map;

@AutoRuleLoader
public class EnchantedRuleLoader implements RuleLoader {

    @Override
    public @NotNull String getType() {
        return "enchanted";
    }

    @Override
    public @NotNull List<String> getAliases() {
        return List.of("is-enchanted");
    }

    @Override
    public @Nullable Rule load(@NotNull Map<String, Object> configuration) {
        int minLevel = RuleConfigHelper.getInt(configuration, "min-level", 1);
        return new EnchantedRule(minLevel);
    }
}
```

`RuleConfigHelper` has `getString`, `getBoolean`, `getInt`, `getStringList`, `getIntegerList`, `getMapList` and `getEnum`. A loader that returns `null` makes the rule invalid.

For a rule on the item ids of another plugin, extend `AbstractPluginItemRule` (implement `resolveId(ItemStack)`, override `getType()`) and `AbstractPluginRuleLoader` (implement `getType()` and `createRule(items, ignoreCase)`). They read `items` (exact ids or `*` wildcards) and `ignore-case` (default `true`).

### Registering a rule loader

Rule loaders live in `Registries.RULE`, keyed by `getType()` read with `ZMenuKeys.parse`, with `aliases()` as other names:

```java
zMenu.registerAddon(this, context -> {
    EnchantedRuleLoader loader = new EnchantedRuleLoader();
    context.registry(Registries.RULE).register(loader, loader.aliases().toArray(Key[]::new));
});
```

With `@AutoRuleLoader` and `context.registerAutoClasses()`, the aliases are registered for you.

### Material tags

The `tag` rule checks Bukkit material tags by name. They live in `Registries.MATERIAL_TAG` as `MaterialTag(Key, Tag<Material>)` records. zMenu registers every material tag of `org.bukkit.Tag` by its field name: `Tag.WOOL` is `zmenu:wool`, which `WOOL`, `wool` and `Wool` name. Register your own with `MaterialTag.of(name, tag)`:

```java
import org.bukkit.Material;
import org.bukkit.NamespacedKey;
import org.bukkit.Tag;
import org.jetbrains.annotations.NotNull;

import java.util.EnumSet;
import java.util.Set;

public record GemsTag(@NotNull NamespacedKey namespacedKey) implements Tag<Material> {

    private static final Set<Material> VALUES = EnumSet.of(Material.DIAMOND, Material.EMERALD, Material.AMETHYST_SHARD);

    @Override
    public boolean isTagged(@NotNull Material material) {
        return VALUES.contains(material);
    }

    @Override
    public @NotNull Set<Material> getValues() {
        return VALUES;
    }

    @Override
    public @NotNull NamespacedKey getKey() {
        return this.namespacedKey;
    }
}
```

```java
zMenu.registerAddon(this, context -> context.registry(Registries.MATERIAL_TAG)
        .register(MaterialTag.of("myplugin:gems", new GemsTag(new NamespacedKey(this, "gems")))));
```

```yaml
rule:
  type: tag
  tags:
    - myplugin:gems
    - WOOL
```

## See also

- [Actions](./api-actions): the actions run by requirements, and the `MenuContext`
- [Requirements (configuration)](../configurations/requirements): every requirement type in YAML
- [Item Rules (configuration)](../configurations/item-rules): every rule type in YAML
- [Javadoc](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0)
