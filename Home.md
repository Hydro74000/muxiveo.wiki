# Muxiveo

FULL Vibecoded App for Proof of Concept - no human code, only human prompts and eyes.

Interface graphique pour préparer des fichiers vidéo, remuxer sans perte, réencoder avec `ffmpeg` (et `NVencC` en option pour NVidia), et fusionner des métadonnées Dolby Vision / HDR10+.

Cette documentation correspond à **Muxiveo v3.0.0**.

## Vue rapide

| Outil | Usage | Qualité |
|-------|-------|---------|
| **Conteneur & Encodage** | sélectionner les pistes, les réordonner, éditer langue/titre/flags, gérer titre/tags/chapitres/pièces jointes, enrichir les tags via TMDB/IMDb, puis copier ou réencoder | copie = sans perte, encodage = avec recompression |
| **Fusion DoVi / HDR10+** | injecter les métadonnées HDR d'un fichier source dans le flux vidéo HEVC d'un autre fichier | sans perte |

> Les panneaux **Remuxage** et **Encodage** forment un seul workflow. Le panneau Remuxage prépare le conteneur ; le panneau Encodage décide comment traiter la vidéo et l'audio.

**Drag-and-drop global** : n'importe quel fichier média peut être déposé directement sur la fenêtre principale, quelle que soit la page active. Les formats sources supportés sont centralisés dans `core/file_types.py` (MKV, MP4, MOV, M4V, AVI, TS, M2TS, WEBM, HEVC brut, SRT, etc.).

**Ouverture système** : l'application se déclare comme candidate dans les menus "Ouvrir avec..." sur Linux (AppImage), Windows (.exe) et macOS (.app), sans devenir l'application par défaut. Quand elle est lancée avec un fichier, celui-ci est chargé automatiquement comme source.

## Fonctionnalités documentées

- Documentation alignée sur **Muxiveo**, avec le dépôt `Hydro74000/muxiveo` et le wiki `muxiveo.wiki`.
- Workflow **Conteneur & Encodage** unifié : remux `ffmpeg`, encodage logiciel ou matériel, offload GPU, TMDB, covers, `.nfo`, pièces jointes, chapitres et patch Matroska `MuxingApp`.
- Profils décisionnels : éditeur low-code, groupes/règles, critères obligatoires ou préférés, expressions `&` / `|`, aliases, keywords, ordre de pistes et application GUI/CLI.
- CLI headless enrichi : schéma JSON public, `exact-job`, `decision-profile`, validation/preview JSON, batch par dossier, `--auto-tmdb`, `--output-template`, `--summary` et logs JSON Lines.
- Synchronisation audio : calcul de décalage multi-source, offsets visibles par piste, réécriture physique optionnelle des offsets et stratégies audio avancées pour TrueHD/MLP, DTS/DTS-HD/DTS:X, EAC3+JOC/Atmos, PCM/LPCM, lossless et lossy.
- Distribution : binaires renommés Muxiveo, AppImage, DMG macOS, installateur Windows, metadata AppStream et intégration Homebrew Linux/macOS.

## Focus profils

Le chapitre [[Profils]] est une section de référence à part entière. Il couvre l'éditeur low-code, les critères avec expressions, les aliases, le rendu régionalisé des langues et l'utilisation CLI/JSON.

<img src="assets/profiles/profile-lifecycle.svg" alt="Cycle d'application d'un profil Muxiveo" width="760">

## Navigation

- [[Installation]]
- [[Interface et usage|Interface-et-usage]]
- [[Profils]]
  - [[Éditeur et règles|Profils-editeur-et-regles]]
  - [[Critères et expressions|Profils-criteres-expressions]]
  - [[Actions et keywords|Profils-actions-keywords]]
  - [[Aliases et langues|Profils-aliases-langues]]
  - [[CLI et JSON|Profils-cli-json]]
- [[Thèmes et localisation|Themes-et-localisation]]
- [[Configuration]]
- [[Workflows]]
- [[CLI headless|CLI-headless]]
- [[Outils externes|Outils-externes]]
- [[Troubleshooting windows|Troubleshooting-windows]]
