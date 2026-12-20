![Release Check : les nouveautés de Jellyfin sur votre tableau de bord, dans votre langue](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/banner.svg)

**🇫🇷 Français** · [[🇬🇧 English|English]]

# Release Check pour Jellyfin

**Release Check** est un plugin Jellyfin qui vous prévient quand une nouvelle version de Jellyfin est disponible et vous présente ses nouveautés **traduites dans la langue de votre interface**.

## Ce que fait le plugin

| Fonction | Description |
|---|---|
| 🔔 **Bandeau sur le tableau de bord** | Un bandeau « Jellyfin X est disponible » apparaît en haut de l'accueil du tableau de bord, pour les administrateurs. |
| 📄 **Page du plugin** | Accessible depuis le menu du tableau de bord : état de la vérification, dernier changelog traduit, configuration. |
| 🌍 **Nouveautés traduites** | Les notes de version GitHub (rédigées en anglais) sont traduites avec Google, LibreTranslate ou DeepL, sans abîmer leur mise en forme. Un bouton permet de revenir au texte original. |
| 📝 **Journal d'activité** | Une entrée est ajoutée au journal d'activité de Jellyfin à chaque nouvelle version. |
| 📣 **Notifications** | Message dans les sessions Jellyfin des administrateurs et, en option, notification ntfy, Discord, Telegram ou webhook. Voir [[Notifications]]. |
| ⏱️ **Tâche planifiée** | La vérification a lieu au démarrage du serveur, puis toutes les 6 heures. |

## Fonctionnement

![Fonctionnement : GitHub, Release Check, puis bandeau, page du plugin et journal d'activité](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/how-it-works.svg)

## Pour commencer

1. [[Installation]] : ajouter le dépôt et installer le plugin.
2. [[Utilisation]] : où trouver le bandeau, la page du plugin et les nouveautés.
3. [[Configuration]] : tous les réglages, onglet par onglet.

## Pour aller plus loin

- [[Traduction]] : choisir un service, langues, fonctionnement.
- [[Notifications]] : message dans Jellyfin, ntfy, Discord, Telegram, webhook.
- [[Bandeau du tableau de bord|Bandeau-du-tableau-de-bord]] : comment le bandeau est installé, cas de Docker et du plugin File Transformation.
- [[Dépannage]] : questions fréquentes et solutions.
- [[Développement]] : compiler, tester, publier une version, API.

## Compatibilité

| Release Check | Jellyfin |
|---|---|
| 1.0.0 et plus | 12.4 et plus |

Le plugin est distribué sous licence [GPL-3.0](https://github.com/abarthau/jellyfin-plugin-release-check/blob/main/LICENSE).
