[[🇫🇷 Français|Installation]] · **🇬🇧 English**

# Installing

Jellyfin **12.4** or later is required.

## From the plugin repository (recommended)

This way, plugin updates are then offered directly in Jellyfin.

1. Open **Dashboard → Plugins → Repositories** and click **+**.
2. Fill in:
   - **Name**: `Release Check`
   - **URL**: `https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/manifest.json`
3. Save, then open the **Catalog**.
4. Install **Release Check** (*General* category).
5. **Restart Jellyfin.**

> ℹ️ After adding the repository, Jellyfin may take a few minutes to show the plugin in the catalog.

## Manual installation

1. Download the zip of the latest version from the [releases](https://github.com/abarthau/jellyfin-plugin-release-check/releases) page.
2. Create a `ReleaseCheck` folder in the `plugins` folder of your Jellyfin configuration (for example `/config/data/plugins/ReleaseCheck` with Docker).
3. Put `Jellyfin.Plugin.ReleaseCheck.dll` in it.
4. Restart Jellyfin.

With this method, plugin updates are manual too.

## Checking the installation

- **Dashboard → Plugins**: *Release Check* is listed as active.
- The dashboard menu has a **Release Check** entry.
- The server logs contain `Loaded plugin: "Release Check"` at startup.

If you run Docker, also read [[Dashboard banner|Dashboard-banner]]: an extra plugin is often needed to show the banner.

## Updating the plugin

**Dashboard → Plugins**: when a new version of Release Check is available, update it, then restart Jellyfin.

## Uninstalling

**Dashboard → Plugins → Release Check → Uninstall**, then restart Jellyfin.

If the plugin had added its script to `index.html` (non-Docker installs), the tag stays in that file until the next Jellyfin update. It does nothing once the plugin is removed.
