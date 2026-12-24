---
title: Texte et placeholders
description: Formater du texte, rendre des templates, transmettre des valeurs et ajouter des balises MiniMessage et des placeholders %zmenu_…% avec l'API zMenu
---

# Texte et placeholders

zMenu formate tous ses textes avec **MiniMessageFlow**, un moteur de templates au-dessus de MiniMessage. Un texte configuré est compilé une seule fois en template, puis rendu pour chaque joueur avec un ensemble de valeurs. Cette page montre comment un addon utilise le même moteur : compiler et rendre du texte, transmettre des valeurs avec `Placeholders`, envoyer des messages, ajouter des balises MiniMessage et enregistrer des placeholders `%zmenu_…%`.

<CalloutContainer type="warning">

<CalloutTitle>MiniMessageFlow est relocalisé</CalloutTitle>

<CalloutDescription>
zMenu et le jar `zmenu-api` embarquent tous deux MiniMessageFlow relocalisé sous `fr.maxlego08.menu.hooks.minimessageflow`. Importez `Template`, `TextTemplate`, `TemplateList`, `Values`, `ValueTag`… depuis `fr.maxlego08.menu.hooks.minimessageflow`, jamais depuis `fr.robie.minimessageflow`, et n'embarquez pas MiniMessageFlow vous-même : ses classes ne seraient pas celles qu'utilise zMenu.
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`PaperMetaUpdater` est fusionné dans `MetaUpdater`, les anciennes classes `api.placeholder` ainsi que `LocalPlaceholder`/`AutoPlaceholder` sont supprimées, et les getters qui renvoyaient le texte tel qu'écrit passent désormais par le template compilé. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

## Le service de texte

`TextService.get()` donne le service de texte de zMenu, et `flow()` son instance `MiniMessageFlow`. Utilisez-la plutôt que de construire votre propre MiniMessage : elle lit les codes couleur legacy, les balises MiniMessage, les modificateurs de zMenu (`%name.upper%`), PlaceholderAPI, `%player%` et les placeholders `%zmenu_…%`, exactement comme dans les menus.

```java
import fr.maxlego08.menu.api.text.TextService;
import fr.maxlego08.menu.hooks.minimessageflow.MiniMessageFlow;

MiniMessageFlow flow = TextService.get().flow();
```

| Méthode | Donne | À utiliser pour |
|---|---|---|
| `compile(String)` | `Template` | Un texte que vous gardez et rendez souvent (un nom, un message de votre configuration) |
| `compileList(List<String>)` | `TemplateList` | Plusieurs lignes gardées ensemble (une lore, une page d'aide) |
| `compileText(String)` | `TextTemplate` | Un texte rendu en `String` (une commande, un montant, une URL) : seuls les placeholders `%key%` sont lus, les valeurs placées telles quelles |
| `format(String, Values, Pointered)` | `Component` | Un texte ponctuel : compilé la première fois, puis servi depuis un cache borné |
| `formatText(String, Values, Pointered)` | `String` | Un texte ponctuel rendu en `String`, comme `compileText` |

`format` et `formatText` ont aussi des surcharges sans spectateur, et `format(String)` formate un texte sans valeurs. `compile`, `compileList` et `compileText` ne mettent rien en cache : gardez le template dans un champ et compilez-le à nouveau quand votre configuration est rechargée.

```java
import fr.maxlego08.menu.api.text.Placeholders;
import net.kyori.adventure.text.Component;

Placeholders placeholders = new Placeholders();
placeholders.register("amount", "5");

Component message = TextService.get().flow().format("<green>You got %amount% coins, %player%!", placeholders.values(), player);
player.sendMessage(message);
```

## Templates

Un `Template` est un texte compilé une fois. Gardez-le, et rendez-le aussi souvent que nécessaire avec les valeurs du moment :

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

Ce qu'offre un template :

- `source()` : le texte tel qu'écrit. Utilisez-le pour réécrire le texte dans un fichier ou l'afficher dans un éditeur.
- `render(Values, Pointered)` : le `Component` pour un spectateur (`render()` sans valeurs). Un `Template` a aussi `renderLines` (découpé aux sauts de ligne) et `renderPlain`.
- `isStatic()` : vrai quand le texte n'a aucun placeholder, chaque rendu donne donc le même résultat.
- `placeholders()` : les noms des placeholders utilisés par le texte.
- `style(Style)` : le même template avec un style racine.

Un `TextTemplate` a `source()`, `placeholders()`, `isStatic()` et `render(Values, Pointered)`, qui renvoie une `String`. Un `TemplateList` se rend en `List<Component>` et expose ses `templates()`.

### Méthodes statiques de `TextService`

| Méthode | Rôle |
|---|---|
| `TextService.compileItemLine(String)` | Compile un nom d'item, sans italique sauf si le texte le demande (comme zMenu le fait pour les items) |
| `TextService.compileItemLines(List<String>)` | Pareil pour les lignes de lore ; une ligne contenant `\n` donne plusieurs lignes |
| `TextService.itemLineStyle(String)` | Le style par défaut utilisé par les deux méthodes ci-dessus : sans italique. Donnez-le à `Template.defaultStyle`, pas à `Template.style`, qui retirerait aussi l'italique demandé par le texte |
| `TextService.text(String)` | `compileText` qui accepte null (et donne null) |
| `TextService.texts(List<String>)` | Compile chaque ligne en `TextTemplate` |
| `TextService.render(TextTemplate, Placeholders, Pointered)` | Rend un `TextTemplate` avec les valeurs de zMenu ; null pour un template null |
| `TextService.legacy(Template, Placeholders, Pointered)` | Rend en texte legacy `§`, pour ce qui n'accepte que du texte |
| `TextService.sources(TemplateList)`, `sources(List<TextTemplate>)`, `source(TextTemplate)` | Le texte tel qu'écrit de templates compilés |

Les getters des objets de zMenu renvoient aussi des templates. Par exemple, la lore d'un item telle qu'écrite est `TextService.sources(context.getLoreTemplate(null))`, où `context` est un `MenuItemStackContext` (voir [MenuItemStack](./api-menu-item-stack)).

## Transmettre des valeurs : `Placeholders`

`Placeholders` contient les valeurs avec lesquelles un template est rendu. zMenu vous en fournit un dans les actions, les boutons et les requirements ; créez le vôtre avec `new Placeholders()`.

| Méthode | La valeur est |
|---|---|
| `register(key, value)` | Du texte formaté : ses codes couleur et balises MiniMessage sont lus. Pour du texte écrit par l'administrateur du serveur ou par vous |
| `registerRaw(key, value)` | **Du texte saisi par un joueur** : affiché exactement tel qu'écrit, jamais lu comme couleurs, balises ou placeholders |
| `registerNumber(key, long)` | Un nombre : les modificateurs de nombre s'y appliquent (`%count.comma%`) |
| `registerComponent(key, ComponentLike)` | Un composant déjà rendu, inséré tel quel |
| `register(key, value, Scope)` | Du texte formaté écrit dans la portée `LOCAL`, `PARENT` ou `ROOT` |
| `registerLookup(prefix, Function)` / `registerRawLookup(...)` | Toutes les clés commençant par `prefix`, résolues par une fonction |

<CalloutContainer type="error">

<CalloutTitle>Toujours registerRaw pour les saisies des joueurs</CalloutTitle>

<CalloutDescription>
Un nom choisi par un joueur, un texte d'enclume, une saisie de dialogue, un argument de commande : enregistrez-les avec `registerRaw`. Avec `register`, un joueur pourrait taper `<click:run_command:...>` ou `%placeholder%` et le faire interpréter. Une valeur brute accepte toujours les modificateurs (`%new_text.max:16%`).
</CalloutDescription>

</CalloutContainer>

```java
Placeholders placeholders = new Placeholders()
        .withFormatted("rank", "<gold>VIP")
        .withRaw("nickname", typedName)
        .withNumber("level", 12);
```

Autres méthodes utiles :

- `values()` : les valeurs en `Values` MiniMessageFlow, à passer à `Template#render` ou à `format`.
- `child()` : une portée enfant qui lit les valeurs de son parent et peut les masquer ; ce que l'enfant enregistre reste chez lui.
- `get(key)`, `has(key)`, `flatten()` (une copie de toutes les valeurs visibles en `Map<String, String>`).
- `parse(String)`, `parse(List<String>)` : remplace les `%key%` d'une chaîne par les valeurs, sans formatage. Préférez les templates ; réservez `parse` au texte construit en chaîne.
- `Placeholders.raw(key, value)` : des placeholders contenant une seule valeur brute. `Placeholders.of(Values)` : une portée au-dessus de `Values` que vous possédez déjà.

## `MetaUpdater`

`MenuPlugin#getMetaUpdater()` renvoie le `MetaUpdater`, qui formate le texte et l'applique aux items, aux inventaires et aux joueurs.

```java
MetaUpdater meta = zMenu.getMetaUpdater();

Component title = meta.render("<gold>%player%'s chest", placeholders, player);
Inventory inventory = meta.createInventory(title, 27, holder);

ItemMeta itemMeta = item.getItemMeta();
meta.updateDisplayName(itemMeta, "<aqua>Ruby", player);
meta.updateLoreComponents(itemMeta, lines, LoreType.REPLACE);
item.setItemMeta(itemMeta);
```

- `render(String, Placeholders, Player)` : un texte configuré, compilé une fois (mis en cache par son texte), rendu avec vos valeurs, puis PlaceholderAPI.
- `getComponent(String)` : formate un texte sans valeurs.
- `updateDisplayName` (depuis un texte ou un `Component`), `updateLore(ItemMeta, List<String>, LoreType)`, `updateLoreComponents`.
- `formatLore(List<String>)` : les lignes de lore formatées comme le fait `updateLore`, à modifier avant `updateLoreComponents`.
- `createInventory` avec un titre en texte ou en `Component`.
- `withValueTag(name, ValueTag)` : une balise calculée à chaque rendu pour le spectateur (`<name:args>`, aussi `%name:args%`). `withTagResolver(TagResolver)` ajoute des balises dont le résultat ne change jamais. Pour des balises qui disparaissent avec votre plugin, préférez le [registre des balises](#balises-minimessage-personnalisées).
- `getLegacyMessage(String)`, `getMiniMessage(Component)`, `openBook(...)`.

### `MessageSender`

`MetaUpdater` étend `MessageSender`, qui envoie du texte formaté :

```java
meta.sendMessage(sender, "<green>Saved!");
meta.sendAction(player, "<yellow>+5 coins");
meta.sendTitle(player, "<gold>Welcome", "<gray>to the server", 10, 70, 20);
```

`sendTitle` prend le titre, le sous-titre et trois durées : apparition, maintien et disparition.

## PlaceholderAPI : `MenuPlugin#parse`

`MenuPlugin#parse(Player, String)` (aussi avec un `OfflinePlayer`, ou une `List<String>`) remplace les placeholders d'une chaîne construite en texte. Avec PlaceholderAPI, il effectue une seule passe PlaceholderAPI, dans laquelle l'expansion de zMenu répond aux `%zmenu_…%` ; sans PlaceholderAPI, il résout les placeholders de zMenu. Les placeholders inconnus restent tels qu'écrits.

```java
String line = zMenu.parse(player, "Balance: %vault_eco_balance%");
```

Pour un texte affiché, préférez un template : PlaceholderAPI est déjà lu pendant le rendu.

## Balises MiniMessage personnalisées

Enregistrez un `TextTag` dans `Registries.TEXT_TAG`. Ses balises fonctionnent dans tous les textes que zMenu formate (menus, dialogues, messages) tant qu'il est enregistré ; quand votre plugin se désactive, elles sont retirées et les textes déjà compilés sont recompilés à leur prochaine utilisation.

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

`TextTag.of(String, Tag)` enregistre une balise, `<server>`, sous son nom. `TextTag.of(String, TagResolver)` enregistre plusieurs balises sous une seule clé. Une balise donnée ici peut n'être résolue qu'une fois, à la compilation d'un texte : pour une valeur qui change selon le spectateur ou dans le temps, utilisez `MetaUpdater#withValueTag`.

## Placeholders `%zmenu_…%`

Les placeholders de zMenu sont des entrées `ZMenuPlaceholder` de `Registries.PLACEHOLDER`. Ils fonctionnent dans tous les textes de zMenu et, via PlaceholderAPI, dans les autres plugins sous la forme `%zmenu_<name>%`.

### Construire un placeholder

```java
import fr.maxlego08.menu.api.text.placeholder.ZMenuPlaceholder;

ZMenuPlaceholder coins = ZMenuPlaceholder.exact("coins")
        .withoutPlayer("0")
        .text(context -> String.valueOf(this.economy.coins(context.player())));

ZMenuPlaceholder bank = ZMenuPlaceholder.prefix("bank_")
        .withoutPlayer("0")
        .text(context -> String.valueOf(this.banks.balance(context.player(), context.argument())));
```

- `ZMenuPlaceholder.exact(name)` répond uniquement à `%zmenu_<name>%`.
- `ZMenuPlaceholder.prefix(name)` répond à toutes les clés commençant par `name` ; le reste est `context.argument()` (`%zmenu_bank_gold%` donne `gold`).
- `withoutPlayer(value)` : le placeholder a besoin d'un joueur. Sans joueur, il donne `value` sans appeler votre fonction, donc `context.player()` n'y est jamais null. Sans `withoutPlayer`, le joueur peut être null.
- La fonction reçoit un `PlaceholderContext` : `player()` (un `OfflinePlayer`), `onlinePlayer()` (null hors ligne), `argument()` (vide pour un placeholder exact).

Le type de valeur est choisi par le dernier appel :

| Méthode | La valeur est |
|---|---|
| `text(...)` | Du texte formaté : couleurs et balises MiniMessage sont lues |
| `plain(...)` | Affichée telle qu'écrite (à utiliser pour tout ce qu'un joueur a saisi) |
| `component(...)` | Un `Component`, inséré avec son propre style |
| `resolve(...)` | N'importe quelle `PlaceholderValue` (`PlaceholderValue.text`, `plain`, `component`, `none`) |

Renvoyez null (ou `PlaceholderValue.none()`) pour laisser le placeholder tel qu'écrit. Un placeholder est résolu sur le thread qui rend le texte, quel qu'il soit : gardez-le rapide et thread-safe.

<CalloutContainer type="tip">

<CalloutTitle>Deux types PlaceholderValue</CalloutTitle>

<CalloutDescription>
La `fr.maxlego08.menu.api.text.placeholder.PlaceholderValue` de zMenu est celle que renvoient les placeholders. MiniMessageFlow a sa propre `PlaceholderValue` : vérifiez votre import.
</CalloutDescription>

</CalloutContainer>

### L'enregistrer

Enregistrez-le via `registerAddon`, depuis `onLoad` : le placeholder est retiré quand votre plugin se désactive.

```java
zMenu.registerAddon(this, context -> {
    context.registry(Registries.PLACEHOLDER).register(coins);
    context.registry(Registries.PLACEHOLDER).register(bank);
});
```

Le raccourci `MenuPlugin#registerPlaceholder(String, BiFunction<OfflinePlayer, String, String>)` enregistre un préfixe dont la fonction reçoit le joueur (null s'il n'y en a pas) et l'argument, et renvoie du texte formaté ou null. Un placeholder enregistré ainsi appartient à zMenu et reste quand votre plugin se désactive ; un nom déjà enregistré garde son premier placeholder.

```java
zMenu.registerPlaceholder("kills_", (player, argument) -> player == null ? "0" : String.valueOf(this.stats.kills(player, argument)));
```

### Résoudre des placeholders depuis le code

`PlaceholderService` résout les placeholders `%zmenu_…%`. Obtenez-le avec `MenuPlugin#getInventoryManager().getPlaceholderService()`, ou `PlaceholderService.installed()` depuis du code qui n'a pas de `MenuPlugin` sous la main (null avant l'activation de zMenu).

```java
import fr.maxlego08.menu.api.text.placeholder.PlaceholderService;

PlaceholderService service = zMenu.getInventoryManager().getPlaceholderService();

String page = service.resolve("player_page", player).asText();
String line = service.parse("Coins: %zmenu_coins%", player);
ZMenuPlaceholder found = service.find("bank_gold");
```

- `resolve(key, player)` : la clé sans `%` et sans `zmenu_` ; donne une `PlaceholderValue` (`asText()` vaut null quand aucun placeholder ne répond).
- `parse(text, player)` : remplace chaque `%zmenu_<key>%` d'un texte par son texte ; ceux sans valeur restent tels qu'écrits.
- `find(key)` : le placeholder qui répond à une clé, ou null.

### Priorité et erreurs

- Un nom exact l'emporte sur un préfixe, et le préfixe le plus long l'emporte sur un plus court, quel que soit l'ordre d'enregistrement.
- Dans le moteur de texte de zMenu, une valeur `plain` et un `component` sont insérés sans être interprétés. Via PlaceholderAPI, qui n'accepte que du texte, un composant est transmis en texte legacy.
- Un placeholder qui lève une exception ne casse pas le texte : il reste tel qu'écrit et l'erreur est journalisée une seule fois.
