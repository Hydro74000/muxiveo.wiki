# Profils - Aliases et langues

Les aliases changent le rendu des keywords dans les titres et templates de
sortie. Ils ne changent pas les critères de matching.

<img src="assets/profiles/aliases-rendering.svg" alt="Rendu des aliases sur les keywords" width="880">

## Syntaxe dans l'éditeur

Le bouton **Aliases** accepte une ligne par remplacement :

```text
EAC3=DDP
AC3=Dolby Digital
lang_name:French=Français
codec:TRUEHD=Dolby TrueHD
```

| Forme | Effet |
|---|---|
| `EAC3=DDP` | alias global, utilisable par tous les keywords rendus |
| `lang_name:French=Français` | alias ciblé sur le keyword `{lang_name}` |
| `codec:TRUEHD=Dolby TrueHD` | alias ciblé sur `{codec}` |

Priorité :

```text
alias ciblé > alias global > valeur originale
```

Le matching est insensible à la casse et aux espaces de bord. Il n'y a pas de
remplacement récursif.

## Format JSON

Les nouveaux profils sauvegardent les aliases dans `variables.aliases` :

```json
{
  "variables": {
    "aliases": {
      "*": {
        "EAC3": "DDP",
        "AC3": "Dolby Digital"
      },
      "lang_name": {
        "French": "Français",
        "French (Canada)": "Français canadien"
      }
    }
  }
}
```

`*` contient les aliases globaux. Les autres clés ciblent un keyword précis,
par exemple `lang_name`, `codec` ou `codec_name`.

Les anciens profils avec `variables.codec_names` restent lus pour compatibilité,
mais les nouveaux profils doivent utiliser `variables.aliases`.

## Rendu seulement

Les aliases sont appliqués après la détection et après les critères.

Exemple :

```text
Critère codec : EAC3
Alias global  : EAC3=DDP
Pattern titre : {lang_name} {codec} {channels}
Résultat      : French DDP 5.1
```

Le critère reste `EAC3`. Écrire `DDP` dans un critère de codec ne matchera pas
une piste technique `EAC3`.

Pour afficher le codec technique brut dans un titre, utilisez :

```text
{codec_raw}
```

## Rendu régionalisé de `{lang_name}`

`{lang_name}` affiche le nom de langue sans région quand il s'agit de la
variante d'origine. Les variantes régionales non standard gardent la région
entre parenthèses.

| Langue | `{lang_name}` |
|---|---|
| `fr-FR` | `French` |
| `fr-CA` | `French (Canada)` |
| `pt-PT` | `Portuguese` |
| `pt-BR` | `Portuguese (Brazil)` |

Les aliases ciblés peuvent ensuite remplacer ce rendu :

```text
lang_name:French=Français
lang_name:French (Canada)=Français canadien
lang_name:Portuguese (Brazil)=Portugais brésilien
```

## Exemple complet

Aliases :

```text
EAC3=DDP
lang_name:French=Français
lang_name:French (Canada)=Français canadien
```

Pattern :

```text
{lang_name} {codec} {channels}
```

Résultats :

| Piste | Résultat |
|---|---|
| `fr-FR`, `EAC3`, `5.1` | `Français DDP 5.1` |
| `fr-CA`, `EAC3`, `5.1` | `Français canadien DDP 5.1` |
| `en-US`, `EAC3`, `5.1` | `English (United States) DDP 5.1` |
