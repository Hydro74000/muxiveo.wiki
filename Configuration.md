# Configuration

## Priorité des réglages

L'application résout ses paramètres dans cet ordre :

1. `config.ini` (Linux/macOS : `~/.config/muxiveo/config.ini` ; Windows dev : racine du projet ; Windows packagé : `%APPDATA%\muxiveo\config.ini`)
2. les valeurs persistées par l'interface (`QSettings`)
3. les valeurs par défaut internes

Sous Windows, `setup.py` et le démarrage de l'application peuvent auto-détecter les outils et renseigner automatiquement la section `[tools]` de `config.ini`.

Le plus simple est de passer par le panneau **Paramètres** (un onglet par section, voir [[Interface et usage|Interface-et-usage#paramètres]]) : il n'écrit dans `config.ini` que les valeurs modifiées et vérifie chaque valeur avant de l'enregistrer. Une clé laissée vide dans `config.ini` revient à la valeur par défaut.

## Paramètres principaux

| Paramètre | Défaut | Description |
|-----------|--------|-------------|
| `work_dir` | `$XDG_CACHE_HOME/muxiveo/work` ou `~/.cache/muxiveo/work` sur Linux ; temporaire système `Muxiveo_work` ailleurs | dossier des fichiers temporaires |
| `output_dir` | dossier Vidéos de l'OS | dossier de sortie par défaut |
| `theme` | `dark` | thème visuel (`dark` ou `light`) |
| `language` | auto-détecté | langue de l'interface (`fra` ou `eng`) |
| `startup_panel` | `dashboard` | panneau ouvert au démarrage (`dashboard`, `container`, `encoding`, `hybrid`, `hdr`, `dovi`, `extensions`, `settings`) |
| `mux_backend` (section `[matroska]`) | `auto` | assembleur final : `ffmpeg`, `auto` ou `native` |
| `regenerate_statistics` (section `[matroska]`) | `true` | écrit les statistiques de chaque piste (débit, durée, nombre d'images) lues par MediaInfo |
| `update_channel` (section `[ui]`) | `stable`, ou `unstable` pour un build de préversion | canal de mise à jour : `stable` ou `unstable` |
| `check_updates` (section `[ui]`) | `true` | vérifie les mises à jour à chaque démarrage |
| `update_popup` (section `[ui]`) | `true` | affiche une fenêtre popup de notification de mise à jour au démarrage |
| `auto_update` (section `[plugins]`) | `true` | mises à jour automatiques des extensions |
| `tensorrt_enabled` (section `[plugins]`) | `true` | autorise l’accélération TensorRT lorsqu’elle est installée et compatible |
| `release_group_tag_enabled` (section `[paths]`) | `false` | ajoute le suffixe de groupe au nom de sortie |
| `release_group_tag` (section `[paths]`) | vide | nom du groupe, utilisé lorsque le suffixe est activé ; vide = `NoGroup` |
| `tmdb_api_key` | vide | clé API TMDB v3 utilisée par la recherche IMDb/TMDB |
| `tmdb_bearer_token` | vide | token Bearer TMDB v4 (utilisé si `tmdb_api_key` est vide, ou via `MUXIVEO_TMDB_BEARER_TOKEN`) |
| `generate_nfo` | `true` | génère un fichier `.nfo` MediaInfo à côté du MKV final après workflow réussi |
| `threads` (section `[ffmpeg]`) | cœurs logiques × 0,75 | threads de calcul de FFmpeg (décodage, filtres, x264, SVT-AV1…) ; 0 = choix de FFmpeg ; sans effet sur x265 |
| `x265_frame_threads` (section `[ffmpeg]`) | `0` (auto) | images encodées en parallèle par x265 (1 à 16) ; x265 utilise toujours tous les cœurs, limitez-les avec `pools=N` dans les paramètres avancés de la piste |
| `max_parallel_video_encodes` (section `[encoding]`) | `1` | nombre maximal de pistes vidéo encodées en même temps (projet à plusieurs pistes vidéo) |
| `ram_buffer_threshold_pct` (section `[encoding]`) | `15` | réserve de RAM libre (%) : un encodage vidéo de plus ne démarre en parallèle (pipeline multi-pistes) que si elle reste disponible ; 0 = aucune réserve |
| `rewrite_enabled` (section `[sync]`) | `false` | autorise la réécriture physique expérimentale des offsets sous-titres/audio |
| `advanced_audio_rewrite_enabled` (section `[sync]`) | `false` | autorise les stratégies audio avancées pour TrueHD/MLP, DTS/DTS-HD/DTS:X, EAC3+JOC/Atmos, PCM/LPCM, lossless et lossy |
| `quick_audio_check` (section `[sync]`) | `true` | vérification rapide de synchronisation audio avant de basculer sur l'analyse continue |
| `cadence_auto_apply` (section `[sync]`) | `true` | applique automatiquement la conversion PAL ↔ Cinéma détectée |
| `cadence_audio_method` (section `[sync]`) | `auto` | méthode de conversion audio : `auto` (analyse de hauteur/pitch), `atempo` ou `asetrate` |

## En ligne de commande

Les réglages du panneau Paramètres (et ceux des extensions) se lisent et s'écrivent aussi en CLI, sous la forme `section.clé` :

```bash
Muxiveo-cli config path                      # config.ini et fichier des réglages de l'interface
Muxiveo-cli config show sync                 # valeurs effectives et provenance (ini, settings, default)
Muxiveo-cli config set ui.log_max_lines 5000
Muxiveo-cli config unset ui.theme            # retire la surcharge config.ini
Muxiveo-cli config reset ui.theme            # revient au défaut
Muxiveo-cli workdir clean --dry-run          # comme « Nettoyer » au démarrage
Muxiveo-cli nvencc status --check            # NVEncC : présence, version, mise à jour
```

`set` valide la valeur avant d'écrire (booléen, entier borné, choix, langue de l'interface). Après `unset`, le réglage enregistré par l'interface peut reprendre la main ; `reset` revient à la valeur par défaut.

## Choisir le multiplexage et les mises à jour

Le réglage global `[matroska] mux_backend` vaut **Auto** par défaut : le muxer natif pour toute sortie `.mkv` que le plan permet, sinon FFmpeg avec la raison dans le journal. Un réglage **FFmpeg** enregistré par une version antérieure à la 5.2 (ancien défaut) passe une fois à Auto ; une valeur `ffmpeg` écrite dans `config.ini` est respectée. **Natif** refuse une opération non prise en charge au lieu de basculer. Un choix explicite dans un job CLI ou `--mux-backend` prend le dessus. Voir [[Workflows]].

Les canaux de l’application sont décrits dans [[Mises à jour|Mises-a-jour]] ; la gestion des extensions dans [[Plugins]]. `MUXIVEO_CONFIG_HOME` permet de choisir un autre dossier de configuration. Sous Windows, les préférences de l’interface sont dans `muxiveo.conf`, distinct de `config.ini`.

Le suffixe de groupe se règle dans **Chemins**. Il s’ajoute au nom de sortie lorsque l’option est activée ; vérifiez le nom proposé avant le lancement, notamment en batch.

## Pic de l'écran (HDR Studio)

Le pic de luminance de l'écran simulé se règle dans l'onglet **Luminance** de [HDR Studio](HDR-Studio) (100 à 10 000 nits, 1000 par défaut) ; la dernière valeur choisie est retenue d'une session à l'autre. Ce n'est pas un réglage de `config.ini`. En CLI : `--hdr-display-peak` (`inspect --hdr --hdr-advice`) et `--display-peak` (`hdr-patch`), sinon la valeur retenue par HDR Studio.

## Outils configurables

Vous pouvez définir explicitement dans `config.ini` :

- `ffmpeg`, `ffprobe`
- `mediainfo`
- `dovi_tool`, `hdr10plus_tool`
- `nvencc` (NVEncC, détecté seulement avec un GPU NVIDIA)
- `muxiveo_rife` (moteur vidéo MVO : utilisé seulement si l'extension n'est pas installée depuis **Extensions**, qui reste prioritaire)

Un champ vide laisse Muxiveo détecter l'outil (outils embarqués des paquets tout inclus, puis `PATH`).

Exemple :

```ini
[paths]
output_dir = /mnt/nas/videos

[tools]
ffmpeg = /opt/ffmpeg/bin/ffmpeg
dovi_tool = /usr/local/bin/dovi_tool

[matroska]
mux_backend = auto

[ui]
theme = light
language = eng
startup_panel = container
check_updates = true
update_popup = true

[metadata]
tmdb_api_key = <VOTRE_CLE_API_TMDB_V3>
tmdb_bearer_token = <VOTRE_TOKEN_BEARER_TMDB_V4>
generate_nfo = true

[sync]
rewrite_enabled = false
advanced_audio_rewrite_enabled = false
quick_audio_check = true
cadence_auto_apply = true
cadence_audio_method = auto
```
