# Accélération NVIDIA — TensorRT

L’extension **mvo-rife-trt** accélère les réseaux du moteur vidéo MVO sur les GPU NVIDIA compatibles : l’interpolation MVO-RIFE et le [[débruitage MVO-R2|Debruitage-MVO-R2]]. Elle concerne ces traitements de l’image, tandis que NVENC et NVEncC concernent l’encodage : vous pouvez utiliser l’un sans l’autre.

## Prérequis

| Élément | Requis |
|---|---|
| Système | Linux x86-64 (glibc 2.28+) ou Windows 10/11 x64 |
| GPU | NVIDIA Turing (RTX 20xx, GTX 16xx) ou plus récent |
| Pilote | NVIDIA 575 ou plus récent |
| Moteur vidéo MVO | Extension « Moteur vidéo MVO (débruitage, interpolation) » installée, voir [MVO-RIFE](Plugin-MVO-RIFE) |

macOS et les GPU AMD/Intel utilisent le moteur Vulkan. La page **Extensions** explique pourquoi TensorRT n’est pas proposé sur une machine.

## Installation

1. Ouvrez **Extensions** et installez d’abord le moteur vidéo MVO si nécessaire.
2. Choisissez **Installer…** sur **Accélération NVIDIA (TensorRT)**.
3. Consultez et acceptez la licence NVIDIA pour poursuivre.
4. Attendez le téléchargement vérifié et la préparation des moteurs.
5. Activez l’interpolation ou le débruitage MVO-R2 dans Encodage ; les journaux indiquent le moteur réellement utilisé.

![Page Extensions : cartes des plugins et contrôles de compatibilité](assets/img/Muxiveo-fr-plugins.png)

_La page Extensions regroupe installation et mises à jour. Les états affichés dépendent de la machine._


Utilisez une version compatible proposée dans **Extensions**. L’accélération couvre les cinq préréglages d’interpolation et le débruitage MVO-R2, et réutilise les calculs entre images de sortie lorsque le modèle le permet. Le gain dépend du modèle, de la résolution et de la carte, avec de possibles différences d’arrondi.

## Premier lancement et cache

Le moteur est préparé pour votre GPU au premier usage d’un modèle ou d’une configuration encore absente du cache. Ce premier démarrage peut donc être plus long. Les usages suivants réutilisent le cache ; un changement de pilote ou de version peut nécessiter sa reconstruction.

Les emplacements sont indiqués dans [[Plugins]]. Le cache est reconstructible : le supprimer impose simplement une nouvelle préparation.

## Repli Vulkan et suppression

En mode automatique, sans extension utilisable ou en cas d’échec de son activation, le moteur vidéo MVO revient à Vulkan et le journal en indique la raison. Cela ne supprime pas les contraintes de mémoire du traitement Vulkan.

Si TensorRT reste « en vérification », attendez la fin de la sonde. S’il est installé mais inutilisé, vérifiez le pilote, la compatibilité de la carte et la présence du moteur vidéo MVO. Le bouton **Supprimer** retire l’extension et son cache ; l’interpolation et le débruitage restent disponibles sur Vulkan.
