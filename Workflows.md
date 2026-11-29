# Workflows

Un workflow rassemble vos sources, les pistes retenues, les réglages et la destination. Choisissez le parcours qui correspond au résultat souhaité ; le bouton commun au-dessus du journal lance l’opération prête dans le panneau actif.

## Conteneur et remuxage

Pour changer les pistes, leurs langues ou les informations d’un fichier en conservant l’image :

1. Ajoutez les sources dans **Conteneur**.
2. Sélectionnez et ordonnez les pistes ; réglez titres, langues et drapeaux.
3. Choisissez les chapitres, les tags et les pièces jointes à conserver ou ajouter.
4. Laissez la vidéo en **Copy** dans **Encodage**.
5. Vérifiez le nom de sortie et lancez le traitement.

La copie ne recomprime pas l’image. Une conversion audio, une synchronisation physique ou une conversion de sous-titres peut néanmoins demander une préparation des pistes concernées. Voir [[Interface et usage|Interface-et-usage#conteneur--encodage]].

## Choisir le muxage Matroska

| Réglage | Comportement |
|---|---|
| **Auto** (par défaut) | Utilise le muxer natif pour toute sortie `.mkv` que le projet permet, sinon FFmpeg avec une explication dans le journal |
| **Natif** | Utilise le muxer intégré ; refuse une opération non prise en charge |
| **FFmpeg** | Utilise FFmpeg pour l’assemblage |

Le muxer natif écrit les paquets de toutes les pistes dans l’ordre de leurs horodatages, quelle que soit la disposition des sources (audio ou sous-titres d’une autre source, sous-titres rangés hors de l’ordre d’affichage par certains disques UHD) ; le journal signale une piste qui resterait écrite plus de 2 s en retard. Il ne nécessite pas MKVToolNix. FFmpeg reste nécessaire pour les encodages et certaines préparations. Le choix global se fait dans [[Configuration]] ; un job ou une commande CLI peut le préciser pour un traitement.

## Encodage vidéo et audio

![Quand copier les pistes, réencoder les pixels ou corriger le HDR](assets/guides/workflow-choice.svg)


Réencodez pour réduire le poids, changer de codec ou modifier l’image.

1. Préparez les pistes dans **Conteneur**.
2. Dans **Encodage**, choisissez un codec et un objectif de qualité, de débit ou de taille.
3. Réglez dimensions, profondeur, filtres et métadonnées HDR.
4. Si nécessaire, activez la reconstruction [[Merge FEL|Plugin-Merge-FEL]], le [[débruitage MVO-R2|Debruitage-MVO-R2]] ou l’[[interpolation MVO-RIFE|Plugin-MVO-RIFE]].
5. Vérifiez l’aperçu et testez un extrait avant un traitement long.

La reconstruction FEL précède les filtres et l’interpolation. Conserver le RPU Dolby Vision est un choix distinct. La taille cible porte sur le fichier complet en **Mio**, audio et conteneur compris ; les postes estimés ou inconnus sont signalés. Voir [[Encodage vidéo et HDR|Encodage-video-et-HDR]].

## Hybridation et synchronisation

Pour réunir la vidéo d’une édition et les pistes d’une autre :

1. Ouvrez **Hybridation** et choisissez les références, les donneurs et la sortie.
2. Vérifiez l’appariement, notamment les numéros d’épisodes et le modèle de pistes retenues.
3. Lancez l’analyse acoustique, appliquez un décalage manuel connu ou choisissez aucune synchronisation pour des pistes déjà alignées.
4. Contrôlez les formes d’onde, la pré-écoute, la cadence et les éventuelles coupures.
5. Réglez les informations et le nom de sortie, puis lancez l’hybridation.

Une édition avec des coupures ou une vitesse différente ne se corrige pas toujours avec un décalage constant. Le guide [[Hybridation]] explique la calibration et les contrôles utiles.

## Inspecter et corriger le HDR

Dans [[HDR Studio|HDR-Studio]], ouvrez une piste vidéo puis choisissez le niveau d’examen : en-têtes, métadonnées dynamiques ou mesure de l’image avec une extension compatible. Vous pouvez comparer une seconde édition et exporter le rapport.

Pour corriger des métadonnées sans réencoder, préparez les changements dans **Édition**, choisissez une destination distincte, puis utilisez **Écrire le fichier corrigé** dans la barre d’exécution commune. Cette correction concerne les sources HEVC en MKV ou en flux brut.

## Fusion DoVi / HDR10+

Le panneau **Fusion DoVi / HDR10+** transfère les métadonnées d’une édition HEVC vers la vidéo d’une autre.

1. Choisissez **Film 1**, qui fournit l’image et les pistes à conserver.
2. Choisissez **Film 2**, qui fournit les métadonnées Dolby Vision, HDR10+ ou les deux.
3. Choisissez le mode d’alignement (**Automatique** par défaut) et les métadonnées à injecter.
4. Indiquez la sortie, lancez la fusion et contrôlez sa lecture.

En mode **Automatique**, Muxiveo retrouve sur l’image la correspondance entre les deux éditions (images en plus ou en moins, cadrage IMAX ou format large) et vérifie chaque plan ; les images propres à Film 1 reçoivent les métadonnées voisines, les écarts locaux sont signalés au journal et seule une non-correspondance globale est refusée. En mode **Strict**, les nombres d’images doivent correspondre ; une option explicite permet de retirer au plus quatre trames de métadonnées excédentaires en fin de flux, une source de métadonnées plus courte est refusée, et des comptages égaux ne prouvent pas l’alignement du montage. Cette fusion ne reconstruit pas l’apport FEL dans les pixels : voir [[Merge FEL|Plugin-Merge-FEL]] pour cet objectif.

## Protection des fichiers

Les traitements préparent un fichier candidat et le valident avant de le placer à la destination finale. Les dossiers de travail d’opérations actives sont protégés du nettoyage. Prévoyez de la place dans le dossier de travail et à côté de la sortie.

Un remplacement de sortie doit être autorisé. Si un autre traitement ou logiciel modifie la destination entre-temps, Muxiveo peut refuser de la remplacer et indiquer où se trouve le candidat conservé. Les collisions de noms au sein d’un batch sont refusées, même avec `--force` ; choisissez un modèle qui distingue les épisodes ou les sources.

En cas d’échec, consultez le journal avant de relancer. Un repli signalé, notamment sur la couche de base sans FEL, peut produire un résultat différent de l’objectif initial.

## Sauvegarder et automatiser

Le bouton **Workflow** permet de sauvegarder et charger le projet, ou de reprendre la dernière session. Les [[profils|Profils]] automatisent la sélection des pistes ; la [[CLI|CLI-headless]] permet de réutiliser les projets et de traiter des lots. Voir [[Sauvegarde et reprise|Workflows-sauvegarde]].
