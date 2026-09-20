# Hybridation et synchronisation audio

L'hybridation dans Muxiveo permet de combiner le meilleur de plusieurs sources pour créer la version parfaite de vos vidéos : par exemple, associer une superbe image 4K ou Blu-ray (la **référence**) avec la piste audio française ou les sous-titres d'une autre édition (le **donneur**).

Muxiveo analyse le son des deux versions, trouve automatiquement le décalage temporel à la milliseconde près, et synchronise parfaitement l'audio et les sous-titres sans aucun décalage dans vos lecteurs.

---

## 1. Pourquoi utiliser l'hybridation ?

Lorsque vous récupérez une piste audio ou des sous-titres provenant d'une autre édition, ils sont presque toujours décalés par rapport à votre vidéo de référence :
- Logos de début de film de durées différentes.
- Présence ou absence de cartons d'avertissement ou de scènes de transition.
- Épisodes TV ayant subi des coupures publicitaires.

**Les avantages Muxiveo :**
1. **Détection acoustique intelligente :** Muxiveo analyse les empreintes sonores des deux fichiers pour calculer le décalage exact sans intervention manuelle.
2. **Synchronisation physique (*Zero Delay*) :** Au lieu d'écrire un décalage virtuel dans l'en-tête du fichier (souvent mal interprété par certains téléviseurs ou lecteurs comme Plex), Muxiveo recale physiquement la piste sonore (en ajoutant un silence propre au début ou en retirant l'excédent). Le résultat est garanti fluide sur tous vos appareils.
3. **Recalage automatique des sous-titres :** Vos fichiers de sous-titres (SRT, ASS, VTT) sont automatiquement calés sur le même décalage.

---

## 2. Utilisation dans l'interface graphique

### A. Le Studio d'Hybridation (pour les séries et les lots d'épisodes)

Idéal pour traiter une saison complète sans effort :

1. Cliquez sur **Hybridation** dans la barre latérale de gauche.
2. Indiquez ou glissez-déposez vos deux dossiers :
   - **Référence :** dossier contenant vos épisodes vidéo de référence.
   - **Donneur :** dossier contenant vos épisodes donneurs (audio FR, sous-titres).
   - **Sortie :** dossier où enregistrer les épisodes finaux.
3. Cliquez sur **Analyser la saison** :
   - Muxiveo apparie chaque épisode automatiquement (`S01E01` avec `S01E01`, etc.).
   - Le système analyse les décalages audio et les affiche dans le tableau.
4. *(Optionnel)* Cliquez sur un épisode pour visualiser les courbes sonores et écouter le résultat grâce au bouton **Pré-écoute**.
5. Cliquez sur **Lancer l'hybridation** pour démarrer la création de vos épisodes hybrides.

### B. Le panneau Conteneur (pour un film individuel)

Pour assembler un film :
1. Rendez-vous dans le panneau **Conteneur**.
2. Glissez votre fichier vidéo principal et votre fichier audio/sous-titres additionnel.
3. L'option **Synchronisation physique (Zero Delay)** est cochée par défaut pour une compatibilité maximale.
4. Lancez le remuxage ou sauvegardez votre travail.

### C. Sauvegarder et reprendre : le bouton Workflow

Dans le panneau Conteneur, le bouton **Workflow** vous permet de :
- **Sauvegarder le workflow…** : enregistre vos réglages (pistes cochées, titres, langues) dans un fichier JSON pour pouvoir le réutiliser plus tard.
- **Charger un workflow…** : rouvre un projet précédent en rechargeant toutes les pistes et paramètres.
- **Reprendre la dernière session** : recharge votre travail en cours d'un simple clic.

---

## 3. Utilisation en ligne de commande (CLI)

Pour les utilisateurs avancés ou l'automatisation en script :

### Assembler un film
```bash
Muxiveo-cli hybrid --ref video_4k.mkv --donor audio_fr.mkv -o film_final.mkv
```

### Traiter une saison complète de série
```bash
Muxiveo-cli hybrid --ref-dir "Saison 01 (4K)" --donor-dir "Saison 01 (FR)" -o "Saison 01 (Hybride)"
```

### Options utiles
- `--dry-run` : Simule l'analyse et calcule les décalages sans créer de fichier final.
- `--detect-cuts` : Détecte les variations de montage et les coupures publicitaires entre les deux versions.
- `--auto-tmdb 2734` : Télécharge et applique les titres des épisodes et les métadonnées depuis TheMovieDB.
- `--export-workflow dossier/` : Génère les fichiers de projet JSON pour chaque épisode sans les créer immédiatement.

---

## 4. Questions fréquentes

**Faut-il installer MKVToolNix ?**  
Non. Muxiveo utilise son propre moteur de remuxage Matroska natif, sans besoin d'installer de logiciel tiers.

**Les pistes Dolby Atmos ou DTS:X sont-elles dégradées ?**  
Non. Muxiveo protège ces formats complexes et évite tout réencodage destructif des métadonnées spatiales.

**Que faire si l'analyse automatique hésite sur un épisode ?**  
Dans le Studio d'Hybridation, sélectionnez l'épisode, observez la forme d'onde sonore et ajustez la valeur en millisecondes avec le bouton **Pré-écoute** pour vérifier à l'oreille avant de lancer.
