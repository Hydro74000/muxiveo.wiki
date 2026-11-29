# Sauvegarde et reprise de workflow

Dans le panneau Conteneur, le bouton **Workflow** vous permet de sauvegarder, charger et reprendre votre travail à tout moment.

![Conteneur : pistes, destination et menu Workflow](assets/img/Muxiveo-fr-workflow-menu.png)

_Le bouton Workflow se trouve avec les commandes du projet, au-dessus du tableau des pistes._

Les actions Sauvegarder et Charger utilisent les raccourcis standards de votre système
(Ctrl+S/Ctrl+O sur Windows/Linux ou Cmd+S/Cmd+O sur macOS). Le format de projet est un fichier JSON réutilisable :

```sh
Muxiveo-cli remux -i source.mkv -o sortie.mkv --export-workflow projet.json
Muxiveo-cli run --config projet.json
```

### Contenu sauvegardé et restauration fidèle

Le document de workflow JSON conserve l'intégralité de l'agencement :
- **Identité et ordre des pistes :** les pistes sont repérées par leur identité dans la source, préservant la désignation exacte même après réordonnancement ou ajout de variantes audio.
- **Synchronisation et chaînage :** les décalages individuels, les calibrations multi-segments, le mode de synchronisation (physique ou conteneur) et les liens de synchronisation en chaîne sont sauvegardés.
- **Réanalyse automatique au chargement :** lors de l'ouverture du workflow, les sources sont réinspectées et l'ordre restauré. Si des conversions de cadence étaient restées en méthode « auto » non tranchée (par exemple si le studio avait été fermé avant l'analyse acoustique), une réanalyse de la hauteur audio est automatiquement exécutée en arrière-plan pour finaliser le choix (`asetrate` ou `atempo`).

Une source manquante peut être retrouvée à côté du JSON ou relocalisée manuellement.
La session prête est sauvegardée automatiquement dans le dossier de configuration de l’application. **Reprendre la dernière session** recharge cet instantané à tout moment.

Dans le Studio d'Hybridation, **Exporter la recette…** et **Importer la recette…** conservent de la même façon la sélection des pistes et les réglages d'une saison, à réappliquer sur d'autres épisodes.

Voir [[Hybridation]] pour les calibrations, le studio et les limites des codecs.

## Équivalents en ligne de commande

| Dans l'interface | En CLI |
|---|---|
| Exporter le workflow (exact-job) du Conteneur | `remux … --export-workflow job.json`, puis `run --config job.json` |
| Sauvegarder les workflows du Studio d'Hybridation | `hybrid … --plan --export-jobs jobs/`, puis `batch --batch jobs/` |
| Exporter / importer la recette du Studio | `hybrid … --save-recipe recette.json`, `hybrid … --recipe recette.json` |
| Capturer un profil | `profile capture -i source.mkv --name NOM --save` |
