---
title: Bouton INVENTORY
description: Bouton qui ouvre un autre inventaire
---

# Type de bouton INVENTORY

Le type de bouton `INVENTORY` ouvre un autre inventaire au clic. L'inventaire que le joueur quitte est ajouté à son historique : un bouton [BACK](./back) dans le nouvel inventaire le ramène donc, sur la page qu'il a quittée.

## Utilisation

```yaml
items:
  open-shop:
    type: INVENTORY
    slot: 13
    inventory: "shop"
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Shop"
      lore:
        - "<gray>Click to open the shop"
```

## Propriétés

### inventory

**Obligatoire.** Le nom de l'inventaire à ouvrir : son nom de fichier sans `.yml` dans le dossier `inventories/`.

```yaml
items:
  open-menu:
    type: INVENTORY
    slot: 0
    inventory: "my_other_menu"
```

Quand `enable-inventory-paths` est activé dans `config.yml`, un inventaire placé dans un sous-dossier est nommé par son chemin : `inventories/admin/shop.yml` s'appelle `admin/shop`.

Si l'inventaire n'existe pas, le menu du joueur se ferme et il reçoit le message « inventaire introuvable ».

---

### plugin

Ouvre un inventaire enregistré par un autre plugin.

```yaml
items:
  open-external:
    type: INVENTORY
    slot: 0
    inventory: "external_menu"
    plugin: "OtherPlugin"
```

---

### arguments

Définit des arguments de commande pour le joueur avant l'ouverture de l'inventaire. Chaque entrée s'écrit `nom:valeur` ; l'inventaire cible la lit avec `%zmenu_argument_<nom>%`. Les placeholders sont lus dans la valeur.

```yaml
items:
  open_with_args:
    type: INVENTORY
    slot: 0
    inventory: "category_menu"
    arguments:
      - "category:swords"
      - "owner:%player%"
```

Dans `category_menu`, `%zmenu_argument_category%` donne `swords`.

---

### to-page

Ouvre l'inventaire à une page donnée (par défaut : `1`). Alias : `toPage`.

```yaml
items:
  open_page_3:
    type: INVENTORY
    slot: 0
    inventory: "paginated_menu"
    to-page: 3
```

## Exemples

### Navigation de base

```yaml
items:
  shop:
    type: INVENTORY
    slot: 11
    inventory: "shop"
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Shop"
      lore:
        - "<gray>Buy and sell items"
        - ""
        - "<yellow>▸ Click to open"

  warps:
    type: INVENTORY
    slot: 13
    inventory: "warps"
    item:
      material: ENDER_PEARL
      name: "<dark_purple><bold>Warps"
      lore:
        - "<gray>Teleport around the world"
        - ""
        - "<yellow>▸ Click to open"

  settings:
    type: INVENTORY
    slot: 15
    inventory: "settings"
    item:
      material: COMPARATOR
      name: "<red><bold>Settings"
      lore:
        - "<gray>Configure your preferences"
        - ""
        - "<yellow>▸ Click to open"
```

### Avec des exigences

```yaml
items:
  vip-shop:
    type: INVENTORY
    slot: 22
    inventory: "vip_shop"
    item:
      material: DIAMOND_BLOCK
      name: "<aqua><bold>VIP Shop"
      lore:
        - "<gray>Exclusive VIP items"
    view-requirement:
      requirements:
        - type: permission
          permission: "server.vip"
    else:
      item:
        material: COAL_BLOCK
        name: "<dark_gray><bold>VIP Shop"
        lore:
          - "<red>Requires VIP rank"
```

### Ouverture à une page donnée

```yaml
items:
  page_1:
    type: INVENTORY
    slot: 10
    inventory: "items_catalog"
    item:
      material: PAPER
      name: "<gray>Page 1"

  page_2:
    type: INVENTORY
    slot: 11
    inventory: "items_catalog"
    to-page: 2
    item:
      material: PAPER
      name: "<gray>Page 2"
```

## Alternative : utiliser les actions

L'[action `inventory`](../actions) fait la même chose depuis n'importe quel bouton, et peut aussi transmettre des valeurs au menu ouvert avec `data` :

```yaml
items:
  open-shop:
    slot: 13
    item:
      material: GOLD_INGOT
      name: "<yellow><bold>Shop"
    actions:
      - type: inventory
        inventory: "shop"
```

## Historique de navigation

Chaque joueur a son propre historique. Ouvrir un inventaire avec un bouton `INVENTORY` (ou l'action `inventory`) y ajoute l'inventaire actuel et sa page. [BACK](./back) revient d'un cran, [HOME](./home) revient au premier inventaire. Changer de page avec `NEXT`, `PREVIOUS` ou `JUMP` conserve l'historique.

## Bonnes pratiques

1. **Donnez des noms clairs** à vos fichiers d'inventaire
2. **Ajoutez un retour** avec des sons à l'ouverture des menus
3. **Utilisez les exigences** pour restreindre l'accès, et `else` pour afficher les menus verrouillés
4. **Organisez en dossiers** les grandes structures de menus

## Prochaines étapes

- Découvrez les boutons [BACK](./back) pour la navigation
- Créez des inventaires à plusieurs pages avec [NEXT](./next)
- Voir toutes les [propriétés des boutons](../button)
