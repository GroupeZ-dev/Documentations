---
title: Placeholders globaux
description: Définir des valeurs utilisables dans tous les inventaires
---

# Placeholders globaux

Les placeholders globaux vous permettent de définir des valeurs à un seul endroit et de les utiliser dans tous vos menus : nom du serveur, IP, liens, prix...

## Fichier de configuration

Les placeholders globaux sont définis dans `plugins/zMenu/global-placeholders.yml`, une valeur par clé de premier niveau :

```yaml
# Version of this file. Do not change it.
config-version: 1

server-name: "My Awesome Server"
server-ip: "play.myserver.com"
discord: "discord.gg/myserver"
website: "https://myserver.com"
```

Ne modifiez pas `config-version` : zMenu s'en sert pour mettre le fichier à jour.

## Utiliser les placeholders globaux

Il existe deux façons de lire un placeholder global.

**Dans les fichiers de menu**, écrivez `%<clé>%`. La valeur est écrite dans le fichier au chargement du menu, elle fonctionne donc dans toutes les clés du menu :

```yaml
items:
  server-info:
    slot: 4
    item:
      material: BOOK
      name: "<gold><bold>%server-name%"
      lore:
        - "<gray>IP: <white>%server-ip%"
        - "<gray>Discord: <blue>%discord%"
```

**Partout** (menus, dialogues, messages, autres plugins via PlaceholderAPI), utilisez `%zmenu_global_placeholders_<clé>%` :

```yaml
lore:
  - "<gray>Website: <aqua>%zmenu_global_placeholders_website%"
```

Une clé inconnue donne le texte `global-placeholder-not-found` du fichier de messages.

## Valeurs en liste

Une valeur peut être une liste. Écrite seule sur une ligne de lore sous la forme `%<clé>%`, elle donne une ligne par élément :

```yaml
# global-placeholders.yml
rules:
  - "<gray>- Be respectful to others"
  - "<gray>- No cheating or hacking"
  - "<gray>- Have fun!"
```

```yaml
# Dans un menu
lore:
  - "<gold>Rules:"
  - "%rules%"
```

## Nommer les clés

Seules les clés de premier niveau sont lues : ne placez pas de valeur dans une sous-section et n'utilisez pas de points dans les noms de clés. Regroupez plutôt les valeurs liées avec un préfixe :

```yaml
social-discord: "discord.gg/myserver"
social-youtube: "youtube.com/myserver"

rank-vip-price: "9.99"
rank-vip-name: "<green><bold>VIP"
rank-mvp-price: "19.99"
rank-mvp-name: "<aqua><bold>MVP"
```

```yaml
# inventories/ranks.yml
items:
  vip:
    slot: 11
    item:
      material: IRON_BLOCK
      name: "%rank-vip-name%"
      lore:
        - "<gray>Price: <green>$%rank-vip-price%"

  mvp:
    slot: 13
    item:
      material: GOLD_BLOCK
      name: "%rank-mvp-name%"
      lore:
        - "<gray>Price: <green>$%rank-mvp-price%"
```

## Comparaison avec les placeholders locaux

| Caractéristique | Placeholders globaux                                   | Placeholders locaux       |
|-----------------|--------------------------------------------------------|---------------------------|
| Portée          | Tous les menus                                         | Un fichier de menu        |
| Fichier         | `global-placeholders.yml`                              | `local-placeholders` dans le fichier du menu |
| Accès           | `%clé%` dans les menus, `%zmenu_global_placeholders_clé%` partout | `%clé%`        |
| Usage           | Valeurs pour tout le serveur                           | Valeurs propres à un menu |

Un placeholder local qui a la même clé qu'un placeholder global l'emporte dans son menu, sans changer les autres menus.

```yaml
local-placeholders:
  category: "Weapons"
  discount: "20%"

items:
  header:
    item:
      name: "<gold>%category% Shop"
      lore:
        - "<gray>Sale: %discount% off!"
```

## Rechargement

Après avoir modifié `global-placeholders.yml`, rechargez zMenu :

```
/zm reload
```

`/zm reload config` ne relit pas `global-placeholders.yml`.

## Étapes suivantes

- Découvrez les [Patterns](./patterns) pour des modèles réutilisables
- Consultez les [Données joueur](./player-data) pour des valeurs par joueur
- Consultez tous les [Placeholders](./placeholders)
