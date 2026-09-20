# Sauvegarde et reprise de workflow

Branche `devel-hybrid`. Dans le panneau Conteneur, ouvrir **Workflow**.
Les actions Sauvegarder et Charger utilisent les raccourcis standards de l’OS
(Ctrl+S/Ctrl+O ou Cmd+S/Cmd+O). Le format exact-job v1 est partagé avec la CLI :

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
