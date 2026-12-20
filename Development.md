[[🇫🇷 Français|Développement]] · **🇬🇧 English**

# Development

## Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- The `Jellyfin.Controller` and `Jellyfin.Model` packages (downloaded automatically), version 12.4.

## Code layout

Code comments are written in French.

| File | Purpose |
|---|---|
| `Plugin.cs` | Entry point, settings page in the dashboard menu. |
| `Configuration/PluginConfiguration.cs` | Plugin settings. |
| `Configuration/configPage.html` | Plugin page: status, latest changelog, settings. |
| `Services/ReleaseService.cs` | Reads releases from GitHub, compares versions, writes the activity log. |
| `Services/ReleaseVersion.cs` | Parses and compares version numbers (`v12.5.0-rc2`…). |
| `Services/TranslationService.cs` | Calls Google, LibreTranslate and DeepL, picks the language, caches results. |
| `Services/MarkdownTranslator.cs` | Line-by-line Markdown translation that protects code, links, mentions… |
| `Services/ScriptInjector.cs`, `IndexHtml.cs` | Adds the banner script (File Transformation or `index.html`). |
| `Services/CheckReleasesTask.cs` | Scheduled task. |
| `Api/ReleaseCheckController.cs` | API used by the banner and the plugin page. |
| `Web/releasecheck.js` | Banner, release notes window, Markdown rendering, interface strings. |

## Build and test

```powershell
dotnet run --project tests
dotnet build Jellyfin.Plugin.ReleaseCheck -c Release
```

Real translation check (Internet access): downloads the latest Jellyfin release notes and translates them with Google.

```powershell
dotnet run --project tests -- --live de
```

## Publishing a release

1. Push your changes to `main`.
2. On GitHub: **Actions → Publier une version → Run workflow**.
3. Enter the version number (`1.2.0`) and the changelog.

The workflow tests, builds, creates the release with the zip and adds the version to `manifest.json` (with its MD5 checksum).

### Following a new Jellyfin version

When a Jellyfin release changes the plugin interface:

1. update `Jellyfin.Controller` and `Jellyfin.Model` in the `.csproj`;
2. update `TARGET_ABI` in `.github/workflows/release.yml`;
3. publish a new plugin version.

## Adding a banner language

The banner and release notes window strings are in the `I18N` object of `Web/releasecheck.js`. Add an entry with the two-letter language code, using the same keys as `en`.

## API

All routes except the script require an administrator.

| Route | Purpose |
|---|---|
| `GET /ReleaseCheck/Status` | Installed version, newer releases, latest release, last check date, error if any. |
| `POST /ReleaseCheck/Check` | Queries GitHub right away and clears the translation cache. |
| `GET /ReleaseCheck/Changelog?tag=v12.5.0&lang=de` | Release notes: original text, translated text, language, error if any. |
| `GET /ReleaseCheck/ClientScript` | Banner script (public, loaded by every page). |

Sample `Status` response:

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
