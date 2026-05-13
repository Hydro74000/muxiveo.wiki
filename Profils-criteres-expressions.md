# Profils - Critères et expressions

Les champs texte de critères acceptent une mini-syntaxe commune au GUI et au
CLI. Elle évite de multiplier les règles quand une même intention a plusieurs
formes possibles.

<img src="assets/profiles/expression-tree.svg" alt="Expression de critère transformée en arbre AND OR" width="880">

## Champs concernés

Les expressions s'appliquent aux champs de critères :

- Langue ;
- Codec ;
- Titre contient ;
- Flags ;
- Keywords critères ;
- Keywords préférés.

Elles ne s'appliquent pas aux champs d'action comme **Titre pattern**.

## Opérateurs

| Syntaxe | Sens | Exemple |
|---|---|---|
| `&` | AND | `VFQ & Forced` |
| `|` | OR | `VFQ | VFF` |
| `(...)` | priorité | `(VFQ | VFF) & Forced` |

La priorité est :

1. parenthèses ;
2. `&` ;
3. `|`.

Les champs différents restent combinés entre eux par AND. Si une règle indique
`type = audio` et `codec = EAC3 | AC3`, la piste doit être audio et avoir l'un
des deux codecs.

## Exemples

| Champ | Expression | Effet |
|---|---|---|
| Titre contient | `VFQ | VFF` | titre contenant VFQ ou VFF |
| Titre contient | `(VFQ | VFF) & Forced` | variante VFQ/VFF et marque Forced |
| Codec | `EAC3 | AC3` | codec EAC3 ou AC3 |
| Keywords préférés | `{atmos} | {dtsx}` | bonus Atmos ou DTS:X |

Pour corriger un cas comme un sous-titre dont le titre contient `VFQ`, mettez
le critère **Titre contient** à `VFQ` ou `VFQ | VFF`, puis l'action voulue,
par exemple langue `fr-CA`.

## Littéraux avec opérateurs

Si `&`, `|`, `(` ou `)` doivent être cherchés comme texte réel, utilisez des
guillemets ou un échappement.

```text
"A | B"
'Dolby & DTS'
A \| B
Dolby \& DTS
\(VFQ\)
```

Les guillemets gardent le contenu comme une seule valeur. L'échappement protège
le caractère suivant hors guillemets.

## Erreurs contrôlées

Les erreurs de syntaxe ne doivent pas faire planter l'éditeur. Elles sont
affichées dans la preview et bloquent la sauvegarde.

Cas refusés :

- expression vide ;
- guillemet non fermé ;
- échappement final, par exemple `VFQ \` ;
- parenthèse fermante sans ouvrante ;
- parenthèse ouvrante jamais fermée ;
- opérateur sans valeur autour.

## Format JSON CLI

Le runtime CLI accepte `expr` dans une condition de profil :

```json
{
  "field": "source_title",
  "op": "contains",
  "expr": "(VFQ | VFF) & Forced"
}
```

`expr` est compilé en conditions standard `all` / `any` avant évaluation.

Une condition feuille ne peut pas contenir à la fois `value` et `expr`.

Les attributs `required` et `weight` placés sur la condition `expr` sont
propagés aux feuilles générées.

## Keywords booléens

Les atoms de type `{atmos}` ou `{dtsx}` ciblent les champs booléens connus du
moteur. Exemple :

```json
{
  "expr": "{atmos} | {dtsx}",
  "required": false,
  "weight": 25
}
```

Cette expression donne un bonus aux pistes Atmos ou DTS:X sans changer les
critères techniques comme `codec`.
