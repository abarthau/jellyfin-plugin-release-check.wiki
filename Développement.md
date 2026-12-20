**🇫🇷 Français** · [[🇬🇧 English|Development]]

# Développement

## Prérequis

- [SDK .NET 10](https://dotnet.microsoft.com/download)
- Les paquets `Jellyfin.Controller` et `Jellyfin.Model` (téléchargés automatiquement), en version 12.4.

## Organisation du code

| Fichier | Rôle |
|---|---|
| `Plugin.cs` | Point d'entrée, page de configuration dans le menu du tableau de bord. |
| `Configuration/PluginConfiguration.cs` | Réglages du plugin. |
| `Configuration/configPage.html` | Page du plugin : état, dernier changelog, configuration. |
| `Services/ReleaseService.cs` | Lecture des versions sur GitHub, comparaison, journal d'activité. |
| `Services/ReleaseVersion.cs` | Lecture et comparaison des numéros de version (`v12.5.0-rc2`…). |
| `Services/TranslationService.cs` | Appels à Google, LibreTranslate et DeepL, choix de la langue, cache. |
| `Services/MarkdownTranslator.cs` | Traduction ligne par ligne du Markdown en protégeant code, liens, mentions… |
| `Services/ScriptInjector.cs`, `IndexHtml.cs` | Ajout du script du bandeau (File Transformation ou `index.html`). |
| `Services/CheckReleasesTask.cs` | Tâche planifiée. |
| `Api/ReleaseCheckController.cs` | API utilisée par le bandeau et la page du plugin. |
| `Web/releasecheck.js` | Bandeau, fenêtre des nouveautés, rendu du Markdown, textes de l'interface. |

## Compiler et tester

```powershell
dotnet run --project tests
dotnet build Jellyfin.Plugin.ReleaseCheck -c Release
```

Essai réel de la traduction (accès Internet) : télécharge les dernières notes de Jellyfin et les traduit avec Google.

```powershell
dotnet run --project tests -- --live fr
```

## Publier une version

1. Envoyez les modifications sur `main`.
2. Sur GitHub : **Actions → Publier une version → Run workflow**.
3. Indiquez le numéro (`1.2.0`) et les nouveautés.

Le workflow teste, compile, crée la release avec le zip et ajoute la version à `manifest.json` (avec son empreinte MD5).

### Suivre une nouvelle version de Jellyfin

Quand une version de Jellyfin change l'interface des plugins :

1. mettez à jour `Jellyfin.Controller` et `Jellyfin.Model` dans le `.csproj` ;
2. mettez à jour `TARGET_ABI` dans `.github/workflows/release.yml` ;
3. publiez une nouvelle version du plugin.

## Ajouter une langue au bandeau

Les textes du bandeau et de la fenêtre des nouveautés sont dans l'objet `I18N` de `Web/releasecheck.js`. Ajoutez une entrée avec le code de langue à deux lettres en reprenant les clés de `en`.

## API

Toutes les routes sont réservées aux administrateurs, sauf le script.

| Route | Rôle |
|---|---|
| `GET /ReleaseCheck/Status` | Version installée, versions plus récentes, dernière version publiée, date de vérification, erreur éventuelle. |
| `POST /ReleaseCheck/Check` | Interroge GitHub immédiatement et vide le cache de traduction. |
| `GET /ReleaseCheck/Changelog?tag=v12.5.0&lang=fr` | Notes d'une version : texte original, texte traduit, langue, erreur éventuelle. |
| `GET /ReleaseCheck/ClientScript` | Script du bandeau (public, chargé par toutes les pages). |

Exemple de réponse de `Status` :

```json
{
  "CurrentVersion": "12.4.0",
  "LatestVersion": "12.5.0",
  "UpdateAvailable": true,
  "NewReleases": [
    { "Tag": "v12.5.0", "Version": "12.5.0", "Name": "12.5.0", "PublishedAt": "2026-12-15T10:00:00Z", "Url": "https://github.com/…", "PreRelease": false }
  ],
  "LastChecked": "2026-12-20T10:00:00Z",
  "Error": null,
  "ShowBanner": true,
  "LatestRelease": { "Tag": "v12.5.0", "Version": "12.5.0", "…": "…" }
}
```
