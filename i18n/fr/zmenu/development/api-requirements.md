---
title: Requirements
description: Écrire vos propres types de requirements et règles d'items, et lire les requirements de zMenu depuis le code
---

# Requirements

Un requirement est une condition vérifiée avant que quelque chose se produise : afficher un bouton, accepter un clic, ouvrir un menu. En YAML, c'est une entrée d'une liste `requirements` avec un `type`, plus des actions `deny` et `success` (voir [Requirements](../configurations/requirements) pour la partie YAML). Un addon peut ajouter ses propres types de requirements et ses propres règles d'items.

Dans l'API, une condition est un `Permissible`, construit par un `PermissibleLoader`. Un `Requirement` regroupe des permissibles avec les actions à exécuter en cas de succès ou d'échec.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`Permissible#hasPermission`, `Requirement#execute`, `RefreshRequirement` et `ConditionalName` prennent un [`MenuContext`](./api-actions#le-menucontext). Les loaders de permissibles vont dans `Registries.PERMISSIBLE` et les loaders de règles dans `Registries.RULE`, au lieu de `ButtonManager#registerPermissible` et `registerRuleLoader`. Voir [Migrer vers 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Écrire un type de requirement

Ce requirement `level` vérifie le niveau d'expérience du joueur :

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

### Le permissible

Étendez `fr.maxlego08.menu.api.requirement.Permissible`. Son constructeur prend les actions deny et success ; implémentez `hasPermission(MenuContext)` et `isValid()` :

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

`hasPermission` se contente de répondre. zMenu exécute lui-même les actions deny ou success (voir [Comment un requirement s'exécute](#comment-un-requirement-sexécute)). Le contexte peut ne pas avoir de vue : un requirement peut être vérifié dans un dialogue, un formulaire Bedrock ou une commande.

### Le loader

Étendez `fr.maxlego08.menu.api.requirement.PermissibleLoader`. Son constructeur prend le nom utilisé comme `type`, et `load` lit la map de l'entrée :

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

`PermissibleLoader` fournit des méthodes protégées qui lisent une liste de la map :

| Méthode | Lit |
|---|---|
| `loadAction(ButtonService, accessor, key, path, file)` | une liste d'actions, comme `deny` et `success` |
| `loadAction(…, actionPatterns, useSuccess, stopOnEmpty)` | la même, complétée par des patterns d'actions |
| `loadPermissible(ButtonService, accessor, key, path, file)` | une liste imbriquée de requirements |

Un loader qui renvoie `null`, ou un permissible dont `isValid()` vaut false, est signalé comme une erreur et remplacé par un requirement qui refuse toujours.

### Noms

`key()` est le nom lu avec `ZMenuKeys.parse`, comme un `type` dans un fichier : `level`, `Level` et `zmenu:level` sont la même clé, et `myplugin:level` garde son namespace. `getKey()` renvoie le nom tel qu'il a été donné. Un loader de permissible a un seul nom, sans alias.

## Enregistrer un type de requirement

Les loaders de permissibles sont dans `Registries.PERMISSIBLE`. Un nom déjà pris lève une `RegistrationException`.

Depuis votre `onLoad`, avec `MenuPlugin#registerAddon` :

```java
zMenu.registerAddon(this, context -> {
    context.registry(Registries.PERMISSIBLE).register(new LevelPermissibleLoader(zMenu));
});
```

Avec `@AutoPermissibleLoader`, appelez plutôt `context.registerAutoClasses()`. La classe a besoin d'un constructeur public qui prend le `MenuPlugin`, le `ButtonService`, la classe de votre plugin, un `Plugin`, ou rien. Depuis `onEnable`, `getInventoryManager().getRegistries().writable(Registries.PERMISSIBLE).register(this, loader)` fonctionne aussi.

Comme pour les actions, une entrée peut être remplacée ou enveloppée avec `replace`, `registerOrReplace` et `compose` : voir [Remplacer ou envelopper une action intégrée](./api-actions#remplacer-ou-envelopper-une-action-intégrée). `ButtonService#getPermission(String)` trouve un loader par son nom.

## Comment un requirement s'exécute

`fr.maxlego08.menu.api.requirement.Requirement` est une liste `requirements` avec ses propres actions `success` et `deny`, ses `clicks` et son `minimum-requirement`.

| Méthode | Renvoie |
|---|---|
| `getRequirements()` | les permissibles |
| `getMinimumRequirements()` | combien doivent réussir ; par défaut tous |
| `getSuccessActions()`, `getDenyActions()` | les actions du requirement entier |
| `getClickTypes()` | les clics concernés |
| `execute(MenuContext)` | le vérifie, exécute les actions, renvoie s'il a réussi |

`execute` vérifie chaque permissible et exécute ses propres actions `success` ou `deny`. Quand tous les permissibles sont exigés, il s'arrête au premier qui échoue. Il exécute ensuite les actions `success` ou `deny` du requirement. Une action qui renvoie `STOP` termine sa propre liste.

Lisez et exécutez un requirement depuis le code avec `ButtonService` :

```java
Requirement requirement = zMenu.getButtonManager().loadRequirement(configuration, "unlock", file);
MenuContext context = zMenu.getInventoryManager().context(player, null, new Placeholders(), MenuTrigger.OTHER);
if (requirement.execute(context)) {
    unlock(player);
}
```

`loadRequirements(configuration, path, file)` lit une map de requirements nommés, et `loadPermissible(...)` une simple liste de permissibles. `loadRequirement` et `loadRequirements` lèvent une `InventoryException` pour une section invalide.

### Où apparaissent les requirements

| Getter | YAML |
|---|---|
| `Button#getViewRequirement()` | `view-requirement` d'un bouton |
| `Button#getClickRequirements()` | `click-requirement` d'un bouton |
| `Button#getRefreshRequirement()` | `refresh-requirements` d'un bouton |
| `Menu#getOpenRequirement()` | `open-requirement` d'un menu |
| `Menu#getConditionalNames()` | titres conditionnels d'un menu |

`RefreshRequirement` décide quand un bouton est mis à jour : `getRequirements()`, `getEnableRequirements()`, `isTask()`, `isRefreshLore()`, `isRefreshName()`, `isRefreshButton()`, `getUpdateInterval()`, et `needRefresh(MenuContext)` / `canRefresh(MenuContext)`.

`ConditionalName` est un record `(name, permissibles, priority)`. `hasPermission(MenuContext)` est vrai quand tous les permissibles réussissent ; le nom valide de plus haute priorité est utilisé.

## Types de requirements intégrés

Les types lus par zMenu ont une classe abstraite dans `fr.maxlego08.menu.api.requirement.type`, ce qui permet d'inspecter un requirement chargé avec `instanceof` :

| `type` YAML | Classe | Getters |
|---|---|---|
| `permission` | `PermissionPermissible` | `getPermission()`, `isReverse()` |
| `placeholder` | `PlaceholderPermissible` | `getPlaceholder()`, `getPlaceholderAction()`, `getValue()` |
| `data` | `DataPermissible` | `getKey()`, `getAction()`, `getValue()`, `getScope()`, `isNegated()` |
| `money` | `CurrencyPermissible` | `getAmount()` (une `String`), `getCurrencyName()` |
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

`PlaceholderPermissible#getPlaceholderAction()` renvoie la comparaison d'un requirement `placeholder`. `PlaceholderAction.from(String)` la lit depuis son nom ou son symbole, et `isString()` distingue une comparaison de texte d'une comparaison de nombres.

| Valeur | Symbole |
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

### La quantité d'un requirement item

`ItemPermissible#getAmount()` renvoie un `ResolvableInt` : la clé `amount` peut être un nombre ou une expression avec placeholders. Résolvez-la pour un joueur avec un `BuildContext` ; une quantité inférieure à 1 exige un item :

```java
int amount = Resolvable.resolveOrDefault(buildContext, permissible.getAmount(), 1);
```

Quand `getAmount().isDynamic()` vaut false, `getAmount().getResolvedValue()` donne le nombre sans contexte. `Resolvable` est dans `fr.maxlego08.menu.api.resolvable`, `BuildContext` dans `fr.maxlego08.menu.api.item` ; voir [Items de menu](./api-menu-item-stack).

## Règles d'items

Une règle d'item indique si un item correspond : son matériau, son nom, son lore, son custom model data, l'identifiant d'un item de plugin. Les règles sont utilisées par le bouton `item_drag` et le requirement `item-rule` (voir [Règles d'items](../configurations/item-rules)) :

```yaml
rule:
  type: enchanted
  min-level: 3
```

### Écrire une règle

Implémentez `fr.maxlego08.menu.api.rule.Rule`. `matches` reçoit un `ItemRuleContext` : `getItemStack()`, `getMaterial()`, `hasDisplayName()`, `getDisplayName()`, `hasLore()`, `getLore()`, `hasCustomModelData()`, `getCustomModelData()`.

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

`isValid()` (true par défaut) et `serialize()` (lève une exception par défaut) peuvent être redéfinies.

### Écrire le loader de règle

Implémentez `fr.maxlego08.menu.api.rule.RuleLoader` : `getType()` est le nom, `getAliases()` les autres noms, et `load(Map)` lit la section `rule`. `RuleConfigHelper` lit les valeurs de cette map :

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

`RuleConfigHelper` propose `getString`, `getBoolean`, `getInt`, `getStringList`, `getIntegerList`, `getMapList` et `getEnum`. Un loader qui renvoie `null` rend la règle invalide.

Pour une règle sur les identifiants d'items d'un autre plugin, étendez `AbstractPluginItemRule` (implémentez `resolveId(ItemStack)`, redéfinissez `getType()`) et `AbstractPluginRuleLoader` (implémentez `getType()` et `createRule(items, ignoreCase)`). Elles lisent `items` (identifiants exacts ou jokers `*`) et `ignore-case` (`true` par défaut).

### Enregistrer un loader de règle

Les loaders de règles sont dans `Registries.RULE`, avec pour clé `getType()` lu par `ZMenuKeys.parse`, et `aliases()` comme autres noms :

```java
zMenu.registerAddon(this, context -> {
    EnchantedRuleLoader loader = new EnchantedRuleLoader();
    context.registry(Registries.RULE).register(loader, loader.aliases().toArray(Key[]::new));
});
```

Avec `@AutoRuleLoader` et `context.registerAutoClasses()`, les alias sont enregistrés pour vous.

### Tags de matériaux

La règle `tag` vérifie des tags de matériaux Bukkit par leur nom. Ils sont dans `Registries.MATERIAL_TAG`, sous forme de records `MaterialTag(Key, Tag<Material>)`. zMenu enregistre chaque tag de matériaux de `org.bukkit.Tag` sous le nom de son champ : `Tag.WOOL` est `zmenu:wool`, que `WOOL`, `wool` et `Wool` désignent. Enregistrez les vôtres avec `MaterialTag.of(name, tag)` :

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

## Voir aussi

- [Actions](./api-actions) : les actions exécutées par les requirements, et le `MenuContext`
- [Requirements (configuration)](../configurations/requirements) : tous les types de requirements en YAML
- [Règles d'items (configuration)](../configurations/item-rules) : tous les types de règles en YAML
- [Javadoc](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0)
