# Sonorium

Lecteur de musique pour **Android** et **Windows**, qui utilise ta propre musique stockée sur l'appareil.

## Télécharger

- **Windows** : télécharge `Sonorium Setup x.y.z.exe` depuis la dernière [release](https://github.com/CantinP/Sonorium-downloads/releases/latest), puis lance-le.
- **Android** : télécharge `Sonorium.apk` depuis la dernière [release](https://github.com/CantinP/Sonorium-downloads/releases/latest), ouvre-le et autorise l'installation depuis cette source si Android le demande.

## Avertissements à l'installation

Windows et Android peuvent afficher un avertissement de sécurité à l'installation, du genre « éditeur inconnu », « application dangereuse » ou « application non vérifiée ». C'est normal : Sonorium n'est pas signée par une entreprise certifiée. Les certificats qui permettent à Windows et Android de reconnaître un éditeur coûtent cher chaque année, et Sonorium est un projet gratuit. Le code est fait pour lire ta musique, il n'y a rien de caché dedans.

- **Windows** : clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.
- **Android** : accepte l'installation depuis cette source, puis valide. Si Google Play Protect demande son avis, choisis **Installer quand même**.

Si tu n'es pas à l'aise avec ça, ne télécharge que depuis cette page.

## Autorisations

### Android

Accordées à l'installation, sans question :
- **Lire les fichiers audio** (`READ_MEDIA_AUDIO`, ou `READ_EXTERNAL_STORAGE` sur les anciennes versions d'Android) : pour trouver tes musiques.
- **Lecture en arrière-plan** (`FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`) : la musique continue quand l'écran est éteint.
- **Rester éveillé pendant la lecture** (`WAKE_LOCK`).
- **Régler le son** (`MODIFY_AUDIO_SETTINGS`) : pour l'égaliseur.
- **Installer les mises à jour** (`REQUEST_INSTALL_PACKAGES`).
- **Internet** : pour les paroles, le tempo et les mises à jour.

Demandées dans l'app, au moment où tu utilises la fonction :
- **Accès à la médiathèque** : au premier lancement, pour afficher ta bibliothèque. Sans elle, aucune musique ne s'affiche.
- **Localisation précise, pendant l'utilisation** : pour le mode voiture. Elle n'est utilisée que quand l'app est ouverte.
- **Suppression de fichiers** : si tu supprimes un titre depuis l'app, Android demande une confirmation.
- **Notifications** : pour afficher les contrôles de lecture.

Si tu refuses une autorisation, l'app peut t'ouvrir les réglages pour que tu la donnes à la main.

### Windows

- **Aucune autorisation spéciale** pour lire ta musique : Sonorium lit les dossiers de ton compte.
- **Pas besoin d'administrateur** pour l'installer, sauf si tu choisis un dossier protégé comme `Program Files`.
- **Internet** : pour les paroles en ligne, la première transcription (téléchargement du modèle) et les mises à jour.
- **Pare-feu Windows** : l'overlay OBS tourne uniquement sur ton ordinateur. Si Windows demande une autorisation, accepte-la, sinon le lien OBS ne fonctionnera pas.

## Fonctionnalités

### Commun aux deux versions

- Bibliothèque complète : titres, artistes, albums, dossiers.
- Recherche, tri, favoris, étiquettes et playlists.
- Playlists intelligentes qui se remplissent toutes seules selon des règles : durée minimum, artiste, étiquette, favoris, pas écoutée depuis X jours, et tempo (BPM).
- Statistiques d'écoute.
- Sauvegarde et restauration de tes favoris, playlists et étiquettes.
- Thème nuit ou jour.
- Paroles synchronisées : d'abord cherchées en ligne, sinon transcrites automatiquement sur ton appareil.
  - Choix de la langue parmi plus de 30 langues, avec détection automatique possible.
  - Relance de la transcription si le résultat ne convient pas.
  - Décalage des paroles de ±0,5 s pour les synchroniser.
  - Recherche de titres à partir d'un mot des paroles.
- Tempo (BPM) : calcul automatique pour chaque titre, et filtre par tempo.
- Égaliseur à 10 bandes avec des préréglages.

### Android

- Mode voiture : s'active tout seul quand tu roules, avec un écran simplifié, des commandes faciles à atteindre et les paroles.
- Le thème du mode voiture suit le lever et le coucher du soleil.
- Vérification et installation des mises à jour depuis l'app.

### Windows

- Scan automatique de tes dossiers de musique. Les dossiers de jeux et d'applications sont ignorés.
- Normalisation du volume : les titres ont à peu près le même niveau sonore.
- Effets audio : boost des basses, amélioration des voix et réverbération.
- Overlay pour OBS : affiche le titre en cours dans ton stream, avec couleurs personnalisables et un assistant de configuration.
- Réduction dans la barre système : Sonorium continue de jouer quand tu fermes la fenêtre. Pour quitter, clique droit sur l'icône de la barre système, puis **Quitter**.
- Mises à jour automatiques.

## Mises à jour automatiques

Tu n'as pas besoin de retélécharger l'app à chaque nouvelle version :

- **Windows** : au démarrage et toutes les 6 heures, Sonorium vérifie s'il existe une nouvelle version. Si oui, elle se télécharge en arrière-plan, puis l'app propose de **redémarrer l'app** (seule Sonorium redémarre, pas l'ordinateur) pour installer la mise à jour. Tu peux aussi lancer la vérification à la main dans **Réglages → Mises à jour**.
- **Android** : au lancement, l'app vérifie s'il existe une nouvelle version et propose de l'installer. Il suffit de valider : l'installeur Android s'ouvre, et il n'y a pas de redémarrage du téléphone. Tu peux aussi vérifier à la main dans **Réglages → Mises à jour**.

Les mises à jour ne sont jamais forcées : tu choisis quand les installer.

## Changelog

Les changements de chaque version sont dans [CHANGELOG.md](CHANGELOG.md).
