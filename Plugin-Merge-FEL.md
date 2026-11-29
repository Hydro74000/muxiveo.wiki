# Merge FEL

L’extension **Merge FEL** (`mvo-fel`) reconstruit l’apport de la couche d’amélioration **FEL** d’une vidéo Dolby Vision avant les filtres et l’encodage. Elle sert à intégrer cet apport dans l’image de sortie, y compris lorsque le RPU Dolby Vision n’est pas conservé.

Le traitement demande un réencodage vidéo. Il est distinct du panneau **Fusion DoVi / HDR10+**, qui transfère des métadonnées entre deux éditions (alignées automatiquement sur l’image) sans recomprimer l’image.

![Reconstruction depuis BL, RPU et FEL, puis filtres, interpolation et encodage](assets/guides/fel-pipeline.svg)


## Prérequis et installation

Installez l’extension depuis **Extensions**, ou utilisez :

```bash
Muxiveo-cli plugins install mvo-fel
```

La compatibilité et la version proposées dépendent du catalogue et de votre plateforme. Le moteur prend en charge Linux x86-64, Windows x64 et macOS Apple Silicon. Il peut calculer sur CPU ou sur un GPU compatible ; sous macOS, le choix **Auto** utilise le CPU et le GPU reste un choix manuel. Consultez l’état de validation de la version proposée, notamment s’il s’agit d’une préversion.

La source doit contenir un **FEL actif**, généralement dans un Dolby Vision Profil 7. Le profil seul ne suffit pas : un P7 peut être MEL. La présence du FEL est confirmée au lancement ; un MEL ou une source sans couche d’amélioration donne une opération sans effet, indiquée dans le journal.

## Préparer l’encodage

1. Ajoutez la source dans **Conteneur**, puis ouvrez sa piste vidéo dans **Encodage**.
2. Choisissez un codec vidéo autre que **Copy**.
3. Dans **HDR → Dolby Vision**, cochez **Intégrer la couche FEL à l’image avant encodage**. Cette option est **décochée par défaut**.
4. Choisissez la précision et le moteur de reconstruction.
5. Réglez séparément la conservation Dolby Vision, HDR10+ et HDR10 statique, ou le tone mapping vers SDR selon la sortie recherchée.
6. Consultez l’aperçu, lancez le traitement et vérifiez le moteur réellement utilisé dans le journal.

La reconstruction précède le recadrage, les autres filtres, le tone mapping, l’[[interpolation MVO-RIFE|Plugin-MVO-RIFE]] et l’encodage. Elle ne conserve pas une seconde couche FEL dans le fichier final : son apport est intégré aux pixels réencodés. Un RPU P7 conservé lors du réencodage est normalisé en P8.1.


![Où activer la reconstruction FEL dans le panneau Encodage](assets/img/Muxiveo-fr-fel-encoding.png)

_La case d’intégration FEL, sa précision et son moteur se trouvent dans les réglages Dolby Vision._

## Choisir la précision et le moteur

| Précision | Usage |
|---|---|
| **Lent (recommandé)** | Référence de précision ; sur GPU, exige la double précision. Auto privilégie un GPU dédié compatible, sinon le CPU |
| **Standard (rapide, moins précis)** | Compromis de calcul avec de légers écarts possibles ; GPU dédié puis intégré compatible en Auto, sinon CPU |
| **Rapide (non recommandé)** | Calcul GPU en simple précision, plus largement compatible ; des écarts plus grands sont possibles sur des couleurs extrêmes |

Le CPU calcule toujours avec la précision de référence. Vous pouvez laisser **Auto**, choisir **CPU** ou une carte précise dans **Moteur de reconstruction FEL**. Une carte sans double précision utilise le CPU pour Lent et Standard. Si une carte mémorisée n’est plus présente, Muxiveo revient au choix automatique pour l’exécution et l’indique.

Le temps total dépend aussi du décodage, des filtres, de l’interpolation et de l’encodeur. Une reconstruction plus rapide ne raccourcit pas nécessairement un encodage dont une autre étape limite le débit.

## HDR10+ et MaxCLL/MaxFALL

Avec le FEL intégré, les anciennes métadonnées HDR10+ de la source décrivent la couche de base et peuvent différer de l’image reconstruite. Pour une sortie HEVC conservant HDR10+, le réglage **HDR10+ avec FEL intégré** propose :

- **Recalculé sur l’image reconstruite (recommandé)** : utilise les statistiques produites par mvo-fel 0.3.0 ou plus récent. Les MaxCLL/MaxFALL peuvent aussi être recalculés lorsque les métadonnées statiques sont activées et qu’aucune valeur manuelle ne les remplace.
- **Conservé depuis la source (décrit la BL)** : reprend les métadonnées d’origine. Le journal rappelle leur provenance.

Avec une extension ne fournissant pas les statistiques nécessaires, Muxiveo signale la conservation des métadonnées source ou l’estimation disponible. Mettez l’extension à jour pour accéder au recalcul.

## Évaluer l’apport avant un film complet

Le bouton **Analyser l’apport du FEL…** ouvre l’onglet FEL de [[HDR Studio|HDR-Studio]]. Avec **mvo-fel 0.4.0 ou plus récent**, vous pouvez comparer les couches, lire l’apport par catégorie et tester sa conservation après un court encodage au débit choisi. L’échantillonnage aide à décider ; contrôlez aussi les scènes qui vous intéressent sur votre lecteur.

Cliquez sur la vignette d’un moment pour ouvrir le [visualisateur et comparateur FEL](HDR-Studio#visualiser-et-comparer-un-moment-fel) en pleine définition. Déplacez le trait entre **Sans FEL (P8.1)** et **Avec FEL**, zoomez dans les détails ou affichez la carte des écarts avant de choisir votre traitement.


![Résultat illustratif du FEL Analyzer et choix de débit du test de survie](assets/img/Muxiveo-fr-hdr-fel.png)

_HDR Studio aide à lire l’apport par catégorie. Cet exemple utilise des données de démonstration._

## Vérifier le résultat et dépanner

| Message ou situation | Signification et action |
|---|---|
| FEL confirmé | La reconstruction est active avant les filtres et l’encodage |
| Reconstruction sans effet | MEL ou source sans FEL actif ; aucune contribution à reconstruire |
| Extension absente ou échec FEL | Le journal peut annoncer un **repli sur la couche de base (BL)**. Une sortie produite ainsi n’intègre pas le FEL ; corrigez la cause puis relancez si cet apport est requis |
| Calcul sur CPU malgré un GPU sélectionné | Vérifier la double précision nécessaire et les messages du journal |
| Traitement lent | Comparer CPU/GPU et précision, puis contrôler le coût des filtres et de l’encodeur sur un extrait |
| HDR10+ conservé depuis la source | Vérifier le choix de recalcul et la version de l’extension |

Inspectez le fichier final et vérifiez des scènes sombres, lumineuses et riches en détails. La compatibilité Dolby Vision dépend du format produit et du lecteur ; la reconstruction ne garantit pas à elle seule sa prise en charge par tous les appareils.
