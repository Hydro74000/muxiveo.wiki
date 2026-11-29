# Nouveautés de Muxiveo v5.2.0

Muxiveo v5.2.0 apporte un nouveau débruiteur, MVO-R2, l’alignement automatique de la Fusion DoVi / HDR10+, l’extraction de pistes et de couches Dolby Vision depuis le panneau Conteneur, des Paramètres réorganisés et une ligne de commande qui couvre désormais toutes les fonctions de l’interface.

---

## 🧽 Débruitage MVO-R2

- **Nouveau débruiteur par défaut** du filtre « Débruitage » (panneau Encodage) : il s’appuie sur les images voisines pour retirer le grain et le bruit en gardant le détail. NLMeans reste au choix.
- **Niveau Auto** dosé plan par plan (une source propre est à peine touchée), ou Léger, Moyen, Fort ; réglage Animation.
- **Compensation de netteté** : rend une partie du détail fin retiré, jamais le grain.
- **Mode Auto** : calcul allégé en UHD, sans perte de détail visible.
- **HDR et Dolby Vision** : sortie 10 bits, MaxCLL / MaxFALL conservés ou mesurés sur l’image débruitée, métadonnées dynamiques copiées et contrôlées ; débruitage puis interpolation dans le même passage ; accélération TensorRT sur NVIDIA compatible.
- L’extension `mvo-rife` s’appelle désormais **Moteur vidéo MVO (débruitage, interpolation)**.

Guide : [[Débruitage MVO-R2|Debruitage-MVO-R2]].

---

## 🎬 Fusion DoVi / HDR10+ : alignement automatique

- **Mode Automatique** (par défaut) : Muxiveo compare l’image des deux films et retrouve la correspondance image par image avant d’injecter le Dolby Vision et le HDR10+ — images en plus ou en moins (logos, plans coupés ou ajoutés), cadrage IMAX ou format large, autre définition, Film 1 en MKV, MP4 ou TS. Chaque plan est vérifié sur l’image ; refus seulement si les deux films ne se correspondent pas globalement (moins de 90 % de la durée des plans vérifiés concordante), tout écart local étant signalé.
- **Zone active (L5)** recalculée d’après le cadrage de Film 1, **L6** aligné sur le HDR10 de la sortie, **chapitres** de Film 2 recalés sur Film 1.
- Images ajoutées dans Film 1 comblées par les métadonnées voisines (jamais de trou), signalées ; case **« Vérifier Film 2 image par image »** ; le mode **Strict** garde l’ancien comportement (comptages identiques exigés).
- **Film 2 illisible** : arrêt avec la cause (jamais de repli silencieux vers le HDR10 seul) ; une fenêtre propose de **forcer l’alignement sur les métadonnées** (coupes seules, non vérifié sur l’image, signalé), pour ce lancement seulement.

Guide : [Fusion DoVi / HDR10+](Interface-et-usage#fusion-dovi--hdr10).

---

## 📦 Conteneur et encodage

- **Muxage Matroska natif par défaut** : le réglage « Backend de muxage » vaut désormais **Auto**, qui choisit l’assembleur natif pour toute sortie `.mkv` possible (FFmpeg reste au choix ; un réglage FFmpeg enregistré par une version précédente passe une fois à Auto). Les paquets sont écrits dans l’ordre de leurs horodatages : l’audio et les sous-titres pris dans une autre source que la vidéo ne sont plus écrits des minutes en avance, les sous-titres qu’un disque UHD range hors de l’ordre d’affichage sont remis en ordre, et les pistes d’une source MP4 / MOV sont copiées sans fichier intermédiaire. Le journal signale une piste encore écrite en retard. Voir [Choisir le muxage Matroska](Workflows#choisir-le-muxage-matroska).
- **Extraire** par clic droit : piste audio ou de sous-titres, flux vidéo, RPU Dolby Vision, métadonnées HDR10+, couches de base et d’amélioration d’un Dolby Vision profil 7, pièces jointes. Voir [Extraire une piste](Interface-et-usage#extraire-une-piste-une-couche-ou-une-pièce-jointe).
- **Encodage en échec** : une fenêtre propose de conserver les fichiers temporaires pour examen. Voir [Si un encodage échoue](Encodage-video-et-HDR#si-un-encodage-échoue).
- **x265** : réglage des images encodées en parallèle (frame-threads) et nouveaux paramètres avancés (`qg-size`, `deblock`, `qcomp`, `cbqpoffs` / `crqpoffs`, `b-intra`, `rc-lookahead`).
- **HDR10+ généré depuis le Dolby Vision** : nouvelle option du panneau Encodage, à l’encodage comme en copie, valeurs mesurées sur l’image (extension mvo-fel) ou estimées depuis le L1 du RPU. Voir [Générer le HDR10+](Encodage-video-et-HDR#générer-le-hdr10-depuis-le-dolby-vision).
- **Panneau Encodage plus prévisible** : avec « Appliquer à toutes », les options HDR (HDR10, Dolby Vision, HDR10+, tone mapping) suivent votre choix commun sans écraser celles des autres pistes ; les valeurs HDR10 saisies sont conservées.

---

## 🎙️ Studio d’Hybridation

- **Recette** : **Exporter la recette…** / **Importer la recette…** enregistrent la sélection des pistes et les réglages d’une saison pour les réappliquer. Voir [[Hybridation]].

---

## ⚙️ Paramètres et installation

- **Paramètres en onglets** (un par thème), avec une fenêtre Enregistrer / Ignorer / Annuler si vous quittez avec des modifications non enregistrées. Les options sans effet ont été retirées ; le pic de l’écran simulé se règle dans HDR Studio. Voir [Paramètres](Interface-et-usage#paramètres).
- **Variante AllInc NoVidia** (AppImage et installateur Windows) : identique à l’AllInc, sans NVEncC, installé au premier lancement si un GPU NVIDIA est détecté. Voir [[Installation]].
- **NVEncC dans Extensions** : installation, mise à jour et suppression depuis la page Extensions. Voir [NVEncC](Plugins#nvencc).

---

## 💻 Ligne de commande

Toutes les fonctions de l’interface, sauf Fusion DoVi, sont disponibles en ligne de commande :

- **encodage complet** (`encode`), aperçus et presets d’encodage ;
- **extraction** de pistes, couches Dolby Vision et pièces jointes (`extract`) ;
- **HDR Studio** : recommandations et correction des métadonnées (`inspect --hdr --hdr-advice`, `hdr-patch`) ;
- **synchronisation en chaîne** et calibrations du Synchro Studio (`calibration`) ;
- **hybridation** sur le moteur du Studio, avec ses recettes (`hybrid`) ;
- **TMDB**, profils, titres Blu-ray, **réglages** (`config`), dossier de travail, NVEncC et **installation des mises à jour** (`version --install`) ;
- **aide complète et traduite** (`help`).

Pour piloter Muxiveo depuis un script ou un autre logiciel, chaque fonction s’appelle aussi en JSON (`call`) ou via un processus de service (`serve`).

> **Changement pour `hybrid` :** sans recette ni profil, la sélection des pistes est désormais celle du Studio (audio du master en anglais, japonais ou VO ; audio et sous-titres français des donneurs).

Guides : [[CLI headless|CLI-headless]], [[Encodage et extraction|CLI-Encodage]], [[HDR en CLI|CLI-HDR]], [[API et automatisation|CLI-API-et-automatisation]].

---

## 🛠️ Corrections notables

- Fusion DoVi : un RPU qui ne correspond pas à l’image de base de Film 1 (P8.4 sur un Film 1 PQ, Film 1 Dolby Vision P5…) est refusé avec la marche à suivre ; une sortie HLG avec RPU P8.4 est annoncée P8.4.
- Dolby Vision P8.4 accompagné de HDR10+ reconnu (il était lu comme P8.1).
- Fusion DoVi : cadence de la sortie lue 24,417 i/s au lieu de 23,976 dans le panneau Conteneur.
- Encodage depuis le panneau Conteneur avec tous les sous-titres décochés : tous ceux de la source étaient copiés en sortie.
- Sous-titres VobSub extraits en Matroska (`.mks`) : l’extraction échouait.
- Paramètres avancés saisis à la main repris dans le dialogue pour tous les encodeurs.
- Titre ou langue de piste vidés dans Conteneur (ou par un profil) : effacés en sortie au lieu d’être repris de la source, variantes audio comprises.
- Cadence aberrante `500/21` de certaines sources lue comme 23,976 i/s.
- Jeton TMDB (*bearer*) reconnu lorsqu’il est saisi dans le champ de la clé d’API.
