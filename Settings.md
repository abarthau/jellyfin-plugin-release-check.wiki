[[🇫🇷 Français|Configuration]] · **🇬🇧 English**

# Settings

Settings are on the plugin page (**Dashboard → Release Check**), in the **Plugin settings** panel. Click **Save** after your changes: a new check runs right away.

> ℹ️ Since version 1.2.0, the plugin page follows your interface language (English, French, German, Spanish, Italian, Portuguese or Dutch; English otherwise).

## Check tab

| Setting | Default | Description |
|---|---|---|
| **Watched GitHub repository** | `jellyfin/jellyfin` | Repository whose releases are followed, as `owner/repository`. |
| **Also report test versions** | off | Also takes *beta* and *rc* versions into account. Handy to try new features before release, or to check that the banner shows up. |
| **GitHub token** | empty | Optional. Without a token, GitHub allows 60 requests per hour per IP address, which is plenty. A fine-grained token with read-only public access lifts this limit. |

The check **frequency** is set in the scheduled tasks (see [[Usage]]).

## Display tab

| Setting | Default | Description |
|---|---|---|
| **Show a banner on the dashboard** | on | Shows the banner when an update is available. See [[Dashboard banner|Dashboard-banner]]. |
| **Add an activity log entry** | on | One entry per new release. |

## Translation tab

| Setting | Default | Description |
|---|---|---|
| **Translation service** | Google Translate | Google (free, no key), LibreTranslate, DeepL, or no translation. |
| **LibreTranslate server address** | `https://libretranslate.com` | Shown with LibreTranslate. Your server's address, for example `http://192.168.1.10:5000`. |
| **LibreTranslate API key** | empty | Depends on the server. The public `libretranslate.com` server requires one. |
| **DeepL API key** | empty | Shown with DeepL. Required. |
| **Translation language** | each user's interface language | Keep the default so each administrator reads in their interface language. Pick a language to force it for everyone. |

Details in [[Translation]].

## Where are the settings stored?

In the `plugins/configurations/Jellyfin.Plugin.ReleaseCheck.xml` file of your Jellyfin configuration. API keys and the GitHub token are stored in plain text there, as with other plugins: protect access to that folder.
