# Mises à jour de Muxiveo

Muxiveo peut rechercher une nouvelle version au démarrage et afficher une notification dans le menu latéral. Ce contrôle peut être désactivé dans **Paramètres → Interface** ; il est limité à une vérification par 24 heures au démarrage.

## Choisir son canal

| Canal | Usage |
|---|---|
| **Stable** | Versions stables publiées depuis la branche principale |
| **Unstable** | Préversions de développement, plus récentes mais moins testées |

Consultez la version installée dans l’application et les paquets proposés dans la release correspondante. Une préversion peut proposer des fonctions ou extensions absentes de la version stable.

Le canal Unstable tient également compte d’une version stable plus récente. Les extensions ont leur propre catalogue et leur propre réglage de mises à jour : voir [[Plugins]].

## Installer une mise à jour

### Notification et fenêtre de mise à jour

Au démarrage, lorsqu'une nouvelle version est disponible, une fenêtre s'ouvre pour l'annoncer (une fois par version et par session). Si un dialogue ou un traitement est en cours, elle attend sagement sa fin avant d'apparaître.
- Les **notes de version** sont consultables directement dans un volet replié.
- La case **« Ne plus afficher de popup de mise à jour »** permet de désactiver cette fenêtre (également disponible dans **Paramètres → Interface** via l'option `update_popup`). La nouvelle version reste alors discrètement signalée en bas du menu latéral.

### Installation intégrée en un clic

Muxiveo intègre un mécanisme d'installation automatisé pour les formats suivants :
- **Windows** : téléchargement et exécution de l'installeur (UAC non bloquant avec COM explicite).
- **Linux (AppImage)** : téléchargement et remplacement de l'AppImage en cours d'exécution.
- **macOS (.app)** : mise à jour directe de l'application dans le dossier `/Applications`.
- **Archives sources** (à partir de la v5.1.0) : déballage et mise à niveau de l'arborescence locale.

**Sécurité et retour arrière :**
Tous les téléchargements sont contrôlés par leur somme SHA-256. Avant toute mise en place définitive, la nouvelle version est essayée en arrière-plan. Le fichier `config.ini`, les profils et les fichiers ajoutés au dossier sont intégralement conservés. En cas d'anomalie ou d'échec du lancement, l'ancienne version est automatiquement restaurée et relancée, et le résultat est notifié au démarrage suivant.

### Installations gérées en externe

Quand l'installation intégrée n'est pas possible (environnement en lecture seule, paquet système Flatpak, formule Homebrew ou dépôt Git clone), le bouton **« Installer »** est grisé et son info-bulle explicative indique la commande ou la méthode adaptée :
- **Homebrew** : `brew update && brew upgrade muxiveo`
- **Flatpak** : `flatpak update`
- **Dépôt Git** : un dépôt Git n'est jamais écrasé par l'installeur intégré (`git pull` puis `pip install -r requirements.txt`).

## Vérifier sans interface graphique

```bash
Muxiveo-cli version
Muxiveo-cli version --check --channel stable
Muxiveo-cli version --check --channel unstable --log-format jsonl
Muxiveo-cli version --install --yes
```

`version --install --yes` télécharge, vérifie (SHA-256) et installe la dernière version du canal, comme l'installation intégrée, sans relancer l'interface. Une AppImage est remplacée aussitôt ; l'installeur Windows, une archive source ou l'application macOS s'installent à la fin du processus, et le compte rendu s'affiche au prochain `version --install` (et dans l'interface).

La vérification consulte un flux léger par canal, puis utilise l’API GitHub en secours si nécessaire. Si le réseau est indisponible, vous pouvez continuer à travailler avec la version installée ; l’absence de réponse ne prouve pas que vous êtes à jour.
