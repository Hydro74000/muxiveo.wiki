# Tutoriel débutant : l’encodage (panneau Encodage)

Le panneau **Encodage** sert uniquement lorsque vous souhaitez **réduire le poids** d’un fichier, **changer de codec**, **convertir une piste audio**, **recadrer/redimensionner** ou **appliquer des filtres** (sinon, restez en copie sans perte dans [[Conteneur|Tutoriel-debutant]]).

![Parcours Encodage en quatre onglets : Sources et Audio, Video et HDR, Géométrie et Filtres, Preview et Lancement](assets/guides/encode-quickstart.svg)

---

## 1. Préparer un encodage en 4 onglets

Commencez toujours par charger vos fichiers, cocher les pistes et définir le **Fichier de sortie** dans **Conteneur**, puis cliquez sur **Encodage** dans la barre latérale *(un point vert s’affiche dès qu’un réencodage est actif)*.

### Onglet 1 — Sources & Audio

- **Copier ou réencoder une piste existante** : dans le tableau **PISTES AUDIO**, chaque ligne affiche la source (pastille de couleur), le format, le bitrate d’origine, la langue, le nom, le sélecteur **Encodage** et le **Débit** (`kbps`). Par défaut tout est sur **Copie (sans réencodage)** ; vous pouvez choisir **`AAC`**, **`EAC3`**, **`AC3`** ou **`FLAC`** et ajuster le débit. Un double-clic sur **Lang** ou **Nom** met aussi à jour la piste.
- **Ajouter une variante audio sans toucher à l’originale** : cliquez sur **+ Ajouter une piste…** pour ouvrir la fenêtre de sélection, choisissez la piste audio source, le codec cible et le débit, puis validez avec **Ajouter la piste**.

![Fenêtre d’ajout d’une piste audio supplémentaire depuis une piste source](assets/img/Muxiveo-fr-07.png)

- La nouvelle variante s’ajoute en bas du tableau **PISTES AUDIO** avec un bouton **×** rouge actif pour la supprimer à tout moment *(le bouton **×** des pistes d’origine reste grisé : leur suppression ou décochage se fait dans **Conteneur**)*.

![Onglet Sources et Audio avec trois pistes copiées et une variante AC-3 ajoutée](assets/img/Muxiveo-fr-encode-sources-audio.png)

### Retour visuel dans Conteneur

Tout ce qui est modifié ou ajouté dans **Encodage** devient immédiatement visible dans le tableau **PISTES** de **Conteneur** :

- **Vidéo réencodée** : le codec cible (`HEVC`, `H264`, `AV1`…) s’affiche en **rouge et gras**, et la ligne est mise en avant en **bleu et gras**.
- **Variante audio ajoutée** : toute nouvelle piste créée via **+ Ajouter une piste…** apparaît en **rouge et gras** avec la mention **`NEW`** et son débit cible (`NEW · 5.1 576 kbps`). Vous pouvez ensuite la réordonner par glisser-déposer ou éditer ses drapeaux comme n’importe quelle piste.
- **Piste audio existante réencodée** : ses colonnes *Codec* et *Info* reflètent le nouveau format et le débit choisi.
- **Résumé en bas** : la barre d’exécution indique en clair ce qui va être traité (ex. `vidéo x265 — HEVC CRF 18 · 1 piste audio réencodée`).

![Panneau Conteneur montrant la vidéo réencodée et la variante audio ajoutée en rouge et gras](assets/img/Muxiveo-fr-container-encoded.png)

### Onglet 2 — Video

- Choisissez votre **Codec** : **logiciel** (`x265`, `x264`, `SVT-AV1` — meilleure qualité par mégaoctet) ou **matériel** (`NVENC`, `QSV`, `VAAPI`, `AMF`, `NVEncC` — très rapide selon votre GPU).
- Réglez le **Mode** (qualité, débit ou taille cible) et, si la source est HDR, les options de la carte **HDR**.

![Onglet Video : choix du codec, du mode CRF et des réglages HDR](assets/img/Muxiveo-fr-08.png)

### Onglet 3 — Géométrie / Filtres

- Activez uniquement si vous avez choisi un codec d’encodage (indisponible en `Copy`).
- Permet de **Redimensionner**, **Recadrer** (avec **Auto-crop** pour détecter les bandes noires) et d’activer les filtres image (désentrelacement, deblock, débruitage, lissage chroma, interpolation).

### Onglet 4 — Preview / Commande

- Avant de lancer un encodage long, générez une **Preview réelle** (*Image* ou *Vidéo* de 5 à 30 s, au timecode voulu ou au **Hasard**) pour juger le rendu final avec vos filtres et votre codec.
- Cliquez ensuite sur le bouton bleu **Remux & Encode** en bas à droite.

---

## 2. Choisir un mode d’encodage (sans se perdre dans les options)

Sans entrer dans les réglages avancés de chaque codec, trois choix suffisent dans 95 % des cas :

| Mode | Principe | Quand l’utiliser ? |
|---|---|---|
| **CRF / Qualité** *(recommandé)* | Vous fixez un niveau visuel constant ; le poids final varie selon la complexité du film | Usage courant pour garder une belle image sans gaspiller d’espace |
| **Taille cible (Mo)** | Vise un poids total **fichier complet** en Mio (audio, sous-titres et conteneur inclus) | Pour faire tenir le MKV final dans un budget précis *(double passe auto sur encodeurs logiciels compatibles)* |
| **Débit (Bitrate)** | Impose un débit vidéo fixe en kbps | Besoin d’un plafond de débit matériel |

![Mode Taille cible en Mio et options HDR dans l’onglet Video](assets/img/Muxiveo-fr-video-budget.png)

> **Astuce :** si vous avez trouvé un réglage qui vous convient, enregistrez-le dans **Profils d’encodage** (en bas de la carte *Encodage vidéo*) pour le recharger en un clic sur vos prochains fichiers.

---

## 3. Options HDR : conservation, profils Dolby Vision, HDR10+ et SDR

Les options HDR se règlent dans **Encodage → onglet Video → carte HDR** *(même si vous laissez le codec vidéo sur `Copy` pour convertir un profil Dolby Vision ou générer du HDR10+ sans réencoder)*.

![Carte HDR complète dans Encodage : HDR10 statique, Dolby Vision P8.1, FEL, HDR10+ et tone mapping](assets/img/Muxiveo-fr-hdr-options.png)

### Conserver le HDR (`Copy` vs réencodage)

- **HDR10 statique (`Injecter les métadonnées HDR10 statiques`)** : laissé coché par défaut. Laissez *Master Display* et *MaxCLL / MaxFALL* vides pour conserver les valeurs de la source, ou cliquez sur **Valeurs source** pour les afficher/modifier.
- **Dolby Vision (`Copier le RPU Dolby Vision`) & HDR10+ (`Copier les métadonnées HDR10+`)** : en `Copy`, la vidéo reste intacte ; au réencodage (y compris avec recadrage ou interpolation MVO-RIFE), Muxiveo extrait, réaligne les plans/zones actives (`L5`) et réinjecte les métadonnées compatibles.
- **Attention** : décocher HDR10, Dolby Vision ou HDR10+ **retire uniquement les métadonnées** — cela **ne convertit pas** l’image en SDR. Pour une sortie SDR, cochez **Tone-mapping HDR → SDR (zscale + tonemap)** en bas de la carte HDR et contrôlez le rendu dans **Preview / Commande**.

### Profils Dolby Vision (`P5`, `P7`, `P8.1`, `P8.2`, `P8.4`)

| Profil source | En mode `Copy` | Lors d’un réencodage vidéo |
|---|---|---|
| **Profil 5 (P5)** *(streaming, sans base HDR10)* | Conservé tel quel en P5 | L’image est convertie en **HDR10** (via `libplacebo` ou `NVEncC`) et le RPU en **P8.1** si Dolby Vision est conservé *(analyse HDR10 statique proposée)* |
| **Profil 7 (P7)** *(Blu-ray UHD avec MEL ou FEL)* | Conservé en P7 par défaut, ou converti en **P8.1** si vous cochez **Convertir en P8.1** | Sortie normalisée en **P8.1** (couche MEL/FEL retirée sauf si vous l’intégrez aux pixels ci-dessous) |
| **Profil 8.1 (P8.1)** *(base HDR10 + RPU)* | Conservé en P8.1 | Conservé et réaligné en P8.1 |
| **Profils 8.2 / 8.4** | Conservés avec leurs contraintes | Respect des contraintes du profil (conversions incompatibles refusées) |

- **Convertir en P8.1 (en `Copy`)** : cochez **Convertir en P8.1 (retire la couche d’amélioration MEL/FEL)** si votre lecteur ou téléviseur gère mal le Profil 7.
- **Intégrer la couche FEL avant réencodage** *(extension **Merge FEL** / `mvo-fel`)* : cochez **Intégrer la couche FEL à l’image avant encodage** pour fusionner l’apport lumineux et colorimétrique du FEL dans les pixels avant les filtres et l’encodage. Le bouton **Analyser l’apport du FEL…** permet de vérifier au préalable si le gain sur ce film justifie le temps de calcul.

![Options FEL dans la carte HDR : intégration aux pixels, précision, moteur et recalcul HDR10+](assets/img/Muxiveo-fr-fel-encoding.png)

### Générer le HDR10+ depuis le Dolby Vision

Pour profiter des métadonnées dynamiques sur un téléviseur compatible **HDR10+** sans Dolby Vision (ex. Samsung) :

1. Chargez une source **Dolby Vision à base PQ** et ouvrez **Encodage → Video → carte HDR**.
2. Choisissez un codec compatible (`x265`, `NVENC`, `QSV`, `VAAPI`, `AMF`, `NVEncC HEVC`/`AV1`) **ou laissez sur `Copy`** *(Muxiveo patche alors le MKV sans réencoder la vidéo, tout en gardant le RPU et la couche d’amélioration intacts)*.
3. Cochez **Générer les métadonnées HDR10+ depuis le Dolby Vision** *(remplace un éventuel HDR10+ source)*.
4. Si vous intégrez aussi la couche **FEL**, réglez **HDR10+ avec FEL intégré** sur **Recalculé sur l’image reconstruite (recommandé)**.

> **Précision :** avec l’extension **`mvo-fel`**, Muxiveo mesure réellement chaque image pour générer un HDR10+ fidèle ; sans cette extension (ou sur une source P5), les valeurs sont estimées depuis le L1 du RPU.

---

## 4. Spécificités Muxiveo

Muxiveo ne se contente pas de lancer une commande FFmpeg isolée : plusieurs mécanismes sont pensés pour les flux modernes (MKV multi-pistes, HDR, audio multicanal).

- **Pipeline unifié Conteneur + Encodage** : un seul lancement **Remux & Encode** réencode uniquement les pistes voulues et réassemble le tout en conservant vos langues, titres, flags, synchro audio, chapitres, tags TMDB et pièces jointes.
- **Variantes audio sans écraser l’original** : depuis **Sources & Audio**, **+ Ajouter une piste…** duplique une piste audio vers un autre codec (`AC-3`, `E-AC-3`, `AAC`, `FLAC`) en préservant son lien avec la source et sa synchronisation.
- **Détection matérielle réelle et offload GPU** : dans le **Tableau de bord**, les encodeurs GPU (`NVENC`, `QSV`, `VAAPI`, `AMF`, `NVEncC`) sont testés réellement au démarrage ; lorsqu’un encodeur matériel compatible est choisi, le décodage GPU est activé automatiquement.
- **Gestion HDR complète intégrée** *(section 3 ci-dessus)* : conservation ou conversion des profils Dolby Vision (`P5`/`P7 → P8.1`), reconstruction **FEL**, génération de **HDR10+** depuis le Dolby Vision (y compris en `Copy`), et **tone-mapping HDR → SDR**.
- **Preview réelle bout-en-bout** : l’aperçu de l’onglet **Preview / Commande** passe par le vrai pipeline (géométrie, filtres, tone mapping, encodeur choisi), pas par un simple lecteur brut.
- **Diagnostic en cas d’échec** : si un encodage échoue, une fenêtre propose de conserver les fichiers temporaires pour comprendre la cause.

---

## 5. Filtre spécifique : Débruitage MVO-R2

**MVO-R2** est le débruiteur par défaut de Muxiveo. Contrairement aux filtres classiques image par image (comme **NLMeans**, toujours disponible en secours), MVO-R2 analyse **plusieurs images voisines recalées sur le mouvement** pour retirer le grain et le bruit numérique tout en conservant les textures, contours et textes.

- **Prérequis** : extension **Moteur vidéo MVO (débruitage, interpolation)** (incluse dans les paquets tout inclus, sinon installable dans **Extensions**) et un GPU compatible Vulkan (accélération optionnelle via **TensorRT** sur NVIDIA).
- **Où l’activer** : **Encodage → Géométrie / Filtres → FILTRES → Débruitage** (vérifiez que **MVO-R2** est sélectionné).

| Réglage | Choix | Conseil pratique |
|---|---|---|
| **Niveau** | **Auto** *(défaut)*, Léger, Moyen, Fort | **Auto** dose plan par plan : une source propre reste quasi intacte ; passez à *Moyen* ou *Fort* pour un gros grain ou bruit TV, ou *Léger* pour garder le grain d’origine |
| **Netteté** | **Compensée** *(défaut)*, Telle quelle | Restitue le détail fin stable sans jamais recréer le grain |
| **Mode** | **Auto** *(défaut)*, Normal, Rapide | **Auto** passe en *Rapide* au-dessus de 2560 px (UHD) pour accélérer sans perte notable |
| **Animation** | **Auto** *(défaut)*, Oui, Non | Retire un cran supplémentaire sur les dessins animés (détecté via TMDB en mode *Auto*) |

> **Bon réflexe :** en 4K, le débruitage fixe souvent la vitesse totale. Testez toujours une scène sombre et des visages via **Preview / Commande** avant de lancer le film entier. En profondeur **Auto**, la sortie reste en **10 bits** et préserve HDR10, Dolby Vision, HDR10+ et FEL.

---

## 6. Filtre spécifique : Interpolation MVO-RIFE

**MVO-RIFE** génère des images intermédiaires par IA pour augmenter la fluidité de la vidéo (**×2**, **×2,5**, **×3** ou **×4**) **sans modifier la durée du film** ni accélérer l’audio (par exemple `23,976 → 59,94 i/s` ou `24 → 60 i/s` avec `×2,5`).

- **Prérequis** : même extension **Moteur vidéo MVO** et GPU Vulkan (avec accélération **TensorRT** optionnelle sur NVIDIA).
- **Où l’activer** : **Encodage → Géométrie / Filtres → FILTRES → Interpolation**.

![Ligne Interpolation MVO-RIFE : multiplicateur, préréglage Qualité, Mode et TTA](assets/img/Muxiveo-fr-interpolation.png)

| Réglage | Choix | Conseil pratique |
|---|---|---|
| **Multiplicateur** | `×2`, `×2,5`, `×3`, `×4` | Vérifiez la cadence `source -> sortie` affichée à droite (`24 -> 60 i/s`) |
| **Préréglage** | **Qualité** *(défaut)*, Rapide, Équilibré, Ultra, Light | **Qualité** convient à la majorité des films ; *Rapide* pour tester vite ; *Light* si la VRAM GPU est limitée ; *Ultra* sur scènes difficiles |
| **Mode** | **Normal** *(défaut)*, Fast | *Fast* allège la mémoire et accélère la 4K au prix d’une légère perte de détail |
| **TTA** | Désactivé *(défaut)*, `×2`, `×4`, `×8` | Lisse certains petits artefacts au prix d’un calcul nettement plus long |

### Synergie MVO-R2 + MVO-RIFE et HDR

- Si **Débruitage MVO-R2** et **Interpolation MVO-RIFE** sont activés ensemble, Muxiveo **débruite d’abord, puis interpole dans le même passage GPU** : cela évite de créer des images intermédiaires à partir du grain.
- Si la source porte du **Dolby Vision** ou du **HDR10+**, Muxiveo réaligne automatiquement le nombre d’images des métadonnées dynamiques sur la nouvelle cadence.

---

## Pour aller plus loin

- [[Tutoriel Remux|Tutoriel-debutant]] — préparer les pistes, flags, TMDB, chapitres et synchro avant d’encoder.
- [[Encodage vidéo et HDR|Encodage-video-et-HDR]] — détails avancés par codec, paramètres x265 et matrice HDR.
- [[Débruitage MVO-R2|Debruitage-MVO-R2]] — guide complet MVO-R2 et dépannage.
- [[Interpolation MVO-RIFE|Plugin-MVO-RIFE]] — préréglages, cache GPU et modèles RIFE.
- [[Reconstruction Merge FEL|Plugin-Merge-FEL]] & [[Plugins et extensions|Plugins]] — installation des extensions MVO, TensorRT et NVEncC.
