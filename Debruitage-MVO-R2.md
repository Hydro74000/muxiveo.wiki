# Débruitage — MVO-R2

MVO-R2 retire le grain et le bruit d’une vidéo en gardant le détail. C’est le débruiteur proposé par défaut dans le panneau **Encodage**. Il fait partie du **moteur vidéo MVO**, la même extension que l’[[interpolation MVO-RIFE|Plugin-MVO-RIFE]].

Chaque image est nettoyée à l’aide des images voisines, recalées sur le mouvement : ce qui change d’une image à l’autre (grain, bruit numérique) est retiré, ce qui reste stable (contours, textures, texte) est conservé. Un filtre image par image comme NLMeans ne dispose pas de cette information et doit davantage lisser.

Le débruitage modifie l’image : il nécessite un réencodage de la vidéo.

## Prérequis

- L’extension **Moteur vidéo MVO (débruitage, interpolation)** installée depuis [[Extensions|Plugins]]. Elle est déjà incluse dans les paquets tout inclus.
- Un GPU compatible Vulkan sous Linux x86-64, Windows x64 ou macOS Apple Silicon. Une carte NVIDIA n’est pas obligatoire ; sur une carte NVIDIA compatible, l’extension [[TensorRT|Plugin-TensorRT]] accélère aussi le débruitage.

Sans le moteur vidéo MVO, le filtre **NLMeans** reste disponible.

## Débruiter une vidéo

1. Chargez la source dans **Conteneur** et gardez les pistes souhaitées.
2. Dans **Encodage**, sélectionnez la piste vidéo et choisissez un codec (pas **Copy**).
3. Dans la carte **Filtres**, cochez **Débruitage** : **MVO-R2** est sélectionné par défaut.
4. Laissez le niveau sur **Auto** pour un premier essai.
5. Vérifiez le badge **MVO-R2** et l’aperçu, puis lancez le traitement.

Faites un essai sur un extrait représentatif (scènes sombres, plans larges, visages) avant de traiter un film complet : le débruitage est un traitement exigeant, en 4K c’est souvent lui qui fixe la vitesse de l’encodage.

## Les réglages

| Réglage | Choix | Conseil |
|---|---|---|
| **Niveau** | **Auto** (défaut), Léger, Moyen, Fort | Auto dose le traitement plan par plan d’après le grain mesuré : une source propre est à peine touchée. Léger préserve davantage la texture d’origine ; Fort convient aux grains épais ou au bruit numérique marqué. |
| **Netteté** | **Compensée** (défaut), Telle quelle | La compensation rend une petite part du détail fin retiré, seulement là où il est stable d’une image à l’autre : jamais le grain, jamais plus que ce qui a été retiré. |
| **Mode** | **Auto** (défaut), Normal, Rapide | Auto utilise le mode rapide pour les images de plus de 2560 px de large (UHD) et le mode normal en dessous. Le mode rapide calcule le mouvement à plus basse définition : plus rapide, perte de qualité très faible. |
| **Animation** | **Auto** (défaut), Oui, Non | Pour un dessin animé, le niveau Auto retire un cran de plus. Auto se fie au genre « Animation » de la fiche TMDB. Sans effet avec un niveau choisi à la main. |

Une option grisée signale un moteur vidéo MVO trop ancien : mettez-le à jour depuis **Extensions**.

## Choisir le niveau

- **Film récent, image propre** : Auto. Le traitement reste discret.
- **Film argentique au grain marqué** : Auto, puis Moyen si le grain gêne encore. Sur un grain épais, un rendu plus calme est souvent plus confortable, mais vérifiez que les visages et les textures ne prennent pas un aspect lisse ou « cireux ».
- **Vieille vidéo, bruit numérique, capture TV** : Fort.
- **Vous tenez à la texture d’origine** : Léger.

Comparez toujours avec la source sur le même passage, de préférence sur votre téléviseur.

## HDR, Dolby Vision et profondeur

- En profondeur **Auto**, la sortie est en 10 bits. Si vous imposez 8 bits, un tramage limite les aplats en escalier ; un avertissement le rappelle.
- **HDR10** : les valeurs MaxCLL / MaxFALL de la source sont gardées lorsque le débruitage ne les change pas de façon visible ; sinon elles sont mesurées sur l’image débruitée.
- **Dolby Vision et HDR10+** : les métadonnées dynamiques de la source sont copiées, puis contrôlées image par image ; le journal signale un écart notable.
- **Couche FEL** : compatible avec l’[[intégration FEL|Plugin-Merge-FEL]], qui reconstruit l’image avant le débruitage.
- Une source à cadence variable dont on copie Dolby Vision ou HDR10+ est refusée : les métadonnées ne pourraient pas rester alignées sur les images.

## Débruiter et interpoler

Si l’[[interpolation MVO-RIFE|Plugin-MVO-RIFE]] est aussi active, le débruitage est appliqué d’abord, puis l’interpolation, dans le même passage du moteur.

## MVO-R2 ou NLMeans ?

| | MVO-R2 | NLMeans |
|---|---|---|
| Principe | Réseau appris sur plusieurs images voisines | Filtre image par image |
| Dosage | Automatique plan par plan | Intensité fixe pour tout le film |
| Matériel | GPU (Vulkan, TensorRT en option) | CPU, ou GPU Vulkan |
| Disponible | Avec le moteur vidéo MVO | Toujours |

Le choix se fait dans la liste du filtre **Débruitage**. Il est mémorisé, même lorsque la case est décochée.

## En ligne de commande

```bash
Muxiveo-cli encode -i film.mkv -o film.x265.mkv --video-codec libx265 --crf 18 --denoise mvo-r2
Muxiveo-cli encode -i film.mkv -o film.x265.mkv --video-codec libx265 --crf 18 --denoise mvo-r2:moyen
```

Le niveau suit les deux-points (`auto`, `leger`, `moyen`, `fort`). Les autres réglages (mode, netteté, animation) sont décrits dans [[Encodage et extraction en CLI|CLI-Encodage]].

## Dépannage

| Situation | Que faire ? |
|---|---|
| MVO-R2 absent de la liste | Installer ou mettre à jour le moteur vidéo MVO dans **Extensions** |
| Image trop lisse | Passer à Léger, garder la netteté compensée |
| Grain encore visible | Passer à Moyen ou Fort |
| Mémoire GPU insuffisante | Fermer les applications qui utilisent le GPU, essayer le mode Rapide |
| Traitement très long | Mode Auto ou Rapide en UHD ; TensorRT sur une carte NVIDIA compatible |
