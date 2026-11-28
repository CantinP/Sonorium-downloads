# Changelog

## 1.0.5

- **Réglages qui défilent** : sur Android, les panneaux des réglages (autorisations, apparence, couleurs, sauvegarde…) se parcourent maintenant jusqu'au bout. Auparavant, la fin de la page pouvait être inaccessible.

## 1.0.4

- **Mise à jour Windows corrigée** : le fichier d'installation s'appelle maintenant `Sonorium-Setup-x.y.z.exe`, le même nom que celui que l'app demande lors de la mise à jour. Le téléchargement ne renvoie plus d'erreur 404.

## 1.0.3

- **Couleurs personnalisables** : dans les réglages, tu peux choisir l'accent, le logo, le fond, les cartes, le texte et le texte secondaire. Chaque mode (nuit et jour) a sa propre palette. Des préréglages et un retour aux couleurs d'origine sont disponibles.

## 1.0.2

- **Mises à jour contrôlées** : l'app demande ta permission avant de télécharger une mise à jour, puis affiche une barre de progression. Un bouton « Vérifier les mises à jour » est dans les réglages.
- **Recherche d'artiste et de pochette** améliorée (voir 1.0.1).

## 1.0.1

Recherche des pochettes et des artistes améliorée, sur Android et sur Windows.

- **Artiste inconnu** : l'app consulte maintenant Deezer, iTunes et YouTube en même temps, au lieu de s'arrêter à la première source. Elle trouve donc l'artiste plus souvent.
- **Titres avec « feat. »** : le nom de l'invité sert à choisir le bon résultat. « Can't Hold Us (feat. Ray Dalton) » est rattaché au bon artiste.
- **Prudence conservée** : si plusieurs artistes correspondent au même titre, l'app laisse « Artiste inconnu » plutôt que de deviner. Tu peux toujours corriger à la main avec **✎ Modifier**.
- **Tolérance de durée** : une petite différence de durée (jusqu'à 10 secondes) est acceptée, par exemple entre une version album et une version radio, s'il n'y a qu'un seul artiste possible.
- **YouTube activé sur l'APK** : la source YouTube était désactivée dans les versions précédentes. Elle est maintenant active sur Android comme sur Windows.
- Les titres marqués « Artiste inconnu » sont recherchés à nouveau au premier lancement.

## 1.0.0

Première version publique, pour Android et Windows.

- Bibliothèque, recherche, favoris, étiquettes, playlists et playlists intelligentes (avec règles de tempo).
- Paroles synchronisées : recherche en ligne, transcription locale, plus de 30 langues, décalage et recherche dans les paroles.
- Tempo (BPM) et égaliseur.
- Android : mode voiture automatique, thème jour/nuit selon le soleil, mises à jour depuis l'app.
- Windows : normalisation du volume, effets audio, overlay pour OBS, réduction dans la barre système, mises à jour automatiques.
