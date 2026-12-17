---
title: zMenu+
description: L'addon premium de zMenu avec des fonctionnalités avancées
---

# zMenu+

**zMenu+** est l'addon premium de zMenu. Il ajoute des fonctionnalités avancées au plugin gratuit.

## Qu'est-ce que zMenu+ ?

zMenu+ est un plugin à part qui fonctionne à côté de zMenu. Vos menus existants continuent de fonctionner tels quels : zMenu+ ajoute seulement de nouvelles options, de nouveaux boutons et de nouvelles actions.

<CalloutContainer type="info">

<CalloutTitle>Soutenez le développement gratuit</CalloutTitle>

<CalloutDescription>
En achetant zMenu+, vous aidez zMenu à rester **gratuit pour tous**. Votre soutien finance le développement de la version gratuite utilisée par des milliers de serveurs.
</CalloutDescription>

</CalloutContainer>

## Fonctionnalités

### Rechargement à chaud

Enregistrez un fichier de menu, le menu est mis à jour en jeu, sans `/zm reload`. L'option se trouve dans le `config.yml` de zMenu (`hot-reload.enable`), mais elle ne démarre que si zMenu+ est sur le serveur. Voir [Rechargement à chaud](./hot-reload).

### Animations de slots

Les menus révèlent leurs items l'un après l'autre à l'ouverture et les retirent à la fermeture, et les boutons peuvent faire défiler leurs items tant que le menu reste ouvert. Avec zMenu+, les menus utilisent :

- `open-animation` et `close-animation` sur un inventaire,
- `animation` et `idle-animation` sur un bouton,
- l'action `animation`, qui joue une animation sur le menu ouvert,
- les fichiers du dossier `animations/` de zMenu (`fancy_open`, `glint`, `heartbeat`, `pulse`, `sparkle`, `wave_in`).

zMenu joue les animations, et `/zm resetanimation` permet à une animation jouée une seule fois de se rejouer. Sans zMenu+, les fichiers de `animations/` ne sont pas lus et les clés d'animation de vos menus n'ont aucun effet.

### Boutons

- `pagination` et `dynamic_pagination` : boutons de [pagination](./configurations/buttons/types/pagination) et de [pagination dynamique](./configurations/buttons/types/dynamic-pagination)
- `input` : bouton de [saisie](./configurations/buttons/types/input), pour demander au joueur de taper une valeur

### Options d'inventaire

- `player-inventory` : des boutons placés dans l'inventaire du joueur
- `conditional-name` : change le titre d'un inventaire selon des conditions

### Actions et conditions

- Actions `random_player_command` et `random_console_command`
- Conditions `and` et `or`, pour construire des conditions complexes

### Support premium

Support prioritaire pour les clients de zMenu+.

## Achat

Vous pouvez acheter zMenu+ sur :

- **Minecraft Inventory Builder** : [https://minecraft-inventory-builder.com/resources/zmenu-addon](https://minecraft-inventory-builder.com/resources/zmenu-addon)
- **SpigotMC** : [https://www.spigotmc.org/resources/zmenu-premium-zmenu-addon.115533/](https://www.spigotmc.org/resources/zmenu-premium-zmenu-addon.115533/)

## Installation

1. Achetez et téléchargez zMenu+
2. Vérifiez que zMenu est installé sur votre serveur
3. Placez le jar de zMenu+ dans votre dossier `plugins/`
4. Redémarrez le serveur

<CalloutContainer type="info">

<CalloutTitle>Demande zMenu</CalloutTitle>

<CalloutDescription>
zMenu+ est un addon et a besoin de zMenu pour fonctionner. Mettez à jour zMenu+ quand vous mettez à jour zMenu, pour que les deux versions correspondent.
</CalloutDescription>

</CalloutContainer>

## Support

Pour le support de zMenu+ :

- **Discord** : [https://discord.groupez.dev](https://discord.groupez.dev)
- Ouvrez un ticket sur le serveur Discord pour un support prioritaire

## Comparaison gratuit / zMenu+

| Fonctionnalité | zMenu (gratuit) | zMenu+ |
|---------|--------------|--------|
| Menus, boutons, actions, conditions | Oui | Oui |
| Patterns, données joueur, dialogues, formulaires Bedrock | Oui | Oui |
| Rechargement à chaud | Non | Oui |
| Animations de slots dans les menus | Non | Oui |
| Boutons de pagination, pagination dynamique et saisie | Non | Oui |
| Boutons dans l'inventaire du joueur, titres conditionnels | Non | Oui |
| Conditions `and` / `or`, commandes aléatoires | Non | Oui |
| Support | Communauté | Prioritaire |
| Prix | Gratuit | Payant |

## Questions fréquentes

### zMenu+ est-il obligatoire pour utiliser zMenu ?

Non, zMenu est entièrement fonctionnel en tant que plugin gratuit. zMenu+ est facultatif et ajoute des fonctionnalités.

### Puis-je essayer zMenu+ avant de l'acheter ?

Rejoignez le serveur Discord pour voir des exemples et poser vos questions sur zMenu+.

### Y a-t-il une politique de remboursement ?

Consultez le site Minecraft Inventory Builder pour sa politique de remboursement.

### Mes inventaires fonctionneront-ils avec zMenu+ ?

Oui. zMenu+ est compatible avec vos configurations zMenu existantes : il ajoute seulement des fonctionnalités.
