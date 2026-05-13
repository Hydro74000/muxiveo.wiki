# Profils - Éditeur et règles

L'éditeur de profils est l'interface low-code des `decision-profile`. Il sert à
décrire des intentions plutôt qu'à fixer des index de pistes.

<img src="assets/profiles/rule-anatomy.svg" alt="Anatomie d'une règle de profil" width="880">

## Ouvrir l'éditeur

Dans le panneau Remux, cliquez sur **Éditer profil**.

La fenêtre se lit en trois zones :

| Zone | Rôle |
|---|---|
| Gauche | Groupes et règles |
| Centre | Critères, actions, priorité, mode d'écriture, tags et patterns |
| Droite | Preview piste par piste |

Deux départs sont possibles :

- **Profil vide** : construire les règles à la main.
- **Capturer l'état courant** : partir de la table de pistes actuelle puis
  généraliser.

## Anatomie d'une règle

Une règle répond toujours à trois questions :

| Question | Réglage |
|---|---|
| Quelles pistes regarder ? | Critères : type, langue, codec, titre, flags, HDR, résolution, keywords |
| Combien de pistes appliquer ? | Portée : `best`, `first`, `all` |
| Que faire sur ces pistes ? | Actions : activer, désactiver, renommer, changer la langue, écrire des flags, créer une variante, ordonner |

Les critères d'un même champ peuvent utiliser des expressions. Les champs
différents restent combinés entre eux par AND. Voir
[[Critères et expressions|Profils-criteres-expressions]].

## Critères obligatoires ou préférés

Un critère **obligatoire** exclut la piste si elle ne correspond pas.

Un critère **préféré** donne des points à la piste compatible, sans bloquer le
fallback.

Exemple pour choisir une VF principale :

| Critère | Mode | Effet |
|---|---|---|
| Langue `fr-FR` | Obligatoire | Exclut les autres langues |
| Codec `EAC3 | AC3` | Obligatoire | Garde une piste compatible Dolby Digital ou DDP |
| Keyword `{atmos}` | Préféré | Choisit Atmos si disponible |

Si aucune piste Atmos n'existe, la règle peut quand même choisir la meilleure
piste française compatible.

## Portée des règles

| Portée | Effet | Usage typique |
|---|---|---|
| `best` | Choisit la piste qui a le meilleur score | Une seule vidéo, une seule VF, une seule VO |
| `first` | Choisit la première piste compatible dans l'ordre source | Sources très stables |
| `all` | Applique la règle à toutes les pistes compatibles | Renommer toutes les pistes, désactiver tous les commentaires, tagger tous les forcés |

`all` signifie bien : toutes les pistes qui matchent les critères et règles
choisis. Il ne contourne pas les filtres.

## Priorité et conflits

Les règles sont évaluées du groupe le plus prioritaire au moins prioritaire,
puis de la règle la plus prioritaire à la moins prioritaire.

```text
priorité effective = priorité du groupe, puis priorité de la règle
```

Le mode d'écriture décide quoi faire si deux règles veulent écrire le même
champ d'une même piste :

| Mode | Effet |
|---|---|
| Priorité | La valeur déjà écrite par la règle la plus prioritaire gagne |
| Remplacer | La règle écrase la valeur déjà proposée |
| Compléter | La règle complète sans écraser, par exemple en ajoutant un fragment de titre |

Une égalité de priorité avec deux valeurs différentes reste un conflit. Le GUI
le signale dans la preview ; la CLI bloque avec un rapport JSON.

## Ordonner les pistes

L'ordre de sortie se règle avec l'action **Ordre**. Plus la valeur est haute,
plus la piste remonte.

| Règle | Portée | Critères | Action d'ordre |
|---|---|---|---|
| Vidéo principale | `best` | vidéo, 2160p/HDR/Dolby Vision préférés | `1000` |
| Audio FR principale | `best` | `fr-FR`, codec voulu, Atmos préféré | `800` |
| Audio VO principale | `best` | `en-US`, codec voulu, Atmos préféré | `700` |
| Sous-titres FR forcés | `all` | `fr-FR`, forced | `400` |
| Sous-titres FR complets | `best` | `fr-FR`, non forced | `300` |

Pour garder les profils lisibles, séparez souvent les intentions :

- une règle choisit ou désactive les pistes ;
- une règle renomme ;
- une règle ordonne.

## Tags temporaires

Les tags de pistes permettent de chaîner des règles sans dépendre uniquement
des propriétés sources. Une règle peut tagger une piste repérée, puis une autre
règle peut matcher ce tag pour écrire un titre, un flag ou une priorité d'ordre.

Cette approche est pratique quand une décision doit être réutilisée plusieurs
fois dans le même profil.
