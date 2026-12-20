[[🇫🇷 Français|Utilisation]] · **🇬🇧 English**

# Usage

Release Check is only visible to server **administrators**.

## The dashboard banner

When a version newer than the installed one is published, a banner appears at the top of the **dashboard home page**:

![“Jellyfin 12.5.0 is available” banner on the dashboard](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/dashboard-banner-en.svg)

- **See what's new** opens a window listing every version newer than yours, with translated release notes.
- **Hide** hides the banner until the next release (remembered by the browser).

The banner and the plugin page are translated into English, French, German, Spanish, Italian, Portuguese and Dutch, following your interface language.

It **only appears when an update exists**. If your server is up to date, seeing nothing is expected. If it never shows up, see [[Dashboard banner|Dashboard-banner]].

## The plugin page

Open **Dashboard → Release Check** (in the menu, plugins section). The page has three blocks. It follows your interface language, like the banner, and the release notes it shows are translated into your language.

![Plugin page: status, latest translated changelog, settings](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/plugin-page-en.svg)

### 1. Check status

- ✅ **Jellyfin is up to date**, or 🔵 **Jellyfin X is available**, or ❗ **Check failed** (with the reason).
- The installed version and the date of the last check.
- **Check now** queries GitHub immediately.
- **All release notes** appears when several newer versions are waiting: it opens the window that shows them all.

### 2. The latest changelog

The notes of the latest published version, translated right away:

- **New version** label when an update is available;
- **Installed version** label when you are already up to date (you then see what's new in your version).

Above the text:

- **Translated / Original** to switch between the translation and the English text;
- **View on GitHub** to open the release page;
- a note shows the translation service and language, or reports a translation error (the original text is then shown).

### 3. Plugin settings

A collapsible panel with four tabs: **Check**, **Display**, **Translation**, **Notifications**. See [[Settings]].

## Notifications

Each administrator gets a “Jellyfin X is available” message once per release in their open Jellyfin sessions (web, mobile, TV), or at their next sign-in. You can also get the new release on your phone or chat app (ntfy, Discord, Telegram, webhook): see [[Notifications|Setting-up-notifications]].

![“Jellyfin 12.5.0 is available” message in Jellyfin and ntfy notification on a phone](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/notifications-en.svg)

## The activity log

For each new release found, a “Jellyfin X is available” entry is added to the **activity log** (shown on the dashboard home page). It is added only once per release.

## The scheduled task

**Dashboard → Scheduled Tasks → Release Check → Check for a new Jellyfin release** (the name follows the server language).

Default: at server startup, then every 6 hours. You can change these triggers or run the task manually.
