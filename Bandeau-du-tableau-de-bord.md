**🇫🇷 Français** · [[🇬🇧 English|Dashboard-banner]]

# Bandeau du tableau de bord

Jellyfin ne permet pas aux plugins d'ajouter directement des éléments au tableau de bord. Release Check ajoute donc un petit script à l'interface web, qui affiche le bandeau quand une mise à jour existe.

![Bandeau « Jellyfin 12.5.0 est disponible » sur le tableau de bord](https://raw.githubusercontent.com/abarthau/jellyfin-plugin-release-check/main/docs/images/dashboard-banner.svg)

## Comment le script est installé

Au démarrage du serveur, le plugin essaie dans cet ordre :

1. **Avec le plugin [File Transformation](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation)**, s'il est installé : la page `index.html` est modifiée à la volée au moment où elle est envoyée au navigateur. Rien n'est écrit sur le disque.
2. **Sinon, en modifiant `index.html`** dans le dossier de l'interface web. La balise est remise automatiquement à chaque démarrage, par exemple après une mise à jour de Jellyfin.

Le résultat est écrit dans les journaux du serveur :

| Message | Signification |
|---|---|
| `Bandeau installé via le plugin File Transformation` | ✅ Méthode 1 |
| `Bandeau ajouté à /…/index.html` | ✅ Méthode 2 |
| `Impossible de modifier "/usr/share/jellyfin/web/index.html" (Access to the path … is denied.)` | ❌ Le dossier est en lecture seule : installez File Transformation |
| `Fichier introuvable : …/index.html` | ❌ Interface web absente ou ailleurs : installez File Transformation |

## Cas de Docker

Dans l'image Docker officielle, le dossier de l'interface (`/usr/share/jellyfin/web`) n'est **pas modifiable** par Jellyfin. La méthode 2 échoue donc, et le bandeau ne s'affiche pas tant que File Transformation n'est pas installé.

### Installer File Transformation

1. Suivez les instructions d'installation du [projet File Transformation](https://github.com/IAmParadox27/jellyfin-plugin-file-transformation) (ajout de son dépôt dans **Plugins → Dépôts**, puis installation depuis le catalogue).
2. Redémarrez Jellyfin.
3. Vérifiez dans les journaux la présence de `Bandeau installé via le plugin File Transformation`.
4. Rechargez complètement la page dans le navigateur (Ctrl+F5).

> 💡 Sans File Transformation, **tout le reste fonctionne** : la page du plugin dans le menu du tableau de bord affiche l'état et le dernier changelog traduit, le journal d'activité et la tâche planifiée sont actifs.

## Le bandeau ne s'affiche toujours pas ?

- **Votre Jellyfin est à jour** : le bandeau n'apparaît que s'il existe une version plus récente. Vérifiez sur la page du plugin. Pour tester, cochez *Signaler aussi les versions de test* (onglet Vérification) s'il existe une beta ou rc plus récente.
- **Vous l'avez masqué** : le bouton *Masquer* le cache jusqu'à la version suivante, dans ce navigateur.
- **Vous n'êtes pas administrateur** : le bandeau est réservé aux administrateurs.
- **Le réglage est désactivé** : onglet Affichage, *Afficher un bandeau sur le tableau de bord*.
- **Cache du navigateur** : rechargez avec Ctrl+F5.

Voir aussi [[Dépannage]].
