# Profils

Les profils forment le chapitre d'automatisation de Mediarecode. Ils permettent
de transformer une décision faite une fois dans l'interface en règles
réutilisables sur d'autres fichiers, en GUI comme en CLI.

<img src="assets/profiles/profile-lifecycle.svg" alt="Cycle d'application d'un profil Mediarecode" width="880">

## Choisir le bon format

| Besoin | Format | À utiliser quand |
|---|---|---|
| Refaire exactement le même traitement | `exact-job` | Les fichiers ont la même structure et les mêmes index de pistes |
| Réappliquer des décisions intelligentes | `decision-profile` | Les sources varient mais les intentions restent les mêmes |

Un **exact job** contient les sources, la sortie et des sélecteurs stricts. Il
est idéal pour rejouer un traitement précis.

Un **decision profile** ne contient ni source ni sortie. Il décrit comment
retrouver, choisir, renommer, tagger et ordonner les pistes selon leurs
propriétés.

## Parcours recommandé

1. Chargez un fichier représentatif dans le panneau Remux.
2. Ouvrez **Éditer profil** et créez les règles.
3. Vérifiez la preview piste par piste.
4. Appliquez le profil sur un fichier, puis sur un dossier en batch.
5. Ajustez les critères quand une source réelle ne suit pas exactement le même
   modèle.

Les profils GUI sont enregistrés ici :

```text
<dossier de config Mediarecode>/profiles/decision/
```

## Pour aller plus loin

| Page | Ce que vous y trouverez |
|---|---|
| [Éditeur et règles](Profils-editeur-et-regles) | Anatomie d'une règle, portée `best` / `first` / `all`, priorités, conflits, ordre |
| [Critères et expressions](Profils-criteres-expressions) | Critères obligatoires/préférés, mini-syntaxe `&`, `|`, parenthèses, guillemets et échappements |
| [Actions et keywords](Profils-actions-keywords) | Actions disponibles, patterns de titres, liste des keywords et templates de sortie |
| [Aliases et langues](Profils-aliases-langues) | Aliases génériques/ciblés, compatibilité `codec_names`, rendu régionalisé de `{lang_name}` |
| [CLI et JSON](Profils-cli-json) | Utilisation des profils avec `mediarecode-cli`, `python3 main.py --cli`, exemples JSON |

## Exemple express

Objectif : garder une piste audio française EAC3 ou AC3, préférer Atmos si
présent, puis renommer proprement la piste.

| Réglage | Valeur |
|---|---|
| Type | `audio` |
| Langue | `fr-FR` |
| Codec | `EAC3 | AC3` |
| Keyword préféré | `{atmos}` |
| Portée | `best` |
| Titre | `{lang_name} {codec} {channels} {audio_object}` |

Avec les aliases `EAC3=DDP` et `lang_name:French=Français`, un titre peut
devenir :

```text
Français DDP 5.1 Atmos
```

Le matching reste technique : les aliases changent le rendu, pas les critères.
