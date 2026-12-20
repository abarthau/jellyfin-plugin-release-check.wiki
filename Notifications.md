**🇫🇷 Français** · [[🇬🇧 English|Setting-up-notifications]]

# Notifications

Depuis la version 1.2.0, Release Check prévient les administrateurs quand une nouvelle version de Jellyfin sort, sans qu'ils aient à ouvrir le tableau de bord.

![Message « Jellyfin 12.5.0 est disponible » dans Jellyfin et notification ntfy sur un téléphone](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/notifications.svg)

Deux moyens, réglés dans **Tableau de bord → Release Check → Configuration du plugin → onglet Notifications** :

| Moyen | Réglage | Quand |
|---|---|---|
| 💬 **Message dans Jellyfin** | activé par défaut, rien à configurer | Une fois par administrateur et par version, dans ses sessions ouvertes ou à sa prochaine connexion. |
| 📱 **Service externe** : ntfy, Discord, Telegram ou webhook | à choisir et configurer | Une fois par version, dès qu'elle est détectée (au démarrage puis toutes les 6 heures). |

## Message dans Jellyfin

Quand une nouvelle version est détectée, chaque administrateur connecté voit s'afficher une fenêtre « Jellyfin X est disponible » sur ses appareils : interface web, application mobile, application TV… Un administrateur qui n'est pas connecté la voit à sa prochaine connexion.

- Le message n'est montré qu'**une fois par administrateur et par version**, même après un redémarrage du serveur.
- Il ne dépend pas de la modification de `index.html` : il fonctionne aussi avec Docker, sans le plugin File Transformation.
- Il est rédigé dans la langue du serveur (**Tableau de bord → Paramètres → Langue d'affichage préférée**).
- Son affichage dépend de l'application : la plupart des applications officielles l'affichent, certaines applications tierces non.

Pour le désactiver, décochez **Afficher un message dans les sessions Jellyfin des administrateurs**.

## Service externe

Choisissez le service dans **Envoyer aussi à**, remplissez les champs qui apparaissent, cliquez sur **Enregistrer**, puis sur **Envoyer une notification de test**.

La notification contient le titre (« Jellyfin X est disponible »), la version installée, un **extrait des nouveautés traduites** et le lien vers la page GitHub de la version. La langue est celle imposée dans l'onglet Traduction, sinon celle du serveur.

> 🔒 Le texte de la notification passe par le service choisi. Les jetons et URL sont enregistrés en clair dans la configuration du plugin, comme pour les autres plugins.

### ntfy

[ntfy](https://ntfy.sh) envoie des notifications push sur Android, iPhone et navigateur. Il est gratuit, sans compte, et peut être auto-hébergé.

1. Installez l'application ntfy sur votre téléphone.
2. Choisissez un nom de sujet **difficile à deviner**, par exemple `jellyfin-a7f3k9q2`. Sur ntfy.sh, toute personne qui connaît le nom peut lire le sujet.
3. Dans l'application, touchez **+** et abonnez-vous à ce sujet.
4. Dans Release Check : **Envoyer aussi à** → *ntfy*, **Serveur ntfy** `https://ntfy.sh` (ou l'adresse de votre serveur), **Sujet ntfy** : le nom choisi.
5. **Jeton d'accès** : seulement si votre serveur ntfy protège le sujet. Créez un jeton dans l'interface web de ntfy (**Compte → Jetons d'accès**) ou avec `ntfy token add <utilisateur>`.

### Discord

1. Dans Discord, ouvrez **Paramètres du serveur → Intégrations → Webhooks → Nouveau webhook**.
2. Choisissez le salon, puis cliquez sur **Copier l'URL du webhook**.
3. Dans Release Check : **Envoyer aussi à** → *Discord*, collez l'URL dans **URL du webhook Discord**.

Le message apparaît dans le salon, envoyé par « Release Check », avec un lien vers la version.

### Telegram

1. Dans Telegram, écrivez à [@BotFather](https://t.me/BotFather), envoyez `/newbot` et suivez les étapes. Il vous donne un **jeton** du type `123456789:AAE…`.
2. Ouvrez la conversation avec votre nouveau bot et envoyez-lui un message (par exemple `/start`). Sans cela, le bot n'a pas le droit de vous écrire.
3. Trouvez l'**identifiant de la conversation** :
   - en écrivant à [@userinfobot](https://t.me/userinfobot), qui renvoie votre identifiant ;
   - ou en ouvrant `https://api.telegram.org/bot<jeton>/getUpdates` dans un navigateur : c'est la valeur `"chat":{"id": …}`.
   Pour un groupe, ajoutez le bot au groupe : l'identifiant commence alors par `-`.
4. Dans Release Check : **Envoyer aussi à** → *Telegram*, puis renseignez le jeton et l'identifiant.

### Webhook générique (Home Assistant, n8n, Apprise…)

Release Check envoie une requête `POST` avec ce JSON :

```json
{
  "event": "jellyfin.update_available",
  "title": "Jellyfin 12.5.0 est disponible",
  "message": "Jellyfin 12.5.0 est disponible (version installée : 12.4.0). Les nouveautés sont dans Tableau de bord → Release Check.",
  "installedVersion": "12.4.0",
  "latestVersion": "12.5.0",
  "tag": "v12.5.0",
  "url": "https://github.com/jellyfin/jellyfin/releases/tag/v12.5.0",
  "language": "fr",
  "releaseNotes": "# 🚀 Serveur Jellyfin 12.5\n\n…"
}
```

`releaseNotes` contient les notes complètes, traduites, en Markdown.

**Exemple avec Home Assistant** : créez une automatisation déclenchée par un webhook (**Paramètres → Automatisations → Créer → Déclencheur : Webhook**), puis mettez dans Release Check l'URL `http://homeassistant.local:8123/api/webhook/<identifiant>`. En YAML :

```yaml
alias: Nouvelle version de Jellyfin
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

## Tester

**Envoyer une notification de test** enregistre les réglages, puis envoie un test avec la dernière version publiée de Jellyfin, même si vous l'avez déjà :

- un message dans **vos** sessions Jellyfin (si le message aux administrateurs est activé) ;
- une notification au service externe, avec un titre commençant par « Notification de test de Release Check ».

Le bouton est masqué quand aucune notification n'est activée. En cas d'échec, l'erreur renvoyée par le service s'affiche aussitôt.

## En cas de problème

| Erreur ou symptôme | Cause probable |
|---|---|
| `401` ou `403` | Jeton refusé (ntfy, Telegram) ou URL de webhook Discord révoquée. |
| `404` | Adresse incorrecte : URL du webhook, serveur ntfy, ou jeton Telegram mal copié. |
| Telegram : `chat not found` | Vous n'avez pas encore écrit au bot, ou l'identifiant est faux. |
| `missing …` | Un champ obligatoire est vide. |
| Délai dépassé, nom d'hôte inconnu | Le serveur Jellyfin n'a pas accès à Internet ou à cette adresse (pare-feu, réseau Docker). |
| Pas de message dans Jellyfin | Seuls les administrateurs le reçoivent, une fois par version ; vérifiez que l'application utilisée affiche les messages du serveur. |

Si une notification externe échoue, elle est retentée à la vérification suivante. Les erreurs sont aussi écrites dans les journaux du serveur, dans les lignes qui commencent par `Jellyfin.Plugin.ReleaseCheck`. Voir aussi [[Dépannage]].
