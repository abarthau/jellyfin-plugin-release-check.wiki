**🇫🇷 Français** · [[🇬🇧 English|Installing]]

# Installation

Jellyfin **12.4** ou plus récent est nécessaire.

## Depuis le dépôt de plugins (recommandé)

Cette méthode permet ensuite de recevoir les mises à jour du plugin directement dans Jellyfin.

1. Ouvrez **Tableau de bord → Plugins → Dépôts** et cliquez sur **+**.
2. Renseignez :
   - **Nom** : `Release Check`
   - **URL** : `https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/manifest.json`
3. Enregistrez, puis ouvrez le **Catalogue**.
4. Installez **Release Check** (catégorie *Général*).
5. **Redémarrez Jellyfin.**

> ℹ️ Après l'ajout du dépôt, Jellyfin peut mettre quelques minutes à afficher le plugin dans le catalogue.

## Installation manuelle

1. Téléchargez le zip de la dernière version sur la page des [releases](https://github.com/abarthau/jellyfin-plugin-release-check/releases).
2. Créez un dossier `ReleaseCheck` dans le dossier `plugins` de la configuration de Jellyfin (par exemple `/config/data/plugins/ReleaseCheck` avec Docker).
3. Placez-y `Jellyfin.Plugin.ReleaseCheck.dll`.
4. Redémarrez Jellyfin.

Avec cette méthode, les mises à jour du plugin se font aussi à la main.

## Vérifier l'installation

- **Tableau de bord → Plugins** : *Release Check* apparaît comme actif.
- Le menu du tableau de bord contient une entrée **Release Check**.
- Dans les journaux du serveur, une ligne `Loaded plugin: "Release Check"` apparaît au démarrage.

Si vous utilisez Docker, lisez aussi [[Bandeau du tableau de bord|Bandeau-du-tableau-de-bord]] : un plugin complémentaire est souvent nécessaire pour afficher le bandeau.

## Mettre à jour le plugin

**Tableau de bord → Plugins** : quand une nouvelle version de Release Check est disponible, mettez-la à jour puis redémarrez Jellyfin.

## Désinstaller

**Tableau de bord → Plugins → Release Check → Désinstaller**, puis redémarrez Jellyfin.

Si le plugin avait ajouté son script dans `index.html` (installation hors Docker), la balise reste dans ce fichier jusqu'à la prochaine mise à jour de Jellyfin. Elle est sans effet une fois le plugin retiré.
