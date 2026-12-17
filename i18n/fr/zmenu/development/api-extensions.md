---
title: Étendre zMenu
description: Ajouter, remplacer et envelopper les types de zMenu grâce à ses registres, registerAddon et l'enregistrement automatique
---

# Étendre zMenu

Tout ce qu'un fichier de menu peut nommer (boutons, actions, conditions, composants d'items, placeholders, éléments de dialogue…) vit dans un **registre**. Un addon y ajoute ses propres entrées, et peut aussi remplacer ou envelopper celles de zMenu. Ce qu'un addon enregistre lui appartient : quand l'addon se désactive, ses entrées sont retirées et ce qu'il avait remplacé revient.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les méthodes `register…` des managers (`ButtonManager#register`, `registerAction`, `registerPermissible`, `ComponentsManager#registerComponent`…) sont supprimées : enregistrez dans le registre correspondant. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Enregistrer un addon

La méthode recommandée est `MenuPlugin#registerAddon(Plugin, Consumer<RegistrationContext>)`, appelée depuis le `onLoad` de votre plugin :

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.registry.Registries;
import org.bukkit.plugin.java.JavaPlugin;

public final class MyAddon extends JavaPlugin {

    @Override
    public void onLoad() {
        MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
        zMenu.registerAddon(this, context -> {
            context.registry(Registries.BUTTON).register(new MyButtonLoader(this));
            context.registry(Registries.ACTION).register(new MyActionLoader());
            context.registerAutoClasses();
        });
    }
}
```

Votre `plugin.yml` (ou `paper-plugin.yml`) doit dépendre de zMenu pour qu'il soit chargé avant.

**Quand le callback s'exécute.** Appelé depuis `onLoad`, le callback attend que zMenu ait enregistré ses propres types, et s'exécute avant que zMenu ne lise ses patterns, inventaires, dialogues, formulaires Bedrock et commandes : ces fichiers peuvent utiliser ce que votre addon ajoute dès leur premier chargement. Appelé plus tard (depuis `onEnable`), il s'exécute immédiatement, et les registres auxquels vous avez donné un provider ou un validateur sont rechargés. Une exception levée par le callback est journalisée et interrompt la suite du callback.

| Méthode de `RegistrationContext` | Rôle |
|---|---|
| `plugin()` | votre plugin |
| `registries()` | tous les registres, en lecture (`RegistryAccess`) |
| `registry(type)` | un `OwnedRegistry` d'un registre ouvert, qui écrit au nom de votre addon : `register(value, Key... aliases)`, `replace(value)`, `registerOrReplace(value)`, `compose(key, wrapper)`, `unregister(key)`, plus toutes les méthodes de lecture de `KeyedRegistry`. Lève `IllegalArgumentException` pour un registre qui n'est pas ouvert |
| `createRegistry(type)` | crée votre propre registre, avec propriétaires, rechargement et nettoyage comme ceux de zMenu |
| `reloadable(type, provider)` | ajoute un `ReloadableProvider` à un registre rechargeable : il s'exécute à chaque rechargement, avec ceux de zMenu |
| `validator(type, validator)` | ajoute un `ReloadValidator` qui vérifie chaque nouvel instantané d'un registre rechargeable avant sa mise en service |
| `registerAutoClasses()` | enregistre vos classes `@Auto*` (voir [Enregistrement automatique](#enregistrement-automatique)) et renvoie l'`AutoRegistration` |

Quand votre addon se désactive, tout ce qui a été fait via le contexte est annulé : entrées et alias retirés, remplacements et enveloppes défaits, providers et validateurs retirés et leurs registres rechargés sans eux.

## Le système de registres

Les types sont dans `fr.maxlego08.menu.api.registry`.

### Registries

`Registries` contient le `RegistryType` de chaque registre de zMenu. Chaque clé est `zmenu:<name>`.

| Constante | Entrées | Type |
|---|---|---|
| `SLOT_ANIMATION` | `SlotAnimationLoader` : les types d'animations de slots | ouvert |
| `INVENTORY` | `Menu` : les menus chargés | rechargeable |
| `ANIMATION` | `Animation` : les animations de slots | rechargeable |
| `PERMISSIBLE` | `PermissibleLoader` : les types de conditions (`permission`, `placeholder`…) | ouvert |
| `ACTION` | `ActionLoader` : les types d'actions (`message`, `console_command`…) | ouvert |
| `BUTTON` | `ButtonLoader` : les types de boutons (`next`, `inventory`…) | ouvert |
| `RULE` | `RuleLoader` : les types de règles d'items (`material`, `tag`, `and`…) | ouvert |
| `ITEM_VERIFICATION` | `ItemStackSimilar` : les façons de comparer deux items (`full`, `material`, `lore`…) | ouvert |
| `MATERIAL_LOADER` | `MaterialLoader` : les items d'autres plugins, par préfixe de matériau (`itemsadder`, `hdb`, `base64`…) | ouvert |
| `ITEM_COMPONENT` | `ItemComponentLoader` : les composants qu'un item peut définir | ouvert |
| `COMMAND_ARGUMENT_TYPE` | `CommandArgumentType` : les types d'arguments des commandes personnalisées (`player`, `integer`…) | ouvert |
| `MECHANIC` | `MechanicFactory` : les mécaniques des items personnalisés | ouvert |
| `BUTTON_OPTION` | `ButtonOptionType` : des options ajoutées à tous les boutons | ouvert |
| `MENU_OPTION` | `MenuOption` : des options lues dans chaque fichier de menu (menus coffre, dialogues, formulaires Bedrock) | ouvert |
| `CLEAR_INVENTORY_MODE` | `ClearInventoryMode` : comment `clear-inventory` vide l'inventaire du joueur (`zmenu:default`…) | ouvert |
| `MENU_TYPE` | `MenuType` : les sortes de menus de type coffre (`zmenu:chest`, `zmenu:anvil`) | ouvert |
| `GLYPH_PROVIDER` | `GlyphProvider` : les sources d'images des canvas de dialogue (`zmenu`, `minecraft`, `nexo`…) | ouvert |
| `CANVAS_PACK_TARGET` | `CanvasPackTarget` : les façons de livrer le pack de ressources des canvas | ouvert |
| `CANVAS_ELEMENT` | `CanvasElementLoader` : les types d'éléments des canvas de dialogue (`image`, `text`…) | ouvert |
| `CANVAS_SOURCE` | `CanvasSource` : les entrées que les plugins fournissent aux listes des canvas | ouvert |
| `DIALOG_ACTION` | `DialogActionLoader` : les actions des boutons de dialogue | ouvert |
| `STORAGE_PROVIDER` | `StorageProvider` : les backends de stockage, par `storage-type` (`zmenu:sql`, `zmenu:memory`…) | ouvert |
| `TITLE_ANIMATION` | `TitleAnimationLoader` : les fournisseurs de titres d'inventaire animés | ouvert |
| `MATERIAL_TAG` | `MaterialTag` : les tags de matériaux que la règle `tag` peut vérifier | ouvert |
| `TEXT_TAG` | `TextTag` : des tags MiniMessage ajoutés au moteur de texte de zMenu | ouvert |
| `PLACEHOLDER` | `ZMenuPlaceholder` : les placeholders `%zmenu_…%` | ouvert |
| `PATTERN` | `Pattern` : les patterns utilisables par les menus | rechargeable |
| `ACTION_PATTERN` | `ActionPattern` : les patterns d'actions | rechargeable |
| `DIALOG` | `DialogInventory` : les dialogues du dossier `dialogs` de zMenu | rechargeable |
| `BEDROCK_INVENTORY` | `BedrockInventory` : les formulaires du dossier `bedrock` de zMenu | rechargeable |
| `SETTINGS` | `Settings` : les paramètres enregistrés par les plugins, par `<plugin>:<schema id>` | ouvert |

### RegistryType

Un `RegistryType<T>` est un record composé d'une `Key`, de la classe de ses entrées et d'un `Kind`. Les entrées implémentent `Keyed` d'Adventure.

| Kind | Comportement | Créé avec |
|---|---|---|
| `OPEN` | accepte des entrées à tout moment ; les entrées d'un plugin sont retirées quand il se désactive | `RegistryType.createOpen(key, type)` |
| `RELOADABLE` | reconstruit depuis ses providers à chaque rechargement, remplacé d'un coup | `RegistryType.createReloadable(key, type)` |
| `STATIC` | figé une fois le serveur chargé (`ServerLoadEvent`) ; toute modification lève alors `RegistrationException` | `RegistryType.createStatic(key, type)` |

Aucun registre de zMenu n'est statique.

### Clés

Les clés des registres sont des `Key` Adventure. `fr.maxlego08.menu.api.ZMenuKeys` les construit :

- `ZMenuKeys.key("message")` donne `zmenu:message`.
- `ZMenuKeys.parse(text)` lit un nom comme le font les fichiers de menu : en minuscules, espaces et `-` deviennent `_`, sans namespace c'est `zmenu`. `Play-Animation` donne `zmenu:play_animation` ; `myaddon:spiral` garde son namespace.
- `ZMenuKeys.inventoryKey(reference)` lit une référence de menu (`shop` ou `myaddon:shop`), en gardant les `-`.

La clé d'un loader vient de ses noms : `ActionLoader#key()` est le `ZMenuKeys.parse` de son premier nom, `aliases()` ses autres noms.

### KeyedRegistry

Le côté lecture, via `RegistryAccess#registry(type)` :

| Méthode | Renvoie |
|---|---|
| `get(Key)`, `getOrThrow(Key)` | l'entrée (un `Optional`, ou l'entrée ou `NoSuchElementException`) |
| `contains(Key)`, `containsValue(T)` | si elle existe |
| `owner(Key)` | le nom de ce qui l'a enregistrée |
| `aliases()` | les alias, de l'alias vers la clé de l'entrée |
| `keys()`, `values()`, `stream()`, `size()` | le contenu ; un registre est aussi `Iterable` |

`RegistryAccess` propose aussi `find(Key registryKey)` et `types()`.

### WritableRegistry

Le côté écriture, via `RegistryManager#writable(type)`. Chaque méthode prend un propriétaire : un `Plugin` ou son nom.

| Méthode | Rôle |
|---|---|
| `register(owner, value)`, `register(owner, value, aliases)` | enregistre sous la clé de l'entrée et ses alias ; tous les noms ou aucun |
| `replace(owner, value)` | remplace l'entrée de même clé, garde ses alias, renvoie l'entrée précédente |
| `registerOrReplace(owner, value[, aliases])` | enregistre, ou remplace si la clé existe |
| `compose(owner, key, wrapper)` | remplace l'entrée par `wrapper.apply(current)`, par exemple un loader qui journalise puis appelle celui qu'il enveloppe |
| `alias(owner, from, to)`, `isAliasOf(alias, key)` | ajoute ou vérifie un autre nom |
| `unregister(key)` | retire une entrée et ses alias, ou un seul alias |
| `unregisterAll(owner)` | retire tout ce qu'un propriétaire a enregistré |

Une entrée remplacée ou enveloppée est conservée : quand le propriétaire du remplacement est retiré, ce qui arrive quand son plugin se désactive, l'entrée précédente revient avec son propre propriétaire.

`OwnedRegistry` (via `RegistrationContext#registry`) a les mêmes méthodes, sans l'argument propriétaire.

### RegistryManager

`RegistryManager` étend `RegistryAccess`. Récupérez-le avec `MenuPlugin#getInventoryManager().getRegistries()`.

| Méthode | Rôle |
|---|---|
| `registry(type)` | le côté lecture |
| `writable(type)` | le côté écriture |
| `create(type)` | crée un registre vide pour votre propre point d'extension ; lève `RegistrationException` si la clé existe |
| `listen(type, RegistryListener)` | suit les changements d'un registre (`onRegister`, `onReplace`, `onUnregister`, `onReload`) ; renvoie un `Runnable` qui arrête l'écoute |
| `provider(type, owner, ReloadableProvider)` | ajoute un provider à un registre rechargeable, exécuté au prochain rechargement |
| `validator(type, owner, ReloadValidator)` | ajoute une vérification exécutée sur chaque nouvel instantané avant sa mise en service |
| `reload(type)`, `reloadAll()` | reconstruit les registres rechargeables et renvoie des `ReloadReport` ; un instantané avec une erreur est rejeté et le précédent reste en service |

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.registry.Registries;
import fr.maxlego08.menu.api.registry.RegistryManager;

RegistryManager registries = menuPlugin.getInventoryManager().getRegistries();
registries.writable(Registries.BUTTON).register(this, loader, loader.aliases());
boolean hasHeadDatabase = registries.registry(Registries.MATERIAL_LOADER).contains(ZMenuKeys.key("hdb"));
```

### Remplacer et envelopper les entrées de zMenu

```java
import fr.maxlego08.menu.api.ZMenuKeys;
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionLoader;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import fr.maxlego08.menu.api.registry.Registries;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;

zMenu.registerAddon(this, context -> context.registry(Registries.ACTION).compose(ZMenuKeys.key("message"), original -> new ActionLoader(original.getKeys()) {
    @Override
    public @Nullable Action load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        getLogger().info("message action at " + path + " in " + file.getName());
        return original.load(path, accessor, file);
    }
}));
```

L'enveloppe doit garder la même clé. Quand votre addon se désactive, l'action `message` d'origine revient.

### Votre propre registre

```java
import fr.maxlego08.menu.api.registry.RegistryType;
import net.kyori.adventure.key.Key;
import net.kyori.adventure.key.Keyed;
import org.jetbrains.annotations.NotNull;

public record Reward(@NotNull Key key, int coins) implements Keyed {

    public static final RegistryType<Reward> REGISTRY = RegistryType.createOpen(Key.key("myaddon", "reward"), Reward.class);
}
```

```java
zMenu.registerAddon(this, context -> {
    context.createRegistry(Reward.REGISTRY);
    context.registry(Reward.REGISTRY).register(new Reward(Key.key("myaddon", "daily"), 100));
});
```

Utilisez une clé dans votre propre namespace. Les autres addons peuvent alors y enregistrer leurs récompenses.

### Registres rechargeables

Un registre rechargeable est reconstruit à partir de ses providers. Un provider reçoit un `ReloadContext` : `register(value)`, `previous()` (l'instantané en service, pour garder une entrée dont le fichier ne peut plus être lu), `onPublish(Runnable)`, et `error`/`warn` pour signaler les problèmes. Une erreur rejette tout l'instantané.

```java
zMenu.registerAddon(this, context -> context.reloadable(Registries.PATTERN, reload -> reload.register(myPattern)));
```

### RegistrationException

`RegistrationException` (non vérifiée) est levée quand une valeur ne peut pas être enregistrée : le registre est figé, la clé est déjà prise, ou la valeur n'a pas le bon type. Un nom déjà pris est une erreur, jamais ignorée en silence.

## Enregistrement automatique

Un addon peut utiliser les annotations `@Auto*` de zMenu (`fr.maxlego08.menu.api.annotation`). Le processeur d'annotations de zMenu écrit l'index de vos classes annotées dans votre jar à la compilation ; aucun scan du classpath n'a lieu à l'exécution.

```kotlin
dependencies {
    compileOnly("fr.maxlego08.menu:zmenu-api:1.2.0.0")
    annotationProcessor("fr.maxlego08.menu:zmenu-processor:1.2.0.0")
}
```

```java
import fr.maxlego08.menu.api.action.Action;
import fr.maxlego08.menu.api.action.ActionLoader;
import fr.maxlego08.menu.api.annotation.AutoActionLoader;
import fr.maxlego08.menu.api.annotation.RequiresPlugin;
import fr.maxlego08.menu.api.config.TypedMapAccessor;
import org.jetbrains.annotations.NotNull;
import org.jetbrains.annotations.Nullable;

import java.io.File;

@AutoActionLoader
@RequiresPlugin("Vault")
public class PayActionLoader extends ActionLoader {

    private final MyAddon plugin;

    public PayActionLoader(MyAddon plugin) {
        super("myaddon:pay");
        this.plugin = plugin;
    }

    @Override
    public @Nullable Action load(@NotNull String path, @NotNull TypedMapAccessor accessor, @NotNull File file) {
        return new PayAction(this.plugin, accessor.getDouble("amount"));
    }
}
```

`PayAction` est votre `Action` (voir [Actions](./api-actions)). Appelez ensuite `context.registerAutoClasses()` dans `registerAddon`, ou `menuPlugin.registerAutoClasses(this)` depuis `onEnable`. Seul l'index de votre jar est lu.

| Annotation | Enregistre dans |
|---|---|
| `@AutoActionLoader` | `Registries.ACTION` |
| `@AutoButtonLoader` | `Registries.BUTTON` |
| `@AutoPermissibleLoader` | `Registries.PERMISSIBLE` |
| `@AutoRuleLoader` | `Registries.RULE` |
| `@AutoComponentLoader` | `Registries.ITEM_COMPONENT` |
| `@AutoMaterialLoader` | `Registries.MATERIAL_LOADER` |
| `@AutoItemStackSimilar` | `Registries.ITEM_VERIFICATION` |
| `@AutoSlotAnimationLoader` | `Registries.SLOT_ANIMATION` |
| `@AutoCommandArgumentType` | `Registries.COMMAND_ARGUMENT_TYPE` |
| `@AutoGlyphProvider` | `Registries.GLYPH_PROVIDER` |
| `@AutoCanvasPackTarget` | `Registries.CANVAS_PACK_TARGET` |
| `@AutoListener` | un listener Bukkit de votre plugin |

Une classe est construite avec un constructeur qui prend le `MenuPlugin`, la classe de votre plugin, un `Plugin`, ou rien. Ces filtres ignorent une classe sans compter d'échec :

- `@RequiresPlugin("Name")` : seulement si ce plugin est installé (`version`, `type` et `checkMode` affinent la vérification).
- `@SinceVersion("1.21.5")`, `@UntilVersion("…")` : seulement sur ces versions de Minecraft.
- `@RequireSupport` : seulement si le serveur prend en charge les dialogues (`DIALOG`, par défaut) ou les formulaires Bedrock (`BEDROCK_INVENTORY`).

Les entrées appartiennent à votre plugin et sont retirées quand il se désactive ; les listeners sont enregistrés pour votre plugin. `@AutoHook` et `@AutoFontImage` ne sont pas pris en charge pour les addons.

`registerAutoClasses` renvoie une `AutoRegistration` : `registered()` (les nombres par nom d'annotation), `total()`, `failures()` (un message par classe qui n'a pas pu être construite, dont le nom est pris, ou dont l'annotation n'est pas prise en charge) et `isSuccessful()`. Rien n'est levé pour une classe.

```java
import fr.maxlego08.menu.api.registry.AutoRegistration;

AutoRegistration result = context.registerAutoClasses();
result.failures().forEach(failure -> getLogger().warning(failure));
```

## Points d'extension

| Pour ajouter | Registre | Détails |
|---|---|---|
| un type de bouton | `BUTTON`, `BUTTON_OPTION` | [Boutons](./api-buttons), [Boutons paginés](./api-paginate-button) |
| une action | `ACTION` | [Actions](./api-actions) |
| une condition | `PERMISSIBLE` | [Conditions](./api-requirements) |
| un composant d'item, une source d'items, une comparaison d'items | `ITEM_COMPONENT`, `MATERIAL_LOADER`, `ITEM_VERIFICATION` | [Items de menu](./api-menu-item-stack) |
| un type de menu ou une option de menu | `MENU_TYPE`, `MENU_OPTION`, `CLEAR_INVENTORY_MODE` | [Inventaires](./api-inventory) |
| un placeholder ou un tag MiniMessage | `PLACEHOLDER`, `TEXT_TAG` | [Texte](./api-text) |
| une action de dialogue, un élément ou une source de canvas | `DIALOG_ACTION`, `CANVAS_ELEMENT`, `CANVAS_SOURCE`, `GLYPH_PROVIDER` | [Dialogues](./api-dialogs) |
| un type d'argument de commande | `COMMAND_ARGUMENT_TYPE` | [Commandes](./api-commands) |
| vos propres paramètres | `SETTINGS` | [Paramètres](./api-settings) |
| un backend de stockage | `STORAGE_PROVIDER` | `api.storage.spi.StorageProvider` |
| réagir à zMenu | événements Bukkit | [Événements](./api-events) |
| les services exposés par zMenu | `ServicesManager` | [Services](./api-services) |
