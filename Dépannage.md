**🇫🇷 Français** · [[🇬🇧 English|Troubleshooting]]

# Dépannage

## Où trouver les journaux ?

**Tableau de bord → Journaux**, fichier du jour (`log_AAAAMMJJ.log`). Avec Docker, ils sont aussi dans le dossier `log` de la configuration. Les messages du plugin commencent par `Jellyfin.Plugin.ReleaseCheck`.

## Le bandeau n'apparaît pas sur le tableau de bord

Voir [[Bandeau du tableau de bord|Bandeau-du-tableau-de-bord]]. Le cas le plus fréquent est une installation Docker sans le plugin File Transformation.

## « Vérification impossible »

La page du plugin affiche la raison :

| Message | Cause | Solution |
|---|---|---|
| `GitHub a répondu 403` | Limite de 60 requêtes par heure atteinte (souvent plusieurs serveurs derrière la même adresse IP). | Attendez une heure, ou renseignez un **jeton GitHub** (onglet Vérification). |
| `GitHub a répondu 404` | Dépôt mal orthographié. | Vérifiez *Dépôt GitHub surveillé* : `jellyfin/jellyfin`. |
| `GitHub a répondu 401` | Jeton GitHub invalide ou expiré. | Corrigez ou effacez le jeton. |
| Erreur de connexion / délai dépassé | Le serveur n'a pas accès à Internet (pare-feu, proxy, DNS). | Vérifiez que le serveur peut joindre `api.github.com`. |

## « La traduction a échoué : texte original affiché »

| Service | Causes fréquentes |
|---|---|
| Google | Google limite ou bloque les requêtes depuis votre adresse IP. Réessayez plus tard, ou changez de service. |
| LibreTranslate | Adresse incorrecte, serveur arrêté, clé manquante (`Visit https://portal.libretranslate.com to get an API key` pour le serveur public), langue non chargée sur votre serveur. |
| DeepL | Clé absente ou invalide (`403`), quota mensuel épuisé (`456`), langue non prise en charge. |

Le message exact est dans les journaux (`Traduction impossible avec …`).

## Les nouveautés restent en anglais, sans message d'erreur

- Le service est réglé sur **Aucune traduction** ;
- ou la langue retenue est l'**anglais** : vérifiez la langue de votre interface (Paramètres → Affichage) ou la *Langue de traduction* imposée.

## La version détectée ne correspond pas à ma version

Release Check compare la version du serveur (visible dans **Tableau de bord → Accueil**) aux étiquettes des versions GitHub (`v12.4.1`). Les versions de test (`rc`, `beta`) ne sont prises en compte que si l'option correspondante est cochée.

## Je ne vois pas l'entrée dans le journal d'activité

- Option *Ajouter une entrée au journal d'activité* désactivée (onglet Affichage) ;
- ou l'entrée a déjà été ajoutée pour cette version : le plugin n'en crée qu'une par version.

## Signaler un problème

Ouvrez une [issue](https://github.com/abarthau/jellyfin-plugin-release-check/issues) en indiquant :

- les versions de Jellyfin et de Release Check ;
- le type d'installation (Docker, paquet, Windows…) ;
- les lignes du journal contenant `ReleaseCheck`.
