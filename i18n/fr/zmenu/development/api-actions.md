---
title: Actions
description: Écrire vos propres types d'actions, remplacer ceux de zMenu, exécuter des actions depuis le code et utiliser le MenuContext dans lequel elles s'exécutent
---

# Actions

Une action est une entrée d'une liste `actions` dans un menu, un dialogue, une commande ou un item : envoyer un message, jouer un son, exécuter une commande. zMenu fournit de nombreux types d'actions (voir [Actions](../configurations/buttons/actions) pour la partie YAML). Un addon peut ajouter ses propres types, remplacer ou envelopper ceux de zMenu, et exécuter des actions depuis le code.

Chaque action s'exécute dans un [`MenuContext`](#le-menucontext) : le joueur, le menu, la vue ouverte quand il y en a une, le bouton, les placeholders et la raison de l'exécution.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`Action#execute` prend un seul `MenuContext` au lieu de `(Player, Button, InventoryEngine, Placeholders)`, et les loaders d'actions s'enregistrent dans `Registries.ACTION` au lieu de `ButtonManager#registerAction`. Voir [Migrer vers 1.2.0.0](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Comment une action est lue

Chaque entrée d'une liste `actions` est une map. Son `type` désigne le type d'action, les autres clés appartiennent à ce type :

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

zMenu trouve le loader enregistré sous `type`, lui donne la map, puis applique les clés communes à toutes les actions sur l'action renvoyée :

| Clé | Défaut | Signification |
|---|---|---|
| `delay` | `0` | ticks à attendre avant l'exécution |
| `chance` | `100` | pourcentage d'exécutions où l'action s'exécute vraiment |
| `deny-chance-actions` | aucune | actions exécutées à la place quand le tirage échoue |
| `debug` | `false` | indicateur de debug de l'action |

Votre loader ne lit que ses propres clés. Un `type` inconnu est signalé dans les logs et l'entrée est ignorée ; un loader qui renvoie `null` fait aussi ignorer l'entrée.

## Écrire une action

Étendez `fr.maxlego08.menu.api.action.Action` et implémentez `execute(MenuContext)` :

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

`context.placeholders()` contient les valeurs de l'exécution, partagées par toutes les actions de la liste ; `player` est toujours enregistré. `context.placeholders().parse("%player%")` remplace les valeurs de zMenu dans une chaîne. Pour du texte MiniMessage avec placeholders et PlaceholderAPI, compilez votre texte une fois dans le loader avec le moteur de texte : voir [Texte](./api-text).

### Arrêter le reste de la liste

Une action peut empêcher les actions suivantes de s'exécuter, par exemple quand un paiement échoue. Redéfinissez `executeChain` pour renvoyer un `ActionResult`, et renvoyez `true` dans `canStop()` :

| Valeur | Effet |
|---|---|
| `ActionResult.CONTINUE` | les actions suivantes de la liste s'exécutent |
| `ActionResult.STOP` | aucune des actions restantes de la liste ne s'exécute |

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

Avec cette liste, le diamant n'est donné que si les niveaux ont été retirés :

```yaml
actions:
  - type: take-levels
    levels: 10
  - type: console_command
    commands:
      - "give %player% diamond 1"
```

<CalloutContainer type="warning">

<CalloutTitle>Actions différées et canStop()</CalloutTitle>

<CalloutDescription>
Avec un `delay`, une action dont `canStop()` vaut `true` retient le reste de la liste jusqu'à son exécution, et la suite ne s'exécute que si elle ne l'a pas arrêtée. Sans `canStop()`, une action différée laisse toujours la liste continuer. Seule `Action.runAll` retient la liste : ne bouclez pas vous-même sur `preExecuteChain`.
</CalloutDescription>

</CalloutContainer>

### Comment une action s'exécute

| Méthode | Ce qu'elle fait |
|---|---|
| `preExecuteChain(MenuContext)` | enregistre `player`, tire la `chance` (exécute `deny-chance-actions` en cas d'échec), attend le `delay`, puis appelle `executeChain` ; renvoie l'`ActionResult` |
| `executeChain(MenuContext)` | appelle `execute` et renvoie `CONTINUE` ; redéfinissez-la pour renvoyer `STOP` |
| `execute(MenuContext)` | ce que fait l'action |
| `canStop()` | `false` par défaut ; renvoyez `true` quand `executeChain` peut renvoyer `STOP` |
| `preExecute(MenuContext)` | exécute l'action et ignore son résultat |
| `Action.runAll(List<Action>, MenuContext)` | exécute une liste dans l'ordre jusqu'à ce qu'une action renvoie `STOP` ; renvoie `STOP` si c'est le cas |
| `Action.runAll(List<Action>, MenuContext, Predicate<Action>, BiConsumer<Action, RuntimeException>)` | la même chose pour les actions acceptées par le filtre ; le dernier argument reçoit l'exception d'une action qui échoue, puis la liste continue (`null` : l'exception est levée) |

Utilisez `Action.runAll` dès que vous exécutez une liste vous-même, pour qu'une action comme `TakeLevelsAction` puisse arrêter la suite. Quand une action différée retient la liste, `runAll` renvoie `CONTINUE` avant que la suite se soit exécutée.

### Réécrire une action en YAML

`Action#serialize()` écrit une action sous forme de map, pour les convertisseurs et les éditeurs. Elle écrit `delay`, `chance`, `debug` et `deny-chance-actions`, et appelle `serializeProperties(Map)` pour le reste. Redéfinissez-la en commençant par votre `type` :

```java
@Override
protected void serializeProperties(@NotNull Map<String, Object> map) {
    map.put("type", "add-levels");
    map.put("levels", this.levels);
}
```

Sans cette redéfinition, `serialize()` lève une `UnsupportedOperationException`.

## Écrire le loader

`fr.maxlego08.menu.api.action.ActionLoader` transforme une entrée de la liste en `Action`. Son constructeur prend les noms du type, le premier étant sa clé :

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

| Paramètre | Contenu |
|---|---|
| `path` | l'emplacement de la liste dans le fichier, pour vos messages d'erreur |
| `accessor` | la map de l'entrée : `getString`, `getInt`, `getDouble`, `getBoolean`, `getStringList`, `getMapList`, `contains`, `getObject`… la plupart avec une valeur par défaut optionnelle |
| `file` | le fichier en cours de lecture |

Une action qui contient d'autres actions les lit avec `ButtonService#loadActions` :

```java
List<Action> then = plugin.getButtonManager().loadActions(accessor.getMapList("then"), path + ".then", file);
```

### Noms et clés

Le loader est `Keyed` : `key()` est son premier nom, `aliases()` les autres. Les noms sont lus avec `ZMenuKeys.parse`, comme le `type` écrit dans un fichier :

- la casse est ignorée, et `-` et les espaces sont lus comme `_` : `Add Levels`, `add-levels` et `add_levels` sont la même clé ;
- sans namespace, la clé appartient à `zmenu` : `add-levels` est `zmenu:add_levels` ;
- `myplugin:add-levels` garde son namespace, et un menu le désigne par `type: myplugin:add-levels`.

Un namespace à vous évite les conflits avec les types de zMenu et des autres addons.

## Enregistrer le loader

Les loaders d'actions sont dans `Registries.ACTION`. Une clé ou un alias déjà pris lève une `RegistrationException`.

### Avec `registerAddon` (recommandé)

Appelez `MenuPlugin#registerAddon` depuis votre `onLoad`. Tout ce qui est enregistré dans le callback appartient à votre plugin et est retiré quand il se désactive. Le callback s'exécute une fois que zMenu a enregistré ses propres types et avant qu'il lise les menus : votre action fonctionne dans les menus dès leur premier chargement.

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

`OwnedRegistry#register` n'ajoute que les alias que vous lui passez : donnez-lui `loader.aliases()` pour que les autres noms fonctionnent.

### Avec `@AutoActionLoader`

Annotez le loader avec `@AutoActionLoader` (comme ci-dessus) et appelez `context.registerAutoClasses()` dans le callback, ou `MenuPlugin#registerAutoClasses(Plugin)`. Le loader est enregistré avec ses alias. Il lui faut un constructeur public qui prend le `MenuPlugin`, la classe de votre plugin, un `Plugin`, ou rien. La configuration du processeur d'annotations est décrite dans [Extensions](./api-extensions).

### Avec le `RegistryManager`

Depuis `onEnable`, les registres de `MenuService#getRegistries()` fonctionnent aussi :

```java
RegistryManager registries = zMenu.getInventoryManager().getRegistries();
AddLevelsLoader loader = new AddLevelsLoader();
registries.writable(Registries.ACTION).register(this, loader, loader.aliases());
```

Les menus chargés avant cet appel ne connaissent pas le type tant qu'ils ne sont pas rechargés.

### Retrouver un loader

```java
Optional<ActionLoader> byName = zMenu.getButtonManager().getActionLoader("add-levels");
Optional<ActionLoader> byKey = zMenu.getInventoryManager().getRegistries()
        .registry(Registries.ACTION).get(ZMenuKeys.key("message"));
```

`getActionLoader(String)` lit le nom comme un `type` dans un fichier.

## Remplacer ou envelopper une action intégrée

Toute entrée de `Registries.ACTION`, y compris celles de zMenu, peut être remplacée ou enveloppée. Quand votre plugin se désactive, l'entrée précédente revient.

| Méthode (`WritableRegistry` / `OwnedRegistry`) | Ce qu'elle fait |
|---|---|
| `replace(value)` | remplace l'entrée de même clé, garde ses alias, renvoie la précédente |
| `registerOrReplace(value)` | enregistre, ou remplace si la clé existe |
| `compose(key, wrapper)` | remplace l'entrée par `wrapper.apply(current)` ; la clé peut être un alias |

Un loader qui remplace `message` garde sa clé en utilisant le même premier nom :

```java
context.registry(Registries.ACTION).replace(new MyMessageLoader());
```

Pour en envelopper un, construisez un loader autour du loader actuel. Celui-ci journalise chaque action `console_command` avant son exécution :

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

zMenu applique `delay` et `chance` à l'action renvoyée par votre loader, ici l'enveloppe. L'action enveloppée ne les reçoit jamais : elle garde les valeurs par défaut d'une action, aucun délai et une `chance` de 100, donc le tirage n'a lieu qu'une fois, sur l'enveloppe. Une enveloppe doit garder la clé de l'entrée qu'elle enveloppe : `super(delegate.getKeys())` s'en charge.

## Exécuter des actions depuis le code

Chargez les actions avec `ButtonService#loadActions`, construisez un contexte et exécutez-les avec `Action.runAll` :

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

`loadActions` lit la liste comme un menu, `delay`, `chance` et `deny-chance-actions` compris. Elle accepte aussi une `List<Map<String, Object>>` au lieu d'une configuration et d'un chemin.

Une action créée avec `new` s'exécute toujours : sa `chance` vaut 100 et elle n'a aucun délai tant que vous n'appelez pas `setChance` ou `setDelay`.

```java
Action action = new AddLevelsAction(5);
action.preExecute(context);
```

### Sans vue

Un contexte construit avec `MenuService#context` ou `MenuContext.builder` n'a pas de vue, comme les actions d'un dialogue, d'un formulaire Bedrock, d'une commande ou d'un item. Les actions intégrées `close`, `back`, `inventory`, `dialog` et `bedrock` y fonctionnent. `refresh`, `refresh-slot` et `set-item` ne font rien sans vue, et `check-inventory` échoue. Vos propres actions doivent passer par `context.view()` (un `Optional`) et ne jamais supposer qu'un menu coffre est ouvert.

## Le MenuContext

`fr.maxlego08.menu.api.menu.context.MenuContext` est ce que reçoivent les actions, les requirements et les noms conditionnels. zMenu en construit un à chaque exécution.

| Méthode | Renvoie |
|---|---|
| `player()` | le `Player` |
| `plugin()` | zMenu, en tant que `MenuPlugin` |
| `placeholders()` | les `Placeholders` de l'exécution, partagés par les actions d'une liste |
| `menu()` | le `Menu` concerné : un menu coffre, un dialogue ou un formulaire Bedrock ; `null` pour une commande ou un item |
| `view()` | `Optional<MenuView>` : la vue coffre ouverte quand l'exécution en vient, vide sinon |
| `history()` | le `MenuHistory` : les menus par lesquels le joueur est passé |
| `button()` | le `Button` d'où vient l'exécution, `null` s'il n'y en a pas |
| `trigger()` | le `MenuTrigger` : la raison de l'exécution |

N'utilisez la vue qu'à travers `view()` :

```java
@Override
protected void execute(@NotNull MenuContext context) {
    Button button = context.button();
    if (button != null) {
        context.view().ifPresent(view -> view.cancel(button.getSlot()));
    }
}
```

`MenuHistory` est immuable : `entries()`, `first()` et `last()` (un `Optional<MenuHistory.Entry>`), `contains(Menu)`. Les vues ouvertes et la session du joueur sont décrites dans [Inventaires](./api-inventory).

### Déclencheurs

| `MenuTrigger` | L'exécution vient de |
|---|---|
| `CLICK` | un clic sur un bouton |
| `OPEN` | l'ouverture d'un menu (open requirement, actions d'ouverture) |
| `CLOSE` | la fermeture d'un menu (actions de fermeture) |
| `RENDER` | un bouton affiché ou rafraîchi (view requirements, refresh requirements, noms conditionnels) |
| `DIALOG` | un dialogue : ses boutons, ses champs ou son canvas |
| `BEDROCK` | un formulaire Bedrock |
| `COMMAND` | une commande YAML |
| `ITEM` | un item : open-with-item, mécaniques d'items |
| `ANIMATION` | une étape d'animation de slot |
| `ANVIL_TEXT` | le texte saisi dans un menu enclume a changé |
| `ANTI_DUPE` | un item de menu utilisé hors de son menu a été retiré (`anti-dupe-actions`) |
| `OTHER` | tout le reste, par exemple un addon qui exécute des actions |

### Modifier un contexte

Un contexte est immuable. Chaque méthode `with*` renvoie une copie avec une valeur changée :

| Méthode | Copie avec |
|---|---|
| `withPlayer(Player)` | un autre joueur, par exemple pour exécuter des actions pour quelqu'un d'autre avec les mêmes valeurs |
| `withButton(Button)` | un autre bouton, ou `null` |
| `withPlaceholders(Placeholders)` | d'autres placeholders |
| `withTrigger(MenuTrigger)` | un autre déclencheur |

```java
Action.runAll(actions, context.withPlayer(target));
```

### Construire un contexte

| Moyen | Résultat |
|---|---|
| `MenuService#context(player, menu, placeholders, trigger)` | sans vue, avec l'historique actuel du joueur ; `menu` peut être `null` |
| `MenuContext.of(view, player, button, placeholders, trigger)` | dans une vue ouverte : son menu, son historique et son plugin |
| `MenuContext.builder(player, plugin)` | tous les autres cas |

Par défaut, le builder n'a ni menu, ni vue, un historique vide, aucun bouton, de nouveaux placeholders et `MenuTrigger.OTHER` :

```java
MenuContext context = MenuContext.builder(player, zMenu)
        .menu(menu)
        .placeholders(placeholders)
        .trigger(MenuTrigger.OTHER)
        .build();
```

Il propose aussi `view(MenuView)`, `history(MenuHistory)` et `button(Button)`.

## Voir aussi

- [Requirements](./api-requirements) : les conditions, leurs actions deny et success, les règles d'items
- [Texte](./api-text) : compiler et afficher du texte avec des placeholders
- [Extensions](./api-extensions) : les classes `@Auto*` et le processeur d'annotations
- [Actions (configuration)](../configurations/buttons/actions) : tous les types d'actions intégrés
- [Javadoc](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0)
