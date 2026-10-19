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

Ouvrez la notification et suivez l’action proposée pour votre installation. Les possibilités dépendent du système et du paquet : téléchargement de l’installateur, remplacement de l’AppImage ou ouverture de la release. Les téléchargements de mise à jour sont contrôlés par leur somme SHA-256.

Si vous utilisez Homebrew ou un gestionnaire d’AppImage, utilisez le mécanisme de mise à jour de ce gestionnaire. Depuis les sources, mettez à jour votre copie puis relancez l’installation des dépendances si nécessaire.

Les réglages et les extensions installées dans le dossier utilisateur sont séparés du paquet de l’application. Gardez une copie de vos profils et workflows avant de changer de canal.

## Vérifier sans interface graphique

```bash
Muxiveo-cli version
Muxiveo-cli version --check --channel stable
Muxiveo-cli version --check --channel unstable --log-format jsonl
```

La vérification consulte un flux léger par canal, puis utilise l’API GitHub en secours si nécessaire. Si le réseau est indisponible, vous pouvez continuer à travailler avec la version installée ; l’absence de réponse ne prouve pas que vous êtes à jour.
