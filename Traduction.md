**🇫🇷 Français** · [[🇬🇧 English|Translation]]

# Traduction des nouveautés

Les notes de version de Jellyfin sont rédigées en anglais sur GitHub. Release Check les traduit à la demande, quand vous ouvrez un changelog.

![Notes de version en anglais traduites en français, mise en forme préservée](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/translation.svg)

## Choisir un service

| Service | Clé | Avantages | Limites |
|---|---|---|---|
| **Google Traduction** (par défaut) | aucune | Gratuit, rien à configurer, bonne qualité. | Service non officiel : Google peut le limiter ou le bloquer à tout moment. |
| **LibreTranslate** | selon le serveur | Libre, auto-hébergeable : le texte ne quitte pas votre réseau. | Qualité un peu inférieure ; le serveur public demande une clé payante. |
| **DeepL** | obligatoire | Excellente qualité. Offre gratuite jusqu'à 500 000 caractères par mois. | Compte DeepL nécessaire. |
| **Aucune** | — | — | Notes affichées en anglais. |

### Google Traduction

Rien à faire. Le plugin utilise un premier point d'accès gratuit de Google et, s'il est refusé, un second. Si les deux sont bloqués pour votre serveur, la page indique « La traduction a échoué » et affiche le texte original : passez alors à LibreTranslate ou DeepL.

### LibreTranslate auto-hébergé

Avec Docker :

```bash
docker run -d -p 5000:5000 libretranslate/libretranslate --load-only en,fr
```

Puis, dans l'onglet **Traduction** : service *LibreTranslate*, adresse `http://<ip-du-serveur>:5000`, clé vide.

### DeepL

1. Créez un compte sur [deepl.com/pro-api](https://www.deepl.com/pro-api) (l'offre *DeepL API Free* suffit).
2. Copiez la clé d'authentification.
3. Dans l'onglet **Traduction** : service *DeepL*, collez la clé. Les clés gratuites (terminées par `:fx`) sont reconnues automatiquement.

## Quelle langue ?

La langue est choisie dans cet ordre :

1. la **langue imposée** dans la configuration, si elle est renseignée ;
2. sinon la **langue de l'interface** de l'utilisateur (Jellyfin → Paramètres → Affichage → Langue) ;
3. sinon la langue du serveur.

Si la langue est l'anglais, aucune traduction n'est faite.

## Ce qui est préservé

Le Markdown est traduit ligne par ligne. Ne sont **jamais** modifiés :

- les titres, puces, listes numérotées, cases à cocher et citations (seul leur texte est traduit) ;
- les blocs de code et le `code en ligne` ;
- les liens (le texte du lien est traduit, pas l'adresse) ;
- les mentions `@auteur`, les numéros `#1234` et les numéros de version `12.4.1` ;
- les fins de ligne GitHub du type « by @auteur in https://… ».

Si le service de traduction abîme une ligne, le plugin la retraduit morceau par morceau plutôt que d'afficher un résultat faux.

## Cache

Les traductions sont gardées en mémoire jusqu'au redémarrage du serveur. **Vérifier maintenant** et **Enregistrer** vident ce cache, ce qui permet de voir immédiatement l'effet d'un changement de service.

## Confidentialité

Seul le texte des notes de version (public, issu de GitHub) est envoyé au service de traduction. Aucune donnée de votre serveur ni de vos utilisateurs n'est transmise.
