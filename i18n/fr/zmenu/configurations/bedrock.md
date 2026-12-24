---
title: Formulaires Bedrock
description: Creer des formulaires natifs Bedrock Edition pour les joueurs connectes via Geyser/Floodgate
---

# Formulaires Bedrock

Les formulaires Bedrock vous permettent d'afficher des formulaires natifs Bedrock Edition aux joueurs connectes via Geyser/Floodgate. Au lieu de voir un inventaire classique a base de coffre, les joueurs Bedrock obtiennent une experience de formulaire native adaptee a leur plateforme.

<CalloutContainer type="warning">

<CalloutTitle>Prerequis</CalloutTitle>

<CalloutDescription>
Les formulaires Bedrock nécessitent **Floodgate** sur votre serveur (avec Geyser sur le serveur ou le proxy). zMenu utilise l'[API Floodgate](https://wiki.geysermc.org/floodgate/) pour détecter les joueurs Bedrock et envoyer les formulaires. Avec Geyser seul, les formulaires Bedrock sont désactivés et zMenu affiche un avertissement.
</CalloutDescription>

</CalloutContainer>

## Emplacement des fichiers

Les formulaires Bedrock sont stockés dans le dossier `plugins/zMenu/bedrock/`, sous-dossiers compris. Chaque fichier YAML représente un formulaire. Deux formulaires portant le même nom de fichier dans des sous-dossiers différents sont tous les deux chargés, et un fichier illisible au rechargement garde sa version précédente.

```
plugins/zMenu/bedrock/
├── simple-form.yml
├── modal-form.yml
└── custom-form.yml
```

## Types de formulaires

zMenu supporte trois types de formulaires Bedrock :

| Type | Description |
|------|-------------|
| `simple` | Un formulaire avec un titre, un texte optionnel et une liste de boutons |
| `modal` | Un formulaire de confirmation avec un titre, un texte et exactement 2 boutons |
| `custom` | Un formulaire avec des champs de saisie (texte, toggle, liste deroulante, curseur, label) |

## Formulaire Simple

Un formulaire simple affiche une liste de boutons sur lesquels le joueur peut cliquer. Chaque bouton peut avoir une image optionnelle.

![Formulaire Simple](/img/bedrock-3.png)

### Configuration

```yaml
type: simple
name: "Simple Form"

buttons:
  button1:
    type: "bedrock_button"
    text: "Bouton 1"
    click-requirement:
      1:
        success:
          - type: message
            messages:
              - "&aAction pour le bouton 1"
  button2:
    type: "bedrock_button"
    text: "Bouton 2"
    image-type: "URL"
    image-value: "https://github.com/GeyserMC.png?size=200"
    click-requirement:
      1:
        success:
          - type: message
            messages:
              - "&aAction pour le bouton 2"
  button3:
    type: "bedrock_button"
    text: "Bouton 3"
    image-type: "PATH"
    image-value: "textures/i/glyph_world_template.png"
    click-requirement:
      1:
        success:
          - type: message
            messages:
              - "&aAction pour le bouton 3"
```

### bedrock_button

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte du bouton affiche au joueur |
| `image-type` | String | Non | Type d'image : `URL` (image web), `PATH` (chemin de texture du resource pack) ou `NONE` (par défaut). Accepte un placeholder |
| `image-value` | String | Non | L'URL de l'image ou le chemin de la texture. Accepte des placeholders |
| `click-requirement` | Section | Non | Exigences et actions executees quand le bouton est clique |
| `view-requirement` | Section | Non | Masque le bouton aux joueurs qui ne la remplissent pas |

Le placeholder `%content%` est disponible dans les actions de clic et contient le texte de contenu du formulaire.

`image-type` peut venir d'un placeholder, résolu pour chaque joueur à l'ouverture du formulaire. Un résultat invalide donne `NONE` (pas d'image) :

```yaml
image-type: "%my_plugin_image_type%"   # gives URL, PATH or NONE
image-value: "https://example.com/%player_name%.png"
```

---

## Formulaire Modal

Un formulaire modal est un simple dialogue de confirmation avec un titre, un contenu et exactement **2 boutons**.

![Formulaire Modal](/img/bedrock-2.png)

### Configuration

```yaml
type: modal
name: "Modal Form"
content: "Bienvenue dans le contenu"

buttons:
  button1:
    type: "bedrock_modal_button"
    text: "Bouton 1"
    click-requirement:
      1:
        success:
          - type: message
            messages:
              - "Merci pour votre retour ! texte : %content%"
  button2:
    type: "bedrock_modal_button"
    text: "Bouton 2"
    click-requirement:
      1:
        success:
          - type: message
            messages:
              - "Nous sommes desoles ! Dites-nous comment nous ameliorer. %content%"
```

### bedrock_modal_button

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte du bouton |
| `click-requirement` | Section | Non | Exigences et actions executees au clic |

<CalloutContainer type="info">

<CalloutDescription>
Un formulaire modal doit avoir exactement 2 boutons. S'il y en a moins de 2, le formulaire ne se chargera pas. S'il y en a plus de 2, seuls les deux premiers seront utilises. Un bouton masqué par son `view-requirement` est affiché vide et ne fait rien.
</CalloutDescription>

</CalloutContainer>

Le placeholder `%content%` est disponible dans les actions de clic et contient le texte de contenu du formulaire.

---

## Formulaire Custom

Un formulaire custom vous permet de creer un formulaire avec differents champs de saisie. Le joueur remplit le formulaire et le soumet. Les valeurs de chaque champ sont disponibles comme placeholders en utilisant le nom de cle du bouton (`%cle%`).

![Formulaire Custom](/img/bedrock-1.png)

### Configuration

```yaml
type: custom
name: "Custom Form"

buttons:
  # Label texte (lecture seule)
  label:
    type: bedrock_label
    text: "J'adore les inventaires bedrock."
  # Saisie de texte
  text:
    type: bedrock_text
    text: "Partagez vos impressions sur notre serveur :"
    placeholder: "Ce serveur est genial parce que..."
  # Toggle (on/off)
  toggle:
    type: bedrock_toggle
    text: "Souhaitez-vous recevoir les mises a jour du serveur ?"
    initial-value: true
  # Selection deroulante
  dropdown:
    type: bedrock_dropdown
    text: "Choisissez votre mode"
    options:
      option1:
        id: "survival"
        display: "Mode Survie"
        initial: true
      option2:
        id: "creative"
        display: "Mode Creatif"
        initial: false
      option3:
        id: "adventure"
        display: "Mode Aventure"
        initial: false
      option4:
        id: "pvp"
        display: "Arene PvP"
        initial: false
  # Curseur
  slider:
    type: bedrock_slider
    text: "Combien d'heures jouez-vous par jour ?"
    start: 1
    end: 12
    step: 1
    initial-value: 3

actions:
  1:
    success:
      - type: message
        messages:
          - "Merci ! texte: %text%, toggle: %toggle%, dropdown: %dropdown%, slider: %slider%"
```

### Types de boutons de saisie

#### bedrock_label

Un label texte en lecture seule. Ne produit aucune valeur.

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte du label a afficher |

---

#### bedrock_text

Un champ de saisie de texte libre. Accepte egalement l'alias `bedrock_text_input`.

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte au-dessus de la zone |
| `placeholder` | String | Non | L'indication grise affichée tant que la zone est vide |
| `default-value` | String | Non | Le texte de départ de la zone. Accepte des placeholders |

<CalloutContainer type="info">

<CalloutTitle>Modifié en 1.2.0.0</CalloutTitle>

<CalloutDescription>
`default-value` s'affichait comme l'indication grise d'une zone vide. Il remplit maintenant la zone. Pour une indication, utilisez la nouvelle clé `placeholder`.
</CalloutDescription>

</CalloutContainer>

Ce que tape un joueur est brut : affiché exactement comme tapé dans les messages et les menus, ses codes couleur, balises MiniMessage et placeholders ne sont jamais lus.

---

#### bedrock_toggle

Un interrupteur on/off.

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte du toggle |
| `initial-value` | Boolean | Non | Etat par defaut (`true` ou `false`, defaut : `true`). Accepte un placeholder |

---

#### bedrock_dropdown

Une liste de selection deroulante.

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte de la liste deroulante |
| `options` | Section | Oui | Liste des options |

Chaque option possede :

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `id` | String | Non | La valeur de `%cle%` quand cette option est choisie. Sans `id`, la valeur est l'index de l'option (la première vaut `0`) |
| `display` | String | Oui | Le texte affiche dans la liste deroulante |
| `initial` | Boolean | Non | Si cette option est selectionnee par defaut (une seule peut etre `true`) |

---

#### bedrock_slider

Un curseur numerique.

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `text` | String | Oui | Le texte du curseur |
| `start` | Number | Non | Valeur minimum (defaut : `0`) |
| `end` | Number | Non | Valeur maximum (defaut : `100`) |
| `step` | Number | Non | Increment du pas (defaut : `1`) |
| `initial-value` | Number | Non | Valeur par defaut (par defaut : point median entre start et end) |

`start`, `end`, `step` et `initial-value` acceptent des placeholders, résolus pour chaque joueur à l'ouverture du formulaire. Un résultat invalide revient à la valeur par défaut.

```yaml
slider:
  type: bedrock_slider
  text: "How many levels do you spend?"
  start: 1
  end: "%player_level%"
  step: 1
  initial-value: 1
```

### Placeholders du formulaire custom

Dans un formulaire custom, chaque valeur de saisie est disponible comme placeholder en utilisant le nom de cle YAML du bouton. Par exemple, si vous avez un bouton avec la cle `text`, vous pouvez utiliser `%text%` dans la section actions.

Certaines saisies exposent aussi des valeurs supplementaires, avec `%cle.<valeur>%` :

| Saisie | Placeholders supplementaires |
|--------|------------------------------|
| `bedrock_slider` | `%cle.min%`, `%cle.max%`, `%cle.percent%` |
| `bedrock_dropdown` | `%cle.index%`, `%cle.count%`, `%cle.display%` (le texte de l'option choisie), `%cle.id%` (quand les options ont un `id`) |
| `bedrock_toggle` | `%cle.bool%`, `%cle.int%` (`1`/`0`), `%cle.yesno%`, `%cle.onoff%`, `%cle.not%` |

Pour un `bedrock_dropdown`, `%cle%` est l'`id` de l'option choisie. `%cle.index%` donne toujours son index.

Toutes les valeurs acceptent aussi les [modificateurs de placeholders](./placeholders#modificateurs-de-placeholders), par exemple `%text.trim.safe%`.

### Actions du formulaire custom

Contrairement aux formulaires simple et modal ou chaque bouton a son propre `click-requirement`, les formulaires custom utilisent une section `actions` partagee au niveau racine. Ces actions sont executees quand le joueur soumet le formulaire, avec toutes les valeurs de saisie disponibles comme placeholders.

---

## Boutons dynamiques

Les boutons dynamiques generent plusieurs saisies ou boutons a partir d'un seul modele, repete sur une plage numerique — pratique quand le nombre depend de donnees ou devrait autrement etre copie/colle.

Les deux types dynamiques partagent ces options :

| Option  | Type    | Description                                |
|---------|---------|--------------------------------------------|
| `start` | Integer | Premier index, inclus. Compatible placeholders. |
| `end`   | Integer | Dernier index, inclus. Compatible placeholders.  |

A l'interieur du modele repete, le placeholder `%index%` est remplace par le numero d'iteration courant.

### bedrock-dynamic-input-button

Pour les formulaires **custom**. Repete un element `input:` (`bedrock_label`, `bedrock_text`, `bedrock_toggle`, `bedrock_slider`, `bedrock_dropdown`). La valeur de chaque saisie generee est disponible via le placeholder `%<button-name>_<index>%`.

```yaml
type: custom
name: "&6Dynamic Bedrock Example"

buttons:
  # If the player types "Value A" in the first box, %dynamic_input_1% will be "Value A"
  dynamic_input:
    type: bedrock-dynamic-input-button
    start: 1
    end: 2
    input:
      type: bedrock_text
      text: "&6Enter your name #%index%:"

actions:
  1:
    success:
      - type: message
        messages:
          - "&eInput 1: &f%dynamic_input_1%"
          - "&eInput 2: &f%dynamic_input_2%"
```

### bedrock-dynamic-button

Pour les formulaires **simple**. Repete un `button:` cliquable (`bedrock_modal_button`), chacun avec ses propres actions.

```yaml
type: simple
name: "&6Dynamic Bedrock Simple Example"
content: "&7Each button shows its unique index."

buttons:
  dynamic_buttons:
    type: bedrock-dynamic-button
    start: 1
    end: 5
    button:
      type: bedrock_modal_button
      text: "&bClick Me! &e(Button #%index%)"
      actions:
        - type: MESSAGE
          messages:
            - "&aYou clicked dynamic button &6#%index%&a!"
```

Consultez les fichiers `bedrock/dynamic-bedrock-example.yml` et `bedrock/dynamic-simple-bedrock-example.yml` fournis pour des exemples complets.

---

## Options communes

Ces options sont disponibles pour tous les types de formulaires Bedrock.

### name

Le titre affiche en haut du formulaire. Supporte les codes couleur et les placeholders PlaceholderAPI.

```yaml
name: "&6&lTitre de mon formulaire"
```

---

### content

Le texte de contenu affiche dans le corps du formulaire (utilise par les types `simple` et `modal`).

```yaml
content: "Bienvenue ! Veuillez faire votre choix."
```

---

### open-requirement

Exigences qui doivent etre remplies avant que le formulaire puisse etre ouvert. Si les exigences ne sont pas remplies, le formulaire ne s'ouvrira pas.

```yaml
open-requirement:
  requirements:
    - type: permission
      permission: "server.vip"
      deny:
        - type: message
          messages:
            - "&cVous avez besoin du rang VIP pour acceder a ce formulaire !"
```

---

### open-actions

Actions executees a l'ouverture du formulaire.

```yaml
open-actions:
  - type: message
    messages:
      - "&aOuverture du formulaire..."
```

---

### close-actions

Actions executees a la fermeture du formulaire (que ce soit par soumission ou fermeture sans soumission).

```yaml
close-actions:
  - type: message
    messages:
      - "&7Formulaire ferme."
```

---

### open-with-item

Un item qui ouvre ce formulaire quand un joueur Bedrock clique avec.

```yaml
open-with-item:
  item:
    material: BOOK
    name: "&6Boutique"
```

Les options sont les mêmes que pour un [inventaire](./inventories/inventory#open-with-item) : clics, main, temps d'attente, utilisations… `page` ne fait rien. Donnez l'item avec `/zm giveopenitem <formulaire>`, ou depuis un bouton avec l'action [`open_item`](./buttons/actions#open_item).

Un joueur Java qui clique avec l'item reçoit un message et garde son utilisation. Pour un seul item commun, mettez-le sur un inventaire avec un [`inventory-replacement`](#remplacement-dinventaire) : les joueurs Java voient l'inventaire et les joueurs Bedrock le formulaire.

### settings

<CalloutContainer type="info">

<CalloutTitle>Nouveau en 1.2.0.0</CalloutTitle>

<CalloutDescription>
Les formulaires lisent une section `settings` avec les paramètres qui s'appliquent à eux. Aujourd'hui, il n'y a que `enable-toast` (exécuter les actions `toast` du formulaire). Toute autre clé empêche le formulaire de se charger.
</CalloutDescription>

</CalloutContainer>

```yaml
settings:
  enable-toast: false
```

Sans cette section, la valeur de `config.yml` est utilisée.

---

### target-player-name-placeholder

Definir un placeholder personnalise pour le nom du joueur cible, utile lors de l'ouverture du formulaire pour un autre joueur.

```yaml
target-player-name-placeholder: "%player_name%"
```

---

### view-requirement

Les boutons dans les formulaires simple et modal supportent le `view-requirement` pour afficher ou masquer conditionnellement les boutons selon des conditions, similaire aux boutons d'inventaire classiques.

---

## Remplacement d'inventaire

Vous pouvez automatiquement rediriger les joueurs Bedrock vers un formulaire Bedrock lorsqu'ils tentent d'ouvrir un inventaire classique. Cela se configure cote **inventaire classique** avec l'option `inventory-replacement`.

```yaml
# Dans votre fichier d'inventaire classique (ex : inventories/shop.yml)
name: "&6Boutique"
size: 54

inventory-replacement:
  name: "shop-form"       # Nom du fichier de formulaire Bedrock (sans .yml)
  plugin: "zMenu"         # Plugin proprietaire du formulaire Bedrock (defaut : zMenu)
  pages:                  # Optionnel : rediriger uniquement sur des pages specifiques
    - 1

items:
  # ... boutons d'inventaire classique pour les joueurs Java
```

Quand un joueur Bedrock ouvre cet inventaire, il sera automatiquement redirige vers le formulaire Bedrock specifie. Les joueurs Java verront l'inventaire classique normalement.

| Option | Type | Requis | Description |
|--------|------|--------|-------------|
| `name` | String | Oui | Le nom du fichier de formulaire Bedrock (sans `.yml`) |
| `plugin` | String | Non | Le plugin proprietaire du formulaire (defaut : `zMenu`) |
| `pages` | Liste d'entiers | Non | Rediriger uniquement sur ces pages (vide = toutes les pages) |
| `mode` | String | Non | `CUMULUS` (defaut) : ouvrir un formulaire Bedrock. `CHEST` : ouvrir un autre inventaire zMenu a la place, par exemple un menu coffre simplifie concu pour les joueurs Bedrock |

```yaml
# Rediriger les joueurs Bedrock vers un inventaire coffre plus simple au lieu d'un formulaire
inventory-replacement:
  name: "shop-bedrock"    # Un inventaire zMenu classique (inventories/shop-bedrock.yml)
  mode: CHEST
```

---

## Commandes

| Commande | Permission | Description |
|----------|------------|-------------|
| `/zm bedrock open <nom> [joueur] [afficher message]` | `zmenu.open.bedrock` | Ouvrir un formulaire Bedrock |
| `/zm bedrock reload` | `zmenu.reload.bedrock` | Recharger tous les fichiers de formulaires Bedrock |

`/zm b` fonctionne aussi. L'argument `<nom>` accepte le format `nomPlugin:nomFormulaire` ou simplement `nomFormulaire`. Le joueur doit être en ligne : sinon la commande l'indique au lieu d'ouvrir le formulaire pour l'expéditeur.

**Exemples :**
```
/zm bedrock open simple-form
/zm bedrock open zMenu:custom-form
/zm bedrock open modal-form Notch
/zm bedrock open simple-form Notch false
```

<CalloutContainer type="info">

<CalloutDescription>
Les formulaires Bedrock ne peuvent etre ouverts que pour les joueurs Bedrock (connectes via Geyser/Floodgate). Tenter d'ouvrir un formulaire pour un joueur Java affichera un message d'erreur.
</CalloutDescription>

</CalloutContainer>

---

## Action Bedrock

Vous pouvez ouvrir un formulaire Bedrock depuis une action de bouton en utilisant le type d'action `bedrock` :

```yaml
actions:
  - type: bedrock
    bedrock: "simple-form"
```

**Avec un plugin externe :**
```yaml
actions:
  - type: bedrock
    bedrock: "custom-form"
    plugin: "MonPlugin"
```

**Avec des arguments :**
```yaml
actions:
  - type: bedrock
    bedrock: "feedback"
    arguments:
      - "arg1"
      - "arg2"
```

| Option | Type | Description |
|--------|------|-------------|
| `bedrock` | String | Nom du fichier de formulaire Bedrock (sans `.yml`) |
| `plugin` | String | Nom du plugin si utilisation d'un formulaire externe |
| `arguments` | Liste | Arguments a passer |

Dans un formulaire, l'action `close` le ferme et `back` revient au menu depuis lequel il a été ouvert. `refresh`, `refresh-slot` et `set-item` n'y font rien.

---

## Prochaines etapes

- Decouvrez les [Dialogues](./dialogues) pour les popups interactives specifiques a Paper
- Configurez les [Actions](./buttons/actions) pour vos boutons
- Mettez en place les [Exigences](./requirements) pour la logique conditionnelle
