---
title: Variables (données joueur et globales)
description: Lire et écrire les variables joueur, serveur et globales de zMenu avec VariableService, et brancher un stockage
---

# Variables (données joueur et globales)

zMenu conserve des **variables** clé-valeur pour les menus : pièces, interrupteurs, délais, indicateurs d'événement. Les menus les écrivent avec l'action `data` et les lisent avec `%zmenu_player_value_<key>%`. Les addons utilisent les mêmes variables via `VariableService`.

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`DataManager`, `PlayerData`, `Data` et `MenuPlugin#getDataManager()` sont supprimés. Utilisez `VariableService`, décrit sur cette page. Voir [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="warning">

<CalloutTitle>Expérimental</CalloutTitle>

<CalloutDescription>
`VariableService`, `VariableRef`, `VariableScope`, `Variable` et la SPI de stockage (`api.storage.spi`) sont marqués `@ApiStatus.Experimental` : ils peuvent encore changer dans une version mineure.
</CalloutDescription>

</CalloutContainer>

## Obtenir le service

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.variable.VariableService;

MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
VariableService variables = zMenu.getVariableService();
```

## Portées et références

Une variable est identifiée par une `VariableRef` : une `VariableScope`, un propriétaire et un nom.

| Portée | Propriétaire | Une valeur par | Placeholder |
|---|---|---|---|
| `PLAYER` | l'UUID du joueur | joueur | `%zmenu_player_value_<key>%` |
| `SERVER` | le `server-id` de `config.yml` | serveur | `%zmenu_server_value_<key>%` |
| `GLOBAL` | `VariableRef.GLOBAL_OWNER` (`*`) | tous les serveurs utilisant la même base de données | `%zmenu_global_value_<key>%` |

Construisez les références avec les fabriques :

```java
import fr.maxlego08.menu.api.variable.VariableRef;
import fr.maxlego08.menu.api.variable.VariableScope;

VariableRef coins = VariableRef.player(player.getUniqueId(), "coins");
VariableRef dailyReset = VariableRef.server(variables.serverId(), "daily_reset");
VariableRef eventStarted = VariableRef.global("event_started");

VariableRef same = variables.ref(VariableScope.PLAYER, player.getUniqueId(), "coins");
```

`variables.ref(scope, playerId, name)` et `variables.ownerOf(scope, playerId)` choisissent le propriétaire pour vous. `playerId` n'est nécessaire que pour `PLAYER` ; sans lui, ces méthodes lèvent une `IllegalArgumentException`. `VariableScope.parse("global")` lit une portée depuis un texte, et `scope.id()` la redonne en minuscules.

## Lecture

### Depuis la mémoire

Les variables serveur et globales sont toujours en mémoire, de même que celles des joueurs connectés. `getCached` lit uniquement la mémoire et ne touche jamais la base de données :

```java
import fr.maxlego08.menu.api.variable.Variable;

Optional<Variable> coins = variables.getCached(VariableRef.player(player.getUniqueId(), "coins"));
BigDecimal amount = coins.flatMap(Variable::asNumber).orElse(BigDecimal.ZERO);
```

Une variable expirée n'est jamais renvoyée. `getCachedAll(scope, owner)` donne toutes les variables d'un propriétaire présentes en mémoire.

### Joueurs hors ligne

Les variables d'un joueur hors ligne ne sont pas en mémoire. Lisez-les avec les méthodes asynchrones, qui chargent d'abord le propriétaire et le gardent en mémoire quelques minutes :

```java
UUID playerId = offlinePlayer.getUniqueId();

variables.get(VariableRef.player(playerId, "coins")).thenAccept(optional -> {
    String text = optional.map(Variable::text).orElse("0");
});

variables.load(VariableScope.PLAYER, playerId.toString()).thenAccept(all -> {
    for (Variable variable : all) {
        getLogger().info(variable.ref().name() + " = " + variable.text());
    }
});
```

`names(scope)` liste tous les noms utilisés dans une portée, par n'importe quel propriétaire.

### Le record `Variable`

Une `Variable` est une valeur immuable : une écriture en produit une nouvelle.

| Membre | Description |
|---|---|
| `ref()` | la `VariableRef` |
| `text()` | la valeur en texte ; un nombre sous sa forme simple (`15`, `2.5`) |
| `number()` / `asNumber()` | la valeur en `BigDecimal`, ou `null` / vide si ce n'est pas un nombre |
| `expiresAt()` | date d'expiration en millisecondes epoch, `0` pour jamais |
| `isExpired()` | si la date d'expiration est passée |

`Variable.parseNumber(text)` lit un nombre comme le fait zMenu (une virgule est un séparateur décimal ; au-delà de `Variable.MAX_NUMBER_DIGITS` chiffres, c'est du texte), et `Variable.format(number)` en écrit un.

## Écriture

```java
VariableRef coins = VariableRef.player(player.getUniqueId(), "coins");

variables.set(coins, "100", null);
variables.set(VariableRef.player(player.getUniqueId(), "vip_trial"), "true", Duration.ofDays(3));
variables.set(VariableRef.global("event_started"), "true", 0L);

variables.increment(coins, BigDecimal.TEN, null)
        .thenAccept(newValue -> getLogger().info("Coins: " + newValue));
variables.increment(coins, BigDecimal.valueOf(-5), null);

variables.delete(coins);
```

- `set(ref, value, Duration ttl)` : remplace la valeur. `ttl` est sa durée de vie, `null` pour toujours. Un texte qui se lit comme un nombre est conservé comme nombre.
- `set(ref, value, long expiresAt)` : idem avec une date d'expiration absolue en millisecondes epoch, `0` pour jamais.
- `increment(ref, delta, ttl)` : ajoute à un nombre (négatif pour soustraire). Une valeur absente compte pour 0 ; un texte qui n'est pas un nombre est remplacé par le montant. La base de données ajoute elle-même le montant : deux serveurs qui ajoutent en même temps ne perdent jamais de modification. `ttl` ne s'applique qu'à une valeur créée par l'appel. Le future se termine avec la nouvelle valeur telle que ce serveur la voit.
- `delete(ref)` : supprime une variable.
- `deleteName(scope, name)`, `deleteOwner(scope, owner)`, `deleteScope(scope)` : suppressions groupées, chacune renvoyant un `CompletableFuture<Void>`.

Les modifications sont visibles immédiatement sur ce serveur. Les variables joueur sont écrites en base par lots ; les variables serveur et globales sont écrites tout de suite. Les serveurs qui partagent une base de données sont prévenus des modifications (voir `messaging-type` dans [config.yml](../configurations/config-yml)).

## Threads

- Toutes les méthodes peuvent être appelées depuis n'importe quel thread. `getCached`, `getCachedAll`, `set`, `delete` et `names` ne bloquent pas.
- Les futures (`get`, `load`, `increment`, les suppressions groupées) se terminent sur un thread de stockage. Revenez sur le thread du joueur avec le scheduler avant de toucher aux objets Bukkit :

```java
variables.get(VariableRef.player(player.getUniqueId(), "coins")).thenAccept(optional ->
        zMenu.getScheduler().runAtEntity(player, task ->
                player.sendMessage("Coins: " + optional.map(Variable::text).orElse("0"))));
```

## Les variables dans les menus

Les menus écrivent les variables avec l'action `data` (et la section `datas` d'un bouton) et les lisent avec des placeholders. Voir [Données joueur](../configurations/player-data) pour la partie YAML.

```yaml
actions:
  - type: data
    action: ADD        # SET, REMOVE, ADD, SUBTRACT, TOGGLE
    key: coins
    value: 10
    seconds: 0         # expiry, 0 for never
    scope: player      # player (default), server, global
```

Chaque portée (`player`, `server`, `global`) a les mêmes placeholders : `%zmenu_<scope>_value_<key>%`, `%zmenu_<scope>_key_exist_<key>%`, `%zmenu_<scope>_expire_<key>%`, `%zmenu_<scope>_expire_format_<key>%` et `%zmenu_<scope>_is_expired_<key>%`. Ce que vous écrivez avec `VariableService` est lu par ces placeholders, et inversement.

### `ActionPlayerData`

Une entrée de données chargée depuis un menu est une `ActionPlayerData` (`api.action.data`). Un bouton donne ses entrées avec `Button#getData()`.

| Méthode | Description |
|---|---|
| `getKey()` | le nom de la variable |
| `getType()` | `ActionPlayerDataType` : `SET`, `REMOVE`, `ADD`, `SUBTRACT`, `TOGGLE` |
| `getValue()` | la valeur configurée |
| `getSeconds()` | l'expiration en secondes, en texte (peut contenir des placeholders), `"0"` pour jamais |
| `isMathExpression()` | si la valeur est une expression mathématique |
| `getScope()` | la `VariableScope`, `PLAYER` par défaut |
| `execute(Player, Placeholders)` | l'exécute pour un joueur ; la clé, la valeur et les secondes sont lues avec les placeholders |

```java
for (ActionPlayerData data : button.getData()) {
    data.execute(player, new Placeholders());
}
```

## Stockage

### `StorageManager`

`MenuPlugin#getStorageManager()` renvoie `StorageManager` (`api.storage`), pour les données que zMenu conserve en dehors des variables :

| Méthode | Description |
|---|---|
| `isEnable()` | si le stockage est actif |
| `flush()` | écrit immédiatement tous les enregistrements en attente, sur le thread appelant |
| `getVisitedWorlds(playerId)` | les mondes dans lesquels le joueur est déjà entré (lecture en base) |
| `markWorldVisited(playerId, world)` | enregistre la visite d'un monde |
| `loadPlayedAnimations(playerId)` | quand le joueur a vu pour la dernière fois chaque animation qui ne se joue qu'une fois (lecture en base) |
| `markAnimationPlayed(playerId, key, playedAt)` / `clearPlayedAnimations(playerId, key)` | enregistre ou oublie une animation ; une clé `null` les oublie toutes |

`getVisitedWorlds` et `loadPlayedAnimations` lisent la base de données : ne les appelez jamais sur le thread principal. Quand la lecture échoue, elles lèvent une `StorageReadException` au lieu de renvoyer un résultat vide : un résultat vide signifie donc toujours « rien pour l'instant ». Attrapez l'exception et ignorez ce que vous n'accorderiez qu'une fois :

```java
import fr.maxlego08.menu.api.storage.StorageManager;
import fr.maxlego08.menu.api.storage.StorageReadException;

StorageManager storage = zMenu.getStorageManager();
zMenu.getScheduler().runAsync(task -> {
    Set<String> worlds;
    try {
        worlds = storage.getVisitedWorlds(playerId);
    } catch (StorageReadException exception) {
        return;
    }
    if (!worlds.contains("world_nether")) {
        storage.markWorldVisited(playerId, "world_nether");
    }
});
```

### Un stockage personnalisé

zMenu fournit les stockages SQL (SQLite, MySQL, MariaDB, PostgreSQL), Redis, MongoDB et en mémoire. Un addon peut en ajouter un autre en implémentant `StorageProvider` (`api.storage.spi`) :

- `key()` : la clé du fournisseur. Les administrateurs le choisissent avec `storage-type` dans `config.yml` (par exemple `myaddon:files`).
- `capabilities()` : un ensemble de `StorageCapability` : `PERSISTENT` (survit à un redémarrage), `SHARED` (plusieurs serveurs à la fois), `ATOMIC_INCREMENT` (`VariableStore#incrementAndGet` est atomique entre serveurs), `EXPORT` (le contenu peut être listé, pour `/zm storage migrate`).
- `open(StorageContext)` et `close()` : connexion et libération, chacune renvoyant un `CompletableFuture<Void>`. Le `StorageContext` donne le plugin zMenu, son `config.yml`, le dossier de données, un logger et le `serverId`.
- Les stores : `variables()` (`VariableStore`), `savedInventories()`, `worldVisits()`, `animations()`, `inventoryLogs()` (facultatif), ainsi que `broker()` et `sessions()` pour les stockages partagés (vides par défaut).

Chaque méthode d'un store rend la main immédiatement et travaille en arrière-plan ; les écritures sont appliquées dans l'ordre des appels. Enregistrez le fournisseur dans `Registries.STORAGE_PROVIDER` depuis `onLoad`, car zMenu ouvre son stockage pendant son activation :

```java
@Override
public void onLoad() {
    MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
    zMenu.registerAddon(this, context ->
            context.registry(Registries.STORAGE_PROVIDER).register(new FileStorageProvider(this)));
}
```

`VariableStore#apply(List<VariableMutation>)` reçoit les modifications de variables dans l'ordre. Une `VariableMutation` est l'un de trois records : `VariableMutation.Set` (une `Variable` complète), `VariableMutation.Increment` (`ref`, `delta`, `expiresAtIfCreated` ; le store fait l'addition dans la base elle-même) et `VariableMutation.Delete`.

Quand `apply` échoue, zMenu réécrit le lot plus tard. Un store qui écrit le lot dans une seule transaction échoue simplement. Un store qui écrit les modifications une par une (comme Mongo ou Redis) échoue avec une `UnappliedMutationsException` listant les modifications non écrites (celle qui a échoué en premier), afin qu'un incrément déjà écrit ne soit jamais compté deux fois :

```java
import fr.maxlego08.menu.api.storage.spi.UnappliedMutationsException;
import fr.maxlego08.menu.api.storage.spi.VariableMutation;

@Override
public CompletableFuture<Void> apply(List<VariableMutation> mutations) {
    return CompletableFuture.runAsync(() -> {
        for (int index = 0; index < mutations.size(); index++) {
            try {
                this.write(mutations.get(index));
            } catch (Exception exception) {
                throw new UnappliedMutationsException(mutations.subList(index, mutations.size()), exception);
            }
        }
    }, this.executor);
}
```

La Javadoc de chaque interface de store décrit son contrat : [Javadoc de l'API zMenu](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).
