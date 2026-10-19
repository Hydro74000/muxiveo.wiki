# Sauvegarde et reprise de workflow

Dans le panneau Conteneur, le bouton **Workflow** vous permet de sauvegarder, charger et reprendre votre travail à tout moment.

![Conteneur : pistes, destination et menu Workflow](assets/img/Muxiveo-fr-workflow-menu.png)

_Le bouton Workflow se trouve avec les commandes du projet, au-dessus du tableau des pistes._

Les actions Sauvegarder et Charger utilisent les raccourcis standards de votre système
(Ctrl+S/Ctrl+O sur Windows/Linux ou Cmd+S/Cmd+O sur macOS). Le format de projet est un fichier JSON réutilisable :

```sh
python main.py --cli remux -i source.mkv -o sortie.mkv --export-workflow projet.json
python main.py --cli run --config projet.json
```

Le chargement inspecte les sources avant de remplacer l’état courant. Une source
manquante peut être retrouvée à côté du JSON ou relocalisée manuellement.
La session prête est sauvegardée toutes les 30 secondes dans le dossier de
configuration de l’application. **Reprendre la dernière session** recharge cet
instantané ; les modifications postérieures au dernier instantané ne sont pas garanties.

Voir [[Hybridation]] pour les calibrations, le studio et les limites des codecs.
