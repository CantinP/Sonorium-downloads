# Changelog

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
