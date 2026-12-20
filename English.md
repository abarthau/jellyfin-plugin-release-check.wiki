![Release Check: what's new in Jellyfin, right on your dashboard, in your language](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/banner-en.svg)

[[🇫🇷 Français|Home]] · **🇬🇧 English**

# Release Check for Jellyfin

**Release Check** is a Jellyfin plugin that tells you when a new Jellyfin release is available and shows you what's new, **translated into your interface language**.

## What the plugin does

| Feature | Description |
|---|---|
| 🔔 **Dashboard banner** | A “Jellyfin X is available” banner appears at the top of the dashboard home page, for administrators. |
| 📄 **Plugin page** | Available from the dashboard menu: check status, latest translated changelog, settings. |
| 🌍 **Translated release notes** | GitHub release notes (written in English) are translated with Google, LibreTranslate or DeepL, without breaking their formatting. A button switches back to the original text. |
| 📝 **Activity log** | An entry is added to the Jellyfin activity log for each new release. |
| 📣 **Notifications** | A message in administrators' Jellyfin sessions and, optionally, a ntfy, Discord, Telegram or webhook notification. See [[Notifications|Setting-up-notifications]]. |
| ⏱️ **Scheduled task** | Releases are checked at server startup, then every 6 hours. |

## How it works

![How it works: GitHub, Release Check, then dashboard banner, plugin page and activity log](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/how-it-works-en.svg)

## Getting started

1. [[Installing]]: add the repository and install the plugin.
2. [[Usage]]: where to find the banner, the plugin page and the release notes.
3. [[Settings]]: every setting, tab by tab.

## Going further

- [[Translation]]: choosing a service, languages, how it works.
- [[Notifications|Setting-up-notifications]]: message in Jellyfin, ntfy, Discord, Telegram, webhook.
- [[Dashboard banner|Dashboard-banner]]: how the banner is added, Docker and the File Transformation plugin.
- [[Troubleshooting]]: frequent questions and fixes.
- [[Development]]: build, test, publish a release, API.

## Compatibility

| Release Check | Jellyfin |
|---|---|
| 1.0.0 and later | 12.4 and later |

> ℹ️ The banner and the release notes window are translated into English, French, German, Spanish, Italian, Portuguese and Dutch. So is the plugin page in the dashboard (since version 1.2.0).

The plugin is released under the [GPL-3.0](https://github.com/abarthau/jellyfin-plugin-release-check/blob/main/LICENSE) license.
