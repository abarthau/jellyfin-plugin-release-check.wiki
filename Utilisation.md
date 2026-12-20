**🇫🇷 Français** · [[🇬🇧 English|Usage]]

# Utilisation

Release Check n'est visible que des **administrateurs** du serveur.

## Le bandeau du tableau de bord

Quand une version plus récente que celle installée est publiée, un bandeau apparaît en haut de l'**accueil du tableau de bord** :

![Bandeau « Jellyfin 12.5.0 est disponible » sur le tableau de bord](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/dashboard-banner.svg)

- **Voir les nouveautés** ouvre une fenêtre listant toutes les versions plus récentes que la vôtre, avec leurs notes traduites.
- **Masquer** cache le bandeau jusqu'à la version suivante (ce choix est mémorisé par le navigateur).

Le bandeau et la page du plugin sont traduits en français, anglais, allemand, espagnol, italien, portugais et néerlandais, selon la langue de votre interface.

Il n'apparaît **que s'il existe une mise à jour**. Si votre serveur est à jour, c'est normal de ne rien voir. S'il ne s'affiche jamais, voir [[Bandeau du tableau de bord|Bandeau-du-tableau-de-bord]].

## La page du plugin

Ouvrez **Tableau de bord → Release Check** (dans le menu, rubrique des plugins). La page se compose de trois blocs.

![Page du plugin : état, dernier changelog traduit, configuration](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/plugin-page.svg)

### 1. L'état de la vérification

- ✅ **Jellyfin est à jour**, ou 🔵 **Jellyfin X est disponible**, ou ❗ **Vérification impossible** (avec la raison).
- La version installée et la date de la dernière vérification.
- **Vérifier maintenant** interroge GitHub immédiatement.
- **Toutes les nouveautés** apparaît quand plusieurs versions plus récentes sont en attente : il ouvre la fenêtre qui les présente toutes.

### 2. Le dernier changelog

Les notes de la dernière version publiée, directement traduites :

- étiquette **Nouvelle version** si une mise à jour est disponible ;
- étiquette **Version installée** si vous êtes déjà à jour (vous voyez alors les nouveautés de votre version).

Au-dessus du texte :

- **Traduit / Original** pour passer de la traduction au texte anglais ;
- **Voir sur GitHub** pour ouvrir la page de la version ;
- une mention indique le service et la langue de traduction, ou signale une erreur de traduction (le texte original est alors affiché).

### 3. La configuration du plugin

Un panneau repliable à quatre onglets : **Vérification**, **Affichage**, **Traduction**, **Notifications**. Voir [[Configuration]].

## Les notifications

Chaque administrateur reçoit, une fois par version, un message « Jellyfin X est disponible » dans ses sessions Jellyfin ouvertes (navigateur, mobile, TV), ou à sa prochaine connexion. Vous pouvez aussi recevoir la nouvelle version sur votre téléphone ou votre messagerie (ntfy, Discord, Telegram, webhook) : voir [[Configuration]].

## Le journal d'activité

À chaque nouvelle version détectée, une entrée « Jellyfin X est disponible » est ajoutée au **journal d'activité** (visible sur l'accueil du tableau de bord). Elle n'est ajoutée qu'une fois par version.

## La tâche planifiée

**Tableau de bord → Tâches planifiées → Release Check → Rechercher une nouvelle version de Jellyfin** (le nom suit la langue du serveur).

Par défaut : au démarrage du serveur, puis toutes les 6 heures. Vous pouvez modifier ces déclencheurs ou lancer la tâche à la main.
