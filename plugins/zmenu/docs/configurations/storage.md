---
title: Storage and multi-server
description: Choose where zMenu keeps its data, share it between several servers, and migrate from one storage to another
---

# Storage and multi-server

zMenu keeps some data in a storage:

- player, server and global variables (the `data` action and the button `datas`, see [Player data](./player-data));
- visited worlds (first join items) and played animations (animations played once);
- the inventories opened by players, when `enable-player-open-inventory-logs` is `true`.

The storage is chosen in [`config.yml`](./config-yml#3-storage), sections 3 (Storage) and 4 (Multi-server). Storage options are read at startup: restart the server after changing them.

<CalloutContainer type="info">

<CalloutTitle>New in 1.2.0.0</CalloutTitle>

<CalloutDescription>
PostgreSQL, MongoDB and Redis storages, servers sharing a database keeping each other up to date, `/zm storage migrate`, `database-configuration.properties` and `migration-database-configuration`.
</CalloutDescription>

</CalloutContainer>

## storage-type

```yaml
storage-type: SQLITE
```

| Value | Storage |
|---|---|
| `SQLITE` | Default. A file in the zMenu folder. For the first start and for tests: not every feature works with SQLite yet |
| `MYSQL` | MySQL. Recommended |
| `MARIADB` | MariaDB. Recommended |
| `POSTGRESQL` | PostgreSQL, with `database-configuration` (port `5432`). zMenu downloads the driver on the next start |
| `MONGODB` | MongoDB, with the `mongodb` section. zMenu downloads the driver on the next start |
| `REDIS` | Redis, with the `redis` section. zMenu downloads the client on the next start |
| `NONE` | No database: the data is kept in memory until the server stops |

An addon can add its own storage, named by its key.

<CalloutContainer type="warning">

<CalloutTitle>If the storage cannot open</CalloutTitle>

<CalloutDescription>
When zMenu cannot open its storage (wrong password, unreachable host, Redis without disk writes and `require-aof: true`), it logs `Unable to connect to database !` with the error and **disables itself**. An unknown `storage-type` disables it too. Fix the settings and restart.

A player whose data or saved inventory cannot be read is refused at login with a message, instead of joining with missing values that a menu could then overwrite.
</CalloutDescription>

</CalloutContainer>

## SQL databases (MySQL, MariaDB, PostgreSQL)

```yaml
database-configuration:
  table-prefix: "zmenu_"
  host: 192.168.10.10
  port: 3306
  user: homestead
  password: 'secret'
  database: zmenu
  debug: false
  max-lifetime: 1800
  properties: {}
```

| Key | Default | Meaning |
|---|---|---|
| `table-prefix` | `zmenu_` | Prefix of every table. Plugins sharing a database each need their own |
| `host` | `192.168.10.10` | Host of the database |
| `port` | `3306` | MySQL / MariaDB: 3306, PostgreSQL: 5432 |
| `user`, `password` | `homestead`, `secret` | Credentials |
| `database` | `zmenu` | Name of the database |
| `debug` | `false` | SQL debug mode |
| `max-lifetime` | `1800` | Maximum lifetime of a pooled MySQL / MariaDB connection, in seconds. At least 30. `0` keeps connections until the pool closes |
| `properties` | `{}` | Driver properties sent with every MySQL, MariaDB or PostgreSQL connection |

### properties

```yaml
database-configuration:
  properties:
    allowPublicKeyRetrieval: "true"
```

| Property | Use |
|---|---|
| `useSSL: "true"` | MySQL / MariaDB over TLS |
| `allowPublicKeyRetrieval: "true"` | MySQL 8 without TLS ("Public Key Retrieval is not allowed") |
| `sslmode: "disable"` | PostgreSQL without TLS (`"require"` to force it) |

### database-configuration.yml

A `database-configuration.yml` file in the **server folder** (next to `server.properties`) can hold the database settings for every plugin of the server. Its values use the same keys as the `database-configuration` section:

```yaml
host: 10.0.0.5
port: 3306
user: minecraft
password: 'change-me'
database: network
```

A value set in this file wins over `config.yml`. A value set in neither takes the default of `config.yml`. For `properties`, the two are merged key by key: a property of the shared file replaces the one of the same name in `config.yml`.

## MongoDB

```yaml
storage-type: MONGODB
mongodb:
  uri: "mongodb://localhost:27017"
  database: "zmenu"
  collection-prefix: "zmenu_"
```

| Key | Default | Meaning |
|---|---|---|
| `uri` | `mongodb://localhost:27017` | `mongodb://[user:password@]host:port`, or a `mongodb+srv://` connection string |
| `database` | `zmenu` | Database |
| `collection-prefix` | `zmenu_` | Start of every collection name |

Additions to a value are done by MongoDB itself, so two servers adding at the same time never lose one.

## Redis

The `redis` section is used by `storage-type: REDIS` and by `messaging-type: REDIS`.

```yaml
redis:
  uri: "redis://localhost:6379/0"
  cluster: false
  key-prefix: "zmenu"
  require-aof: false
```

| Key | Default | Meaning |
|---|---|---|
| `uri` | `redis://localhost:6379/0` | `redis://[user:password@]host:port/database`, or `rediss://` for TLS |
| `cluster` | `false` | `true` for a Redis Cluster: `uri` then names one of its nodes |
| `key-prefix` | `zmenu` | Start of every key zMenu writes. Change it when several networks share one Redis |
| `require-aof` | `false` | Refuse to start when Redis does not write its data to disk |

<CalloutContainer type="warning">

<CalloutTitle>Make Redis write to disk</CalloutTitle>

<CalloutDescription>
With `storage-type: REDIS`, set `appendonly yes` in `redis.conf`, or a restart of Redis loses the data. zMenu warns when it is off, and refuses to start with `require-aof: true`.
</CalloutDescription>

</CalloutContainer>

## Saving

| Key | Default | Meaning |
|---|---|---|
| `batch-task` | `10` | Seconds between two batch saves, at least 1. Instead of one query per change, the changes are written together. `0` or less writes every second, with a warning |
| `flush-storage-on-quit` | `true` | Write the data of a player as soon as they disconnect, instead of waiting for the next batch. A crash then only loses what arrived since the last disconnect |
| `seconds-save-player-data`, `seconds-save-player-inventories` | `600` | Not used |
| `enable-player-open-inventory-logs` | `true` | Save the inventories opened by the players |

Buffered data is always written when the server stops. Several players leaving at the same time are grouped into one write.

## Saved inventories

A menu with `clear-inventory` empties the player inventory while it is open. Since 1.2.0.0, the emptied inventory is kept in the player's own data (saved by the server with the inventory itself), not in the zMenu database. A crash can never keep one without the other, it works with every `storage-type` (`NONE` included), and the items stay on the server where they were taken.

Items that do not fit when the menu closes are never dropped: they are given back as soon as there is room. Inventories saved by zMenu 1.1 in the database are given back when the player joins, then deleted.

To inspect or give back what zMenu keeps for a player, use `/zm inventory inspect <player>`, `/zm inventory restore <player> <aside|quarantine|pending>` and `/zm inventory claim` (see [Commands and permissions](./commands-permissions)).

## Servers sharing a database

Several servers can use the same MySQL, MariaDB, PostgreSQL, MongoDB or Redis storage. Give each server its own `server-id`:

```yaml
server-id: "survival-1"
```

Empty, zMenu generates a name once and keeps it in `plugins/zMenu/server-id.txt`. zMenu reports another running server with the same `server-id`.

### What is shared

| Data | Shared |
|---|---|
| Player variables (`scope: player`) | Yes: a change on one server reaches the others |
| Global variables (`scope: global`) | Yes: one value for every server |
| Server variables (`scope: server`) | No: one value per server, named by `server-id` |
| Saved inventories (`clear-inventory`) | No: kept in the player data of each server |

### messaging-type

How servers tell each other that a value changed, so they read it again:

```yaml
messaging-type: NONE
messaging-poll-interval: 2
```

| Value | How |
|---|---|
| `AUTO` | MySQL, MariaDB, PostgreSQL or MongoDB: through a table (collection) of the database, read every `messaging-poll-interval` seconds. `storage-type: REDIS`: Redis pub/sub. SQLite is never shared, so it does nothing there |
| `SQL` | Always through the table of the SQL database, even on SQLite (several servers on one SQLite file) |
| `REDIS` | Redis pub/sub (the `redis` section), even with MySQL or MariaDB as storage. Changes and server switches are instant. Recommended for a network |
| `NONE` | Nothing is sent: a server only sees the changes of the others when it reads them again (a player joining, a restart) |

`NONE` is the default, also when the key is missing: set it to `AUTO` or `REDIS` on a network. `messaging-poll-interval` accepts decimals, minimum `0.25`.

### Players switching servers

When a player moves to another server, the new server asks the old one to save the player's changes and reads them once it answers, so nothing done just before the switch is lost or read twice. For about 10 seconds after the switch, the changes the old server still makes for that player (delayed actions, close actions) are written at once.

```yaml
session-handoff-timeout: 3000
```

The new server waits at most `session-handoff-timeout` milliseconds for an old server that does not answer (crashed, no database, older zMenu, `messaging-type: NONE`), then reads anyway and logs a warning. With messaging through the database, the wait is raised to `messaging-poll-interval` + 1.5 seconds. `0` reads at once.

### Example: network with MariaDB and Redis

```yaml
storage-type: MARIADB
database-configuration:
  host: 10.0.0.5
  port: 3306
  user: zmenu
  password: 'change-me'
  database: zmenu
server-id: "lobby"
messaging-type: REDIS
redis:
  uri: "redis://10.0.0.6:6379/0"
```

## Migrating to another storage

`/zm storage migrate <type>` copies every zMenu data (player, server and global variables, visited worlds, played animations) from the storage in use to another one: `SQLITE`, `MYSQL`, `MARIADB`, `POSTGRESQL`, `REDIS` or `MONGODB`.

1. If the target needs a driver zMenu does not have yet (`POSTGRESQL`, `MONGODB`, `REDIS`), set `migration-target` and restart once, so zMenu downloads it:

   ```yaml
   migration-target: "POSTGRESQL"
   ```

2. With no player online, run `/zm storage migrate <type>`, then run it again within 30 seconds to confirm. The copy runs in the background.
3. Change `storage-type` (and its connection settings) and restart.

The target is opened with the settings of `config.yml`. To copy between two SQL databases, for example MariaDB to PostgreSQL, write the connection of the target in `migration-database-configuration`. Each value set there replaces the same value of `database-configuration` (and `database-configuration.yml`) for the copy only:

```yaml
migration-database-configuration:
  host: 127.0.0.1
  port: 5432
  user: zmenu
  password: 'secret'
  database: zmenu
```

After the copy, move these values into `database-configuration`, change `storage-type` and restart.

### Storage commands

| Command | Permission | What it does |
|---|---|---|
| `/zm storage status` | `zmenu.storage.status` | Shows the storage in use, the server id, how changes reach the other servers, and what is in memory |
| `/zm storage migrate <type>` | `zmenu.storage.migrate` | Copies the data to another storage |
