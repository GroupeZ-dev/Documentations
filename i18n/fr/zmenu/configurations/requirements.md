---
title: Exigences
description: Guide complet du système d'exigences de zMenu - conditions pour les boutons et les inventaires
---

# Exigences

Les exigences (requirements) sont des conditions vérifiées avant d'afficher un bouton, avant d'exécuter un clic ou avant d'ouvrir un inventaire. Elles sont au cœur des menus dynamiques et conditionnels de zMenu.

## Comment fonctionnent les exigences

Un bloc d'exigences contient une liste `requirements` (permission, valeur d'un placeholder, item dans l'inventaire...). Chacune est vérifiée dans l'ordre :
- chaque exigence exécute ses propres actions `success` quand elle est remplie, ou ses propres actions `deny` quand elle ne l'est pas ;
- quand assez d'exigences sont remplies (toutes par défaut, voir [`minimum-requirement`](#minimum-requirement)), le bloc exécute ses actions `success` ; sinon il exécute ses actions `deny`.

```yaml
click-requirement:
  vip-requirement:
    clicks:
      - ALL
    requirements:
      - type: permission
        permission: "server.vip"
        deny:
          - type: message
            messages:
              - "<red>Il vous faut le grade VIP !"
    success:
      - type: message
        messages:
          - "<green>Bienvenue, VIP !"
```

---

## Où utiliser les exigences

### view-requirement (Boutons)

Détermine si un bouton est **visible**. Si les exigences ne sont pas remplies, le bouton est masqué (ou son [`else`](#le-système-else) est affiché).

```yaml
items:
  vip-only:
    slot: 0
    view-requirement:
      requirements:
        - type: permission
          permission: "server.vip"
    item:
      material: DIAMOND
      name: "<aqua><bold>Item VIP"
```

### click-requirement (Boutons)

Détermine si un bouton peut être **cliqué**. Le bouton reste visible, mais le clic est refusé si les conditions ne sont pas remplies. Il contient un ou plusieurs [groupes nommés](#exigences-de-clic-nommées).

```yaml
items:
  purchase:
    slot: 0
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: money
            amount: 100
            deny:
              - type: message
                messages:
                  - "<red>Il vous faut 100 $ pour acheter ceci !"
              - type: sound
                sound: ENTITY_VILLAGER_NO
        success:
          - type: withdraw
            amount: 100
          - type: message
            messages:
              - "<green>Achat réussi !"
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Acheter - 100 $"
```

### open-requirement (Inventaires)

Détermine si un **inventaire peut être ouvert**. Il s'écrit à la racine du fichier de l'inventaire. S'il n'est pas rempli, l'inventaire ne s'ouvre pas et les actions `deny` s'exécutent.

```yaml
# Dans votre fichier d'inventaire
name: "<gold>Menu VIP"
size: 54

open-requirement:
  requirements:
    - type: permission
      permission: "server.vip"
      deny:
        - type: message
          messages:
            - "<red>Il vous faut le grade VIP pour ouvrir ce menu !"
```

Les exigences servent aussi dans les [commandes personnalisées](./custom-commands) (`executes.requirements`) et dans les `requirements` de l'[action `broadcast`](./buttons/actions#broadcast).

---

## Types d'exigences

Le `type` ignore la casse, et `-`, `_` et les espaces sont équivalents (`item-rule` et `item_rule` sont le même type).

<CalloutContainer type="warning">

<CalloutTitle>Modifié en 1.2.0.0 : une exigence invalide refuse toujours</CalloutTitle>

<CalloutDescription>
Une exigence qui ne peut pas être chargée (un `type` inconnu, une valeur manquante ou incorrecte) **refuse** désormais **toujours**, avec une erreur dans la console qui nomme le fichier. Avant, elle était ignorée, ce qui laissait passer tous les joueurs quand c'était la seule. Vérifiez votre console après `/zm reload`.
</CalloutDescription>

</CalloutContainer>

Chaque exigence accepte ses propres listes d'actions `success` et `deny` (voir [Actions success et deny](#actions-success-et-deny)).

### permission

Vérifie que le joueur a une permission.

```yaml
requirements:
  - type: permission
    permission: "server.admin"
```

| Clé | Type | Description |
|-----|------|-------------|
| `permission` | Texte | Le nœud de permission (placeholders acceptés) |

<CalloutContainer type="info">

<CalloutDescription>
N'importe quelle permission de n'importe quel plugin de permissions fonctionne. C'est l'exigence la plus simple et la plus courante.
</CalloutDescription>

</CalloutContainer>

---

### placeholder

Compare la valeur d'un placeholder avec une autre valeur. C'est l'exigence la plus polyvalente.

```yaml
requirements:
  - type: placeholder
    placeholder: "%player_level%"
    action: SUPERIOR_OR_EQUAL
    value: 10
```

| Clé | Type | Description |
|-----|------|-------------|
| `placeholder` | Texte | Le placeholder à lire. Alias : `placeHolder` |
| `action` | Texte | La comparaison (tableau ci-dessous, casse ignorée). Obligatoire |
| `value` | Nombre/Texte | La valeur à comparer (placeholders acceptés) |
| `target` | Texte | Lit le placeholder pour ce joueur (un nom, placeholders acceptés) au lieu du joueur qui a cliqué |
| `math` | Booléen | Lit les valeurs comme des expressions mathématiques (défaut `false`) |

#### Comparaisons

Chaque comparaison peut s'écrire avec son nom ou son symbole.

**Nombres :**

| `action` | Symbole | Remplie quand le placeholder est... |
|----------|---------|-------------------------------------|
| `EQUAL_TO` | `==` | égal à `value` |
| `SUPERIOR` | `>` | supérieur à `value` |
| `SUPERIOR_OR_EQUAL` | `>=` | supérieur ou égal à `value` |
| `LOWER` | `<` | inférieur à `value` |
| `LOWER_OR_EQUAL` | `<=` | inférieur ou égal à `value` |

**Texte :**

| `action` | Symbole | Remplie quand le placeholder... |
|----------|---------|---------------------------------|
| `EQUALS_STRING` | `s=` | vaut exactement `value` |
| `DIFFERENT_STRING` | `s!=` | ne vaut pas `value` |
| `EQUALSIGNORECASE_STRING` | `s==` | vaut `value`, sans tenir compte de la casse |
| `CONTAINS_STRING` | `sc` | contient `value` |

**Booléen :**

| `action` | Symbole | Remplie quand le placeholder... |
|----------|---------|---------------------------------|
| `BOOLEAN` | `b=` | a la même valeur booléenne que `value` |

<CalloutContainer type="warning">

<CalloutDescription>
Il n'existe pas de comparaison `DIFFERENT` (ou `!=`) pour les nombres. Pour vérifier qu'une valeur est différente, utilisez `DIFFERENT_STRING` (`s!=`). Une `action` inconnue rend l'exigence invalide : elle refuse alors toujours.
</CalloutDescription>

</CalloutContainer>

```yaml
requirements:
  - type: placeholder
    placeholder: "%player_world%"
    action: s=
    value: "world_nether"
```

#### Expressions mathématiques

Avec `math: true`, les valeurs sont évaluées comme des expressions mathématiques avant d'être comparées :

```yaml
requirements:
  - type: placeholder
    math: true
    placeholder: "%zmenu_player_value_cookie%"
    value: "%price%+(%price%*%zmenu_player_value_upgrades%*1.15)"
    action: SUPERIOR_OR_EQUAL
```

Pratique pour des prix dynamiques, des coûts progressifs ou des conditions complexes.

---

### data

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Lit une valeur écrite par l'[action `data`](./player-data), sans placeholder.
</CalloutDescription>

</CalloutContainer>

```yaml
requirements:
  - type: data
    key: "notifications"
    value: true
```

| Clé | Type | Description |
|-----|------|-------------|
| `key` | Texte | La clé de la valeur (placeholders acceptés). Obligatoire |
| `value` | Tout | La valeur à comparer (placeholders acceptés). Sans elle, la donnée doit seulement exister |
| `action` | Texte | Une des [comparaisons](#comparaisons), `EQUALS_STRING` par défaut |
| `scope` | Texte | `player` (défaut), `server` ou `global` |
| `target` | Texte | Lit la donnée de ce joueur (un nom ou un UUID, placeholders acceptés) au lieu du joueur qui a cliqué |
| `negate` | Booléen | Accepte quand la vérification échoue (défaut `false`) |

Une valeur expirée est une valeur absente. Une valeur absente est comparée comme sa valeur par défaut de `default_values.yml`, et ne correspond pas quand elle n'en a pas.

```yaml
requirements:
  - type: data          # au moins 10 points
    key: "points"
    action: ">="
    value: 10
  - type: data          # jamais récupérée, ou expirée
    key: "daily_reward"
    negate: true
```

Les données d'un `target` hors ligne sont lues en arrière-plan : l'exigence refuse tant qu'elles ne sont pas là, même avec `negate`.

---

### money

Vérifie que le joueur a assez d'argent. Utilise [CurrenciesAPI](https://github.com/Traqueur-dev/CurrenciesAPI), qui prend en charge Vault, PlayerPoints, BeastTokens, ElementalTokens, ElementalGems, Level, Experience, zEssentials, EcoBits, CoinsEngine, VotingPlugin et d'autres.

```yaml
requirements:
  - type: money
    amount: 1000
```

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `amount` | Nombre | - | Le solde minimum (placeholders acceptés) |
| `currency` | Texte | `VAULT` | Le plugin d'économie (`VAULT`, `PLAYERPOINTS`, `COINSENGINE`...) |
| `economy` | Texte | - | Le nom de la monnaie, pour les plugins qui en ont plusieurs (zEssentials, CoinsEngine, EcoBits...) |

```yaml
requirements:
  - type: money
    amount: 500
    currency: COINSENGINE
    economy: "gems"
```

<CalloutContainer type="warning">

<CalloutDescription>
Cette exigence vérifie seulement le solde. Pour retirer l'argent, utilisez l'[action `withdraw`](./buttons/actions#withdraw) dans le bloc `success`.
</CalloutDescription>

</CalloutContainer>

---

### item

Vérifie que le joueur a un item dans son inventaire.

```yaml
requirements:
  - type: item
    amount: 5
    verification: SIMILAR
    item:
      material: DIAMOND
```

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `item` | Item | - | L'item recherché. Ses clés peuvent aussi être écrites directement dans l'exigence |
| `amount` | Nombre | `1` | Nombre d'items nécessaires : un nombre ou un placeholder. En dessous de 1, un item est nécessaire |
| `verification` | Texte | `SIMILAR` | Comparaison des items : `SIMILAR`, `MATERIAL` ou `MODELID` (casse ignorée) |

| `verification` | Correspond à |
|----------------|--------------|
| `SIMILAR` | Le même item (matériau, nom, lore, meta), quelle que soit la quantité |
| `MATERIAL` | Le même matériau uniquement |
| `MODELID` | Le même custom model data que le `model-id` de l'item |

```yaml
requirements:
  - type: item
    amount: "%zmenu_player_value_price%"
    item:
      material: DIAMOND_SWORD
      name: "<gold>Lame légendaire"
```

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Sans `amount`, ou avec un placeholder comme `amount`, l'exigence `item` laissait passer tous les joueurs. Désormais `amount` vaut `1` par défaut, peut être un placeholder (comme pour l'[action `take_item`](./buttons/actions#take_item)), et au moins un item est toujours nécessaire. `verification` ignore la casse.
</CalloutDescription>

</CalloutContainer>

---

### check-inventory

Vérifie l'item d'un slot du menu (ou de l'inventaire du joueur). Contrairement à `item`, qui parcourt tout l'inventaire, elle cible un seul slot. Elle sert surtout avec le bouton `item_drag` pour vérifier ce qu'un joueur a déposé dans un slot.

```yaml
requirements:
  - type: check-inventory
    slot: 13
    item:
      material: DIAMOND
    verification: full
    require-player-item: false
    is-player-inventory: false
    success:
      - type: message
        messages:
          - "<green>Bon item !"
    deny:
      - type: message
        messages:
          - "<red>Mauvais item !"
```

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `slot` | Nombre | - | Le slot à vérifier (obligatoire) |
| `item` | Item | - | L'item à comparer |
| `verification` | Texte | `full` | Comparaison des items : `full`, `material`, `modelId`, `name`, `lore`, `itemModel` |
| `require-player-item` | Booléen | `false` | Le slot doit contenir un item du joueur, pas un item de menu |
| `is-player-inventory` | Booléen | `false` | Vérifie un slot de l'inventaire du joueur au lieu du menu |
| `in-spigot-inventory` | Booléen | `false` | Lit l'item réellement présent dans le slot au lieu du bouton zMenu placé là. Avec `is-player-inventory: true`, fonctionne aussi sans menu ouvert |

---

### item-rule

Vérifie l'item qu'un joueur tient ou porte avec une [règle d'item](./item-rules).

```yaml
requirements:
  - type: item-rule
    item-source: HAND
    amount: 1
    rule:
      type: material
      materials:
        - DIAMOND
        - EMERALD
    deny:
      - type: message
        messages:
          - "<red>Tenez un diamant ou une émeraude !"
```

| Clé | Type | Défaut | Description |
|-----|------|--------|-------------|
| `rule` | Objet | - | La règle à vérifier (voir [Règles d'items](./item-rules)). Obligatoire |
| `item-source` | Texte | `HAND` | Où lire l'item : `HAND`, `OFF_HAND`, `HELMET`, `CHESTPLATE`, `LEGGINGS`, `BOOTS`, `INVENTORY` |
| `amount` | Nombre | `1` | Nombre d'items correspondants nécessaires |

---

### luckperm

Vérifie que le joueur est dans un groupe LuckPerms. Nécessite [LuckPerms](https://luckperms.net/).

```yaml
requirements:
  - type: luckperm
    group: vip
```

| Clé | Type | Description |
|-----|------|-------------|
| `group` | Texte | Le nom du groupe LuckPerms |

---

### job

Vérifie que le joueur exerce un métier. Nécessite [Jobs Reborn](https://www.spigotmc.org/resources/jobs-reborn.4216/).

```yaml
requirements:
  - type: job
    job: Miner
```

| Clé | Type | Description |
|-----|------|-------------|
| `job` | Texte | Le nom du métier (placeholders acceptés) |

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Quand le métier n'existe pas, l'exigence refuse désormais, avec une erreur dans la console. Avant, elle laissait passer tous les joueurs.
</CalloutDescription>

</CalloutContainer>

---

### regex

Vérifie qu'une valeur correspond à une expression régulière. Souvent utilisée pour vérifier ce qu'un joueur a tapé.

```yaml
requirements:
  - type: regex
    input: "%input%"
    regex: "^[1-9][0-9]?$|^64$"
```

| Clé | Type | Description |
|-----|------|-------------|
| `input` | Texte | La valeur à vérifier |
| `regex` | Texte | L'expression régulière |

**Exemple : accepter un nombre entre 1 et 64 :**

```yaml
items:
  set-amount:
    type: INPUT
    slot: 13
    inputType: NUMBER
    conditions:
      min: 1
      max: 64
    item:
      material: HOPPER
      name: "<gold><bold>Définir la quantité"
    click-requirement:
      check:
        clicks:
          - ALL
        requirements:
          - type: regex
            input: "%input%"
            regex: "^[1-9][0-9]?$|^64$"
            deny:
              - type: message
                messages:
                  - "<red>Entrez un nombre entre 1 et 64"
        success:
          - type: data
            key: "amount"
            value: "%input%"
          - type: refresh
```

---

### playername

Vérifie le nom du joueur.

```yaml
requirements:
  - type: playername
    player-name: "Notch"
```

| Clé | Type | Description |
|-----|------|-------------|
| `player-name` | Texte | Le nom à vérifier (placeholders acceptés). Alias : `playerName`, `playername` |

---

### cuboid

Vérifie que le joueur se trouve dans une zone.

```yaml
requirements:
  - type: cuboid
    cuboids:
      - "world,0,60,0,100,120,100"
```

Le format est `world,x1,y1,z1,x2,y2,z2` : le nom du monde, puis les deux coins opposés.

| Clé | Type | Description |
|-----|------|-------------|
| `cuboids` | Liste de textes | Les zones, au format `world,x1,y1,z1,x2,y2,z2` |

L'exigence est remplie quand le joueur est dans **l'une** des zones :

```yaml
requirements:
  - type: cuboid
    cuboids:
      - "world,0,60,0,100,120,100"
      - "world,-50,40,-50,50,100,50"
      - "world_nether,10,30,10,50,80,50"
```

---

### and

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ uniquement</CalloutTitle>

<CalloutDescription>
Cette exigence n'est disponible qu'avec [zMenu+](../zmenu-plus).
</CalloutDescription>

</CalloutContainer>

Regroupe des exigences qui doivent **toutes** être remplies. Elle peut être imbriquée avec `or` pour une logique complexe.

```yaml
requirements:
  - type: and
    requirements:
      - type: permission
        permission: "server.vip"
      - type: placeholder
        placeholder: "%player_level%"
        action: SUPERIOR_OR_EQUAL
        value: 10
```

| Clé | Type | Description |
|-----|------|-------------|
| `requirements` | Liste | Les exigences qui doivent toutes être remplies |

---

### or

<CalloutContainer type="warning">

<CalloutTitle>zMenu+ uniquement</CalloutTitle>

<CalloutDescription>
Cette exigence n'est disponible qu'avec [zMenu+](../zmenu-plus).
</CalloutDescription>

</CalloutContainer>

Regroupe des exigences dont seul un nombre **minimum** doit être rempli.

```yaml
requirements:
  - type: or
    minimum: 1
    random: false
    requirements:
      - type: permission
        permission: "server.vip"
      - type: permission
        permission: "server.premium"
```

| Clé | Type | Description |
|-----|------|-------------|
| `minimum` | Nombre | Combien d'exigences doivent être remplies |
| `random` | Booléen | Vérifie les exigences dans un ordre aléatoire |
| `requirements` | Liste | Les exigences |

---

### Combiner and + or

Le joueur doit avoir `zmenu.test` **et** `zmenu.test2`, plus `zmenu.test3` **ou** `zmenu.test4` :

```yaml
name: "<dark_gray>Test And/Or"
size: 54
items:
  test:
    slot: 22
    view-requirement:
      requirements:
        - type: and
          requirements:
            - type: permission
              permission: zmenu.test
            - type: permission
              permission: zmenu.test2
        - type: or
          minimum: 1
          requirements:
            - type: permission
              permission: zmenu.test3
            - type: permission
              permission: zmenu.test4
    item:
      material: PAPER
      name: "<green>Test And/Or"
    else:
      item:
        material: PAPER
        name: "<red>Test And/Or"
```

---

## Actions success et deny

Une exigence seule comme le bloc entier peuvent avoir des actions `success` et `deny`. Toutes les [actions](./buttons/actions) sont utilisables.

| Où | `success` s'exécute quand... | `deny` s'exécute quand... |
|----|------------------------------|---------------------------|
| Dans une exigence | cette exigence est remplie | cette exigence n'est pas remplie |
| Sur le bloc (à côté de `requirements`) | assez d'exigences sont remplies | pas assez d'exigences sont remplies |

```yaml
click-requirement:
  purchase:
    clicks:
      - ALL
    requirements:
      - type: money
        amount: 500
        deny:
          - type: message
            messages:
              - "<red>Il vous faut 500 $ !"
          - type: sound
            sound: ENTITY_VILLAGER_NO
    success:
      - type: withdraw
        amount: 500
      - type: console-command
        commands:
          - "give %player% diamond_sword 1"
      - type: message
        messages:
          - "<green>Achat réussi !"
```

Quand toutes les exigences sont nécessaires (par défaut), zMenu s'arrête à la première qui échoue : seul son `deny` s'exécute.

---

## Exigences multiples

Par défaut, **toutes** les exigences doivent être remplies. Si l'une échoue, ses actions `deny` s'exécutent.

```yaml
click-requirement:
  default:
    clicks:
      - ALL
    requirements:
      - type: permission
        permission: "server.vip"
        deny:
          - type: message
            messages:
              - "<red>Il vous faut le grade VIP !"
      - type: money
        amount: 1000
        deny:
          - type: message
            messages:
              - "<red>Il vous faut 1000 $ !"
      - type: item
        amount: 5
        item:
          material: DIAMOND
        deny:
          - type: message
            messages:
              - "<red>Il vous faut 5 diamants !"
    success:
      - type: message
        messages:
          - "<green>Toutes les conditions sont remplies !"
```

### minimum-requirement

`minimum-requirement` fixe le nombre d'exigences du bloc qui doivent être remplies. Avec `minimum-requirement: 1`, une seule exigence remplie suffit :

```yaml
view-requirement:
  minimum-requirement: 1
  requirements:
    - type: permission
      permission: "server.vip"
    - type: permission
      permission: "server.premium"
```

---

## Le système else

`else` fonctionne avec `view-requirement` pour afficher un autre bouton quand l'exigence n'est pas remplie, au lieu de le masquer.

### else simple

```yaml
items:
  vip-button:
    slot: 0
    view-requirement:
      requirements:
        - type: permission
          permission: "vip.access"
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>Contenu VIP"
    else:
      item:
        material: COAL_BLOCK
        name: "<gray><bold>Verrouillé"
        lore:
          - "<red>Nécessite le grade VIP"
```

### Chaînes else imbriquées

Chaque `else` peut avoir son propre `view-requirement`, ce qui donne plusieurs états :

```yaml
items:
  reward:
    slot: 0

    # État 1 : déjà récupérée
    view-requirement:
      requirements:
        - type: placeholder
          placeholder: "%zmenu_player_value_claimed%"
          value: "true"
          action: s=
    item:
      material: MINECART
      name: "<green><bold>Récompense récupérée"

    else:
      # État 2 : niveau trop bas
      view-requirement:
        requirements:
          - type: placeholder
            placeholder: "%player_level%"
            value: 10
            action: LOWER
      item:
        material: BARRIER
        name: "<red><bold>Verrouillé"
        lore:
          - "<gray>Nécessite le niveau 10"

      else:
        # État 3 : prête à être récupérée
        item:
          material: CHEST
          name: "<yellow><bold>Récupérer la récompense"
        actions:
          - type: data
            action: SET
            key: "claimed"
            value: "true"
          - type: console-command
            commands:
              - "give %player% diamond 10"
          - type: refresh
```

zMenu vérifie chaque `view-requirement` de haut en bas et affiche le premier état qui correspond. Le dernier `else`, sans `view-requirement`, est l'état par défaut.

---

## Exigences de clic nommées

`click-requirement` contient des **groupes nommés**, chacun pour certains types de clic. Cela permet des conditions différentes selon le clic.

| Clé | Alias | Type | Description |
|-----|-------|------|-------------|
| `clicks` | - | Liste | Les types de clic de ce groupe |
| `requirements` | `requirement` | Liste | Les exigences |
| `success` | - | Liste | Actions exécutées quand assez d'exigences sont remplies |
| `deny` | - | Liste | Actions exécutées quand pas assez d'exigences sont remplies |
| `minimum-requirement` | `minimumRequirement` | Entier | Combien d'exigences doivent être remplies (défaut : toutes) |

**Types de clic :** `LEFT`, `RIGHT`, `SHIFT_LEFT`, `SHIFT_RIGHT`, `MIDDLE`, `DROP`, `CONTROL_DROP`, `NUMBER_KEY`, `DOUBLE_CLICK`, `SWAP_OFFHAND`... `ALL` (ou `ANY`) correspond aux clics de `all-clicks-type` (dans `config.yml`, ou dans la section `settings` du menu). Sans `clicks`, le groupe utilise `ALL`.

```yaml
click-requirement:
  buy-one:
    clicks:
      - LEFT
    requirements:
      - type: money
        amount: 100
        deny:
          - type: message
            messages:
              - "<red>Il vous faut 100 $ !"
    success:
      - type: withdraw
        amount: 100
      - type: console-command
        commands:
          - "give %player% diamond 1"
  buy-stack:
    clicks:
      - RIGHT
    requirements:
      - type: money
        amount: 6400
        deny:
          - type: message
            messages:
              - "<red>Il vous faut 6400 $ !"
    success:
      - type: withdraw
        amount: 6400
      - type: console-command
        commands:
          - "give %player% diamond 64"
```

---

## Exemples complets

### Item de boutique avec vérification du prix

```yaml
items:
  shop-sword:
    slot: 13
    item:
      material: DIAMOND_SWORD
      name: "<gold><bold>Épée en diamant"
      lore:
        - "<gray>Prix : <green>500 $"
        - "<gray>Votre solde : <yellow>%vault_eco_balance% $"
        - ""
        - "<yellow>▸ Cliquez pour acheter"
      glow: true
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: money
            amount: 500
            deny:
              - type: message
                messages:
                  - "<red>Il vous faut 500 $ pour acheter ceci !"
              - type: sound
                sound: ENTITY_VILLAGER_NO
        success:
          - type: withdraw
            amount: 500
          - type: console-command
            commands:
              - "give %player% diamond_sword 1"
          - type: message
            messages:
              - "<green>Achat réussi !"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
          - type: close
```

### Échanger des items contre une récompense

```yaml
items:
  trade:
    slot: 13
    item:
      material: EMERALD
      name: "<green>Échanger 10 diamants"
    click-requirement:
      trade:
        requirements:
          - type: item
            amount: 10
            item:
              material: DIAMOND
            deny:
              - type: message
                messages:
                  - "<red>Il vous faut 10 diamants !"
        success:
          - type: take_item
            amount: 10
            item:
              material: DIAMOND
          - type: console-command
            commands:
              - "give %player% emerald 1"
```

### Récompense quotidienne avec cooldown

```yaml
items:
  daily-reward:
    slot: 22
    item:
      material: CHEST
      name: "<yellow><bold>Récompense quotidienne"
    click-requirement:
      claim:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_daily_cooldown%"
            action: s!=
            value: "1"
            deny:
              - type: message
                messages:
                  - "<red>Vous avez déjà récupéré la récompense du jour !"
        success:
          - type: data
            action: SET
            key: "daily_cooldown"
            value: 1
            seconds: 86400
          - type: data
            action: ADD
            key: "daily_streak"
            value: 1
          - type: console-command
            commands:
              - "give %player% diamond 5"
          - type: sound
            sound: ENTITY_PLAYER_LEVELUP
```

### Menu réservé aux VIP

```yaml
name: "<gold><bold>Salon VIP"
size: 54

open-requirement:
  requirements:
    - type: permission
      permission: "server.vip"
      deny:
        - type: message
          messages:
            - "<red>Ce menu est réservé aux membres VIP !"
        - type: sound
          sound: ENTITY_VILLAGER_NO

open-actions:
  - type: sound
    sound: BLOCK_CHEST_OPEN

items:
  # ... vos boutons réservés aux VIP
```

### Bouton selon le grade avec une chaîne else

```yaml
items:
  rank-display:
    slot: 4
    view-requirement:
      requirements:
        - type: luckperm
          group: diamond
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>Grade Diamant"
    else:
      view-requirement:
        requirements:
          - type: luckperm
            group: gold
      item:
        material: GOLD_BLOCK
        name: "<gold><bold>Grade Or"
      else:
        item:
          material: STONE
          name: "<gray><bold>Aucun grade"
          lore:
            - "<yellow>Passez sur notre boutique pour en obtenir un !"
```

### Système de dépense de données joueur

```yaml
items:
  spend-coins:
    slot: 15
    item:
      material: DIAMOND
      name: "<aqua><bold>Acheter un diamant"
      lore:
        - "<gray>Coût : <yellow>50 pièces"
        - "<gray>Vos pièces : <white>%zmenu_player_value_coins%"
    click-requirement:
      purchase:
        clicks:
          - ALL
        requirements:
          - type: placeholder
            placeholder: "%zmenu_player_value_coins%"
            action: SUPERIOR_OR_EQUAL
            value: 50
            deny:
              - type: message
                messages:
                  - "<red>Il vous faut 50 pièces !"
        success:
          - type: data
            action: SUBTRACT
            key: "coins"
            value: 50
          - type: console-command
            commands:
              - "give %player% diamond 1"
          - type: refresh
```
