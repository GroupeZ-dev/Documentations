---
title: Boutons
description: Tous les types de boutons disponibles pour les inventaires de zAuctionHouse
---

# Types de Boutons

Cette page liste tous les types de boutons disponibles dans zAuctionHouse. Chaque type de bouton possède des fonctionnalités et des options de configuration spécifiques.

Tous les inventaires de zAuctionHouse sont propulsés par [zMenu](https://modrinth.com/plugin/zmenu). Pour la configuration générale des boutons zMenu (objets, emplacements, lore, etc.), consultez la [documentation zMenu](https://docs.groupez.dev/zmenu).

## Boutons d'Affichage des Objets

Ces boutons affichent et gèrent les objets de l'hôtel des ventes.

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_LISTED_ITEMS`](#zauctionhouse_listed_items) | Affiche tous les objets en vente avec pagination | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_EXPIRED_ITEMS`](#zauctionhouse_expired_items) | Affiche les objets expirés du joueur | [Objets Expirés](./expired-items) |
| [`ZAUCTIONHOUSE_PURCHASED_ITEMS`](#zauctionhouse_purchased_items) | Affiche les objets achetés du joueur | [Objets Achetés](./purchased-items) |
| [`ZAUCTIONHOUSE_SELLING_ITEMS`](#zauctionhouse_selling_items) | Affiche les objets en vente du joueur | [Objets en Vente](./selling-items) |
| [`ZAUCTIONHOUSE_COMBINED_ITEMS`](#zauctionhouse_combined_items) | Combine les objets en vente, expirés et achetés dans une seule vue | [Items Combinés](./combined-items) |
| [`ZAUCTIONHOUSE_HISTORY_ITEMS`](#zauctionhouse_history_items) | Affiche l'historique des ventes du joueur | [Historique](./history) |

---

### ZAUCTIONHOUSE_LISTED_ITEMS

Affiche tous les objets actuellement en vente dans l'hôtel des ventes. Supporte la pagination, le filtrage par catégorie et le tri.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les objets sont affichés (ex. `9-17`, `18-26`) |
| `empty-slot` | Nombre | Emplacement pour le placeholder "aucun objet" |
| `item` | Item | Placeholder affiché quand aucun objet n'existe |

**Exemple :**

```yaml
displayItems:
  type: ZAUCTIONHOUSE_LISTED_ITEMS
  empty-slot: 22
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
  item:
    material: BARRIER
    name: '#ff0000&nNo items found'
```

**Actions au clic :**

| Clic | Action |
|------|--------|
| `Q` (jeter) ou clic molette sur une annonce, avec la permission `zauctionhouse.admin.remove.inventory` | Ouvre la [confirmation de retrait admin](./admin/admin-remove-confirm). Vérifié avant l'aperçu du conteneur et avant les actions d'achat / de retrait |
| Clic droit (`action.container-preview.click`) sur une annonce contenant un conteneur | Ouvre l'[aperçu du contenu](./shulker-content) sans vérifier l'argent |
| N'importe quel clic sur l'annonce d'un autre joueur | Ouvre la confirmation d'achat (si le joueur a assez d'argent) |
| N'importe quel clic sur sa propre annonce | Retire l'annonce (via une confirmation avec `remove-listed-item.open-confirm-inventory`) |

Voir [Aperçu des conteneurs](../configuration/config#aperçu-des-conteneurs) pour changer ou désactiver le clic d'aperçu. Les annonces contenant un conteneur le signalent aux joueurs avec la ligne de lore `%container-preview%` (voir [Indication dans le lore](../configuration/config#indication-dans-le-lore)).

---

### ZAUCTIONHOUSE_EXPIRED_ITEMS

Affiche les objets expirés que le joueur peut récupérer. Cliquez sur un objet pour le récupérer.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les objets sont affichés |
| `empty-slot` | Nombre | Emplacement pour le placeholder "aucun objet" |
| `item` | Item | Placeholder affiché quand aucun objet n'existe |

**Exemple :**

```yaml
items:
  type: ZAUCTIONHOUSE_EXPIRED_ITEMS
  empty-slot: 22
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
  item:
    material: BARRIER
    name: '#ff0000&nNo items found'
```

---

### ZAUCTIONHOUSE_PURCHASED_ITEMS

Affiche les objets que le joueur a achetés mais pas encore récupérés.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les objets sont affichés |
| `empty-slot` | Nombre | Emplacement pour le placeholder "aucun objet" |
| `item` | Item | Placeholder affiché quand aucun objet n'existe |

**Exemple :**

```yaml
items:
  type: ZAUCTIONHOUSE_PURCHASED_ITEMS
  empty-slot: 22
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
  item:
    material: BARRIER
    name: '#ff0000&nNo items found'
```

---

### ZAUCTIONHOUSE_SELLING_ITEMS

Affiche les objets que le joueur a actuellement en vente. Cliquez pour retirer un objet de la vente.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les objets sont affichés |
| `empty-slot` | Nombre | Emplacement pour le placeholder "aucun objet" |
| `item` | Item | Placeholder affiché quand aucun objet n'existe |

**Exemple :**

```yaml
items:
  type: ZAUCTIONHOUSE_SELLING_ITEMS
  empty-slot: 22
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
  item:
    material: BARRIER
    name: '#ff0000&nNo items found'
```

---

### ZAUCTIONHOUSE_COMBINED_ITEMS

Combine les objets en vente, expirés et achetés dans une seule vue paginée. L'action au clic s'adapte automatiquement au type de stockage de l'objet.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les objets sont affichés (ex. `9-17`, `18-26`) |
| `empty-slot` | Nombre | Emplacement pour le placeholder "aucun objet" (-1 pour désactiver) |
| `include-selling` | Booléen | Inclure les objets actuellement en vente (défaut : `true`) |
| `include-expired` | Booléen | Inclure les objets expirés (défaut : `true`) |
| `include-purchased` | Booléen | Inclure les objets achetés (défaut : `true`) |
| `item` | Item | Placeholder affiché quand aucun objet n'existe |

**Exemple :**

```yaml
items:
  type: ZAUCTIONHOUSE_COMBINED_ITEMS
  empty-slot: 22
  include-selling: true
  include-expired: true
  include-purchased: true
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
  item:
    material: BARRIER
    name: '#ff0000&nAucun objet trouvé'
```

**Comportement au clic :**
- **Objets en vente** (statut `AVAILABLE`) : Retire/annule la mise en vente
- **Objets expirés** (statut `REMOVED`) : Récupère l'objet
- **Objets achetés** (statut `PURCHASED`) : Récupère l'objet acheté

Chaque type d'objet utilise automatiquement sa lore correspondante depuis `config.yml` (`selling-item`, `expired-item`, `purchased-item`, `being-purchased-item`).

---

### ZAUCTIONHOUSE_HISTORY_ITEMS

Affiche l'historique des ventes du joueur (objets qu'il a vendus).

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les objets sont affichés |
| `loading-slot` | Nombre | Emplacement pour l'indicateur de chargement |
| `item` | Item | Placeholder de chargement |
| `else` | Objet | Configuration quand aucun historique n'existe |

**Exemple :**

```yaml
items:
  type: ZAUCTIONHOUSE_HISTORY_ITEMS
  loading-slot: 22
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
  item:
    material: BARRIER
    name: "#ff0000Loading..."
  else:
    slots:
      - 22
    item:
      material: BARRIER
      name: '#ff0000&nNo Sales Found'
```

---

## Boutons de Navigation

Ces boutons ouvrent d'autres inventaires.

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_EXPIRED_INVENTORY`](#zauctionhouse_expired_inventory) | Ouvre l'inventaire des objets expirés | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_PURCHASED_INVENTORY`](#zauctionhouse_purchased_inventory) | Ouvre l'inventaire des objets achetés | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_SELLING_INVENTORY`](#zauctionhouse_selling_inventory) | Ouvre l'inventaire des objets en vente | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_HISTORY_INVENTORY`](#zauctionhouse_history_inventory) | Ouvre l'inventaire de l'historique des ventes | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_CATEGORY`](#zauctionhouse_category) | Ouvre les enchères filtrées par catégorie | [Catégories](./categories) |
| [`ZAUCTIONHOUSE_CATEGORY_SWITCHER`](#zauctionhouse_category_switcher) | Parcourt les catégories avec clic gauche/droit | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_SEARCH`](#zauctionhouse_search) | Ouvre le dialog de recherche (ou la saisie par chat) | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_CLEAR_SEARCH`](#zauctionhouse_clear_search) | Efface le filtre de recherche actif | [Enchères](./auction) |

---

### ZAUCTIONHOUSE_EXPIRED_INVENTORY

Ouvre l'inventaire des objets expirés. Affiche des objets différents selon que le joueur possède ou non des objets expirés.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Affiché quand le joueur A des objets expirés |
| `else.item` | Item | Affiché quand le joueur N'A PAS d'objets expirés |
| `open-when-empty` | Booléen | Ouvre l'inventaire même quand la liste est vide (défaut : `false`). À mettre sur le bouton `else`, avec le même `type`, pour que le bouton « aucun objet » reste cliquable |

**Placeholders :**
- `%expired-items%` - Nombre d'objets expirés
- `%s%` - Suffixe de pluralisation ("" pour 1, "s" pour 2+)

**Exemple :**

```yaml
expired-items:
  type: ZAUCTIONHOUSE_EXPIRED_INVENTORY
  slot: 45
  item:
    url: "eyJ0ZXh0dXJlcy..."
    name: "#2CCED2<bold>ᴇxᴘɪʀᴇᴅ ɪᴛᴇᴍs"
    lore:
      - "#92ffffYou have #2CCED2%expired-items% #92ffffexpired item%s%."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto open"
  else:
    type: ZAUCTIONHOUSE_EXPIRED_INVENTORY
    open-when-empty: true
    item:
      url: "eyJ0ZXh0dXJlcy..."
      name: "#2CCED2<bold>ᴇxᴘɪʀᴇᴅ ɪᴛᴇᴍs"
      lore:
        - "#ff3535You have no expired items."
```

---

### ZAUCTIONHOUSE_PURCHASED_INVENTORY

Ouvre l'inventaire des objets achetés.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Affiché quand le joueur A des objets achetés |
| `else.item` | Item | Affiché quand le joueur N'A PAS d'objets achetés |
| `open-when-empty` | Booléen | Ouvre l'inventaire même quand la liste est vide (défaut : `false`). À mettre sur le bouton `else`, avec le même `type`, pour que le bouton « aucun objet » reste cliquable |

**Placeholders :**
- `%purchased-items%` - Nombre d'objets achetés
- `%s%` - Suffixe de pluralisation

**Exemple :**

```yaml
purchased-items:
  type: ZAUCTIONHOUSE_PURCHASED_INVENTORY
  slot: 46
  item:
    url: "eyJ0ZXh0dXJlcy..."
    name: "#2CCED2<bold>ᴘᴜʀᴄʜᴀsᴇᴅ ɪᴛᴇᴍs"
    lore:
      - "#92ffffYou have #2CCED2%purchased-items% #92ffffbought item%s%."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto open"
  else:
    type: ZAUCTIONHOUSE_PURCHASED_INVENTORY
    open-when-empty: true
    item:
      url: "eyJ0ZXh0dXJlcy..."
      name: "#2CCED2<bold>ᴘᴜʀᴄʜᴀsᴇᴅ ɪᴛᴇᴍs"
      lore:
        - "#ff3535You have no purchased items."
```

---

### ZAUCTIONHOUSE_SELLING_INVENTORY

Ouvre l'inventaire affichant les objets que le joueur a actuellement en vente.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Affiché quand le joueur A des objets en vente |
| `else.item` | Item | Affiché quand le joueur N'A PAS d'objets en vente |
| `open-when-empty` | Booléen | Ouvre l'inventaire même quand la liste est vide (défaut : `false`). À mettre sur le bouton `else`, avec le même `type`, pour que le bouton « aucun objet » reste cliquable |

**Placeholders :**
- `%selling-items%` - Nombre d'objets en vente
- `%s%` - Suffixe de pluralisation

**Exemple :**

```yaml
selling-items:
  type: ZAUCTIONHOUSE_SELLING_INVENTORY
  slot: 53
  item:
    url: "eyJ0ZXh0dXJlcy..."
    name: "#2CCED2<bold>ʏᴏᴜʀ ɪᴛᴇᴍs"
    lore:
      - "#92ffffYou have #2CCED2%selling-items% #92ffffitem%s% on sale."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto open"
  else:
    type: ZAUCTIONHOUSE_SELLING_INVENTORY
    open-when-empty: true
    item:
      url: "eyJ0ZXh0dXJlcy..."
      name: "#2CCED2<bold>ʏᴏᴜʀ ɪᴛᴇᴍs"
      lore:
        - "#ff3535You have no items for sale."
```

---

### ZAUCTIONHOUSE_HISTORY_INVENTORY

Ouvre l'inventaire de l'historique des ventes.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
history:
  type: ZAUCTIONHOUSE_HISTORY_INVENTORY
  slot: 47
  item:
    material: BOOK
    name: "#2CCED2<bold>sᴀʟᴇs ʜɪsᴛᴏʀʏ"
    lore:
      - "#92ffffView your sales history."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto open"
```

---

### ZAUCTIONHOUSE_CATEGORY

Ouvre l'hôtel des ventes filtré par une catégorie spécifique.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `category` | Chaîne | Nom de la catégorie (doit correspondre à `categories.yml`) |
| `item` | Item | Apparence du bouton |

**Catégories spéciales :**
- `all` - Affiche tous les objets (sans filtrage)

**Placeholders :**
- `%zauctionhouse_category_count_<name>%` - Nombre d'objets dans la catégorie

**Exemple :**

```yaml
weapons:
  type: ZAUCTIONHOUSE_CATEGORY
  category: weapons
  slot: 20
  item:
    material: DIAMOND_SWORD
    name: "#ff5555<bold>ᴡᴇᴀᴘᴏɴs"
    lore:
      - "#92ffffCombat equipment"
      - ""
      - "#92ffffItems#8c8c8c: #2CCED2%zauctionhouse_category_count_weapons%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto browse"
```

---

### ZAUCTIONHOUSE_CATEGORY_SWITCHER

Parcourt les catégories en utilisant le clic gauche/droit. Affiche un lore dynamique montrant l'état activé/désactivé de chaque catégorie.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `enable-text` | Chaîne | Format pour la catégorie actuellement sélectionnée |
| `disable-text` | Chaîne | Format pour les catégories non sélectionnées |
| `categories` | Liste | Liste des identifiants de catégories à parcourir |
| `item` | Item | Apparence du bouton |

**Placeholders :**
- `%category%` - Nom d'affichage de la catégorie actuelle
- `%<category-id>%` - Remplacé par `enable-text` ou `disable-text` pour chaque catégorie

**Exemple :**

```yaml
category-switcher:
  type: ZAUCTIONHOUSE_CATEGORY_SWITCHER
  slot: 49
  enable-text: "&a● %category%"
  disable-text: "&7○ %category%"
  categories:
    - "main"
    - "weapons"
    - "armor"
    - "tools"
    - "blocks"
    - "consumables"
    - "resources"
    - "enchanted-books"
    - "misc"
  item:
    material: COMPASS
    name: "&6Categories &7(&f%category%&7)"
    lore:
      - ""
      - "%main%"
      - "%weapons%"
      - "%armor%"
      - "%tools%"
      - "%blocks%"
      - "%consumables%"
      - "%resources%"
      - "%enchanted-books%"
      - "%misc%"
      - ""
      - "&7Left-click &8» &fNext"
      - "&7Right-click &8» &fPrevious"
```

<CalloutContainer type="info">

<CalloutDescription>
Utilisez `"main"` comme identifiant de catégorie pour représenter "Tous les objets" (sans filtrage).
</CalloutDescription>

</CalloutContainer>

---

## Boutons de Recherche

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_SEARCH`](#zauctionhouse_search) | Ouvre le dialog de recherche (ou la saisie par chat) | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_CLEAR_SEARCH`](#zauctionhouse_clear_search) | Efface le filtre de recherche actif | [Enchères](./auction) |

---

### ZAUCTIONHOUSE_SEARCH

Ouvre le dialog de recherche, dans lequel le joueur saisit un texte et choisit le champ à rechercher et le mode de correspondance. Avec `dialog.enabled: false` (ou si le dialog n'est pas disponible), l'inventaire du joueur se ferme et il tape sa recherche dans le chat. Les deux saisies supportent des opérateurs de filtre avancés pour des recherches ciblées.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `none-value` | Texte | Texte affiché dans `%search_query%` quand aucune recherche n'est active. Par défaut `None` ; traduit selon la langue (FR `Aucune`, ES `Ninguna`, IT `Nessuna`, TH `ไม่มี`). |
| `active-value` | Texte | Texte affiché dans `%search_active%` quand une recherche **est** active. Par défaut `true`. |
| `inactive-value` | Texte | Texte affiché dans `%search_active%` quand aucune recherche n'est active. Par défaut `false`. |
| `dialog.enabled` | Booléen | Ouvre le dialog de recherche au lieu de la saisie par chat (par défaut : `true`). Avec `false`, un clic gauche demande la recherche dans le chat et un clic droit la réinitialise. Voir [Dialog de recherche](#dialog-de-recherche) |
| `item` | Item | Apparence du bouton |

**Placeholders :**
- `%search_query%` - Recherche actuelle sous une forme lisible, par exemple `Tout contient : diamond` ou `Nom exact : Sandaly` (ou la valeur `none-value` configurable, par défaut `None` / traduite, quand aucune recherche n'est active). Le texte est construit à partir des messages `search-display-format`, `search-field-*` et `search-mode-*`, voir [Messages](../configuration/messages#search-messages)
- `%search_query_raw%` - Requête de recherche telle que saisie (par exemple `name == Sandaly`), ou la valeur `none-value` quand aucune recherche n'est active
- `%search_active%` - Indique si une recherche est active (les valeurs `active-value` / `inactive-value` configurables, par défaut `true` / `false`)

**Opérateurs de recherche :**

| Opérateur | Description |
|-----------|-------------|
| `~` | Contient (sensible à la casse) |
| `=` | Correspondance exacte (sensible à la casse) |
| `~=` | Contient (insensible à la casse) |
| `==` | Correspondance exacte (insensible à la casse) |

**Champs recherchables :** `all` (nom, lore, matériau et vendeur à la fois), `name`, `material`, `lore`, `seller`

**Exemple :**

```yaml
search:
  type: ZAUCTIONHOUSE_SEARCH
  slot: 47
  is-permanent: true
  # Valeur affichée dans %search_query% lorsqu'aucune recherche n'est active.
  none-value: "Aucune"
  # Valeur affichée dans %search_active% lorsqu'une recherche est active.
  active-value: "true"
  # Valeur affichée dans %search_active% lorsqu'aucune recherche n'est active.
  inactive-value: "false"
  # Ouvre le dialog de recherche au clic sur le bouton.
  # Mettre false pour utiliser la saisie par chat et la réinitialisation par clic droit.
  # Le dialog bascule sur la saisie par chat sous Paper < 1.21.6.
  dialog:
    enabled: true
  item:
    material: COMPASS
    name: "#2CCED2<bold>sᴇᴀʀᴄʜ"
    lore:
      - ""
      - "#92ffffCurrent search#8c8c8c: #2CCED2%search_query%"
      - ""
      - "#92ffffDialog options#8c8c8c: #76CDCDall#8c8c8c, #76CDCDname#8c8c8c, #76CDCDlore#8c8c8c, #76CDCDmaterial#8c8c8c, #76CDCDseller"
      - "#92ffffMatch modes#8c8c8c: #76CDCDcontains#8c8c8c, #76CDCDexact"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto open the search dialog"
```

<CalloutContainer type="info">

<CalloutDescription>
Sans opérateur, la recherche effectue une correspondance de sous-chaîne insensible à la casse sur le nom de l'objet, le matériau, le lore et le nom du vendeur simultanément. Les recherches insensibles à la casse (sans opérateur, `~=` et `==`) trouvent aussi le texte écrit en petites capitales : `ᴅɪᴀᴍᴏɴᴅ` est trouvé par `diamond`. `~` et `=` restent sensibles à la casse.
</CalloutDescription>

</CalloutContainer>

#### Dialog de recherche

Avec `dialog.enabled: true` (la valeur par défaut), un clic sur le bouton ouvre un dialog natif de Paper (fourni par zMenu) au lieu de demander la recherche dans le chat. Le dialog contient :

- un champ texte, pré-rempli avec le texte de la recherche actuelle (256 caractères maximum)
- un sélecteur **Champ** : `all` (tout), `name`, `lore`, `material` ou `seller`
- un sélecteur **Correspondance** : `contains` (contient) ou `exact`
- trois boutons : **Rechercher**, **Effacer** (supprime la recherche active) et **Annuler** (retour à l'hôtel des ventes)

Les sélecteurs sont pré-sélectionnés à partir de la recherche actuelle. Quand le joueur clique sur **Rechercher**, le texte est combiné avec le champ et le mode choisis : `contains` utilise `~=` et `exact` utilise `==` (tous deux insensibles à la casse), ainsi `diamond` avec **Nom** / **Exact** devient `name == diamond`. Si le texte utilise déjà la syntaxe avancée (par exemple `seller = Notch`), il est utilisé tel quel et les sélecteurs sont ignorés. Un texte vide efface la recherche.

Si le dialog ne peut pas être chargé, la saisie par chat est utilisée. Le dialog nécessite Paper 1.21.6 ou plus récent : sur une version antérieure, il est désactivé automatiquement et la saisie par chat est utilisée. Avec le dialog, chaque clic sur le bouton l'ouvre : utilisez son bouton **Effacer** pour réinitialiser la recherche.

```yaml
search:
  type: ZAUCTIONHOUSE_SEARCH
  dialog:
    enabled: true
```

Le dialog se configure dans `dialogs/search.yml`, fourni dans chaque langue. Les clés `field-label`, `mode-label`, `fields` et `modes` contiennent les libellés des deux sélecteurs ; si elles sont absentes (fichier créé par une version précédente), elles sont ajoutées au démarrage et au rechargement, sans toucher aux valeurs existantes :

```yaml
name: Recherche
type: multi_action
can-close-with-escape: true
pause: false
after-action: CLOSE
number-of-columns: 3
body:
  description:
    type: plain_message
    messages:
    - <gray>Saisissez votre recherche, puis choisissez le champ et le mode de correspondance.
    - <gray>La syntaxe avancée reste acceptée, par exemple seller = Notch.
    width: 350
query-label: Recherche
field-label: Champ
mode-label: Correspondance
fields:
  all: Tout
  name: Nom
  lore: Description
  material: Matériau
  seller: Vendeur
modes:
  contains: Contient
  exact: Exact
search-label: <aqua>Rechercher
clear-label: <yellow>Effacer
cancel-label: <red>Annuler
multi-actions:
  search:
    label: <aqua>Rechercher
  clear:
    label: <yellow>Effacer
  cancel:
    label: <red>Annuler
```

---

### ZAUCTIONHOUSE_CLEAR_SEARCH

Efface le filtre de recherche actif. Ce bouton n'est visible que lorsque le joueur a une requête de recherche active.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Placeholders :**
- `%search_query%` - Recherche actuelle sous une forme lisible (par exemple `Tout contient : diamond`)
- `%search_query_raw%` - Requête de recherche telle que saisie

**Exemple :**

```yaml
clear-search:
  type: ZAUCTIONHOUSE_CLEAR_SEARCH
  slot: 48
  is-permanent: true
  item:
    material: BARRIER
    name: "#ff6b6b<bold>ᴄʟᴇᴀʀ sᴇᴀʀᴄʜ"
    lore:
      - ""
      - "#92ffffSearching for#8c8c8c: #2CCED2%search_query%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto clear search"
```

---

## Bouton de Réclamation

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_CLAIM`](#zauctionhouse_claim) | Affiche l'argent en attente et permet de le réclamer | [Enchères](./auction) |

---

### ZAUCTIONHOUSE_CLAIM

Affiche l'argent en attente du joueur provenant des ventes et lui permet de le réclamer en un seul clic. Affiche les montants par économie en utilisant des placeholders dynamiques et supporte un état de chargement pendant la récupération des données.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `loading-item` | Item | Affiché pendant le chargement des données d'argent en attente |
| `item` | Item | Apparence normale du bouton avec les placeholders d'argent en attente |

**Placeholders :**

| Placeholder | Description |
|-------------|-------------|
| `%pending_total%` | Total de l'argent en attente pour toutes les économies (formaté) |
| `%pending_<economy_name>%` | Argent en attente pour une économie spécifique (ex. `%pending_vault%`) |
| `%has_pending%` | `true` ou `false` |

<CalloutContainer type="info">

<CalloutDescription>
Le nom de l'économie correspond au champ `name` défini dans votre configuration `economies.yml`. Par exemple, si vous avez une économie avec `name: vault`, utilisez `%pending_vault%`.
</CalloutDescription>

</CalloutContainer>

**Exemple :**

```yaml
claim-money:
  type: ZAUCTIONHOUSE_CLAIM
  slot: 48
  loading-item:
    material: CLOCK
    name: "#2CCED2<bold>ᴄʟᴀɪᴍ ᴍᴏɴᴇʏ"
    lore:
      - "#8c8c8c• #ff3535Loading, please wait..."
  item:
    material: GOLD_INGOT
    name: "#2CCED2<bold>ᴄʟᴀɪᴍ ᴍᴏɴᴇʏ"
    lore:
      - ""
      - "#92ffffPending money#8c8c8c: #2CCED2%pending_total%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto claim your money"
```

**Exemple multi-économie :**

```yaml
claim-money:
  type: ZAUCTIONHOUSE_CLAIM
  slot: 48
  loading-item:
    material: CLOCK
    name: "#2CCED2<bold>ᴄʟᴀɪᴍ ᴍᴏɴᴇʏ"
    lore:
      - "#8c8c8c• #ff3535Loading, please wait..."
  item:
    material: GOLD_INGOT
    name: "#2CCED2<bold>ᴄʟᴀɪᴍ ᴍᴏɴᴇʏ"
    lore:
      - ""
      - "#92ffffVault#8c8c8c: #2CCED2%pending_vault%"
      - "#92ffffTokens#8c8c8c: #2CCED2%pending_tokens%"
      - "#92ffffTotal#8c8c8c: #2CCED2%pending_total%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto claim your money"
```

---

## Boutons de Tri

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_CHANGE_SORT`](#zauctionhouse_change_sort) | Change l'ordre de tri des objets en vente | [Enchères](./auction) |
| [`ZAUCTIONHOUSE_HISTORY_SORT`](#zauctionhouse_history_sort) | Change l'ordre de tri de l'historique | [Historique](./history) |

---

### ZAUCTIONHOUSE_CHANGE_SORT

Parcourt les options de tri disponibles pour l'hôtel des ventes.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `sorts` | Liste | Options de tri disponibles |
| `enable-text` | Chaîne | Format pour l'option de tri sélectionnée |
| `disable-text` | Chaîne | Format pour les options de tri non sélectionnées |
| `loading-item` | Item | Affiché pendant le tri |
| `item` | Item | Apparence du bouton |

**Options de tri :**
- `DECREASING_DATE` - Plus récent en premier
- `INCREASING_DATE` - Plus ancien en premier
- `DECREASING_PRICE` - Plus cher en premier
- `INCREASING_PRICE` - Moins cher en premier

**Exemple :**

```yaml
change-sort:
  type: ZAUCTIONHOUSE_CHANGE_SORT
  slot: 52
  sorts:
    - DECREASING_DATE
    - DECREASING_PRICE
    - ASCENDING_DATE
    - ASCENDING_PRICE
  enable-text: ' #F27438➜ %sorting%'
  disable-text: ' #76CDCD➜ %sorting%'
  loading-item:
    material: HOPPER
    name: "#2CCED2<bold>sᴏʀᴛ ᴛʏᴘᴇ"
    lore:
      - "#8c8c8c• #ff3535Loading, please wait"
  item:
    material: HOPPER
    name: "#2CCED2<bold>sᴏʀᴛ ᴛʏᴘᴇ"
    lore:
      - "#92ffffAvailable sort types:"
      - "%DECREASING_DATE%"
      - "%DECREASING_PRICE%"
      - "%ASCENDING_DATE%"
      - "%ASCENDING_PRICE%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto change the sort type"
```

---

### ZAUCTIONHOUSE_HISTORY_SORT

Parcourt les options de tri pour l'historique des ventes.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `sorts` | Liste | Options de tri disponibles |
| `sort-names` | Map | Noms d'affichage pour les options de tri |
| `enable-text` | Chaîne | Format pour l'option de tri sélectionnée |
| `disable-text` | Chaîne | Format pour les options de tri non sélectionnées |
| `item` | Item | Apparence du bouton |

**Options de tri :**
- `DATE_DESC` - Plus récent en premier
- `DATE_ASC` - Plus ancien en premier
- `PRICE_DESC` - Prix le plus élevé en premier
- `PRICE_ASC` - Prix le plus bas en premier
- `BUYER_ASC` - Nom de l'acheteur A-Z
- `BUYER_DESC` - Nom de l'acheteur Z-A

**Exemple :**

```yaml
sort:
  type: ZAUCTIONHOUSE_HISTORY_SORT
  slot: 51
  enable-text: ' #F27438➜ %sorting%'
  disable-text: ' #76CDCD➜ %sorting%'
  sorts:
    - DATE_DESC
    - DATE_ASC
    - PRICE_DESC
    - PRICE_ASC
  sort-names:
    DATE_DESC: "Newest First"
    DATE_ASC: "Oldest First"
    PRICE_DESC: "Highest Price"
    PRICE_ASC: "Lowest Price"
  item:
    material: HOPPER
    name: "#2CCED2<bold>sᴏʀᴛ"
    lore:
      - "#92ffffAvailable sort types:"
      - "%DATE_DESC%"
      - "%DATE_ASC%"
      - "%PRICE_DESC%"
      - "%PRICE_ASC%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto change the sort type"
```

---

## Boutons de l'Inventaire de Vente

Ces boutons sont utilisés dans l'inventaire de vente.

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_SELL_SHOW_ITEM`](#zauctionhouse_sell_show_item) | Affiche les objets sélectionnés | [Vente](./sell) |
| [`ZAUCTIONHOUSE_SELL_PRICE`](#zauctionhouse_sell_price) | Ajuste le prix de mise en vente | [Vente](./sell) |
| [`ZAUCTIONHOUSE_SELL_ECONOMY`](#zauctionhouse_sell_economy) | Sélectionne le type d'économie | [Vente](./sell) |
| [`ZAUCTIONHOUSE_SELL_CONFIRM`](#zauctionhouse_sell_confirm) | Confirme la vente | [Vente](./sell) |
| [`ZAUCTIONHOUSE_SELL_CANCEL`](#zauctionhouse_sell_cancel) | Annule la vente | [Vente](./sell) |

---

### ZAUCTIONHOUSE_SELL_SHOW_ITEM

Affiche les objets sélectionnés pour la vente.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements pour l'affichage des objets |
| `empty-slot` | Nombre | Emplacement pour le placeholder "aucun objet" |
| `item` | Item | Placeholder quand aucun objet n'est sélectionné |

**Exemple :**

```yaml
show-item:
  type: ZAUCTIONHOUSE_SELL_SHOW_ITEM
  slots:
    - 9-44
  empty-slot: 22
  item:
    material: BARRIER
    name: "#ff0000<bold>No Item Selected"
    lore:
      - ""
      - "#8c8c8cHold an item in your hand"
      - "#8c8c8cor select items from your inventory"
```

---

### ZAUCTIONHOUSE_SELL_PRICE

Ajuste le prix de mise en vente avec différents montants par type de clic.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `amounts` | Map | Changements de prix par type de clic |
| `item` | Item | Apparence du bouton |

**Types de clic :**
- `left-click` - Clic gauche classique
- `right-click` - Clic droit classique
- `shift-left-click` - Maj + clic gauche
- `shift-right-click` - Maj + clic droit

**Placeholders :**
- `%price%` - Prix de mise en vente actuel

**Exemple (Diminuer) :**

```yaml
price-decrease:
  type: ZAUCTIONHOUSE_SELL_PRICE
  slot: 48
  amounts:
    left-click: -500
    right-click: -100
    shift-left-click: -1000
    shift-right-click: -2500
  item:
    url: eyJ0ZXh0dXJlcy...
    name: "#ff3333-1,000"
    lore:
      - ""
      - "<white>Current price#8c8c8c: #2CCED2%price%"
      - ""
      - "#8c8c8c• #92ffffLeft click#8c8c8c: -500"
      - "#8c8c8c• #92ffffRight click#8c8c8c: -100"
      - "#8c8c8c• #92ffffShift+Left#8c8c8c: -1,000"
      - "#8c8c8c• #92ffffShift+Right#8c8c8c: -2,500"
```

**Exemple (Augmenter) :**

```yaml
price-increase:
  type: ZAUCTIONHOUSE_SELL_PRICE
  slot: 50
  amounts:
    left-click: 500
    right-click: 100
    shift-left-click: 1000
    shift-right-click: 2500
  item:
    url: eyJ0ZXh0dXJlcy...
    name: '#00cc00+1,000'
    lore:
      - '<white>Current price#8c8c8c: #2CCED2%price%'
      - ''
      - '#8c8c8c• #92ffffLeft click#8c8c8c: +500'
      - '#8c8c8c• #92ffffRight click#8c8c8c: +100'
      - '#8c8c8c• #92ffffShift+Left#8c8c8c: +1,000'
      - '#8c8c8c• #92ffffShift+Right#8c8c8c: +2,500'
```

---

### ZAUCTIONHOUSE_SELL_ECONOMY

Parcourt les économies disponibles.

Avec l'option `economy`, le bouton ne fait plus défiler les économies : un clic sélectionne cette économie. Ajoutez un bouton par économie pour que le joueur choisisse directement.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |
| `economy` | Texte | Optionnel. Économie sélectionnée au clic au lieu de faire défiler (nom dans `economies.yml`) |

**Placeholders :**
- `%economy%` - Nom d'affichage de l'économie (celle du bouton avec `economy`, sinon celle sélectionnée)
- `%economy_name%` - Nom interne de cette économie
- `%price%` - Prix de mise en vente formaté dans cette économie
- `%selected%` - `true` quand cette économie est celle sélectionnée

**Exemple :**

```yaml
select-economy:
  type: ZAUCTIONHOUSE_SELL_ECONOMY
  slot: 49
  item:
    url: eyJ0ZXh0dXJlcy...
    name: "#ffd700<bold>Economy"
    lore:
      - ""
      - "<white>Current#8c8c8c: #2CCED2%economy%"
      - ""
      - "#8c8c8c• #92ffffLeft click#8c8c8c: Next economy"
      - "#8c8c8c• #92ffffRight click#8c8c8c: Previous economy"
```

**Un bouton par économie :**

```yaml
select-money:
  type: ZAUCTIONHOUSE_SELL_ECONOMY
  economy: vault
  slot: 48
  item:
    material: GOLD_INGOT
    name: "#ffd700<bold>Argent"
    lore:
      - "<white>Prix#8c8c8c: #2CCED2%price%"
      - "<white>Sélectionnée#8c8c8c: #2CCED2%selected%"

select-levels:
  type: ZAUCTIONHOUSE_SELL_ECONOMY
  economy: level
  slot: 50
  item:
    material: EXPERIENCE_BOTTLE
    name: "#7cfc00<bold>Niveaux"
    lore:
      - "<white>Prix#8c8c8c: #2CCED2%price%"
      - "<white>Sélectionnée#8c8c8c: #2CCED2%selected%"
```

---

### ZAUCTIONHOUSE_SELL_CONFIRM

Confirme la vente et met les objets en vente.

Avec l'option `economy`, le bouton vend toujours avec cette économie, quelle que soit l'économie sélectionnée : un bouton de confirmation par économie met l'objet en vente en un clic. Les limites de prix de cette économie s'appliquent : un prix hors limites est refusé. Si l'économie n'existe pas, un avertissement est affiché au chargement de l'inventaire et le clic envoie `sell-error-economy`.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |
| `economy` | Texte | Optionnel. Vend toujours avec cette économie (nom dans `economies.yml`) |

**Placeholders :**
- `%economy%` - Économie de la vente (celle du bouton avec `economy`, sinon celle sélectionnée)
- `%economy_name%` - Nom interne de cette économie
- `%price%` - Prix de mise en vente
- `%item_count%` - Nombre d'objets

**Exemple :**

```yaml
confirm:
  type: ZAUCTIONHOUSE_SELL_CONFIRM
  slot: 53
  item:
    material: LIME_STAINED_GLASS_PANE
    name: "#00ff00<bold>CONFIRM SALE"
    lore:
      - ""
      - "<white>Economy#8c8c8c: #2CCED2%economy%"
      - "<white>Price#8c8c8c: #2CCED2%price%"
      - "<white>Items#8c8c8c: #2CCED2%item_count%"
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto confirm the sale"
```

**Un bouton de confirmation par économie :**

```yaml
sell-for-money:
  type: ZAUCTIONHOUSE_SELL_CONFIRM
  economy: vault
  slot: 52
  item:
    material: GOLD_INGOT
    name: "#00ff00<bold>Vendre pour %price%"

sell-for-levels:
  type: ZAUCTIONHOUSE_SELL_CONFIRM
  economy: level
  slot: 53
  item:
    material: EXPERIENCE_BOTTLE
    name: "#00ff00<bold>Vendre pour %price%"
```

---

### ZAUCTIONHOUSE_SELL_CANCEL

Annule la vente et renvoie les objets au joueur.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
cancel:
  type: ZAUCTIONHOUSE_SELL_CANCEL
  slot: 45
  item:
    material: RED_STAINED_GLASS_PANE
    name: "#ff0000<bold>CANCEL"
    lore:
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto cancel and return items"
```

---

## Boutons de Confirmation

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_CONFIRM_PURCHASE`](#zauctionhouse_confirm_purchase) | Confirme un achat | [Confirmation d'Achat](./purchase-confirm) |
| [`ZAUCTIONHOUSE_CONFIRM_REMOVE_LISTED`](#zauctionhouse_confirm_remove_listed) | Confirme le retrait d'une annonce | [Confirmation de Retrait](./remove-confirm) |
| [`ZAUCTIONHOUSE_SHOW`](#zauctionhouse_show) | Affiche l'objet de l'enchère | [Confirmations](./purchase-confirm) |

---

### ZAUCTIONHOUSE_CONFIRM_PURCHASE

Confirme l'achat d'un objet.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements du bouton (zone de clic plus grande) |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
confirm:
  type: ZAUCTIONHOUSE_CONFIRM_PURCHASE
  slots:
    - 0-2
    - 9-11
    - 18-20
  item:
    material: GREEN_STAINED_GLASS_PANE
    name: "#2CCED2<bold>ᴘᴜʀᴄʜᴀsᴇ"
    lore:
      - "#92ffffPurchase this item."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto purchase"
```

---

### ZAUCTIONHOUSE_CONFIRM_REMOVE_LISTED

Confirme le retrait d'un objet de la vente.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements du bouton |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
remove:
  type: ZAUCTIONHOUSE_CONFIRM_REMOVE_LISTED
  slots:
    - 0-2
    - 9-11
    - 18-20
  item:
    material: GREEN_STAINED_GLASS_PANE
    name: "#2CCED2<bold>ʀᴇᴍᴏᴠᴇ"
    lore:
      - "#92ffffRemove this item."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto remove"
```

---

### ZAUCTIONHOUSE_SHOW

Affiche l'objet de l'enchère en cours de confirmation.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position d'affichage |

**Exemple :**

```yaml
show:
  type: ZAUCTIONHOUSE_SHOW
  slot: 13
```

---

## Boutons de Contenu de Conteneurs

Ces boutons affichent le contenu des objets conteneurs (boîtes de shulker, AxShulkers, etc.). Le système est extensible via l'API `ItemContentProvider`, permettant aux plugins d'enregistrer des types de conteneurs personnalisés.

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_SHULKER_OPEN`](#zauctionhouse_shulker_open) | Ouvre le visualiseur de contenu du conteneur | [Confirmations](./purchase-confirm) |
| [`ZAUCTIONHOUSE_SHULKER_CONTENT`](#zauctionhouse_shulker_content) | Affiche le contenu du conteneur | [Contenu Shulker](./shulker-content) |
| [`ZAUCTIONHOUSE_SHULKER_INFO`](#zauctionhouse_shulker_info) | Affiche les informations du conteneur | [Contenu Shulker](./shulker-content) |
| [`ZAUCTIONHOUSE_SHULKER_NAVIGATION`](#zauctionhouse_shulker_navigation) | Navigue entre les conteneurs | [Contenu Shulker](./shulker-content) |

**Types de conteneurs supportés :**
- **Boîtes de shulker vanilla** - intégré, aucun plugin supplémentaire requis
- **AxShulkers** - nécessite le plugin [AxShulkers](https://www.spigotmc.org/resources/axshulkers-open-shulker-boxes-anywhere.112178/)

Les plugins externes peuvent enregistrer des types de conteneurs supplémentaires via l'API :
```java
AuctionPlugin api = getServer().getServicesManager().load(AuctionPlugin.class);
api.getItemContentManager().registerProvider(new MyCustomContentProvider());
```

---

### ZAUCTIONHOUSE_SHULKER_OPEN

Ouvre l'aperçu du contenu du conteneur. Visible uniquement quand l'objet contient des objets conteneurs reconnus (boîtes de shulker, AxShulkers, etc.).

Le même aperçu peut aussi être ouvert directement depuis l'hôtel des ventes avec un clic droit sur l'annonce, sans passer par la confirmation d'achat : voir [Aperçu des conteneurs](../configuration/config#aperçu-des-conteneurs).

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
shulker:
  type: ZAUCTIONHOUSE_SHULKER_OPEN
  slot: 4
  item:
    material: SHULKER_BOX
    name: "#2CCED2<bold>ᴠɪᴇᴡ sʜᴜʟᴋᴇʀ ᴄᴏɴᴛᴇɴᴛ"
    lore:
      - "#92ffffView the content of shulker boxes."
      - ""
      - "#8c8c8c• #2CCED2Click #92ffffto view content"
```

---

### ZAUCTIONHOUSE_SHULKER_CONTENT

Affiche le contenu de la boîte de shulker actuelle.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements pour l'affichage du contenu |

**Exemple :**

```yaml
content:
  type: ZAUCTIONHOUSE_SHULKER_CONTENT
  slots:
    - 9-17
    - 18-26
    - 27-35
    - 36-44
```

---

### ZAUCTIONHOUSE_SHULKER_INFO

Affiche des informations sur le shulker actuel.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Placeholders :**
- `%shulker_current%` - Numéro du shulker actuel
- `%shulker_total%` - Nombre total de shulkers

**Exemple :**

```yaml
shulker-info:
  type: ZAUCTIONHOUSE_SHULKER_INFO
  slot: 4
  item:
    material: SHULKER_BOX
    name: "#2CCED2<bold>sʜᴜʟᴋᴇʀ ʙᴏx"
    lore:
      - "#92ffffViewing shulker #2CCED2%shulker_current% #92ffffof #2CCED2%shulker_total%"
```

---

### ZAUCTIONHOUSE_SHULKER_NAVIGATION

Navigue entre les shulkers dans les ventes en lot.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `direction` | Chaîne | `previous` ou `next` |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
previous:
  type: ZAUCTIONHOUSE_SHULKER_NAVIGATION
  direction: previous
  slot: 48
  item:
    material: ARROW
    name: "#2CCED2<bold>ᴘʀᴇᴠɪᴏᴜs sʜᴜʟᴋᴇʀ"
    lore:
      - "#92ffffView the previous shulker box."

next:
  type: ZAUCTIONHOUSE_SHULKER_NAVIGATION
  direction: next
  slot: 50
  item:
    material: ARROW
    name: "#2CCED2<bold>ɴᴇxᴛ sʜᴜʟᴋᴇʀ"
    lore:
      - "#92ffffView the next shulker box."
```

---

## Boutons d'Objets en Lot

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_ITEM_CONTENT`](#zauctionhouse_item_content) | Affiche tous les objets d'une vente en lot | [Confirmation d'Achat d'Inventaire](./purchase-inventory-confirm), [Confirmation de Retrait d'Inventaire](./remove-inventory-confirm) |

---

### ZAUCTIONHOUSE_ITEM_CONTENT

Affiche tous les objets d'une vente en lot. Utilisé dans les inventaires de confirmation pour les achats et retraits en lot.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements pour l'affichage des objets |

**Exemple :**

```yaml
item-content:
  type: ZAUCTIONHOUSE_ITEM_CONTENT
  slots:
    - 9-44
```

---

## Boutons Récupérer Tout

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_REMOVE_ALL_EXPIRED`](#zauctionhouse_remove_all_expired) | Récupère tous les objets expirés d'un coup | [Objets Expirés](./expired-items) |
| [`ZAUCTIONHOUSE_REMOVE_ALL_SELLING`](#zauctionhouse_remove_all_selling) | Récupère tous les objets en vente d'un coup | [Objets en Vente](./selling-items) |
| [`ZAUCTIONHOUSE_REMOVE_ALL_PURCHASED`](#zauctionhouse_remove_all_purchased) | Récupère tous les objets achetés d'un coup | [Objets Achetés](./purchased-items) |

---

### ZAUCTIONHOUSE_REMOVE_ALL_EXPIRED

Récupère tous les objets expirés d'un coup. Les objets sont donnés un par un et le processus s'arrête lorsque l'inventaire du joueur est plein (si `player-inventory-must-have-free-space` est activé sous `remove-expired-item` dans `config.yml`).

**Exemple :**

```yaml
remove-all:
  type: ZAUCTIONHOUSE_REMOVE_ALL_EXPIRED
  is-permanent: true
  slot: 47
  item:
    material: CHEST
    name: "#2CCED2<bold>Tout Récupérer"
    lore:
      - "#92ffffRécupérer tous les objets expirés."
      - ""
      - "#8c8c8c• #2CCED2Cliquez #92ffffpour tout récupérer"
```

---

### ZAUCTIONHOUSE_REMOVE_ALL_SELLING

Récupère tous les objets en vente d'un coup. Annule les annonces et renvoie les objets au joueur. Les objets en cours d'achat par un autre joueur sont ignorés.

**Exemple :**

```yaml
remove-all:
  type: ZAUCTIONHOUSE_REMOVE_ALL_SELLING
  is-permanent: true
  slot: 47
  item:
    material: CHEST
    name: "#2CCED2<bold>Tout Récupérer"
    lore:
      - "#92ffffRécupérer tous les objets en vente."
      - ""
      - "#8c8c8c• #2CCED2Cliquez #92ffffpour tout récupérer"
```

---

### ZAUCTIONHOUSE_REMOVE_ALL_PURCHASED

Récupère tous les objets achetés d'un coup. Les objets sont donnés un par un et le processus s'arrête lorsque l'inventaire du joueur est plein (si `player-inventory-must-have-free-space` est activé sous `purchased-item` dans `config.yml`).

**Exemple :**

```yaml
remove-all:
  type: ZAUCTIONHOUSE_REMOVE_ALL_PURCHASED
  is-permanent: true
  slot: 47
  item:
    material: CHEST
    name: "#2CCED2<bold>Tout Récupérer"
    lore:
      - "#92ffffRécupérer tous les objets achetés."
      - ""
      - "#8c8c8c• #2CCED2Cliquez #92ffffpour tout récupérer"
```

---

## Boutons Administrateur

### Boutons de Navigation

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_ADMIN_HISTORY_MAIN`](#zauctionhouse_admin_history_main) | Affiche les informations du joueur ciblé | [Historique Admin](./admin/admin-history) |
| [`ZAUCTIONHOUSE_ADMIN_HISTORY_EXPIRED`](#zauctionhouse_admin_history_expired) | Ouvre les objets expirés de la cible | [Historique Admin](./admin/admin-history) |
| [`ZAUCTIONHOUSE_ADMIN_HISTORY_PURCHASED`](#zauctionhouse_admin_history_purchased) | Ouvre les objets achetés de la cible | [Historique Admin](./admin/admin-history) |
| [`ZAUCTIONHOUSE_ADMIN_HISTORY_SELLING`](#zauctionhouse_admin_history_selling) | Ouvre les objets en vente de la cible | [Historique Admin](./admin/admin-history) |
| [`ZAUCTIONHOUSE_ADMIN_HISTORY_LOGS`](#zauctionhouse_admin_history_logs) | Ouvre les journaux d'actions de la cible | [Historique Admin](./admin/admin-history) |
| [`ZAUCTIONHOUSE_ADMIN_HISTORY_TRANSACTIONS`](#zauctionhouse_admin_history_transactions) | Ouvre les transactions de la cible | [Historique Admin](./admin/admin-history) |
| [`ZAUCTIONHOUSE_ADMIN_MAIN`](#zauctionhouse_admin_main) | Ouvre (et actualise) l'annuaire admin des joueurs | [Annuaire Admin des Joueurs](./admin/admin-main), [Historique Admin](./admin/admin-history) |

### Boutons de l'Annuaire des Joueurs

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_ADMIN_PLAYERS`](#zauctionhouse_admin_players) | Liste paginée des joueurs ayant une activité | [Annuaire Admin des Joueurs](./admin/admin-main) |
| [`ZAUCTIONHOUSE_ADMIN_PLAYERS_SORT`](#zauctionhouse_admin_players_sort) | Change le tri de la liste des joueurs | [Annuaire Admin des Joueurs](./admin/admin-main) |

### Boutons de Retrait Admin

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| [`ZAUCTIONHOUSE_ADMIN_REMOVE_CONFIRM`](#zauctionhouse_admin_remove_confirm) | Confirme le retrait d'une annonce | [Confirmation de Retrait Admin](./admin/admin-remove-confirm) |
| [`ZAUCTIONHOUSE_ADMIN_REMOVE_NOTIFY`](#zauctionhouse_admin_remove_notify) | Active/désactive la notification du vendeur | [Confirmation de Retrait Admin](./admin/admin-remove-confirm) |
| [`ZAUCTIONHOUSE_ADMIN_REMOVE_EXPIRE`](#zauctionhouse_admin_remove_expire) | Active/désactive l'envoi de l'objet dans les expirés du vendeur | [Confirmation de Retrait Admin](./admin/admin-remove-confirm) |
| [`ZAUCTIONHOUSE_ADMIN_REMOVE_COPY`](#zauctionhouse_admin_remove_copy) | Active/désactive la remise de l'objet à l'administrateur | [Confirmation de Retrait Admin](./admin/admin-remove-confirm) |

### Boutons d'Affichage des Objets

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| `ZAUCTIONHOUSE_ADMIN_SELLING_ITEMS` | Affiche les objets en vente de la cible | [Objets en Vente Admin](./admin/admin-selling-items) |
| `ZAUCTIONHOUSE_ADMIN_EXPIRED_ITEMS` | Affiche les objets expirés de la cible | [Objets Expirés Admin](./admin/admin-expired-items) |
| `ZAUCTIONHOUSE_ADMIN_PURCHASED_ITEMS` | Affiche les objets achetés de la cible | [Objets Achetés Admin](./admin/admin-purchased-items) |
| `ZAUCTIONHOUSE_ADMIN_LOGS` | Affiche les journaux d'actions | [Journaux Admin](./admin/admin-logs) |
| `ZAUCTIONHOUSE_ADMIN_TRANSACTIONS` | Affiche les transactions | [Transactions Admin](./admin/admin-transactions) |

### Boutons de Filtre

| Type | Description | Utilisé dans |
|------|-------------|--------------|
| `ZAUCTIONHOUSE_ADMIN_LOGS_FILTER_TYPE` | Filtre les journaux par type d'action | [Journaux Admin](./admin/admin-logs) |
| `ZAUCTIONHOUSE_ADMIN_LOGS_FILTER_DATE` | Filtre les journaux par période | [Journaux Admin](./admin/admin-logs) |
| `ZAUCTIONHOUSE_ADMIN_TRANSACTIONS_FILTER_STATUS` | Filtre les transactions par statut | [Transactions Admin](./admin/admin-transactions) |
| `ZAUCTIONHOUSE_ADMIN_TRANSACTIONS_FILTER_DATE` | Filtre les transactions par date | [Transactions Admin](./admin/admin-transactions) |

---

### ZAUCTIONHOUSE_ADMIN_HISTORY_MAIN

Affiche les informations du joueur ciblé (tête du joueur).

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
target:
  type: ZAUCTIONHOUSE_ADMIN_HISTORY_MAIN
  slot: 13
  item:
    player-head: '%target%'
    name: '#2CCED2<bold>%target%'
```

---

### ZAUCTIONHOUSE_ADMIN_HISTORY_EXPIRED

Ouvre l'inventaire admin des objets expirés pour le joueur ciblé.

**Placeholders :**
- `%target%` - Nom du joueur ciblé
- `%expired-items%` - Nombre d'objets expirés
- `%s%` - Suffixe de pluralisation

---

### ZAUCTIONHOUSE_ADMIN_HISTORY_PURCHASED

Ouvre l'inventaire admin des objets achetés pour le joueur ciblé.

**Placeholders :**
- `%target%` - Nom du joueur ciblé
- `%purchased-items%` - Nombre d'objets achetés
- `%s%` - Suffixe de pluralisation

---

### ZAUCTIONHOUSE_ADMIN_HISTORY_SELLING

Ouvre l'inventaire admin des objets en vente pour le joueur ciblé.

**Placeholders :**
- `%target%` - Nom du joueur ciblé
- `%selling-items%` - Nombre d'objets en vente
- `%s%` - Suffixe de pluralisation

---

### ZAUCTIONHOUSE_ADMIN_HISTORY_LOGS

Ouvre l'inventaire admin des journaux d'actions pour le joueur ciblé.

---

### ZAUCTIONHOUSE_ADMIN_HISTORY_TRANSACTIONS

Ouvre l'inventaire admin des transactions pour le joueur ciblé.

---

### ZAUCTIONHOUSE_ADMIN_LOGS_FILTER_TYPE

Parcourt les filtres de type de journal.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `types` | Liste | Types de journaux disponibles pour le filtre |
| `type-names` | Map | Noms d'affichage pour chaque type |
| `enable-text` | Chaîne | Format pour le type sélectionné |
| `disable-text` | Chaîne | Format pour les types non sélectionnés |
| `all-types-name` | Chaîne | Nom d'affichage pour l'option "tous" |

**Types de journaux :**
- `SALE` - L'objet a été mis en vente
- `PURCHASE` - L'objet a été acheté
- `REMOVE_LISTED` - L'objet a été retiré de la liste active
- `REMOVE_SELLING` - L'objet a été récupéré de l'inventaire de vente
- `REMOVE_EXPIRED` - L'objet a été récupéré de l'inventaire des expirés
- `REMOVE_PURCHASED` - L'objet a été récupéré de l'inventaire des achats
- `ADMIN_REMOVE` - Annonce retirée par un administrateur depuis la [confirmation de retrait admin](./admin/admin-remove-confirm)

Si `types` est vide ou absent, tous les types de logs sont disponibles. Le fichier `admin-logs.yml` par défaut ne liste pas `ADMIN_REMOVE` : ajoutez-le à `types` (et `%ADMIN_REMOVE%` au lore) pour pouvoir filtrer dessus.

---

### ZAUCTIONHOUSE_ADMIN_LOGS_FILTER_DATE

Parcourt les filtres de période.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `filters` | Liste | Filtres de date disponibles |
| `filter-names` | Map | Noms d'affichage pour chaque filtre |
| `enable-text` | Chaîne | Format pour le filtre sélectionné |
| `disable-text` | Chaîne | Format pour les filtres non sélectionnés |

**Filtres de date :**
- `ALL` - Toute la période
- `TODAY` - Aujourd'hui uniquement
- `THIS_WEEK` - 7 derniers jours
- `THIS_MONTH` - 30 derniers jours
- `THIS_YEAR` - 365 derniers jours

---

### ZAUCTIONHOUSE_ADMIN_TRANSACTIONS_FILTER_STATUS

Parcourt les filtres de statut de transaction.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `statuses` | Liste | Statuts disponibles |
| `status-names` | Map | Noms d'affichage pour chaque statut |
| `enable-text` | Chaîne | Format pour le statut sélectionné |
| `disable-text` | Chaîne | Format pour les statuts non sélectionnés |
| `all-statuses-name` | Chaîne | Nom d'affichage pour l'option "tous" |

**Statuts :**
- `PENDING` - Argent pas encore réclamé
- `RETRIEVED` - Argent réclamé

---

### ZAUCTIONHOUSE_ADMIN_TRANSACTIONS_FILTER_DATE

Parcourt les filtres de période pour les transactions.

**Configuration :**

Identique à [`ZAUCTIONHOUSE_ADMIN_LOGS_FILTER_DATE`](#zauctionhouse_admin_logs_filter_date).

---

### ZAUCTIONHOUSE_ADMIN_MAIN

Ouvre l'[annuaire admin des joueurs](./admin/admin-main) (`admin-main.yml`). Les données des joueurs sont toujours rechargées au clic : le même bouton sert donc de bouton **Actualiser** dans l'annuaire et de bouton **Tous les joueurs** dans l'[Historique Admin](./admin/admin-history).

Nécessite la permission `zauctionhouse.admin.items`.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `item` | Item | Apparence du bouton |

**Exemple :**

```yaml
refresh:
  type: ZAUCTIONHOUSE_ADMIN_MAIN
  slot: 45
  item:
    material: SUNFLOWER
    name: "#2CCED2Actualiser"
```

---

### ZAUCTIONHOUSE_ADMIN_PLAYERS

Liste paginée de tous les joueurs ayant une activité dans l'hôtel des ventes (annonces, achats, logs ou transactions). Chaque entrée est construite à partir de l'`item` du bouton, avec les placeholders ci-dessous. Un clic sur une entrée ouvre l'[Historique Admin](./admin/admin-history) de ce joueur.

Les données sont chargées de manière asynchrone par une seule requête SQL (le contenu des objets n'est pas chargé), puis l'inventaire se rafraîchit tout seul.

Nécessite la permission `zauctionhouse.admin.items`.

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slots` | Liste | Emplacements où les joueurs sont affichés |
| `item` | Item | Apparence de chaque entrée joueur |
| `else` | Bouton | Bouton affiché quand aucun joueur n'a d'activité |

**Placeholders :**
- `%target%` - Nom du joueur
- `%listed%` - Nombre d'annonces du joueur actuellement en vente (non expirées)
- `%sold%` - Nombre de logs `PURCHASE` où le joueur est le vendeur
- `%purchased%` - Nombre de logs `PURCHASE` où le joueur est l'acheteur (inclut les achats historiques)

**Exemple :**

```yaml
players:
  type: ZAUCTIONHOUSE_ADMIN_PLAYERS
  slots:
    - 0-44
  item:
    material: PLAYER_HEAD
    player-head: "%target%"
    name: "#2CCED2%target%"
    lore:
      - "#92ffffEn vente: #2CCED2%listed%"
      - "#92ffffVendus: #2CCED2%sold%"
      - "#92ffffAchetés: #2CCED2%purchased%"
      - ""
      - "#92ffffCliquez pour consulter son historique"
  else:
    item:
      material: BARRIER
      name: "#ff5555Aucun historique"
    slot: 22
```

---

### ZAUCTIONHOUSE_ADMIN_PLAYERS_SORT

Change l'ordre de tri de [`ZAUCTIONHOUSE_ADMIN_PLAYERS`](#zauctionhouse_admin_players). **Clic gauche** pour le tri suivant, **clic droit** pour le tri précédent.

| Ordre | Tri |
|-------|-----|
| 1 | Nom (A-Z) |
| 2 | En vente (décroissant) |
| 3 | Vendus (décroissant) |
| 4 | Achetés (décroissant) |

**Placeholders :**
- `%name-color%`, `%listed-color%`, `%sold-color%`, `%purchased-color%` - `#2CCED2` pour le tri actif, `#8c8c8c` sinon

**Exemple :**

```yaml
sort:
  type: ZAUCTIONHOUSE_ADMIN_PLAYERS_SORT
  slot: 49
  item:
    material: HOPPER
    name: "#2CCED2Trier les joueurs"
    lore:
      - "%name-color%• Nom"
      - "%listed-color%• En vente (décroissant)"
      - "%sold-color%• Vendus (décroissant)"
      - "%purchased-color%• Achetés (décroissant)"
      - "#8c8c8cClic gauche / droit pour changer"
```

---

### ZAUCTIONHOUSE_ADMIN_REMOVE_CONFIRM

Confirme le retrait de l'annonce dans l'inventaire de [confirmation de retrait admin](./admin/admin-remove-confirm), avec les options choisies grâce aux trois boutons bascule ci-dessous.

Le retrait est compatible cluster (vérification de disponibilité, verrou, puis revalidation). Si l'objet a été vendu ou retiré entre-temps, l'administrateur reçoit le message `admin-item-not-available`. Sinon, il reçoit `admin-item-removed`, un log `ADMIN_REMOVE` est enregistré (visible dans les [Journaux Admin](./admin/admin-logs)) et l'hôtel des ventes principal se rouvre.

Nécessite la permission `zauctionhouse.admin.remove.inventory`.

**Exemple :**

```yaml
confirm:
  type: ZAUCTIONHOUSE_ADMIN_REMOVE_CONFIRM
  slot: 21
  item:
    material: LIME_CONCRETE
    name: "#2CCED2Confirmer le retrait"
```

---

### ZAUCTIONHOUSE_ADMIN_REMOVE_NOTIFY

### ZAUCTIONHOUSE_ADMIN_REMOVE_EXPIRE

### ZAUCTIONHOUSE_ADMIN_REMOVE_COPY

Boutons bascule de l'inventaire de [confirmation de retrait admin](./admin/admin-remove-confirm). Chaque clic active ou désactive l'option. Les options sont réinitialisées à chaque ouverture de l'inventaire.

| Type | Par défaut | Quand l'option est activée |
|------|------------|----------------------------|
| `ZAUCTIONHOUSE_ADMIN_REMOVE_NOTIFY` | Activé | Le vendeur reçoit le message `admin-listing-removed`. S'il est hors ligne, le message lui est envoyé à sa prochaine connexion |
| `ZAUCTIONHOUSE_ADMIN_REMOVE_EXPIRE` | Activé | L'objet est déplacé dans les objets expirés du vendeur (avec la durée normale `expire-expiration`) pour qu'il puisse le récupérer. Désactivée, l'annonce est supprimée |
| `ZAUCTIONHOUSE_ADMIN_REMOVE_COPY` | Désactivé | L'administrateur reçoit l'objet : une copie si l'expiration est activée (le vendeur garde le sien), l'objet lui-même sinon. Si l'objet ne peut pas être remis, il retourne dans les objets récupérables du vendeur au lieu d'être perdu |

**Configuration :**

| Propriété | Type | Description |
|-----------|------|-------------|
| `slot` | Nombre | Position du bouton |
| `enable-material` | Matériau | Matériau utilisé quand l'option est activée (par défaut : `PAPER`) |
| `disable-material` | Matériau | Matériau utilisé quand l'option est désactivée (par défaut : `BARRIER`) |
| `item` | Item | Apparence du bouton |

**Placeholders :**
- `%material%` - `enable-material` ou `disable-material` selon l'état (à utiliser avec `material: '%material%'`)
- `%state-color%` - `#55ff55` si activé, `#ff5555` si désactivé
- `%enabled%` - `true` ou `false`

**Exemple :**

```yaml
notify:
  type: ZAUCTIONHOUSE_ADMIN_REMOVE_NOTIFY
  enable-material: BELL
  disable-material: BARRIER
  slot: 11
  item:
    material: '%material%'
    name: "%state-color%Avertir le joueur"
    lore:
      - "#8c8c8cCliquez pour changer"
```

---

## Boutons intégrés zMenu

Ces boutons sont fournis par zMenu et fonctionnent dans tous les inventaires.

| Type | Description |
|------|-------------|
| `PREVIOUS` | Retourne à la page précédente |
| `NEXT` | Passe à la page suivante |
| `BACK` | Retourne à l'inventaire précédent |
| `inventory` | Ouvre un autre inventaire |

Consultez la [documentation zMenu](https://docs.groupez.dev/zmenu) pour plus de détails.
