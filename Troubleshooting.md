[[🇫🇷 Français|Dépannage]] · **🇬🇧 English**

# Troubleshooting

## Where are the logs?

**Dashboard → Logs**, today's file (`log_YYYYMMDD.log`). With Docker, they are also in the `log` folder of the configuration. Plugin messages start with `Jellyfin.Plugin.ReleaseCheck` and are written in French.

## The banner does not show on the dashboard

See [[Dashboard banner|Dashboard-banner]]. The most common case is a Docker install without the File Transformation plugin.

## “Vérification impossible” (check failed)

The plugin page shows the reason:

| Message | Cause | Fix |
|---|---|---|
| `GitHub a répondu 403` | 60 requests per hour limit reached (often several servers behind the same IP address). | Wait an hour, or set a **GitHub token** (Vérification tab). |
| `GitHub a répondu 404` | Misspelled repository. | Check *Dépôt GitHub surveillé*: `jellyfin/jellyfin`. |
| `GitHub a répondu 401` | Invalid or expired GitHub token. | Fix or clear the token. |
| Connection error / timeout | The server has no Internet access (firewall, proxy, DNS). | Make sure the server can reach `api.github.com`. |

## “La traduction a échoué” (translation failed, original text shown)

| Service | Frequent causes |
|---|---|
| Google | Google throttles or blocks requests from your IP address. Try again later, or switch service. |
| LibreTranslate | Wrong address, server down, missing key (`Visit https://portal.libretranslate.com to get an API key` for the public server), language not loaded on your server. |
| DeepL | Missing or invalid key (`403`), monthly quota used up (`456`), unsupported language. |

The exact message is in the logs (`Traduction impossible avec …`).

## Release notes stay in English, with no error

- The service is set to **no translation**;
- or the chosen language is **English**: check your interface language (Settings → Display) or the forced *Langue de traduction*.

## The detected version does not match mine

Release Check compares the server version (shown in **Dashboard → Home**) with GitHub release tags (`v12.4.1`). Test versions (`rc`, `beta`) are only taken into account when the matching option is ticked.

## No entry in the activity log

- The *Ajouter une entrée au journal d'activité* option is off (Affichage tab);
- or the entry was already added for this release: the plugin creates only one per release.

## Reporting an issue

Open an [issue](https://github.com/abarthau/jellyfin-plugin-release-check/issues) with:

- your Jellyfin and Release Check versions;
- your install type (Docker, package, Windows…);
- the log lines containing `ReleaseCheck`.
