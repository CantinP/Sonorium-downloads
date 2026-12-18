# Changelog

## 1.0.12

Son et confort d'utilisation, sur Android et sur Windows.

- **Fondu entre les titres** : le volume monte et descend de façon continue, sans paliers. La courbe suit l'oreille : le son ne tombe plus d'un coup à la fin.
- **Android en arrière-plan** : le fondu et la normalisation fonctionnent aussi écran éteint. Le titre suivant ne joue plus presque en silence après un fondu.
- **Normalisation** : plus de silence ni de début de morceau écrasé. Le niveau d'un titre déjà mesuré s'applique tout de suite. Pour un titre jamais mesuré, le volume s'ajuste en douceur au lieu de sauter. Les deux titres suivants sont mesurés à l'avance.
- **Réglages** : le fondu (désactivé, 3 s ou 6 s) et la normalisation (activée ou désactivée) se choisissent avec des boutons qui montrent toutes les options.
- **Tri** : « Titre 2 » passe avant « Titre 10 ». Sur Windows, le tri par artiste range ensuite par album, puis par titre.
- **Recherche Android** : sans accents (« angele » trouve « Angèle »).
- **Windows** : le bouton de lecture aléatoire montre s'il est activé, et la barre de recherche est plus large.

## 1.0.11

- **Publication** : les builds ne s'arrêtent plus quand le quota de stockage de GitHub est atteint.

## 1.0.10

- **Sécurité** : le PC restreint les accès réseau et les fichiers que l'interface peut lire ou supprimer. Il n'accepte que les services utilisés par l'app, et seulement des fichiers audio. La fenêtre fonctionne en mode sandbox.
- **Mises à jour** : le téléphone cherche un APK dans les dix dernières releases. Une release sans APK ne bloque plus la détection. Le PC lit toujours la release « latest », qui contient le fichier de mise à jour.
- **Android** : la sauvegarde automatique du compte Google est désactivée pour les données de l'app.
- **Dépendances** : mises à jour de sécurité pour la transcription et la lecture des métadonnées.

## 1.0.9

- **Normalisation** : plus de silence au changement de titre.

## 1.0.8

- **Normalisation du volume** sur Android, comme sur Windows.

## 1.0.7

- **Sécurité** : sauvegarde automatique Android désactivée. Mise à jour des dépendances de build du téléphone.
- **Mises à jour** : la release APK ne devient plus la release « latest », pour que la mise à jour Windows trouve toujours son fichier.

## 1.0.6

- **Mise à jour Android** : correction de la détection d'une version plus récente.
- **Réglages** : le défilement des réglages Android est corrigé.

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
