# Modèles d’interpolation MVO-RIFE

Le plugin de ressources **mvo-rife-models** regroupe les modèles affinés par Muxiveo. Dans l’application, vous les utilisez en choisissant un préréglage de [[MVO-RIFE|Plugin-MVO-RIFE]] : il n’y a pas de carte d’installation séparée pour ces ressources dans la page Extensions.

## Choisir un modèle par son usage

![Choix du préréglage MVO-RIFE dans les réglages d’interpolation](assets/img/Muxiveo-fr-interpolation.png)

_Le modèle se choisit par le préréglage ; aucune manipulation de fichier de poids n’est nécessaire._


| Préréglage | Modèle utilisé |
|---|---|
| Rapide et Équilibré | RIFE v4.6 |
| Qualité et Ultra | RIFE v4.15 affiné par Muxiveo (`rife-v4.15-mvo1`) |
| Light | RIFE v4.15 lite |

Le modèle affiné conserve l’architecture de v4.15, avec des poids adaptés par Muxiveo. Qualité et Ultra l’associent au moteur hybride pour traiter les détails fins, les mouvements complexes et les occultations.

## Installation et mises à jour

Les modèles nécessaires sont livrés avec l’extension d’interpolation. Installez ou mettez à jour **MVO-RIFE** depuis **Extensions** ; il n’est pas nécessaire de copier manuellement des poids ou de préparer un modèle pour Vulkan.

Les versions compatibles de l’extension peuvent faire évoluer les modèles et les réglages des préréglages indépendamment de Muxiveo. Les noms de modèles distinguent les versions affinées ; TensorRT prépare les moteurs correspondant aux modèles livrés. Voir [[Accélération NVIDIA|Plugin-TensorRT]] pour le premier lancement et le cache.

## Quel résultat attendre ?

Un modèle plus élaboré ne corrige pas tous les artefacts. Comparez un extrait représentatif avec Équilibré, Qualité et Ultra, puis retenez le compromis entre rendu, mémoire GPU et durée de calcul. Light vise d’abord les cartes limitées en mémoire.
