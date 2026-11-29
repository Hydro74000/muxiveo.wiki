# Muxiveo

Muxiveo est un logiciel libre et open source (licence GNU GPLv3) permettant de préparer des fichiers vidéo, de remuxer sans recomprimer l’image, de réencoder, de synchroniser des pistes provenant de plusieurs éditions et de travailler les métadonnées HDR. Les traitements se déroulent sur votre machine, dans l’interface graphique ou en ligne de commande.

> ♡ **[Soutenir le développement de Muxiveo via PayPal](https://paypal.me/muxiveo)**

## Vue rapide

| Votre objectif | Outil | Guide |
|---|---|---|
| Choisir les pistes, langues, titres, chapitres et pièces jointes d’un MKV | **Conteneur**, vidéo en **Copy** | [Interface et usage](Interface-et-usage) |
| Réduire le poids, changer de codec ou filtrer l’image | **Encodage**, encodeurs logiciels ou matériels | [Encodage vidéo et HDR](Encodage-video-et-HDR) |
| Assembler une vidéo de référence avec l’audio ou les sous-titres d’une autre édition | **Hybridation**, contrôle du calage et des coupures | [Hybridation et synchronisation](Hybridation) |
| Inspecter le HDR, comparer deux éditions ou corriger leurs métadonnées | **HDR Studio** | [HDR Studio](HDR-Studio) |
| Transférer Dolby Vision/HDR10+ depuis une autre édition | **Fusion DoVi / HDR10+** | [Interface et usage](Interface-et-usage#fusion-dovi--hdr10) |
| Retirer le grain et le bruit en gardant le détail | **Encodage**, filtre Débruitage (MVO-R2) | [Débruitage MVO-R2](Debruitage-MVO-R2) |
| Augmenter la fluidité ou intégrer l’apport d’une couche FEL | **Extensions**, puis **Encodage** | [MVO-RIFE](Plugin-MVO-RIFE), [Merge FEL](Plugin-Merge-FEL) |
| Automatiser les choix et traiter plusieurs fichiers | **Profils** et **CLI** | [Profils](Profils), [CLI headless](CLI-headless) |

![Studio d’Hybridation Muxiveo](assets/img/Muxiveo-fr-11.png)

## Commencer

> **Nouveau sur Muxiveo ?** Suivez les guides pas-à-pas illustrés :
> - **[[Tutoriel Remux (panneau Conteneur)|Tutoriel-debutant]]** — pistes, flags, TMDB, chapitres, synchro audio, tags et pièces jointes.
> - **[[Tutoriel Encodage (panneau Encodage)|Tutoriel-encodage]]** — compresser, variantes audio, spécificités Muxiveo, options HDR (DoVi, HDR10+, FEL), débruitage MVO-R2 et interpolation MVO-RIFE.

Installez Muxiveo en suivant [[Installation]], puis vérifiez les outils dans le **Tableau de bord**. Le guide [[Choisir son workflow|Choisir-son-workflow]] vous oriente selon le résultat souhaité.

**Conteneur** choisit ce que le MKV conservera ; **Encodage** définit le traitement de chaque piste. Garder la vidéo en **Copy** évite sa recompression. Recadrer, débruiter, interpoler ou reconstruire le FEL demande un réencodage.

Déposez vos médias sur la fenêtre ou ouvrez-les avec le menu système **Ouvrir avec…**. Choisissez les pistes et la destination, vérifiez l’aperçu, puis utilisez le bouton d’exécution au-dessus du journal. Vous pouvez [[sauvegarder votre workflow|Workflows-sauvegarde]] pour le reprendre plus tard.

## Fonctionnalités documentées

- **Pistes et conteneur** : langues, titres, drapeaux, chapitres, tags, jaquettes et pièces jointes ; extraction d’une piste, d’une pièce jointe ou d’une couche Dolby Vision / HDR10+ ; assemblage Matroska natif ou FFmpeg selon le réglage.
- **Encodage vidéo et audio** : qualité, débit ou taille cible ; codecs logiciels et matériels selon la machine, variantes audio et filtres, dont le débruitage MVO-R2.
- **Hybridation** : appariement d’épisodes, gestion de donneurs multiples, analyse acoustique, conversion de cadence PAL/Cinéma, références en chaîne, calibration des coupures et contrôle par formes d’onde et pré-écoute.
- **HDR** : conservation ou transformation, inspection et comparaison, luminance, correction sans réencodage et analyse de l’apport FEL.
- **Plugins** : moteur vidéo MVO (débruitage MVO-R2 et interpolation MVO-RIFE), accélération NVIDIA TensorRT et reconstruction Merge FEL, installables depuis Extensions, ainsi que l’encodeur NVEncC.
- **Profils et automatisation** : règles réutilisables de sélection des pistes, gabarit de nom de sortie, recettes du Studio d’Hybridation, jobs JSON et traitements par lots ; toutes les fonctions de l’interface (sauf Fusion DoVi) existent en ligne de commande.
- **Mises à jour intégrées** : notification automatique des nouvelles versions au démarrage, installation en un clic avec essai préalable et restauration sécurisée en cas d'échec.

![HDR Studio : courbes de luminance et simulation du téléviseur](assets/img/Muxiveo-fr-hdr-luminance.png)

_HDR Studio affiche les courbes et les contrôles HDR. Exemple avec données de démonstration ; voir le [[guide HDR Studio|HDR-Studio]]._

## Navigation

- [[Tutoriel Remux|Tutoriel-debutant]]
- [[Tutoriel Encodage|Tutoriel-encodage]]
- [[Choisir son workflow|Choisir-son-workflow]]
- [[Installation]]
- [[Interface et usage|Interface-et-usage]]
- [[Encodage vidéo et HDR|Encodage-video-et-HDR]]
- [[HDR Studio|HDR-Studio]]
- [[Hybridation et synchronisation|Hybridation]]
- [[Sauvegarde et reprise|Workflows-sauvegarde]]
- [[Plugins et extensions|Plugins]]
- [[Profils]]
- [[Configuration]]
- [[Thèmes et localisation|Themes-et-localisation]]
- [[Workflows]]
- [[CLI headless|CLI-headless]]
- [[Mises à jour|Mises-a-jour]]
- [[Outils externes|Outils-externes]]
- [[Licence et conformité|Licence]]
- [[Dépannage Windows|Troubleshooting-windows]]

Pour échanger avec la communauté, rejoignez le [Discord Muxiveo](https://discord.gg/YGAjNjZHQC).
