**🇫🇷 Français** · [[🇬🇧 English|Settings]]

# Configuration

Les réglages se trouvent sur la page du plugin (**Tableau de bord → Release Check**), dans le panneau **Configuration du plugin**. Cliquez sur **Enregistrer** après vos modifications : une vérification est relancée aussitôt.

## Onglet Vérification

| Réglage | Par défaut | Description |
|---|---|---|
| **Dépôt GitHub surveillé** | `jellyfin/jellyfin` | Dépôt dont les versions sont suivies, sous la forme `propriétaire/dépôt`. |
| **Signaler aussi les versions de test** | non | Prend aussi en compte les versions *beta* et *rc*. Utile pour tester les nouveautés avant leur sortie, ou pour vérifier que le bandeau s'affiche. |
| **Jeton GitHub** | vide | Facultatif. Sans jeton, GitHub autorise 60 requêtes par heure et par adresse IP, ce qui suffit largement. Un jeton sans aucune permission (« fine-grained », accès public en lecture seule) lève cette limite. |

La **fréquence** de vérification se règle dans les tâches planifiées (voir [[Utilisation]]).

## Onglet Affichage

| Réglage | Par défaut | Description |
|---|---|---|
| **Afficher un bandeau sur le tableau de bord** | oui | Affiche le bandeau quand une mise à jour est disponible. Voir [[Bandeau du tableau de bord|Bandeau-du-tableau-de-bord]]. |
| **Ajouter une entrée au journal d'activité** | oui | Une entrée par nouvelle version. |

## Onglet Traduction

| Réglage | Par défaut | Description |
|---|---|---|
| **Service de traduction** | Google Traduction | Google (gratuit, sans clé), LibreTranslate, DeepL, ou aucune traduction. |
| **Adresse du serveur LibreTranslate** | `https://libretranslate.com` | Visible avec LibreTranslate. Adresse de votre serveur, par exemple `http://192.168.1.10:5000`. |
| **Clé d'API LibreTranslate** | vide | Selon le serveur. Le serveur public `libretranslate.com` en exige une. |
| **Clé d'API DeepL** | vide | Visible avec DeepL. Obligatoire. |
| **Langue de traduction** | langue de chaque utilisateur | Laisser vide pour que chaque administrateur lise dans la langue de son interface. Choisir une langue pour l'imposer à tous. |

Détails dans [[Traduction]].

## Onglet Notifications

Pas-à-pas pour chaque service, exemple Home Assistant et dépannage : voir [[Notifications]].

| Réglage | Par défaut | Description |
|---|---|---|
| **Afficher un message dans les sessions Jellyfin des administrateurs** | oui | Message « Jellyfin X est disponible » sur chaque appareil connecté (navigateur, application mobile, TV). Un administrateur absent le voit à sa prochaine connexion. Une seule fois par administrateur et par version. |
| **Envoyer aussi à** | rien d'autre | ntfy, Discord, Telegram ou webhook générique. Une seule fois par version. |
| **Serveur ntfy** / **Sujet ntfy** / **Jeton d'accès ntfy** | `https://ntfy.sh` / vide / vide | Abonnez-vous au sujet dans l'application ntfy. Sur ntfy.sh, le sujet est public : choisissez un nom difficile à deviner, ou utilisez votre propre serveur avec un jeton. |
| **URL du webhook Discord** | vide | *Paramètres du salon → Intégrations → Webhooks → Nouveau webhook → Copier l'URL.* |
| **Jeton du bot Telegram** / **Identifiant de la conversation** | vide | Créez un bot avec @BotFather, envoyez-lui un message, puis indiquez l'identifiant de votre conversation (donné par exemple par @userinfobot). |
| **URL du webhook** | vide | Reçoit en POST un JSON : `event` (`jellyfin.update_available`), `title`, `message`, `installedVersion`, `latestVersion`, `tag`, `url`, `language`, `releaseNotes` (traduites). Adapté à Home Assistant, n8n ou Apprise. |

Les notifications externes contiennent un extrait des nouveautés, traduit dans la langue imposée dans l'onglet Traduction, sinon dans celle du serveur. **Envoyer une notification de test** enregistre les réglages puis envoie un test avec la dernière version publiée : un message dans vos sessions et une notification au service choisi. Une erreur (adresse, jeton…) est affichée aussitôt.

## Où sont stockés les réglages ?

Dans le fichier `plugins/configurations/Jellyfin.Plugin.ReleaseCheck.xml` de la configuration de Jellyfin. Les clés d'API et le jeton GitHub y sont enregistrés en clair, comme pour les autres plugins : protégez l'accès à ce dossier.
