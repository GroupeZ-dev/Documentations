---
title: Réglages
description: Déclarer des options typées, validées et traduisibles pour votre addon, les lire, les modifier et laisser les menus les surcharger
---

# Réglages

L'API des réglages (`fr.maxlego08.menu.api.settings`) permet à un addon de déclarer ses options une seule fois, sous forme de constantes `Setting<T>` typées. zMenu les lit ensuite depuis votre fichier, les vérifie, réécrit les modifications sans toucher aux autres clés ni aux commentaires, les affiche dans l'éditeur en jeu `/zm settings` et les commandes de réglages, et laisse les menus les surcharger. Le `config.yml` de zMenu est déclaré de la même façon.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`@ConfigOption`, `@ConfigUpdate`, `ConfigDialogBuilder`, `ConfigFieldProcessor`, `ConfigManagerInt` et `DialogService#getConfigManager()` sont supprimés, ainsi que `Configuration#getInstance()`/`load`/`save`. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Déclarer des réglages

Déclarez chaque option comme une constante `static final` avec une fabrique de `Setting`, puis regroupez-les dans un `SettingsSchema` :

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

L'id d'un réglage se compose de lettres minuscules, chiffres, `_`, `-` et `.`, et sert aussi de chemin dans le fichier sauf si vous appelez `path(...)`. `build()` lève une exception quand il n'y a pas de valeur par défaut ou quand celle-ci ne passe pas les vérifications du réglage.

### Fabriques

| Fabrique | Type | Builder |
|---|---|---|
| `Setting.bool(id)` | `Boolean` | `BooleanSettingBuilder` |
| `Setting.integer(id)`, `longNumber(id)`, `decimal(id)` | `Integer`, `Long`, `Double` | `NumberSettingBuilder` |
| `Setting.text(id)` | `String` | `TextSettingBuilder` |
| `Setting.enumeration(id, Class)` | une constante d'enum | `EnumSettingBuilder` |
| `Setting.enumList(id, Class)` | `List` de constantes d'enum | `ListSettingBuilder` |
| `Setting.textList(id)` | `List<String>` | `ListSettingBuilder` |
| `Setting.list(id, SettingType)` | `List` de n'importe quel type | `ListSettingBuilder` |
| `Setting.duration(id, ChronoUnit)` | `Duration` (l'unité sert pour un nombre seul ; saisie sous la forme `500ms`, `10s`, `1m30s`) | `DurationSettingBuilder` |
| `Setting.of(id, SettingType)` | n'importe quel type, y compris le vôtre | `GenericSettingBuilder` |

### Options communes à tous les builders

| Option | Description |
|---|---|
| `defaultValue(value)` | obligatoire ; utilisée quand le fichier n'a pas de valeur ou une valeur illisible |
| `path(path)` | l'emplacement de la valeur dans le fichier, avec `.` entre les sections ; l'id par défaut |
| `category(category)` | la `SettingCategory` (une page de l'éditeur) ; elle doit être ajoutée au schéma |
| `label(text)`, `description(text)` | textes MiniMessage affichés dans les éditeurs ; le label vaut par défaut la dernière partie de l'id rendue lisible |
| `apply(ApplyMode)` | quand une nouvelle valeur prend effet : `LIVE` (par défaut), `RELOAD`, `RESTART` |
| `sensitive()` | une modification peut nuire au serveur ; les joueurs ne peuvent la changer que si le serveur l'autorise |
| `menuOverridable()` | un fichier de menu peut le modifier pour lui-même (voir [Surcharges par menu](#surcharges-par-menu)) |
| `permission(permission)` | une permission supplémentaire requise pour le modifier |
| `validate(SettingValidator)` | ajoute une vérification |
| `attribute(SettingAttribute, value)` | une indication pour les éditeurs (`SettingAttribute.MIN`, `MAX`, `STEP`, `MAX_LENGTH`, `MULTILINE`… ; `SettingAttribute.of(name)` pour les vôtres) |
| `visibleIf(Predicate<SettingsView>)` | n'affiche le réglage dans les éditeurs que si les autres valeurs correspondent |

### Options propres à chaque type

| Builder | Options |
|---|---|
| `BooleanSettingBuilder` | `labels(trueLabel, falseLabel)` |
| `NumberSettingBuilder` | `min(n)`, `max(n)`, `range(min, max)`, `step(n)` (indication pour un curseur) |
| `TextSettingBuilder` | `maxLength(n)`, `notBlank()`, `matches(regex, description)`, `multiline()` |
| `EnumSettingBuilder` | `choiceLabel(Function)`, `allowed(constants...)` |
| `ListSettingBuilder` | `size(min, max)`, `each(SettingValidator)`, `choiceLabel(Function)` |
| `DurationSettingBuilder` | `min(d)`, `max(d)`, `range(min, max)` |

Une valeur du fichier hors de ses bornes est conservée et signalée dans la console, jamais ramenée dans l'intervalle.

### Le schéma

`SettingsSchema.builder(id)` accepte :

- `title(text)` : le titre MiniMessage de l'éditeur.
- `file(path)` : le fichier, relatif au dossier de données de votre plugin ; `config.yml` par défaut.
- `categories(...)` et `settings(...)` (varargs ou une `Collection`), dans l'ordre d'affichage.

`build()` lève une `IllegalArgumentException` quand deux réglages partagent un id ou un chemin, quand un chemin est à l'intérieur d'un autre (`a` et `a.b`), ou quand une catégorie utilisée par un réglage n'est pas dans le schéma.

## Enregistrer et lire

Enregistrez le schéma avec `SettingsService#register(plugin, schema)`. zMenu copie le fichier depuis votre jar s'il n'existe pas encore (le fichier du jar fournit aussi les valeurs absentes), le lit et journalise les problèmes trouvés. Vous obtenez les `Settings` vivants :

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

- `register` lève une `IllegalArgumentException` si votre plugin a déjà enregistré un schéma avec cet id. Les réglages sont conservés dans `Registries.SETTINGS` et retirés quand votre plugin se désactive.
- Leur clé est `<plugin>:<schema id>` en minuscules (`claimsplugin:claims`). Retrouvez des réglages enregistrés avec `getSettingsService().get(plugin, "claims")` ou `get(Key)`, et listez-les avec `all()`.
- `get(setting)` lit les valeurs courantes sans verrou. Gardez l'objet `Settings`, pas un `SettingsSnapshot` : un commit ou un rechargement remplace le snapshot.
- `problems()` liste ce qui n'allait pas dans le fichier lors de la dernière lecture ; `reload()` relit le fichier et renvoie un `SettingsLoad`.

## Écouter les modifications

```java
Runnable stop = this.settings.listen(ClaimSettings.MAX_CLAIMS, (oldValue, newValue) ->
        getLogger().info("max-claims: " + oldValue + " -> " + newValue));

this.settings.listen(update -> {
    if (update.changed(ClaimSettings.WORLDS)) {
        this.reloadWorlds();
    }
});
```

Les listeners sont appelés sur le thread de la région globale après qu'un commit ou un rechargement a changé quelque chose. `listen(Setting, SettingListener)` reçoit l'ancienne et la nouvelle valeur ; `listen(SettingsListener)` reçoit un `SettingsUpdate` (`cause()` vaut `EDIT` ou `RELOAD`, `actor()`, `before()`, `after()`, `changes()`). Les deux renvoient un `Runnable` qui retire le listener.

## Modifier des réglages

Modifiez les valeurs dans une transaction, puis validez-la. zMenu vérifie les valeurs et les permissions de l'acteur, déclenche `SettingsChangeEvent`, écrit uniquement les clés modifiées dans le fichier (les autres clés et les commentaires sont conservés), puis applique les valeurs et appelle les listeners :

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

- `set(setting, value)`, `setText(setting, text)` (lit un texte saisi ; renvoie un `SettingResult` et ne change rien si le texte est invalide), `revert(setting)` (retour à la valeur de départ de la transaction), `reset(setting)` (retour à la valeur par défaut).
- `changes()` et `validate()` montrent ce qui est en attente et ce qui ne va pas avant le commit.
- `commit(actor)` : l'acteur est vérifié par rapport aux permissions ; `null` désigne votre plugin lui-même. Le future se termine une fois le fichier écrit, avec un `SettingsCommitResult` : `status()` vaut `APPLIED`, `NO_CHANGES`, `INVALID`, `DENIED`, `CONFLICT` (les réglages ou le fichier ont changé depuis le début de la transaction), `CANCELLED` ou `FAILED`. `problems()` et `message()` en donnent la raison ; `pendingEffect()` liste les modifications appliquées qui demandent un rechargement ou un redémarrage.

Une transaction n'est pas thread-safe : utilisez-en une par éditeur.

### `SettingsChangeEvent`

`SettingsChangeEvent` (`api.event`) est déclenché sur le thread de la région globale avant l'application d'un commit, une fois ses valeurs valides et son acteur autorisé. Il n'est pas déclenché pour `reload()`.

```java
@EventHandler
public void onSettingsChange(SettingsChangeEvent event) {
    if (event.getSettings().schema() != ClaimSettings.SCHEMA) return;
    if (event.getAfter().get(ClaimSettings.MAX_CLAIMS) > 50 && !isPremium()) {
        event.cancel("More than 50 claims needs the premium version.");
    }
}
```

`getActor()`, `getBefore()`, `getAfter()` et `getChanges()` décrivent la modification ; `cancel(message)` l'annule avec une raison destinée à l'acteur (le commit se termine avec `CANCELLED`).

## Validateurs et messages

Un `SettingValidator<T>` renvoie `null` quand la valeur est valide, ou un `SettingMessage` qui explique le problème :

```java
import fr.maxlego08.menu.api.settings.SettingMessage;
import fr.maxlego08.menu.api.settings.SettingMessages;
import fr.maxlego08.menu.api.settings.SettingValidators;

public static final Setting<Integer> RADIUS = Setting.integer("radius").defaultValue(16)
        .validate(SettingValidators.range(4, 128))
        .validate(value -> value % 2 == 0 ? null : SettingMessage.of("claims-even", "must be an even number"))
        .build();
```

- `SettingValidators` : `range(min, max)` (et avec un formateur), `maxLength(n)`, `notBlank()`, `matches(regex, description)`, `size(min, max)`, `each(validator)`, `oneOf(collection)`, `all(validators...)`. Les options des builders comme `range` et `maxLength` les ajoutent pour vous.
- `SettingMessages.message(key, arguments...)` construit un message intégré (`SettingMessages.BETWEEN`, `AT_LEAST`, `TOO_LONG`…) avec son texte anglais ; `SettingMessages.defaults()` les liste tous.
- `SettingMessage.of("text")` est votre propre texte, affiché tel quel ; `SettingMessage.of(key, englishText, name, value...)` a une clé, pour que les administrateurs puissent le traduire. Les arguments remplacent les `%name%` du texte.

## Un type de valeur personnalisé

Implémentez `SettingType<T>` pour stocker un type que zMenu ne connaît pas, et déclarez le réglage avec `Setting.of(id, type)` :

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

Dans votre classe de réglages :

```java
public static final Setting<Material> BORDER = Setting.of("border-block", MaterialSettingType.INSTANCE)
        .defaultValue(Material.GOLD_BLOCK).build();
```

`read` reçoit la valeur telle que YAML la donne, `write` renvoie ce qu'il faut écrire dans le fichier, `parse` lit un texte saisi et `format` le réécrit. Gardez le type sans état. Un type dont les valeurs forment une liste finie peut implémenter `ChoiceSettingType<T>` (`choices()`) pour que les éditeurs affichent un choix plutôt qu'un champ texte. Les types intégrés sont dans `SettingTypes`.

## Traductions

Les administrateurs traduisent vos titres, labels, descriptions, choix et messages dans le fichier `lang/<language>/settings-texts.yml` de zMenu, avec une section par clé de réglages et une section `problems` pour les clés de messages :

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

`/zm settings texts export [settings]` écrit les textes actuels de vos réglages dans ce fichier, prêts à être traduits. Quand vous affichez des textes vous-même, lisez-les via `SettingsService#texts()` (`SettingsTexts` : `title`, `label`, `description`, `choice`, `format(message)` pour les logs, `render(message, viewer)` pour un `Component`) afin que les traductions s'appliquent.

## L'éditeur et les commandes de réglages

Les réglages enregistrés apparaissent dans l'éditeur et les commandes de zMenu :

- `/zm settings [settings] [category]` (alias `/zm config`, permission `zmenu.settings`) : l'éditeur en jeu (Paper 1.21.7+ avec les dialogues). Une page par catégorie, les modifications en attente sont appliquées ensemble depuis une page de récapitulatif.
- `/zm settings get <settings> [setting]`, `set <settings> <setting> <value>`, `add` / `remove <settings> <setting> <value>` (une entrée de liste), `reset <settings> <setting>`, `reload [settings]` : depuis le chat ou la console. Permissions `zmenu.settings.get`, `zmenu.settings.set`, `zmenu.settings.reload`.
- `/zm settings menu [menu]` : chaque réglage surchargeable avec la valeur qui s'applique à un menu et sa provenance.

Les réglages sont désignés par `<plugin>:<schema>` ou par le nom du plugin, et un réglage par son id ou son chemin. Un joueur a aussi besoin des permissions des réglages eux-mêmes (la console et le code des plugins peuvent tout modifier) :

- `zmenu.settings.<plugin>.<schema>` pour tous, ou `zmenu.settings.<plugin>.<schema>.<category>` pour une catégorie (plus la `permission` propre de la catégorie si elle en a une) ;
- la `permission(...)` du réglage, s'il en a une ;
- `zmenu.settings.<plugin>.<schema>.sensitive` pour un réglage `sensitive()`, qui demande aussi `settings.allow-sensitive-in-game: true` dans le `config.yml` de zMenu.

`SettingsService#permission(settings)`, `canView(...)`, `canEdit(...)` et `allowsSensitiveInGame()` donnent les mêmes réponses à votre code.

## Les réglages de zMenu

Le `config.yml` de zMenu est le schéma `ZMenuSettings.SCHEMA` (`api.configuration`), enregistré sous `zmenu:zmenu`. Chaque option est une constante de `ZMenuSettings` (`ZMenuSettings.DEBUG`, `MAIN_MENU`, `CLOSE_ON_MOVE`…, et `ZMenuSettings.feature(Feature)` pour la section `features`) :

```java
Settings zMenuSettings = zMenu.getSettingsService().get(zMenu, "zmenu").orElseThrow();
boolean debug = zMenuSettings.get(ZMenuSettings.DEBUG);
zMenuSettings.listen(ZMenuSettings.DEBUG, (oldValue, newValue) -> { });
zMenuSettings.edit().set(ZMenuSettings.DEBUG, true).commit(null);
```

Les champs statiques de `Configuration` (`Configuration.enableDebug`…) sont des copies en lecture seule, recopiées depuis les réglages à la lecture de `config.yml` et après chaque modification. Les lire fonctionne toujours ; ne les assignez jamais, le prochain rechargement les écrase. `Configuration.values()` donne les valeurs courantes sous forme de `SettingsView`.

## Surcharges par menu

Un réglage déclaré `menuOverridable()` peut être modifié par un menu (ou un pattern) dans sa section `settings`. Les réglages de zMenu sont à la racine de la section ; ceux d'un addon sont sous le nom de son plugin en minuscules :

```yaml
settings:
  close-on-move: false
  claimsplugin:
    max-claims: 3
```

Pour un menu ouvert, lisez la valeur avec `MenuView#setting(Setting)` : elle renvoie la valeur du menu, sinon celle du pattern, sinon celle du fichier. Cela fonctionne pour les réglages de zMenu comme pour les vôtres :

```java
int maxClaims = view.setting(ClaimSettings.MAX_CLAIMS);
boolean closeOnMove = view.setting(ZMenuSettings.CLOSE_ON_MOVE);
```

Un menu dont la section `settings` nomme votre plugin attend que vos réglages soient enregistrés avant de se charger, et attend de nouveau tant que votre plugin est désactivé. Voir [Inventaires](./api-inventory) pour `MenuView`.
