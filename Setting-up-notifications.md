[[🇫🇷 Français|Notifications]] · **🇬🇧 English**

# Notifications

Since version 1.2.0, Release Check tells administrators when a new Jellyfin release comes out, without them having to open the dashboard.

![“Jellyfin 12.5.0 is available” message in Jellyfin and ntfy notification on a phone](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/notifications-en.svg)

Two channels, set in **Dashboard → Release Check → Plugin settings → Notifications tab**:

| Channel | Setup | When |
|---|---|---|
| 💬 **Message in Jellyfin** | on by default, nothing to set up | Once per administrator and per release, in their open sessions or at their next sign-in. |
| 📱 **External service**: ntfy, Discord, Telegram or webhook | to choose and set up | Once per release, as soon as it is found (at startup, then every 6 hours). |

## Message in Jellyfin

When a new release is found, every signed-in administrator sees a “Jellyfin X is available” window on their devices: web client, mobile app, TV app… An administrator who is not signed in sees it at their next sign-in.

- The message is shown **once per administrator and per release**, even after a server restart.
- It does not depend on patching `index.html`: it also works with Docker, without the File Transformation plugin.
- It is written in the server language (**Dashboard → General → Preferred display language**).
- Whether it shows depends on the app: most official apps display it, some third-party apps don't.

To turn it off, untick **Show a message in administrators' Jellyfin sessions**.

## External service

Choose the service in **Also send to**, fill in the fields that appear, click **Save**, then **Send a test notification**.

The notification contains the title (“Jellyfin X is available”), the installed version, an **excerpt of the translated release notes** and a link to the release's GitHub page. The language is the one forced in the Translation tab, otherwise the server language.

> 🔒 The notification text goes through the chosen service. Tokens and URLs are stored in plain text in the plugin configuration, as with other plugins.

### ntfy

[ntfy](https://ntfy.sh) sends push notifications to Android, iPhone and browsers. It is free, needs no account, and can be self-hosted.

1. Install the ntfy app on your phone.
2. Pick a **hard-to-guess** topic name, for example `jellyfin-a7f3k9q2`. On ntfy.sh, anyone who knows the name can read the topic.
3. In the app, tap **+** and subscribe to that topic.
4. In Release Check: **Also send to** → *ntfy*, **ntfy server** `https://ntfy.sh` (or your server's address), **ntfy topic**: the name you picked.
5. **Access token**: only if your ntfy server protects the topic. Create a token in the ntfy web app (**Account → Access tokens**) or with `ntfy token add <user>`.

### Discord

1. In Discord, open **Server Settings → Integrations → Webhooks → New Webhook**.
2. Pick the channel, then click **Copy Webhook URL**.
3. In Release Check: **Also send to** → *Discord*, paste the URL into **Discord webhook URL**.

The message appears in the channel, sent by “Release Check”, with a link to the release.

### Telegram

1. In Telegram, message [@BotFather](https://t.me/BotFather), send `/newbot` and follow the steps. It gives you a **token** like `123456789:AAE…`.
2. Open the chat with your new bot and send it a message (for example `/start`). Without this, the bot is not allowed to message you.
3. Find the **chat ID**:
   - message [@userinfobot](https://t.me/userinfobot), which replies with your ID;
   - or open `https://api.telegram.org/bot<token>/getUpdates` in a browser: it is the `"chat":{"id": …}` value.
   For a group, add the bot to the group: the ID then starts with `-`.
4. In Release Check: **Also send to** → *Telegram*, then enter the token and the chat ID.

### Generic webhook (Home Assistant, n8n, Apprise…)

Release Check sends a `POST` request with this JSON:

```json
{
  "event": "jellyfin.update_available",
  "title": "Jellyfin 12.5.0 is available",
  "message": "Jellyfin 12.5.0 is available (installed version: 12.4.0). See what's new in Dashboard → Release Check.",
  "installedVersion": "12.4.0",
  "latestVersion": "12.5.0",
  "tag": "v12.5.0",
  "url": "https://github.com/jellyfin/jellyfin/releases/tag/v12.5.0",
  "language": "en",
  "releaseNotes": "# 🚀 Jellyfin Server 12.5\n\n…"
}
```

`releaseNotes` holds the full release notes, translated, in Markdown.

**Home Assistant example**: create an automation triggered by a webhook (**Settings → Automations → Create → Trigger: Webhook**), then enter `http://homeassistant.local:8123/api/webhook/<id>` in Release Check. In YAML:

```yaml
alias: New Jellyfin release
triggers:
  - trigger: webhook
    webhook_id: jellyfin-update-a7f3k9
    allowed_methods: [POST]
    local_only: true
actions:
  - action: notify.notify
    data:
      title: "{{ trigger.json.title }}"
      message: "{{ trigger.json.message }}"
```

## Testing

**Send a test notification** saves the settings, then sends a test with the latest published Jellyfin release, even if you already have it:

- a message in **your** Jellyfin sessions (if the administrator message is on);
- a notification to the external service, with a title starting with “Release Check test notification”.

The button is hidden when no notification is turned on. If something fails, the error returned by the service is shown right away.

## Troubleshooting

| Error or symptom | Likely cause |
|---|---|
| `401` or `403` | Token rejected (ntfy, Telegram) or Discord webhook URL revoked. |
| `404` | Wrong address: webhook URL, ntfy server, or a badly copied Telegram token. |
| Telegram: `chat not found` | You haven't messaged the bot yet, or the ID is wrong. |
| `missing …` | A required field is empty. |
| Timeout, unknown host name | The Jellyfin server cannot reach the Internet or that address (firewall, Docker network). |
| No message in Jellyfin | Only administrators get it, once per release; check that your app shows server messages. |

If an external notification fails, it is retried at the next check. Errors are also written to the server logs, in lines starting with `Jellyfin.Plugin.ReleaseCheck`. See also [[Troubleshooting]].
