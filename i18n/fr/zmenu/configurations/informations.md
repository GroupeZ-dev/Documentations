---
title: Informations
description: Les informations essentielles pour configurer zMenu
---

# Informations de configuration

Cette page explique comment fonctionne la configuration de zMenu et les bases à connaître avant d'écrire vos premiers menus.

## Comprendre le YAML

zMenu utilise le YAML pour tous ses fichiers de configuration. Si vous découvrez le YAML, voici l'essentiel.

### Règles de base

1. **L'indentation compte** : utilisez des espaces, jamais de tabulations
2. **Espacement régulier** : 2 espaces par niveau
3. **Sensible à la casse** : `Material` est différent de `material`
4. **Un espace après les deux-points** : `key: value`, pas `key:value`

### Exemple de structure

```yaml
# This is a comment
name: "My Inventory"              # String value
size: 54                          # Number value

items:                            # Start of a section
  my-button:                      # Button name (key)
    slot: 0                       # Property of my-button
    item:                         # Nested section
      material: DIAMOND
      name: "<aqua>Diamond"
```

### Outils utiles

- **Validateur YAML** : [YAML Lint](http://www.yamllint.com/) vérifie la syntaxe de votre YAML
- **Extension VS Code** : YAML de Red Hat, pour la coloration et la validation
- **Notepad++** : éditeur léger qui gère le YAML

## Philosophie de configuration

zMenu répartit sa configuration dans plusieurs dossiers.

### Organisation des fichiers

```
plugins/zMenu/
├── config.yml                 # Paramètres globaux
├── global-placeholders.yml    # Valeurs partagées
├── lang/                      # Messages, un dossier par langue (en, fr)
├── commands/                  # Commandes personnalisées
│   └── commands.yml
├── inventories/               # Vos menus
│   ├── menu1.yml
│   └── subfolder/
│       └── menu2.yml
├── patterns/                  # Mises en page réutilisables
├── actions_patterns/          # Listes d'actions réutilisables
├── items/                     # Items personnalisés
├── animations/                # Animations de slots (zMenu+)
├── dialogs/                   # Dialogues (Paper 1.21.7+)
└── bedrock/                   # Formulaires Bedrock (Floodgate)
```

Voir [Installer zMenu](../installation) pour le contenu de chaque dossier.

### Principes clés

1. **Un inventaire par fichier** : chaque fichier YAML de `inventories/` définit un inventaire, nommé d'après son fichier (`shop.yml` s'appelle `shop`)
2. **Sous-dossiers acceptés** : rangez vos inventaires dans des sous-dossiers. Avec `enable-inventory-paths: true` dans `config.yml`, un inventaire d'un sous-dossier est nommé par son chemin (`admin/shop`), donc deux fichiers du même nom peuvent exister dans des dossiers différents
3. **Réutilisation** : utilisez les patterns et les items pour éviter les répétitions
4. **Rechargement** : utilisez `/zm reload` pour appliquer vos modifications sans redémarrer. Avec [zMenu+](../zmenu-plus), le [rechargement à chaud](../hot-reload) applique vos modifications d'inventaires dès que vous enregistrez le fichier

## Couleurs et format du texte

<CalloutContainer type="info">

<CalloutTitle>Changé en 1.2.0.0</CalloutTitle>

<CalloutDescription>
zMenu formate toujours le texte avec MiniMessage : l'ancien formateur est supprimé, et `enable-mini-message-format` dans `config.yml` ne sert plus qu'à activer ou désactiver les dialogues. Les codes couleur `&` sont toujours lus, donc vos menus existants gardent leurs couleurs.
</CalloutDescription>

</CalloutContainer>

### MiniMessage (recommandé)

Tous les textes de zMenu (noms et lores d'items, titres, messages, actions, dialogues...) sont lus en [MiniMessage](https://docs.advntr.dev/minimessage/format.html) :

```yaml
name: "<gradient:red:blue>Gradient Text</gradient>"
lore:
  - "<rainbow>Rainbow text!</rainbow>"
  - "<bold><gold>Bold gold text</gold></bold>"
  - "<click:run_command:/spawn>Click to spawn</click>"
  - "<#FF5555>Hex color"
```

### Codes couleur legacy

Les codes `&` fonctionnent toujours, seuls ou mélangés avec des balises MiniMessage :

| Code | Couleur | Code | Couleur |
|------|-------|------|-------|
| `&0` | Noir | `&8` | Gris foncé |
| `&1` | Bleu foncé | `&9` | Bleu |
| `&2` | Vert foncé | `&a` | Vert |
| `&3` | Cyan foncé | `&b` | Cyan |
| `&4` | Rouge foncé | `&c` | Rouge |
| `&5` | Violet | `&d` | Rose |
| `&6` | Or | `&e` | Jaune |
| `&7` | Gris | `&f` | Blanc |

| Code | Effet |
|------|--------|
| `&l` | Gras |
| `&o` | Italique |
| `&n` | Souligné |
| `&m` | Barré |
| `&k` | Brouillé |
| `&r` | Réinitialisation |

Les couleurs hexadécimales s'écrivent `&#rrggbb` :

```yaml
name: "&#FF5555This is red &#55FF55and this is green"
```

<CalloutContainer type="info">

<CalloutTitle>Les valeurs s'affichent telles quelles</CalloutTitle>

<CalloutDescription>
Une valeur placée dans un texte (un nom de joueur, ce qu'un joueur a tapé...) s'affiche telle qu'elle est écrite : un `<red>` ou un `&c` à l'intérieur ne colore pas le message.
</CalloutDescription>

</CalloutContainer>

## Placeholders

zMenu accepte des placeholders dans vos configurations.

### PlaceholderAPI

Tous les placeholders de PlaceholderAPI fonctionnent dans zMenu :

```yaml
name: "<gold>%player_name%'s Profile"
lore:
  - "<gray>Balance: <green>$%vault_eco_balance%"
  - "<gray>Level: <yellow>%player_level%"
```

### Placeholders intégrés de zMenu

| Placeholder | Description |
|-------------|-------------|
| `%player%` | Nom du joueur |
| `%page%` | Numéro de la page actuelle |
| `%maxPage%` ou `%max-page%` | Nombre total de pages |
| `%zmenu_player_page%` | Page actuelle |
| `%zmenu_player_max_page%` | Page maximale |

Voir la [page des placeholders](./placeholders) pour la liste complète.

## Recharger les configurations

Après vos modifications, rechargez vos configurations :

```
/zm reload                    # Reload everything
/zm reload config             # Reload config.yml, messages, patterns and animations
/zm reload inventory [name]   # Reload every inventory, or one
/zm reload command [name]     # Reload every command, or one
```

Un fichier avec une erreur est signalé dans la console et garde sa version précédente : une erreur ne casse jamais un menu qui fonctionne.

<CalloutContainer type="info">

<CalloutDescription>
Utilisez `/zm reload inventory <name>` pour tester les modifications d'un seul inventaire : c'est plus rapide que de tout recharger. La plupart des options de `config.yml` se modifient aussi avec `/zm settings`, où elles s'appliquent aussitôt.
</CalloutDescription>

</CalloutContainer>

## Erreurs courantes

### 1. Mauvaise indentation

```yaml
# Wrong
items:
my-button:
  slot: 0

# Correct
items:
  my-button:
    slot: 0
```

### 2. Guillemets manquants autour des caractères spéciaux

```yaml
# Wrong - will cause a parsing error
name: &6My Menu

# Correct
name: "&6My Menu"
```

### 3. Tabulations

Le YAML n'accepte pas les tabulations. Utilisez toujours des espaces :

```yaml
# Wrong (tabs)
items:
→ my-button:
→ → slot: 0

# Correct (spaces)
items:
  my-button:
    slot: 0
```

### 4. Clés en double

```yaml
# Wrong - the second 'slot' overwrites the first
my-button:
  slot: 0
  slot: 1

# Correct
my-button:
  slot: 0
another-button:
  slot: 1
```

## Encodage des fichiers

Enregistrez toujours vos fichiers en **UTF-8** pour gérer :
- Les caractères spéciaux
- Les textes dans d'autres langues que l'anglais
- Les symboles dans les noms et les lores

La plupart des éditeurs modernes utilisent l'UTF-8 par défaut ; vérifiez les réglages de votre éditeur si des caractères spéciaux s'affichent mal.

## Prochaines étapes

1. Découvrez les [commandes et permissions](./commands-permissions)
2. Explorez les [placeholders](./placeholders) disponibles
3. [Créez votre premier inventaire](./inventories/create-inventory)
