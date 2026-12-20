[[🇫🇷 Français|Bandeau-du-tableau-de-bord]] · **🇬🇧 English**

# Dashboard banner

Jellyfin does not let plugins add elements to the dashboard directly. Release Check therefore adds a small script to the web client, which shows the banner when an update exists.

![“Jellyfin 12.5.0 is available” banner on the dashboard](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/dashboard-banner-en.svg)

## How the script is added

At server startup, the plugin tries, in this order:

1. **With the [File Transformation](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation) plugin**, if installed: `index.html` is patched on the fly when it is sent to the browser. Nothing is written to disk.
2. **Otherwise, by editing `index.html`** in the web client folder. The tag is added back automatically at each startup, for example after a Jellyfin update.

The result is written to the server logs (messages are in French):

| Message | Meaning |
|---|---|
| `Bandeau installé via le plugin File Transformation` | ✅ Method 1 |
| `Bandeau ajouté à /…/index.html` | ✅ Method 2 |
| `Impossible de modifier "/usr/share/jellyfin/web/index.html" (Access to the path … is denied.)` | ❌ The folder is read-only: install File Transformation |
| `Fichier introuvable : …/index.html` | ❌ Web client missing or elsewhere: install File Transformation |

## Docker

In the official Docker image, the web client folder (`/usr/share/jellyfin/web`) **cannot be modified** by Jellyfin. Method 2 therefore fails, and the banner does not show until File Transformation is installed.

### Installing File Transformation

1. Follow the installation instructions of the [File Transformation project](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation) (add its repository in **Plugins → Repositories**, then install it from the catalog).
2. Restart Jellyfin.
3. Check the logs for `Bandeau installé via le plugin File Transformation`.
4. Fully reload the page in the browser (Ctrl+F5).

> 💡 Without File Transformation, **everything else works**: the plugin page in the dashboard menu shows the status and the latest translated changelog, and the activity log and scheduled task are active.

## Still no banner?

- **Your Jellyfin is up to date**: the banner only appears when a newer version exists. Check the plugin page. To test, tick *Signaler aussi les versions de test* (also report test versions, Vérification tab) if a newer beta or rc exists.
- **You hid it**: the *Hide* button hides it until the next release, in that browser.
- **You are not an administrator**: the banner is for administrators only.
- **The setting is off**: Affichage tab, *Afficher un bandeau sur le tableau de bord*.
- **Browser cache**: reload with Ctrl+F5.

See also [[Troubleshooting]].
