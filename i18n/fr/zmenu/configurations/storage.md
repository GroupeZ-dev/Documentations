---
title: Stockage et multi-serveurs
description: Choisir où zMenu conserve ses données, les partager entre plusieurs serveurs et migrer d'un stockage à un autre
---

# Stockage et multi-serveurs

zMenu conserve certaines données dans un stockage :

- les variables joueur, serveur et globales (l'action `data` et le bouton `datas`, voir [Données joueur](./player-data)) ;
- les mondes visités (items de première connexion) et les animations jouées (animations jouées une seule fois) ;
- les inventaires ouverts par les joueurs, quand `enable-player-open-inventory-logs` vaut `true`.

Le stockage se choisit dans [`config.yml`](./config-yml#3-stockage), sections 3 (Stockage) et 4 (Multi-serveurs). Les options de stockage sont lues au démarrage : redémarrez le serveur après les avoir modifiées.

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Stockages PostgreSQL, MongoDB et Redis, serveurs partageant une base qui se tiennent à jour mutuellement, `/zm storage migrate`, `database-configuration.properties` et `migration-database-configuration`.
</CalloutDescription>

</CalloutContainer>

## storage-type

```yaml
storage-type: SQLITE
```

| Valeur | Stockage |
|---|---|
| `SQLITE` | Par défaut. Un fichier dans le dossier de zMenu. Pour le premier démarrage et les tests : toutes les fonctionnalités ne marchent pas encore avec SQLite |
| `MYSQL` | MySQL. Recommandé |
| `MARIADB` | MariaDB. Recommandé |
| `POSTGRESQL` | PostgreSQL, avec `database-configuration` (port `5432`). zMenu télécharge le driver au prochain démarrage |
| `MONGODB` | MongoDB, avec la section `mongodb`. zMenu télécharge le driver au prochain démarrage |
| `REDIS` | Redis, avec la section `redis`. zMenu télécharge le client au prochain démarrage |
| `NONE` | Aucune base : les données restent en mémoire jusqu'à l'arrêt du serveur |

Un addon peut ajouter son propre stockage, désigné par sa clé.

<CalloutContainer type="warning">

<CalloutTitle>Si le stockage ne peut pas s'ouvrir</CalloutTitle>

<CalloutDescription>
Quand zMenu ne peut pas ouvrir son stockage (mauvais mot de passe, hôte injoignable, Redis sans écriture sur disque avec `require-aof: true`), il affiche `Unable to connect to database !` avec l'erreur et **se désactive**. Un `storage-type` inconnu le désactive aussi. Corrigez les paramètres et redémarrez.

Un joueur dont les données ou l'inventaire sauvegardé ne peuvent pas être lus est refusé à la connexion avec un message, au lieu de rejoindre avec des valeurs manquantes qu'un menu pourrait ensuite écraser.
</CalloutDescription>

</CalloutContainer>

## Bases SQL (MySQL, MariaDB, PostgreSQL)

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

| Clé | Défaut | Signification |
|---|---|---|
| `table-prefix` | `zmenu_` | Préfixe de chaque table. Les plugins qui partagent une base doivent avoir chacun le leur |
| `host` | `192.168.10.10` | Hôte de la base de données |
| `port` | `3306` | MySQL / MariaDB : 3306, PostgreSQL : 5432 |
| `user`, `password` | `homestead`, `secret` | Identifiants |
| `database` | `zmenu` | Nom de la base |
| `debug` | `false` | Mode debug SQL |
| `max-lifetime` | `1800` | Durée de vie maximale d'une connexion MySQL / MariaDB du pool, en secondes. Au moins 30. `0` garde les connexions jusqu'à la fermeture du pool |
| `properties` | `{}` | Propriétés du driver envoyées avec chaque connexion MySQL, MariaDB ou PostgreSQL |

### properties

```yaml
database-configuration:
  properties:
    allowPublicKeyRetrieval: "true"
```

| Propriété | Usage |
|---|---|
| `useSSL: "true"` | MySQL / MariaDB en TLS |
| `allowPublicKeyRetrieval: "true"` | MySQL 8 sans TLS (« Public Key Retrieval is not allowed ») |
| `sslmode: "disable"` | PostgreSQL sans TLS (`"require"` pour l'imposer) |

### database-configuration.yml

Un fichier `database-configuration.yml` dans le **dossier du serveur** (à côté de `server.properties`) peut contenir les paramètres de base de données pour tous les plugins du serveur. Ses valeurs utilisent les mêmes clés que la section `database-configuration` :

```yaml
host: 10.0.0.5
port: 3306
user: minecraft
password: 'change-me'
database: network
```

Une valeur définie dans ce fichier l'emporte sur `config.yml`. Une valeur définie nulle part prend la valeur par défaut de `config.yml`. Pour `properties`, les deux sont fusionnés clé par clé : une propriété du fichier partagé remplace celle du même nom dans `config.yml`.

## MongoDB

```yaml
storage-type: MONGODB
mongodb:
  uri: "mongodb://localhost:27017"
  database: "zmenu"
  collection-prefix: "zmenu_"
```

| Clé | Défaut | Signification |
|---|---|---|
| `uri` | `mongodb://localhost:27017` | `mongodb://[user:password@]host:port`, ou une chaîne de connexion `mongodb+srv://` |
| `database` | `zmenu` | Base de données |
| `collection-prefix` | `zmenu_` | Début du nom de chaque collection |

Les ajouts à une valeur sont faits par MongoDB lui-même : deux serveurs qui ajoutent en même temps n'en perdent jamais un.

## Redis

La section `redis` est utilisée par `storage-type: REDIS` et par `messaging-type: REDIS`.

```yaml
redis:
  uri: "redis://localhost:6379/0"
  cluster: false
  key-prefix: "zmenu"
  require-aof: false
```

| Clé | Défaut | Signification |
|---|---|---|
| `uri` | `redis://localhost:6379/0` | `redis://[user:password@]host:port/database`, ou `rediss://` pour TLS |
| `cluster` | `false` | `true` pour un Redis Cluster : `uri` désigne alors l'un de ses nœuds |
| `key-prefix` | `zmenu` | Début de chaque clé écrite par zMenu. Changez-le quand plusieurs réseaux partagent un même Redis |
| `require-aof` | `false` | Refuser de démarrer quand Redis n'écrit pas ses données sur le disque |

<CalloutContainer type="warning">

<CalloutTitle>Faites écrire Redis sur le disque</CalloutTitle>

<CalloutDescription>
Avec `storage-type: REDIS`, mettez `appendonly yes` dans `redis.conf`, sinon un redémarrage de Redis perd les données. zMenu vous prévient quand c'est désactivé, et refuse de démarrer avec `require-aof: true`.
</CalloutDescription>

</CalloutContainer>

## Sauvegarde

| Clé | Défaut | Signification |
|---|---|---|
| `batch-task` | `10` | Secondes entre deux sauvegardes groupées, au moins 1. Au lieu d'une requête par modification, les modifications sont écrites ensemble. `0` ou moins écrit chaque seconde, avec un avertissement |
| `flush-storage-on-quit` | `true` | Écrire les données d'un joueur dès sa déconnexion, sans attendre la sauvegarde groupée suivante. Un crash ne perd alors que ce qui est arrivé depuis la dernière déconnexion |
| `seconds-save-player-data`, `seconds-save-player-inventories` | `600` | Non utilisés |
| `enable-player-open-inventory-logs` | `true` | Enregistrer les inventaires ouverts par les joueurs |

Les données en attente sont toujours écrites à l'arrêt du serveur. Plusieurs joueurs qui partent en même temps sont regroupés en une seule écriture.

## Inventaires sauvegardés

Un menu avec `clear-inventory` vide l'inventaire du joueur pendant qu'il est ouvert. Depuis la 1.2.0.0, l'inventaire vidé est conservé dans les données du joueur lui-même (sauvegardées par le serveur avec son inventaire), et non dans la base de zMenu. Un crash ne peut jamais garder l'un sans l'autre, cela fonctionne avec tous les `storage-type` (`NONE` compris), et les items restent sur le serveur où ils ont été pris.

Les items qui ne rentrent pas à la fermeture du menu ne sont jamais jetés : ils sont rendus dès qu'il y a de la place. Les inventaires sauvegardés en base par zMenu 1.1 sont rendus à la connexion du joueur, puis supprimés.

Pour inspecter ou rendre ce que zMenu garde pour un joueur, utilisez `/zm inventory inspect <player>`, `/zm inventory restore <player> <aside|quarantine|pending>` et `/zm inventory claim` (voir [Commandes et permissions](./commands-permissions)).

## Serveurs partageant une base

Plusieurs serveurs peuvent utiliser le même stockage MySQL, MariaDB, PostgreSQL, MongoDB ou Redis. Donnez à chaque serveur son propre `server-id` :

```yaml
server-id: "survival-1"
```

S'il est vide, zMenu génère un nom une fois et le conserve dans `plugins/zMenu/server-id.txt`. zMenu signale un autre serveur en marche avec le même `server-id`.

### Ce qui est partagé

| Données | Partagées |
|---|---|
| Variables joueur (`scope: player`) | Oui : une modification sur un serveur atteint les autres |
| Variables globales (`scope: global`) | Oui : une seule valeur pour tous les serveurs |
| Variables serveur (`scope: server`) | Non : une valeur par serveur, désigné par `server-id` |
| Inventaires sauvegardés (`clear-inventory`) | Non : conservés dans les données joueur de chaque serveur |

### messaging-type

Comment les serveurs se préviennent qu'une valeur a changé, pour la relire :

```yaml
messaging-type: NONE
messaging-poll-interval: 2
```

| Valeur | Comment |
|---|---|
| `AUTO` | MySQL, MariaDB, PostgreSQL ou MongoDB : par une table (collection) de la base, lue toutes les `messaging-poll-interval` secondes. `storage-type: REDIS` : pub/sub Redis. SQLite n'est jamais partagé, donc rien n'est fait |
| `SQL` | Toujours par la table de la base SQL, même sur SQLite (plusieurs serveurs sur un même fichier SQLite) |
| `REDIS` | Pub/sub Redis (la section `redis`), même avec MySQL ou MariaDB comme stockage. Les modifications et les changements de serveur sont instantanés. Recommandé pour un réseau |
| `NONE` | Rien n'est envoyé : un serveur ne voit les modifications des autres que lorsqu'il les relit (connexion d'un joueur, redémarrage) |

`NONE` est la valeur par défaut, même quand la clé est absente : passez-la à `AUTO` ou `REDIS` sur un réseau. `messaging-poll-interval` accepte les décimales, minimum `0.25`.

### Joueurs qui changent de serveur

Quand un joueur passe sur un autre serveur, le nouveau serveur demande à l'ancien de sauvegarder les modifications du joueur et les lit une fois qu'il a répondu : rien de ce qui est fait juste avant le changement n'est perdu ni lu deux fois. Pendant environ 10 secondes après le changement, les modifications que l'ancien serveur fait encore pour ce joueur (actions différées, actions de fermeture) sont écrites immédiatement.

```yaml
session-handoff-timeout: 3000
```

Le nouveau serveur attend au plus `session-handoff-timeout` millisecondes un ancien serveur qui ne répond pas (crash, pas de base, ancien zMenu, `messaging-type: NONE`), puis lit quand même et affiche un avertissement. Avec la messagerie par la base, l'attente passe à `messaging-poll-interval` + 1,5 seconde. `0` lit immédiatement.

### Exemple : réseau avec MariaDB et Redis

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

## Migrer vers un autre stockage

`/zm storage migrate <type>` copie toutes les données de zMenu (variables joueur, serveur et globales, mondes visités, animations jouées) du stockage utilisé vers un autre : `SQLITE`, `MYSQL`, `MARIADB`, `POSTGRESQL`, `REDIS` ou `MONGODB`.

1. Si la destination nécessite un driver que zMenu n'a pas encore (`POSTGRESQL`, `MONGODB`, `REDIS`), définissez `migration-target` et redémarrez une fois, pour que zMenu le télécharge :

   ```yaml
   migration-target: "POSTGRESQL"
   ```

2. Sans aucun joueur connecté, lancez `/zm storage migrate <type>`, puis relancez-la dans les 30 secondes pour confirmer. La copie se fait en arrière-plan.
3. Changez `storage-type` (et ses paramètres de connexion) et redémarrez.

La destination est ouverte avec les paramètres de `config.yml`. Pour copier entre deux bases SQL, par exemple de MariaDB vers PostgreSQL, écrivez la connexion de la destination dans `migration-database-configuration`. Chaque valeur définie là remplace la même valeur de `database-configuration` (et de `database-configuration.yml`), pour la copie seulement :

```yaml
migration-database-configuration:
  host: 127.0.0.1
  port: 5432
  user: zmenu
  password: 'secret'
  database: zmenu
```

Après la copie, déplacez ces valeurs dans `database-configuration`, changez `storage-type` et redémarrez.

### Commandes de stockage

| Commande | Permission | Ce qu'elle fait |
|---|---|---|
| `/zm storage status` | `zmenu.storage.status` | Affiche le stockage utilisé, l'identifiant du serveur, comment les modifications atteignent les autres serveurs, et ce qui est en mémoire |
| `/zm storage migrate <type>` | `zmenu.storage.migrate` | Copie les données vers un autre stockage |
