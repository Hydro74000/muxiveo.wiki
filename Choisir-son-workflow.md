# Choisir son workflow

Partez du résultat souhaité pour choisir le panneau et le guide adaptés. Si vous ouvrez Muxiveo pour la première fois, commencez par les guides illustrés pas-à-pas : **[[Tutoriel Remux|Tutoriel-debutant]]** et **[[Tutoriel Encodage|Tutoriel-encodage]]**.

![Trois choix : conserver l’image, la réencoder ou corriger ses métadonnées](assets/guides/workflow-choice.svg)


| Votre besoin | Où commencer ? | Guide |
|---|---|---|
| Garder l’image et choisir les langues ou sous-titres | **Conteneur**, vidéo en **Copy** | [Interface et usage](Interface-et-usage#conteneur--encodage) |
| Réduire le poids, changer de codec ou filtrer l’image | **Encodage** | [Encodage vidéo et HDR](Encodage-video-et-HDR) |
| Associer une vidéo à l’audio d’une autre édition | **Hybridation**, puis contrôle du calage | [Hybridation et synchronisation](Hybridation) |
| Retirer le grain ou le bruit de l’image | **Encodage**, filtre **Débruitage** (MVO-R2) | [Débruitage MVO-R2](Debruitage-MVO-R2) |
| Augmenter la fluidité sans changer la durée | **Encodage**, ligne **Interpolation** (moteur vidéo MVO) | [Interpolation MVO-RIFE](Plugin-MVO-RIFE) |
| Récupérer une piste, une pièce jointe ou le RPU Dolby Vision | **Conteneur**, clic droit → **Extraire** | [Extraire une piste](Interface-et-usage#extraire-une-piste-une-couche-ou-une-pièce-jointe) |
| Intégrer l’apport d’une couche Dolby Vision FEL | Installer **Merge FEL**, puis activer sa reconstruction dans Encodage | [Merge FEL](Plugin-Merge-FEL) |
| Comprendre le HDR ou comparer deux éditions | **HDR Studio** | [HDR Studio](HDR-Studio) |
| Corriger des métadonnées HDR sans réencoder | **HDR Studio → Édition** | [Écrire une copie corrigée](HDR-Studio#écrire-une-copie-corrigée) |
| Transférer Dolby Vision ou HDR10+ d’une autre édition | **Fusion DoVi / HDR10+** | [Fusion de métadonnées](Interface-et-usage#fusion-dovi--hdr10) |
| Réutiliser un projet ou traiter une série de fichiers | **Workflow**, profils ou CLI | [Sauvegarde](Workflows-sauvegarde), [Profils](Profils), [CLI headless](CLI-headless) |

## Préparer un premier fichier

1. Vérifiez les outils et les encodeurs disponibles dans le **Tableau de bord**.
2. Ajoutez les sources et choisissez les pistes à conserver.
3. Gardez **Copy** si vous souhaitez conserver l’image sans recompression ; choisissez un encodeur pour modifier ses pixels.
4. Contrôlez les langues, les sous-titres, la destination et les options HDR.
5. Lancez l’opération depuis la barre au-dessus du journal, puis testez le fichier final sur votre lecteur.

Pour essayer un débruitage ou une interpolation, coûteux en calcul, commencez par un extrait. Pour une hybridation, vérifiez le calage au début et à la fin, ainsi qu’aux changements de montage.

## Installer les fonctions facultatives

La page [[Plugins]] explique comment installer le moteur vidéo MVO (débruitage et interpolation), TensorRT, Merge FEL et NVEncC. Le remuxage, l’encodage classique et la fusion de métadonnées restent disponibles sans ces extensions. Les versions de l’application et des extensions se gèrent séparément : voir [[Mises à jour|Mises-a-jour]].
