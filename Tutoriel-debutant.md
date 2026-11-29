# Tutoriel débutant : le remux (panneau Conteneur)

Ce guide vous montre pas à pas comment préparer un fichier **MKV** propre dans l’interface graphique de **Muxiveo** sans réencoder la vidéo : tri des pistes, drapeaux, métadonnées TMDB, chapitres, synchronisation audio, tags et pièces jointes.

![Parcours Remux en trois étapes : déposer les sources, trier et enrichir, exporter en MKV](assets/guides/gui-quickstart.svg)

---

## 1. Remux simple en 3 clics

*(Au tout premier lancement, ouvrez **Tableau de bord** à gauche et vérifiez que **`ffmpeg`** et **`ffprobe`** sont en **vert** ; sinon cliquez sur **Vérifier les outils**.)*

1. Cliquez sur **Conteneur** dans la barre latérale gauche.
2. Glissez-déposez un ou plusieurs fichiers (`.mkv`, `.mp4`, `.srt`…) dans **FICHIERS SOURCES**, ou cliquez sur **+ Ajouter des fichiers…**.

![Panneau Conteneur vide : zone de dépôt des sources et choix du fichier de sortie](assets/img/Muxiveo-fr-02.png)

3. Vérifiez **FICHIER DE SORTIE** en bas (bouton **Choisir…** pour changer le nom ou le dossier) et laissez **Muxage** sur **Auto** (assembleur Matroska natif rapide par défaut).
4. Cliquez sur le bouton bleu **Remux & Encode** en bas à droite et suivez l’avancement dans la barre et le **Journal d’exécution**.

![Remuxage en cours : barre de progression, bouton Annuler et journal d’exécution](assets/img/Muxiveo-fr-10.png)

> **Astuce :** utilisez le bouton **Workflow** (`Ctrl+S` / `Ctrl+O`) au-dessus des pistes pour sauvegarder votre projet ou recharger la dernière session.

---

## 2. Sélection et ordre des pistes

Chaque fichier ajouté reçoit une **pastille de couleur** (rouge, vert, etc.) dans **FICHIERS SOURCES** et au début de chaque ligne du tableau **PISTES**.

![Panneau Conteneur avec deux sources colorées et le tableau des pistes](assets/img/Muxiveo-fr-03.png)

- **Garder / retirer** : cochez uniquement les pistes voulues (vidéo `V`, audio `A`, sous-titres `S`). La case dans l’en-tête coche ou décoche tout d’un coup ; le bouton **Sélectionnées seulement** masque les pistes décochées.
- **Réordonner** : glissez-déposez une ligne vers le haut ou le bas pour fixer l’ordre final dans le MKV.
- **Sous-titres embarqués EIA-608/708** : lorsqu’ils existent dans la vidéo, ils apparaissent sur une ligne dédiée **décochée par défaut** (suppression propre sans réencoder l’image). Cochez-la uniquement si vous souhaitez les conserver.

![Ligne Sous-titre embarqué EIA-608/708 décochée par défaut](assets/img/Muxiveo-fr-closed-captions.png)

- **Extraire une piste seule** : **clic droit** sur n’importe quelle piste → **Extraire…** pour l’enregistrer séparément sans lancer de remux complet.
- **Repartir à zéro** : le bouton **↺** (à côté de *Appliquer profil*) réinitialise pistes, ordre, éditions, synchro et chapitres d’après les sources.

---

## 3. Langues, titres et flags de pistes

- **Édition rapide** : **double-cliquez** directement sur la colonne **Langue** (code RFC 5646 : `fra`, `eng`, `jpn`, `und`…) ou **Titre** dans le tableau.
- **Édition complète et flags** : cliquez sur le bouton crayon (**✎**) à droite d’une ligne pour ouvrir **Éditer la piste** :
  - **Vidéo** : langue uniquement.
  - **Audio** : nom, langue, flags (*sans Forcé*) et décalage temporel manuel (ms).
  - **Sous-titres** : nom, langue, flags (*avec Forcé, sans Malvoyant*) et décalage temporel manuel (ms).

| Flag | Rôle sur le lecteur | Usage courant |
|---|---|---|
| **Piste activée** | Rend la piste disponible à la lecture | Coché par défaut |
| **Piste par défaut** | Piste sélectionnée automatiquement à l’ouverture | Audio principal et sous-titres principaux |
| **Forcé** *(sous-titres seuls)* | Affiché même si les sous-titres sont coupés | Traductions de panneaux / dialogues étrangers |
| **Malentendant** | Indique un sous-titre descriptif (SDH) ou audio adapté | Pistes `[SDH]` |
| **Malvoyant** *(audio seul)* | Indique une audiodescription | Pistes AD |
| **Langue d’origine** | Signale la VO | Piste audio originale |
| **Commentaires** | Signale une piste de commentaire audio / sous-titres | Commentaire du réalisateur |

---

## 4. Infos TMDB

*(Si besoin, renseignez d’abord votre clé API ou token Bearer TMDB dans **Paramètres → Métadonnées**.)*

1. Dans la carte **PIÈCES JOINTES & BALISES**, cliquez sur **IMDb / TMDB**.
2. La recherche est pré-remplie depuis le nom du fichier (les motifs `SxxExx` sélectionnent automatiquement l’onglet série, la saison et l’épisode).
3. Choisissez le résultat dans la liste puis cliquez sur **Insérer les balises**.

![Fenêtre de recherche TMDB avec pré-remplissage et sélection saison/épisode](assets/img/Muxiveo-fr-04.png)

Muxiveo remplit alors automatiquement le **Titre du fichier** (`Titre (Année)` ou `Titre - SxxExx - Titre épisode`), injecte les balises MKV (`DATE_RELEASED`, `GENRE`, `DIRECTOR`, `CAST`, `SYNOPSIS`…) et prépare la jaquette, téléchargée au lancement du remux.

---

## 5. Chapitres

La carte **CHAPITRES** (sous *Pièces jointes & balises*) gère le chapitrage du MKV final :

- **Conserver les chapitres** : coché par défaut. Décochez pour produire un fichier sans chapitres.
- **Multi-source** : si plusieurs fichiers portent des chapitres, choisissez lequel reprendre dans **Source des chapitres**.
- **Modifier / supprimer** : double-cliquez sur un timecode ou un nom pour l’éditer, ou cliquez sur **×** à droite de la ligne.
- **Ajouter** : cliquez sur **+ Ajouter un chapitre** et saisissez le timecode (`HH:MM:SS` ou `HH:MM:SS.mmm`) et le nom.

![Dialogue Ajouter un chapitre avec saisie du timecode et du nom](assets/img/Muxiveo-fr-06.png)

> Si vous synchronisez une source (étape suivante), les chapitres issus de cette source suivent automatiquement son décalage.

---

## 6. Synchro audio : offset vs sync réelle et contraintes

Quand vous assemblez une vidéo de référence avec l’audio ou les sous-titres d’une autre édition, les deux fichiers sont souvent décalés de quelques millisecondes ou secondes.

### Étape 1 — Calculer ou saisir le décalage

- **Automatique** : cliquez sur l’icône de synchronisation à droite de la piste audio ajoutée (ou **clic droit** → **Synchronisation automatique…** / **Synchronisation approfondie…**). L’écart mesuré s’affiche dans *Info* (`Δt +125 ms`, `Δt -320 ms`).
- **Visuel et à l’oreille** : **clic droit** → **Synchro Studio…** pour aligner les formes d’onde, détecter d’éventuelles coupures ou conversions de cadence (PAL 25 ↔ 23,976), et vérifier avec **Pré-écoute calée**.
- **Manuel** : si vous connaissez déjà l’écart, saisissez-le dans **Éditer la piste** (**✎**) → *Décalage temporel (ms)*.

![Synchro Studio : formes d’onde, ajustement en ms et pré-écoute calée](assets/img/Muxiveo-fr-12.png)

### Étape 2 — Sync offset vs Sync réelle

| Mode | Principe | Avantages | Limites |
|---|---|---|---|
| **Sync offset** *(par défaut)* | Écrit un simple décalage temporel dans l’en-tête du MKV | Instantané, **100 % sans réencodage** | Ne gère ni les coupures ni les changements de cadence ; certains téléviseurs ou lecteurs anciens peuvent mal lire un délai d’en-tête |
| **Sync réelle** *(réécriture physique)* | Aligne réellement le début des flux (ajout de silence / coupe, ou réécriture des timestamps sous-titres) | Compatible avec **tous** les lecteurs (*Zero Delay*) ; indispensable pour les coupures et conversions de cadence | Selon le format audio, peut nécessiter un réencodage ou imposer des limites sur les retards positifs |

- Pour activer la **Sync réelle** sur les décalages constants, cochez **Paramètres → Synchronisation → Réécrire physiquement les décalages audio/sous-titres** (et, au besoin, **Activer la sync réelle audio avancée**).
- Lorsqu’une piste a un décalage constant compatible, un **clic sur le badge** dans la colonne *Info* permet de basculer entre **Sync réelle** et **Sync offset**. (Les calibrations multi-segments ou changements de cadence imposent toujours la Sync réelle.)

### Contraintes selon le format

| Format de piste | Comportement en Sync réelle | Contrainte importante |
|---|---|---|
| **Sous-titres texte** (`SRT`, `ASS`, `VTT`) | Timestamps réécrits directement | **Sans perte** ; suit automatiquement l’audio de sa source (mode miroir) |
| **Sous-titres image** (`PGS`, `VobSub`) | Décalage constant en **Sync offset** | Pas de découpe multi-segments sans conversion texte |
| **Audio simple** (`AC-3`, `E-AC-3` standard, `AAC`) | Ajout de silence / coupe au début | **Audio réencodé** dans le même codec |
| **Atmos (`EAC3+JOC`, `TrueHD Atmos`) et `DTS` / `DTS-HD` / `DTS:X`** *(audio avancé)* | Coupe par paquets complets si avance (`Δt < 0`) | Métadonnées objet **jamais réencodées** ; précision à la trame près ; tout **retard positif (`Δt > 0`) reste en Sync offset** |
| **Lossless (`PCM`, `FLAC`, `TrueHD` sans Atmos)** *(audio avancé)* | Décodage + silence/coupe + réencodage lossless | Contenu sans perte, mais flux binaire différent de l’original (`TrueHD` expérimental) |
| **Autres formats lossy** (`MP3`, `Opus`, `Vorbis`…) *(audio avancé)* | Décodage + réencodage | Perte générationnelle possible |

---

## 7. Tags et pièces jointes

- **TITRE DU FICHIER** : définit la balise `Title` globale du MKV affichée par les lecteurs.
- **PIÈCES JOINTES & BALISES** :
  - Chaque source liste ses balises et ses pièces jointes (polices `.ttf` / `.otf` pour sous-titres ASS, jaquettes…) avec sa pastille de couleur : **cochez** uniquement ce que vous souhaitez conserver.
  - **Éditer les tags** : ouvre l’éditeur de balises globales (`TITLE`, `DATE_RELEASED`, `GENRE`, `SYNOPSIS`, etc.) pour modifier, ajouter ou retirer des champs manuellement.
  - **+ Ajouter…** : permet d’ajouter un fichier externe (jaquette `.jpg`/`.png`, police de sous-titres, `.nfo`…). Un clic sur une image l’ouvre en aperçu zoomable ; un **clic droit** permet de l’**Extraire…**.

![Éditeur de balises MKV globales](assets/img/Muxiveo-fr-05.png)

---

## Pour aller plus loin

- [[Tutoriel Encodage|Tutoriel-encodage]] — compresser, convertir l’audio, gérer le HDR et utiliser les filtres MVO-R2 / MVO-RIFE.
- [[Choisir son workflow|Choisir-son-workflow]] — savoir quand passer du remux à l’encodage ou au HDR Studio.
- [[Sauvegarde et reprise|Workflows-sauvegarde]] — enregistrer et réutiliser un workflow JSON.
- [[Hybridation et synchronisation|Hybridation]] — traiter une saison complète dans le Studio d’Hybridation.
- [[Qualité et réglages de la synchronisation|Synchronisation-qualite]] — seuils de perception et dépannage audio.
- [[Interface et usage|Interface-et-usage]] — référence complète de l’interface, des profils et de la fusion DoVi / HDR10+.
