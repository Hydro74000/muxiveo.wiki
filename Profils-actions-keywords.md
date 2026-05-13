# Profils - Actions et keywords

Les actions décrivent ce que Mediarecode doit écrire sur les pistes qui ont
matché une règle.

## Actions courantes

| Action | Usage |
|---|---|
| Activer / désactiver | Garder ou exclure une piste |
| Changer la langue | Corriger `fr-FR`, `fr-CA`, `en-US`, etc. |
| Renommer | Générer un titre de piste avec un pattern |
| Écrire les flags | Default, forced, hearing impaired, visual impaired, original, commentary |
| Donner un ordre | Fixer une priorité d'ordre de sortie |
| Créer une variante audio | Générer une compatibilité AC3 depuis une piste compatible |
| Ajouter un tag temporaire | Réutiliser une décision dans une autre règle |

## Patterns de titre

Une action de titre peut utiliser un pattern :

```text
{lang_name} {codec} {channels} {audio_object}
```

Exemples :

| Pattern | Résultat possible |
|---|---|
| `VF {codec} {channels}` | `VF DDP 5.1` |
| `{lang_name} {codec} {channels} {flag_forced}` | `French PGS Forced` |
| `{lang_name} {codec_raw} {channels} {audio_object}` | `French EAC3 5.1 Atmos` |

Si une valeur manque, Mediarecode l'omet et nettoie les espaces ou séparateurs
inutiles.

## Keywords disponibles

| Catégorie | Keywords |
|---|---|
| Piste | `{type}` `{source_index}` `{track_index}` |
| Langue | `{language}` `{lang}` `{lang_name}` `{source_language}` |
| Titre | `{title}` `{source_title}` |
| Audio | `{codec}` `{codec_raw}` `{codec_name}` `{channels}` `{channel_layout}` `{audio_object}` |
| Audio objet | `{atmos}` `{dtsx}` `{codec_atmos}` `{codec_dtsx}` |
| Vidéo | `{resolution}` `{width}` `{height}` `{hdr}` `{video_flags_hex}` |
| HDR | `{video_hdr}` `{video_hdr10}` `{video_hdr10plus}` `{video_dolby_vision}` `{video_hlg}` `{video_sdr}` |
| Flags | `{flags}` `{flag_enabled}` `{flag_default}` `{flag_forced}` |
| Accessibilité | `{flag_hearing_impaired}` `{flag_visual_impaired}` |
| Divers | `{flag_original}` `{flag_commentary}` `{track_tags}` |

Pour la vidéo, `width` et `height` sont indépendants. Vous pouvez renseigner
seulement la largeur, seulement la hauteur, les deux ou aucun des deux.

## Insérer des keywords dans l'éditeur

Dans l'éditeur de profils :

- le bouton **Insérer keyword** ouvre une liste par catégories ;
- un clic droit dans un champ compatible propose aussi **Insérer keyword** ;
- les keywords apparaissent comme des badges quand le champ n'est pas en cours
  d'édition.

Les keywords utilisables dans les critères, comme `{atmos}` ou
`{flag_commentary}`, peuvent aussi participer aux expressions. Voir
[[Critères et expressions|Profils-criteres-expressions]].

## Keywords dans `--output-template`

Le CLI réutilise les keywords de pistes dans `--output-template` avec un
préfixe de groupe pour éviter les ambiguïtés :

```text
{audio-lang:all}
{sub-lang:all}
{audio-codec-release:best}
{video-resolution:best}
```

Par défaut, les keywords de pistes utilisent les pistes finales activées.
L'option `--output-all` force la collecte de toutes les valeurs trouvées.

Les aliases du profil s'appliquent aussi aux keywords rendus dans
`--output-template`.

Exemple :

```bash
mediarecode-cli batch --profile profil.json --input-dir "Serie" --recursive \
  --output-template "{title}.S{season}E{episode}.{audio-codec-release:best}"
```

Avec l'alias global `EAC3=DDP`, le nom de sortie peut contenir `DDP`.
