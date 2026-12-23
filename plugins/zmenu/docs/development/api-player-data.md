---
title: Variables (player and global data)
description: Read and write zMenu's player, server and global variables with VariableService, and plug in a storage backend
---

# Variables (player and global data)

zMenu keeps key-value **variables** for menus: coins, toggles, cooldowns, event flags. Menus write them with the `data` action and read them with `%zmenu_player_value_<key>%`. Addons use the same variables through `VariableService`.

<CalloutContainer type="info">

<CalloutTitle>Changed in 1.2.0.0</CalloutTitle>

<CalloutDescription>
`DataManager`, `PlayerData`, `Data` and `MenuPlugin#getDataManager()` are removed. Use `VariableService`, described on this page. See [Migration](./api-migration).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="warning">

<CalloutTitle>Experimental</CalloutTitle>

<CalloutDescription>
`VariableService`, `VariableRef`, `VariableScope`, `Variable` and the storage SPI (`api.storage.spi`) are marked `@ApiStatus.Experimental`: they may still change in a minor version.
</CalloutDescription>

</CalloutContainer>

## Getting the service

```java
import fr.maxlego08.menu.api.MenuPlugin;
import fr.maxlego08.menu.api.variable.VariableService;

MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
VariableService variables = zMenu.getVariableService();
```

## Scopes and references

A variable is identified by a `VariableRef`: a `VariableScope`, an owner and a name.

| Scope | Owner | One value per | Placeholder |
|---|---|---|---|
| `PLAYER` | the player's UUID | player | `%zmenu_player_value_<key>%` |
| `SERVER` | the `server-id` of `config.yml` | server | `%zmenu_server_value_<key>%` |
| `GLOBAL` | `VariableRef.GLOBAL_OWNER` (`*`) | every server using the same database | `%zmenu_global_value_<key>%` |

Build references with the factories:

```java
import fr.maxlego08.menu.api.variable.VariableRef;
import fr.maxlego08.menu.api.variable.VariableScope;

VariableRef coins = VariableRef.player(player.getUniqueId(), "coins");
VariableRef dailyReset = VariableRef.server(variables.serverId(), "daily_reset");
VariableRef eventStarted = VariableRef.global("event_started");

VariableRef same = variables.ref(VariableScope.PLAYER, player.getUniqueId(), "coins");
```

`variables.ref(scope, playerId, name)` and `variables.ownerOf(scope, playerId)` pick the owner for you. `playerId` is only needed for `PLAYER`; without it they throw `IllegalArgumentException`. `VariableScope.parse("global")` reads a scope from text, and `scope.id()` gives it back in lower case.

## Reading

### From memory

Server and global variables are always in memory, and so are the variables of online players. `getCached` reads memory only and never touches the database:

```java
import fr.maxlego08.menu.api.variable.Variable;

Optional<Variable> coins = variables.getCached(VariableRef.player(player.getUniqueId(), "coins"));
BigDecimal amount = coins.flatMap(Variable::asNumber).orElse(BigDecimal.ZERO);
```

An expired variable is never returned. `getCachedAll(scope, owner)` gives every variable of an owner that is in memory.

### Offline players

The variables of an offline player are not in memory. Read them with the asynchronous methods, which load the owner first and keep it in memory for a few minutes:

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

`names(scope)` lists every name used in a scope, by any owner.

### The `Variable` record

A `Variable` is an immutable value: a write produces a new one.

| Member | Description |
|---|---|
| `ref()` | the `VariableRef` |
| `text()` | the value as text; a number in its plain form (`15`, `2.5`) |
| `number()` / `asNumber()` | the value as a `BigDecimal`, or `null` / empty when it is not a number |
| `expiresAt()` | expiry time in epoch milliseconds, `0` for never |
| `isExpired()` | whether the expiry time has passed |

`Variable.parseNumber(text)` reads a number the way zMenu does (a comma is a decimal point; more than `Variable.MAX_NUMBER_DIGITS` digits is text), and `Variable.format(number)` writes one.

## Writing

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

- `set(ref, value, Duration ttl)`: replaces the value. `ttl` is how long it lasts, `null` for ever. A text that reads as a number is kept as a number.
- `set(ref, value, long expiresAt)`: the same with an absolute expiry time in epoch milliseconds, `0` for never.
- `increment(ref, delta, ttl)`: adds to a number (negative to subtract). A missing value counts as 0; a text that is not a number is replaced by the amount. The database adds the amount itself, so two servers adding at the same time never lose a change. `ttl` only applies to a value the call creates. The future completes with the new value as this server sees it.
- `delete(ref)`: deletes one variable.
- `deleteName(scope, name)`, `deleteOwner(scope, owner)`, `deleteScope(scope)`: bulk deletes, each returning a `CompletableFuture<Void>`.

Changes are visible at once on this server. Player variables are written to the database in batches; server and global variables are written at once. Servers sharing a database are told about the changes (see `messaging-type` in [config.yml](../configurations/config-yml)).

## Threading

- Every method can be called from any thread. `getCached`, `getCachedAll`, `set`, `delete` and `names` do not block.
- The futures (`get`, `load`, `increment`, the bulk deletes) complete on a storage thread. Go back to the player's thread with the scheduler before touching Bukkit objects:

```java
variables.get(VariableRef.player(player.getUniqueId(), "coins")).thenAccept(optional ->
        zMenu.getScheduler().runAtEntity(player, task ->
                player.sendMessage("Coins: " + optional.map(Variable::text).orElse("0"))));
```

## Variables in menus

Menus write variables with the `data` action (and the `datas` section of a button) and read them with placeholders. See [Player data](../configurations/player-data) for the YAML side.

```yaml
actions:
  - type: data
    action: ADD        # SET, REMOVE, ADD, SUBTRACT, TOGGLE
    key: coins
    value: 10
    seconds: 0         # expiry, 0 for never
    scope: player      # player (default), server, global
```

Each scope (`player`, `server`, `global`) has the same placeholders: `%zmenu_<scope>_value_<key>%`, `%zmenu_<scope>_key_exist_<key>%`, `%zmenu_<scope>_expire_<key>%`, `%zmenu_<scope>_expire_format_<key>%` and `%zmenu_<scope>_is_expired_<key>%`. What you write with `VariableService` is read by these placeholders, and the reverse.

### `ActionPlayerData`

A data entry loaded from a menu is an `ActionPlayerData` (`api.action.data`). A button gives its entries with `Button#getData()`.

| Method | Description |
|---|---|
| `getKey()` | the variable name |
| `getType()` | `ActionPlayerDataType`: `SET`, `REMOVE`, `ADD`, `SUBTRACT`, `TOGGLE` |
| `getValue()` | the configured value |
| `getSeconds()` | expiry in seconds, as text (may hold placeholders), `"0"` for never |
| `isMathExpression()` | whether the value is a math expression |
| `getScope()` | the `VariableScope`, `PLAYER` by default |
| `execute(Player, Placeholders)` | runs it for a player; the key, value and seconds are read with the placeholders |

```java
for (ActionPlayerData data : button.getData()) {
    data.execute(player, new Placeholders());
}
```

## Storage

### `StorageManager`

`MenuPlugin#getStorageManager()` returns `StorageManager` (`api.storage`), for the data zMenu keeps besides variables:

| Method | Description |
|---|---|
| `isEnable()` | whether storage is on |
| `flush()` | writes every buffered record now, on the calling thread |
| `getVisitedWorlds(playerId)` | worlds a player already entered (database read) |
| `markWorldVisited(playerId, world)` | records a world visit |
| `loadPlayedAnimations(playerId)` | when the player last saw each animation that plays once (database read) |
| `markAnimationPlayed(playerId, key, playedAt)` / `clearPlayedAnimations(playerId, key)` | records or forgets an animation; a `null` key forgets all of them |

`getVisitedWorlds` and `loadPlayedAnimations` read the database: never call them on the main thread. When the read fails they throw `StorageReadException` instead of returning an empty result, so an empty result always means "nothing yet". Catch it and skip anything you would grant only once:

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

### A custom storage backend

zMenu ships SQL (SQLite, MySQL, MariaDB, PostgreSQL), Redis, MongoDB and in-memory storage. An addon can add another backend by implementing `StorageProvider` (`api.storage.spi`):

- `key()`: the provider's key. Server owners select it with `storage-type` in `config.yml` (for example `myaddon:files`).
- `capabilities()`: a set of `StorageCapability`: `PERSISTENT` (survives a restart), `SHARED` (several servers at once), `ATOMIC_INCREMENT` (`VariableStore#incrementAndGet` is atomic across servers), `EXPORT` (the content can be listed, for `/zm storage migrate`).
- `open(StorageContext)` and `close()`: connect and release, each returning a `CompletableFuture<Void>`. The `StorageContext` gives zMenu's plugin, its `config.yml`, the data folder, a logger and the `serverId`.
- The stores: `variables()` (`VariableStore`), `savedInventories()`, `worldVisits()`, `animations()`, `inventoryLogs()` (optional), plus `broker()` and `sessions()` for shared stores (empty by default).

Every store method returns at once and works in the background; writes are applied in call order. Register the provider in `Registries.STORAGE_PROVIDER` from `onLoad`, because zMenu opens its storage while it enables:

```java
@Override
public void onLoad() {
    MenuPlugin zMenu = (MenuPlugin) getServer().getPluginManager().getPlugin("zMenu");
    zMenu.registerAddon(this, context ->
            context.registry(Registries.STORAGE_PROVIDER).register(new FileStorageProvider(this)));
}
```

`VariableStore#apply(List<VariableMutation>)` receives the variable changes in order. A `VariableMutation` is one of three records: `VariableMutation.Set` (a whole `Variable`), `VariableMutation.Increment` (`ref`, `delta`, `expiresAtIfCreated`; the store adds in the database itself) and `VariableMutation.Delete`.

When `apply` fails, zMenu writes the batch again later. A store that writes the batch in one transaction just fails. A store that writes changes one by one (as Mongo or Redis do) fails with `UnappliedMutationsException`, listing the changes it did not write (the failed one first), so an increment already written is never counted twice:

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

The Javadoc of each store interface describes its contract: [zMenu API Javadoc](https://repo.groupez.dev/javadoc/releases/fr/maxlego08/menu/zmenu-api/1.2.0.0).
