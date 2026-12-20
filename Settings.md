[[🇫🇷 Français|Configuration]] · **🇬🇧 English**

# Settings

Settings are on the plugin page (**Dashboard → Release Check**), in the **Configuration du plugin** panel. Click **Enregistrer** (save) after your changes: a new check runs right away.

> ℹ️ The plugin page is currently in French only. French labels are given below with their English meaning.

## Vérification tab (check)

| Setting | Default | Description |
|---|---|---|
| **Dépôt GitHub surveillé** (watched GitHub repository) | `jellyfin/jellyfin` | Repository whose releases are followed, as `owner/repository`. |
| **Signaler aussi les versions de test** (also report test versions) | off | Also takes *beta* and *rc* versions into account. Handy to try new features before release, or to check that the banner shows up. |
| **Jeton GitHub** (GitHub token) | empty | Optional. Without a token, GitHub allows 60 requests per hour per IP address, which is plenty. A fine-grained token with read-only public access lifts this limit. |

The check **frequency** is set in the scheduled tasks (see [[Usage]]).

## Affichage tab (display)

| Setting | Default | Description |
|---|---|---|
| **Afficher un bandeau sur le tableau de bord** (show a dashboard banner) | on | Shows the banner when an update is available. See [[Dashboard banner|Dashboard-banner]]. |
| **Ajouter une entrée au journal d'activité** (add an activity log entry) | on | One entry per new release. |

## Traduction tab (translation)

| Setting | Default | Description |
|---|---|---|
| **Service de traduction** (translation service) | Google Translate | Google (free, no key), LibreTranslate, DeepL, or no translation. |
| **Adresse du serveur LibreTranslate** (LibreTranslate URL) | `https://libretranslate.com` | Shown with LibreTranslate. Your server's address, for example `http://192.168.1.10:5000`. |
| **Clé d'API LibreTranslate** (LibreTranslate API key) | empty | Depends on the server. The public `libretranslate.com` server requires one. |
| **Clé d'API DeepL** (DeepL API key) | empty | Shown with DeepL. Required. |
| **Langue de traduction** (translation language) | each user's language | Leave empty so each administrator reads in their interface language. Pick a language to force it for everyone. |

Details in [[Translation]].

## Where are the settings stored?

In the `plugins/configurations/Jellyfin.Plugin.ReleaseCheck.xml` file of your Jellyfin configuration. API keys and the GitHub token are stored in plain text there, as with other plugins: protect access to that folder.
