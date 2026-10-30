# Nouveautés de Muxiveo v5.1.0

Muxiveo v5.1.0 apporte des évolutions majeures dans la synchronisation acoustique multi-sources, la gestion des lots et séries dans le Studio d'Hybridation, l'automatisation par profils et la mise à jour intégrée de l'application.

---

## 🎙️ Synchronisation acoustique avancée

- **Conversion de cadence (PAL 25 ↔ 23,976) :** le Synchro Studio propose la conversion temporelle (case *Conversion Cadence*) et retient les choix pour chaque source. En mode automatique, l'analyse tonale de la hauteur du son choisit intelligemment entre `asetrate` (vitesse naturelle) et `atempo` (timbre préservé).
- **Références en chaîne :** synchronisez plusieurs sources en cascade (ex. C calée sur B, elle-même calée sur A). Modifier la référence propage instantanément le calage (décalage, coupures, cadence et hauteur de son).
- **Synchro cohérente proposée à la validation :** lorsque l'analyse continue rencontre des passages dissemblables (scènes coupées, redoublées, silences) avec le même décalage de part et d'autre, une fenêtre interactive permet de relire les zones dans le Synchro Studio ou de valider le calage proposé sans blocage.
- **Paliers imperceptibles :** quand une jonction ne peut pas être formellement mesurée, Muxiveo applique un décalage continu sans refuser si les écarts restent sous les seuils de perception humaine (avance ≤ 45 ms, retard ≤ 125 ms).
- **Synchro propre par piste :** un sous-titre configuré sans recalage miroir peut recevoir sa propre calibration indépendamment de l'audio.
- **Analyse accélérée :** décodage audio parallèle en une seule lecture par fichier et extraction du cœur DTS pour les flux DTS 5.1.

---

## 🎬 Studio d'Hybridation & Séries

- **Plusieurs donneurs par épisode :** intégrez plusieurs fichiers donneurs (ex. audio multilingue d'un côté, sous-titres additionnels de l'autre), visibles simultanément dans le plan d'assemblage.
- **Modèle d'assemblage détaillé :** tableau témoin complet avec colonnes de codec, langue, titre, définition, HDR/Dolby Vision, cadence, canaux, Atmos/DTS:X. Double-clic pour renommer langues et titres appliqués à l'ensemble de la saison.
- **Préparation parallèle et cache :** analyse multi-threadée par lots de 4 épisodes en simultané, mise en cache des réponses TMDB et des inspections de fichiers.

---

## 🎯 Profils décisionnels

- **Modèle de nom de sortie (`output_template`) :** définissez directement dans le profil le gabarit de nommage de fichier souhaité (`{title} ({year}) [{resolution} {hdr_format}]`), prévisualisé dans l'éditeur et répercuté automatiquement dans Conteneur, Hybrid Studio et en CLI.
- **Priorité des noms en CLI :** `-o fichier.mkv` > `--output-template` > modèle du profil > `-o dossier/`.

---

## 📦 Mises à jour intégrées

- **Notification au démarrage :** fenêtre pop-up au lancement annonçant la nouvelle version et ses notes de version repliées, avec case « Ne plus afficher » pour les utilisateurs préférant la discrétion.
- **Installation automatisée en un clic :** disponible pour Windows (installeur avec invite UAC non bloquante), Linux (remplacement transparent de l'AppImage), macOS (.app) et archives sources, avec sauvegarde automatique de la configuration et retour arrière sécurisé en cas d'anomalie.
- **Extensions :** une pastille verte signale sur l'entrée « Extensions » du menu latéral lorsqu'une mise à jour de module (MVO-RIFE, TensorRT, Merge FEL) est disponible.

---

## 📄 Licence

- Muxiveo passe sous licence libre et open source **GNU General Public License v3.0 ou ultérieure (GPL-3.0-or-later)**.
