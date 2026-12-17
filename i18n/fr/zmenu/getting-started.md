---
title: Bien démarrer
description: Présentation de zMenu, le plugin d'inventaires le plus puissant pour Minecraft
---

# Bien démarrer avec zMenu

**zMenu** est un plugin d'inventaires (GUI) puissant et flexible pour les serveurs Paper. Vous écrivez vos menus dans des fichiers YAML et vous contrôlez chaque détail : items, clics, conditions, pages, commandes, dialogues et formulaires Bedrock.

## Qu'est-ce que zMenu ?

zMenu permet aux administrateurs de créer des interfaces personnalisées pour leur serveur. Sélecteur de serveurs, boutique ou menu de quêtes : zMenu fournit les outils.

## Vous venez de DeluxeMenus ? Changez en une commande

Inutile de réécrire vos menus. zMenu **convertit automatiquement vos menus DeluxeMenus** : items, slots, commandes de clic, conditions et commandes d'ouverture deviennent des inventaires zMenu en quelques secondes.

```
/zm convert deluxemenus
```

Tout ce qui ne peut pas être converti exactement est listé en haut de chaque fichier converti, et vos fichiers DeluxeMenus ne sont jamais modifiés. [Lire le guide de migration →](./convert-deluxemenus)

## Modifiez en direct avec le rechargement à chaud

Enregistrez un fichier, le menu est mis à jour en jeu. **Pas de `/zm reload`, pas de redémarrage.** Avec le [rechargement à chaud](./hot-reload) (une fonctionnalité de [zMenu+](./zmenu-plus)), zMenu surveille votre dossier `inventories/` et recharge, charge ou décharge les inventaires dès que leurs fichiers changent. Les joueurs qui ont le menu ouvert voient la nouvelle version aussitôt, sur la même page, et un fichier avec une erreur ne remplace jamais la version qui fonctionne.

```yaml
# config.yml
hot-reload:
  enable: true
```

## Fonctionnalités principales

### Migration et méthode de travail
- **[Convertisseur DeluxeMenus](./convert-deluxemenus)** : convertissez tous vos menus DeluxeMenus avec `/zm convert deluxemenus`
- **[Rechargement à chaud](./hot-reload)** (avec zMenu+) : les modifications de vos fichiers d'inventaires s'appliquent aussitôt, sans commande
- **Éditeur de paramètres** : modifiez les options de `config.yml` en jeu avec `/zm settings`, ou depuis la console
- **Éditeur en ligne** : concevez vos menus visuellement sur [minecraft-inventory-builder.com](https://minecraft-inventory-builder.com)

### Des inventaires très personnalisables
- Coffres de 9 à 54 slots, et autres types d'inventaires (entonnoir, distributeur...)
- Menus à plusieurs pages avec des boutons de pagination
- Titres avec placeholders et titres animés
- Items de remplissage pour les slots vides
- Patterns : mises en page réutilisables partagées par plusieurs menus

### Un système de boutons puissant
- [Types de boutons](./configurations/buttons/button) : inventaire, retour, accueil, page suivante et précédente, saut de page, menu principal, switch et plus
- Des actions pour chaque type de clic
- Conditions d'affichage et de clic
- Têtes de joueurs avec textures personnalisées
- Items rafraîchis pendant que le menu est ouvert

### Un système d'actions complet
- De nombreux [types d'actions](./configurations/buttons/actions) : messages, sons, commandes, inventaires, économie, données joueur et plus
- Commandes lancées par le joueur, la console, ou avec les permissions OP
- Actions conditionnelles avec des [conditions](./configurations/requirements)

### Fonctionnalités avancées
- **[Données joueur](./configurations/player-data)** : des valeurs par joueur, par serveur ou pour tout le réseau
- **[Placeholders globaux](./configurations/global-placeholders)** : des valeurs utilisées dans tous les inventaires
- **PlaceholderAPI** : intégration complète
- **MiniMessage** : formatage moderne du texte partout (les codes couleur `&` sont toujours lus)
- **Langues** : les messages de zMenu en anglais ou en français
- **Anti-dupe** : protection intégrée contre la duplication d'items
- **Stockage** : SQLite, MySQL, MariaDB, PostgreSQL, Redis ou MongoDB, avec `/zm storage migrate` pour passer de l'un à l'autre
- **[Dialogues](./configurations/dialogues)** (Paper 1.21.7+) et **[formulaires Bedrock](./configurations/bedrock)** (Floodgate)

### Pensé pour les développeurs
- Une [API](./development/api-introduction) documentée pour ajouter vos propres boutons, actions, conditions et menus
- Des événements pour les interactions avec les inventaires

## Pourquoi choisir zMenu ?

| Fonctionnalité | zMenu | Autres plugins |
|---------|-------|---------------|
| Import des menus DeluxeMenus | Une commande | Réécriture à la main |
| Rechargement à chaud | Automatique, sans commande (zMenu+) | Rechargement manuel |
| Plusieurs pages | Natif | Souvent par des détours |
| Système de patterns | Oui | Non |
| Stockage de données joueur | Oui | Rarement |
| MiniMessage | Oui | Rarement |
| Bases de données | SQLite, MySQL, MariaDB, PostgreSQL, Redis, MongoDB | Souvent des fichiers seulement |
| Dialogues et formulaires Bedrock | Oui | Rarement |
| Gratuit | Oui | Souvent payant |

## Comment ça marche

zMenu utilise des fichiers YAML pour définir vos inventaires :

1. Les **inventaires** sont définis dans le dossier `inventories/`
2. Chaque inventaire contient des **boutons** (items avec lesquels les joueurs interagissent)
3. Les boutons ont des **actions** qui s'exécutent au clic
4. Les **conditions** décident qui peut voir ou cliquer sur les boutons
5. Les **patterns** permettent de réutiliser des mises en page de boutons

### Exemple simple

```yaml
# inventories/my_menu.yml
name: "<gold>My First Menu"
size: 27

items:
  welcome-button:
    slot: 13
    item:
      material: DIAMOND
      name: "<aqua>Welcome!"
      lore:
        - "<gray>Click me to receive a message"
    actions:
      - type: message
        messages:
          - "<green>Hello, %player%!"
          - "<gray>Thanks for using zMenu!"
```

Cet exemple crée un inventaire de 27 slots avec un diamant au centre qui envoie un message au clic. Ouvrez-le avec `/zm open my_menu`.

## Versions de Minecraft supportées

zMenu 1.2.0.0 fonctionne sur **Paper 1.21.4 et plus récent** (Paper 26 compris), avec Java 21 (Java 25 pour Paper 26.1+). Il fonctionne sur :
- Paper
- Les forks de Paper (Purpur...)
- Folia

<CalloutContainer type="warning">

<CalloutTitle>Paper obligatoire</CalloutTitle>

<CalloutDescription>
zMenu fonctionne **uniquement sur Paper** : utilisez Paper, un fork de Paper ou Folia. Sur Spigot, le plugin se charge seulement pour afficher un avertissement indiquant que Paper est obligatoire : aucune fonctionnalité de zMenu n'y marche. zMenu 1.2.0.0 demande Paper 1.21.4 ou plus récent.
</CalloutDescription>

</CalloutContainer>

## Prochaines étapes

1. [Installez zMenu](./installation) sur votre serveur
2. Vous utilisez DeluxeMenus ? [Convertissez vos menus](./convert-deluxemenus) en une commande
3. Avec zMenu+, activez le [rechargement à chaud](./hot-reload) pour voir vos modifications aussitôt
4. Découvrez le [système de configuration](./configurations/informations)
5. [Créez votre premier inventaire](./configurations/inventories/create-inventory)
6. Explorez les [types de boutons](./configurations/buttons/button) et les [actions](./configurations/buttons/actions)

## Obtenir de l'aide

- **Discord** : rejoignez notre [serveur Discord](https://discord.groupez.dev) pour le support
- **Modrinth** : téléchargez depuis [Modrinth](https://modrinth.com/plugin/zmenu)
- **GitHub** : signalez les problèmes sur [GitHub](https://github.com/Maxlego08/zMenu)
- **Versions de développement** : dans le salon `#builds` du Discord
