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

## Mises à jour automatiques

Tu n'as pas besoin de retélécharger l'app à chaque nouvelle version :

- **Windows** : au démarrage et toutes les 6 heures, Sonorium vérifie s'il existe une nouvelle version. Si oui, elle se télécharge en arrière-plan, puis l'app propose de **redémarrer l'app** (seule Sonorium redémarre, pas l'ordinateur) pour installer la mise à jour. Tu peux aussi lancer la vérification à la main dans **Réglages → Mises à jour**.
- **Android** : au lancement, l'app vérifie s'il existe une nouvelle version et propose de l'installer. Il suffit de valider : l'installeur Android s'ouvre, et il n'y a pas de redémarrage du téléphone. Tu peux aussi vérifier à la main dans **Réglages → Mises à jour**.

Les mises à jour ne sont jamais forcées : tu choisis quand les installer.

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

## Changelog

Les changements de chaque version sont dans [CHANGELOG.md](CHANGELOG.md).
