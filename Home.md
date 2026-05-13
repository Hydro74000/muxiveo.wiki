# 🎬 Mediarecode

FULL Vibecoded App for Proof of Concept - no human code, only human prompts and eyes.

Interface graphique pour préparer des fichiers vidéo, remuxer sans perte, réencoder avec `ffmpeg` (et `NVencC` en option pour NVidia), et fusionner des métadonnées Dolby Vision / HDR10+.

Cette documentation correspond à **Mediarecode v2.2.0**.

## Vue rapide

| Outil | Usage | Qualité |
|-------|-------|---------|
| **Conteneur & Encodage** | sélectionner les pistes, les réordonner, éditer langue/titre/flags, gérer titre/tags/chapitres/pièces jointes, enrichir les tags via TMDB/IMDb, puis copier ou réencoder | copie = sans perte, encodage = avec recompression |
| **Fusion DoVi / HDR10+** | injecter les métadonnées HDR d'un fichier source dans le flux vidéo HEVC d'un autre fichier | sans perte |

> Les panneaux **Remuxage** et **Encodage** forment un seul workflow. Le panneau Remuxage prépare le conteneur ; le panneau Encodage décide comment traiter la vidéo et l'audio.

**Drag-and-drop global** : n'importe quel fichier média peut être déposé directement sur la fenêtre principale, quelle que soit la page active. Les formats sources supportés sont centralisés dans `core/file_types.py` (MKV, MP4, MOV, M4V, AVI, TS, M2TS, WEBM, HEVC brut, SRT, etc.).

**Ouverture système** : l'application se déclare comme candidate dans les menus "Ouvrir avec..." sur Linux (AppImage), Windows (.exe) et macOS (.app), sans devenir l'application par défaut. Quand elle est lancée avec un fichier, celui-ci est chargé automatiquement comme source.

## Focus profils

Le chapitre [[Profils]] est maintenant une section de référence à part entière.
Il couvre l'éditeur low-code, les critères avec expressions, les aliases, le
rendu régionalisé des langues et l'utilisation CLI/JSON.

<img src="assets/profiles/profile-lifecycle.svg" alt="Cycle d'application d'un profil Mediarecode" width="760">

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
