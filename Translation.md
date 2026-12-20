[[🇫🇷 Français|Traduction]] · **🇬🇧 English**

# Translating release notes

Jellyfin release notes are written in English on GitHub. Release Check translates them on demand, when you open a changelog.

![English release notes translated into German, formatting preserved](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/translation-en.svg)

## Choosing a service

| Service | Key | Pros | Cons |
|---|---|---|---|
| **Google Translate** (default) | none | Free, nothing to set up, good quality. | Unofficial service: Google may throttle or block it at any time. |
| **LibreTranslate** | depends on the server | Free software, self-hostable: text never leaves your network. | Slightly lower quality; the public server requires a paid key. |
| **DeepL** | required | Excellent quality. Free plan up to 500,000 characters per month. | Needs a DeepL account. |
| **None** | — | — | Notes are shown in English. |

### Google Translate

Nothing to do. The plugin uses a first free Google endpoint and, if it is refused, a second one. If both are blocked for your server, the page reports the translation failure and shows the original text: switch to LibreTranslate or DeepL.

### Self-hosted LibreTranslate

With Docker:

```bash
docker run -d -p 5000:5000 libretranslate/libretranslate --load-only en,de
```

Then, in the **Traduction** tab: service *LibreTranslate*, address `http://<server-ip>:5000`, empty key.

### DeepL

1. Create an account on [deepl.com/pro-api](https://www.deepl.com/pro-api) (the *DeepL API Free* plan is enough).
2. Copy the authentication key.
3. In the **Traduction** tab: service *DeepL*, paste the key. Free keys (ending in `:fx`) are detected automatically.

## Which language?

The language is chosen in this order:

1. the **language forced** in the settings, if any;
2. otherwise the user's **interface language** (Jellyfin → Settings → Display → Language);
3. otherwise the server language.

If the language is English, nothing is translated.

## What is preserved

Markdown is translated line by line. The following are **never** changed:

- headings, bullets, numbered lists, checkboxes and quotes (only their text is translated);
- code blocks and `inline code`;
- links (the link text is translated, not the address);
- `@author` mentions, `#1234` numbers and `12.4.1` version numbers;
- GitHub line endings such as “by @author in https://…”.

If the translation service damages a line, the plugin translates it again piece by piece instead of showing a wrong result.

## Cache

Translations are kept in memory until the server restarts. **Check now** and **Save** clear this cache, so a service change takes effect immediately.

## Privacy

Only the release notes text (public, from GitHub) is sent to the translation service. No data about your server or your users is sent.
