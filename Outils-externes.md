# Outils externes

| Outil | Rôle principal |
|-------|----------------|
| `ffprobe` | analyse des flux, chapitres et métadonnées |
| `mediainfo` | frame count et informations HDR fines |
| `ffmpeg` | encodage, remux, copie de flux, extraction de sous-titres, préparation des pistes et des conteneurs non Matroska |
| `dovi_tool` | extraction, injection, vérification et édition Dolby Vision dans HDR Studio |
| `hdr10plus_tool` | extraction, injection et correction des métadonnées HDR10+ |
| `NVEncC` | encodage et filtres NVIDIA, facultatif ; installable depuis **Extensions** (voir [NVEncC](Plugins#nvencc)) |
| `muxiveo-rife` | moteur vidéo MVO : [débruitage MVO-R2](Debruitage-MVO-R2) et [interpolation MVO-RIFE](Plugin-MVO-RIFE) sur GPU |
| `nvidia-smi` | fallback de détection NVENC sous Linux |

Le muxer Matroska natif est intégré à Muxiveo : **MKVToolNix n’est pas requis**. FFmpeg reste nécessaire pour encoder, convertir ou préparer certains flux. TensorRT est une [[extension facultative|Plugin-TensorRT]], sans obligation de carte NVIDIA pour les fonctions courantes.

La mesure de luminance et l’analyse des couches dans [[HDR Studio|HDR-Studio]] utilisent l’extension [[mvo-fel|Plugin-Merge-FEL]] 0.4.0 ou plus récente. L’inspection des en-têtes et des métadonnées dynamiques reste accessible sans cette extension.
