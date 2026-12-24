---
title: Mécaniques d'item
description: Donnez un comportement aux items personnalisés avec des mécaniques comme itemjoin et on-click
---

# Mécaniques d'item

Les [items personnalisés](./custom-items) définis dans le dossier `plugins/zMenu/items/` peuvent recevoir des **mécaniques** : des comportements attachés à l'item. zMenu enregistre l'id de l'item sur chaque exemplaire, pour que la mécanique le reconnaisse plus tard.

zMenu fournit deux mécaniques, enregistrées par défaut : [`itemjoin`](#itemjoin) et [`on-click`](#on-click). Des addons peuvent en ajouter. Un id de mécanique inconnu affiche un avertissement « No MechanicFactory found » avec la liste des mécaniques disponibles.

<CalloutContainer type="info">

<CalloutDescription>
Les mécaniques ne fonctionnent que si la fonctionnalité `custom-items` est activée dans `config.yml` (c'est le cas par défaut). Voir [Items personnalisés](./custom-items#activer-ou-désactiver-les-items-personnalisés).
</CalloutDescription>

</CalloutContainer>

## Structure du fichier d'item

```yaml
# plugins/zMenu/items/default-items.yml
<item-id>:
  name: "<green>My Item"
  lore:
    - "<gray>A special item"
  mechanics:
    <mechanic-id>:
      # options depend on the mechanic
```

## itemjoin

La mécanique `itemjoin` contrôle **quand l'item est donné** et **comment il est bloqué** dans l'inventaire du joueur.

```yaml
server-guide:
  material: FILLED_MAP
  name: "<yellow>Server Guide"
  lore:
    - "<gray>Everything you need to get started."
  mechanics:
    itemjoin:
      give-first-join: true
      fixed-slot: 8
      prevent-inventory-modification: true
```

### Options

| Option                           | Type             | Défaut  | Description |
|----------------------------------|------------------|---------|-------------|
| `give-first-join`                | Booléen          | `false` | Donne l'item la **première fois** qu'un joueur rejoint le serveur. |
| `give-first-world-join`          | Texte ou liste   | aucun   | Donne l'item la première fois qu'un joueur entre dans l'un de ces mondes (à la connexion ou en changeant de monde). |
| `fixed-slot`                     | Entier           | `-1`    | Slot de l'inventaire où l'item est placé et bloqué. `-1` le désactive ; valeurs valides de `0` à `36`. |
| `prevent-inventory-modification` | Booléen          | `true`  | Bloque l'item dans son `fixed-slot`. |

### Slot fixe

Quand un item a un `fixed-slot` **et** `prevent-inventory-modification: true` :

- Il est donné **dans ce slot**. Si un autre item s'y trouvait, cet item va dans un slot libre, ou tombe au sol si l'inventaire est plein.
- Il reste dans son slot quel que soit le menu ou le conteneur ouvert : cliquer dessus, le déplacer avec une touche numérique, l'échanger avec la main secondaire, le glisser, le jeter ou le poser dans un cadre sont annulés.

Sans `fixed-slot` (ou avec `prevent-inventory-modification: false`), l'item est simplement ajouté à l'inventaire et peut être déplacé librement.

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
L'item qui occupait le slot fixe n'est plus supprimé : il va dans un autre slot, ou tombe au sol si l'inventaire est plein.
</CalloutDescription>

</CalloutContainer>

### Première entrée dans un monde

`give-first-world-join` prend un nom de monde ou une liste. Les mondes visités par un joueur sont enregistrés en base de données : l'item n'est jamais donné deux fois pour le même monde.

```yaml
nether-kit:
  material: FIRE_CHARGE
  name: "<gold>Nether Survival Kit"
  mechanics:
    itemjoin:
      give-first-world-join:
        - world_nether
```

## on-click

La mécanique `on-click` lance des actions zMenu quand le joueur fait un clic gauche ou droit avec l'item en main.

```yaml
magic-wand:
  name: "<light_purple>Magic Wand"
  material: BLAZE_ROD
  mechanics:
    on-click:
      cooldown: 3
      cancel-event: true
      click-target: both
      click-types:
        - RIGHT
        - SHIFT_RIGHT
      click-requirements:
        wand-permission:
          requirements:
            - type: permission
              permission: "server.wand"
          deny:
            - type: message
              messages:
                - "<red>You can't use this wand."
      actions:
        - type: message
          messages:
            - "<light_purple>Poof!"
        - type: player_command
          commands:
            - "spawn"
```

### Options

| Option               | Type    | Défaut  | Description |
|----------------------|---------|---------|-------------|
| `cooldown`           | Entier  | `0`     | Secondes entre deux utilisations, par joueur (`0` = pas de délai). |
| `cancel-event`       | Booléen | `false` | Annule l'interaction (par exemple pour empêcher de poser un bloc ou d'utiliser l'item). |
| `click-target`       | Texte   | `both`  | Ce que le joueur doit cliquer : `air`, `block`, `entity` (une créature, un joueur, un support d'armure...), `both` (air et bloc) ou `any` (tout). `target` fonctionne aussi. |
| `click-types`        | Liste   | tous    | Les clics qui la déclenchent : `LEFT`, `RIGHT`, `SHIFT_LEFT`, `SHIFT_RIGHT` (accroupi donne les variantes `SHIFT_`). Vide, `ALL` ou `ANY` signifie tous les clics. `clicks` fonctionne aussi. |
| `hand`               | Texte   | `main`  | La main qui tient l'item : `main` (principale), `off` (secondaire) ou `any` (les deux). |
| `uses`               | Entier  | aucun   | Le nombre de fois où l'item marche avant de disparaître. `%uses%` et `%max-uses%` marchent dans son nom et son lore. L'interaction est alors toujours annulée. Un `open-with-item` avec `uses` et le même item partage ce compte. |
| `last-use-actions`   | Liste   | aucun   | [Actions](../buttons/actions) exécutées après les `actions` de la dernière utilisation. |
| `click-requirements` | Section | aucune  | [Conditions](../requirements) vérifiées avant les actions. |
| `actions`            | Liste   | aucune  | [Actions](../buttons/actions) lancées au clic. |

### Conditions de clic

`click-requirements` utilise le même format que le `click-requirement` d'un bouton : chaque sous-section (nom libre) a `requirements`, et en option `deny`, `success`, `clicks` et `minimum-requirement`. Une sous-section avec `clicks` n'est vérifiée que pour ces types de clic.

Toutes les sous-sections doivent réussir ; si l'une échoue, ses actions `deny` sont lancées et les `actions` ne sont **pas** lancées. Le délai ne démarre pas dans ce cas, mais `cancel-event` s'applique quand même.

Un clic refusé par un autre plugin, par exemple dans une zone protégée, ne fait rien.

Un item personnalisé peut aussi ouvrir un inventaire, avec l'[`item-id`](../inventories/inventory#utiliser-un-item-personnalisé) de son `open-with-item`.

<CalloutContainer type="info">

<CalloutTitle>Corrigé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`on-click` est enregistrée par défaut, ses `actions` ne sont plus lancées quand ses `click-requirements` échouent, et un clic ne la lance plus deux fois (une par main).
</CalloutDescription>

</CalloutContainer>

<CalloutContainer type="info">

<CalloutDescription>
Aucun menu n'est ouvert quand `on-click` s'exécute : les placeholders de menu (page, valeurs du menu) ne sont pas disponibles dans ses conditions et actions.
</CalloutDescription>

</CalloutContainer>

## Étapes suivantes

- Découvrez comment les items sont définis et donnés dans [Items personnalisés](./custom-items)
- Configurez l'item lui-même avec [Configuration d'item](./item)
- Découvrez les [Actions](../buttons/actions) disponibles
- Mettez en place des [Conditions](../requirements) pour un comportement conditionnel
