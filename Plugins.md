# Plugins et extensions

Les plugins ajoutent des fonctions facultatives à Muxiveo. Vous choisissez ceux dont vous avez besoin depuis **Extensions**, dans la barre latérale. Le remuxage, l’encodage classique, l’hybridation et la fusion de métadonnées DoVi/HDR10+ restent utilisables sans plugin.

![Gestion des extensions Muxiveo](assets/img/Muxiveo-fr-plugins.png)

## Choisir une extension

| Plugin | Pour quel besoin ? | Disponibilité |
|---|---|---|
| Moteur vidéo MVO (`mvo-rife`) : [débruitage MVO-R2](Debruitage-MVO-R2) et [interpolation MVO-RIFE](Plugin-MVO-RIFE) | Retirer le grain et le bruit en gardant le détail ; créer des images intermédiaires pour une vidéo plus fluide | Linux x86-64, Windows x64, macOS Apple Silicon ; GPU Vulkan |
| [Accélération NVIDIA TensorRT](Plugin-TensorRT) (`mvo-rife-trt`) | Accélérer le débruitage et l’interpolation sur une carte NVIDIA compatible | Linux x86-64 et Windows x64 ; moteur vidéo MVO requis |
| [Modèles d’interpolation](Plugin-Modeles-RIFE) (`mvo-rife-models`) | Comprendre les modèles affinés utilisés par les préréglages MVO-RIFE | Ressources livrées avec l’interpolation ; aucune carte séparée dans Extensions |
| [Merge FEL](Plugin-Merge-FEL) (`mvo-fel`) | Intégrer l’apport FEL aux pixels avant encodage ; mesurer la luminance et analyser le FEL dans HDR Studio | Linux x86-64, Windows x64, macOS Apple Silicon ; CPU ou GPU selon les capacités |
| [NVEncC](#nvencc) (extension externe) | Encodeur NVIDIA autonome proposé dans le panneau Encodage | Linux x86-64, Windows x64 ; GPU NVIDIA |

## Installer et utiliser

1. Ouvrez **Extensions** et attendez la fin de la vérification de la machine.
2. Choisissez **Installer…** sur l’extension souhaitée. Consultez les licences proposées ; TensorRT demande l’acceptation de la licence NVIDIA.
3. Laissez le téléchargement et la vérification se terminer. Pour TensorRT, la préparation des moteurs peut également prendre du temps.
4. Revenez dans **Encodage**, sélectionnez la piste vidéo à réencoder et activez la fonction souhaitée (filtre **Débruitage**, ligne **Interpolation**, intégration FEL). Pour mesurer une source sans la réencoder, ouvrez **HDR Studio** avec mvo-fel 0.4.0 ou plus récent.

Les extensions incompatibles sont regroupées sous **Non compatibles avec cette machine**, avec la raison. Un état « en vérification » signifie que la détection n’est pas terminée.

Les paquets tout inclus embarquent le moteur vidéo MVO. Une version installée dans votre dossier utilisateur est prioritaire sur celle du paquet. TensorRT reste une installation facultative.

## Mettre à jour ou supprimer

La page **Extensions** permet de voir la version, d’installer les mises à jour et de supprimer une extension. Un **point vert** sur l’entrée « Extensions » du menu latéral (ou une pastille sur l’icône en mode menu compact) signale qu’une mise à jour d’extension est disponible.

Les mises à jour automatiques des extensions peuvent être désactivées dans la configuration. Elles sont distinctes du canal Stable/Unstable de l’application.

Muxiveo choisit la version la plus récente compatible avec l’application et votre plateforme. Si le catalogue est injoignable, il utilise sa version de repli connue. Le téléchargement et les fichiers sont vérifiés par empreinte SHA-256 avant activation ; l’ancienne extension reste utilisée jusqu’à la bascule.

Supprimer TensorRT retire l’accélération supplémentaire ; le moteur vidéo MVO continue sur Vulkan. Supprimer le moteur vidéo MVO rend le débruitage MVO-R2 et l’interpolation indisponibles jusqu’à sa réinstallation (le débruitage NLMeans reste utilisable).

## NVEncC

NVEncC est un encodeur NVIDIA indépendant (projet NVEnc de rigaya), proposé dans le panneau Encodage à côté de NVENC. Ce n’est pas une extension Muxiveo, mais la page **Extensions** le présente dans une carte **NVEncC** pour l’installer, le mettre à jour ou le supprimer.

- **AllInc** : NVEncC est déjà inclus.
- **AllInc NoVidia** : au premier lancement, si un GPU NVIDIA est détecté, Muxiveo l’installe automatiquement (sinon, installation possible plus tard depuis la carte).
- **Linux** : installation par le gestionnaire de paquets (apt ou dnf, mot de passe administrateur demandé). Si ce n’est pas possible, notamment sur une distribution immuable, NVEncC est installé dans votre dossier utilisateur.
- **Windows** : installation dans votre dossier utilisateur (`%LOCALAPPDATA%\Muxiveo\tools\nvencc`).

**Supprimer** ne retire que la copie installée dans le dossier utilisateur ; un paquet système se désinstalle avec le gestionnaire de paquets. En ligne de commande : `Muxiveo-cli nvencc status|install|update|remove`.

## Emplacements

Les extensions sont stockées dans le dossier utilisateur, hors du paquet de l’application.

| Système | Extensions | Cache TensorRT |
|---|---|---|
| Linux | `$XDG_DATA_HOME/muxiveo/plugins`, sinon `~/.local/share/muxiveo/plugins` | `$XDG_CACHE_HOME/muxiveo/trt-engines`, sinon `~/.cache/muxiveo/trt-engines` |
| Windows | `%LOCALAPPDATA%\Muxiveo\plugins` | `%LOCALAPPDATA%\Muxiveo\cache\trt-engines` |
| macOS | `~/Library/Application Support/Muxiveo/plugins` | `~/Library/Caches/Muxiveo/trt-engines` |

## En ligne de commande

```bash
Muxiveo-cli plugins list
Muxiveo-cli plugins install mvo-rife
Muxiveo-cli plugins install mvo-fel
Muxiveo-cli plugins install mvo-rife-trt --accept-license
Muxiveo-cli plugins update
Muxiveo-cli plugins remove mvo-rife-trt
```

`--accept-license` vaut acceptation explicite de la licence de l’extension concernée. Consultez-la avant d’utiliser cette option dans un script.

## Dépannage

| Situation | Que faire ? |
|---|---|
| Interpolation ou MVO-R2 absent | Installer le moteur vidéo MVO, puis sélectionner un codec vidéo autre que Copy |
| Option MVO-R2 grisée (netteté, mode) | Mettre à jour le moteur vidéo MVO |
| Extension incompatible | Lire la raison indiquée ; vérifier architecture, GPU et pilote |
| Installation impossible | Vérifier l’accès à GitHub, l’espace libre et les droits sur le dossier utilisateur |
| TensorRT installé, Vulkan utilisé | Vérifier le pilote et les messages du journal ; consulter [Plugin TensorRT](Plugin-TensorRT) |
| Mémoire GPU insuffisante | Choisir Light ou Fast et désactiver le cache ; consulter [Plugin MVO-RIFE](Plugin-MVO-RIFE) |

Le code et les notices des extensions sont disponibles dans le [dépôt muxiveo-plugins](https://github.com/Hydro74000/muxiveo-plugins).
