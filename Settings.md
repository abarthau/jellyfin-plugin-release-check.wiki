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

## Notifications tab

Step-by-step setup for each service, a Home Assistant example and troubleshooting: see [[Notifications|Setting-up-notifications]].

| Setting | Default | Description |
|---|---|---|
| **Show a message in administrators' Jellyfin sessions** | on | “Jellyfin X is available” message on every connected device (web, mobile app, TV). An administrator who is away sees it at their next sign-in. Once per administrator and per release. |
| **Also send to** | nothing else | ntfy, Discord, Telegram or generic webhook. Once per release. |
| **ntfy server** / **ntfy topic** / **ntfy access token** | `https://ntfy.sh` / empty / empty | Subscribe to the topic in the ntfy app. On ntfy.sh, topics are public: pick a hard-to-guess name, or use your own server with a token. |
| **Discord webhook URL** | empty | *Channel settings → Integrations → Webhooks → New webhook → Copy URL.* |
| **Telegram bot token** / **chat ID** | empty | Create a bot with @BotFather, send it a message, then enter your chat ID (given for example by @userinfobot). |
| **Webhook URL** | empty | Receives a JSON POST: `event` (`jellyfin.update_available`), `title`, `message`, `installedVersion`, `latestVersion`, `tag`, `url`, `language`, `releaseNotes` (translated). Suitable for Home Assistant, n8n or Apprise. |

External notifications include an excerpt of the release notes, translated into the language forced in the Translation tab, otherwise the server language. **Send a test notification** saves the settings, then sends a test with the latest published release: a message in your sessions and a notification to the chosen service. Any error (address, token…) is shown right away.

## Where are the settings stored?

In the `plugins/configurations/Jellyfin.Plugin.ReleaseCheck.xml` file of your Jellyfin configuration. API keys and the GitHub token are stored in plain text there, as with other plugins: protect access to that folder.
