# Encodage et extraction en CLI

Équivalents headless du panneau **Encodage** et des menus **Extraire…** du panneau **Conteneur**. Mêmes règles que l'interface : réglages par défaut selon la source, politique HDR par codec, presets partagés.

## Encoder

Un job encode dès que son bloc `encode` demande autre chose qu'une copie. Les options courtes de la commande `encode` (aussi `run`, `remux`, `batch`, `profile apply`) remplissent ce bloc :

```bash
Muxiveo-cli encode -i film.mkv -o film.x265.mkv --video-codec libx265 --crf 18 --encoder-preset slow
Muxiveo-cli encode -i film.mkv -o film.mkv --video-codec hevc_nvenc --cq 22 --dv copy --hdr10plus copy
Muxiveo-cli encode -i film.mkv -o film.mkv --crop auto --resize 1080p --denoise mvo-r2:moyen
Muxiveo-cli encode -i film.mkv -o film.mkv --interpolate 60000/1001 --interpolation-preset quality
Muxiveo-cli encode -i film.mkv -o film.mkv --audio-codec 0:1=eac3:640
Muxiveo-cli encode -i film.mkv -o film.mkv --encode-preset "Films 4K" --dry-run
```

| Option | Effet |
|---|---|
| `--video-codec`, `--rate-control`, `--crf` / `--cq` / `--bitrate` / `--target-size`, `--encoder-preset`, `--bit-depth` | codec, mode de débit et qualité |
| `--crop auto\|H,B,G,D`, `--resize`, `--deinterlace` | image |
| `--denoise mvo-r2[:NIVEAU]\|nlmeans[:FORCE]\|off` | débruitage (MVO-R2 par défaut dans l'interface) |
| `--interpolate xN\|CADENCE`, `--interpolation-preset` | interpolation MVO-RIFE |
| `--dv copy\|off`, `--hdr10plus copy\|generate\|off`, `--bake-fel`, `--tonemap [ALGO]` | HDR dynamique (`generate` : HDR10+ généré depuis le Dolby Vision), couche FEL, tone mapping |
| `--audio-codec SOURCE:FLUX=CODEC[:KBPS]` | réencodage audio (répétable) |
| `--video-track SOURCE:FLUX` | options vidéo appliquées à une seule piste |
| `--video-set clé.pointée=valeur` | tout champ du bloc `encode` (ex. `restoration.mode=fast`) |
| `--accept-dovi-nvenc-crop` | accepter le recadrage aligné sur 32 imposé par Dolby Vision + NVENC |
| `--keep-failed-work-dir` | encodage en échec : garder le dossier de travail |

`validate --json` publie le plan résolu ; `preview` les commandes prévues. Ctrl+C annule proprement. Le bloc `encode` du JSON (`video.default`, `video.tracks[]`, `audio[]`, `preset`, `target_size_mb`) est décrit par `Muxiveo-cli schema --version 1` ; exemple : `docs/cli/examples/encode.json` du dépôt.

## Aperçus et presets

```bash
Muxiveo-cli encode -i film.mkv -o film.mkv --video-codec libx265 --crf 18 --preview-image 600 --preview-image 1800
Muxiveo-cli encode -i film.mkv -o film.mkv --video-codec libx265 --crf 18 --preview-video 600:10 --preview-dir apercus/
Muxiveo-cli encode-preset list
Muxiveo-cli encode-preset save "x265 rapide" --video-codec libx265 --crf 22 --encoder-preset fast
Muxiveo-cli encode-preset export "x265 rapide" preset.json
Muxiveo-cli capabilities --section encoders
```

Les aperçus sont de vrais encodages (image ou extrait), copiés dans le dossier demandé. Les presets sont ceux de l'interface ; un preset n'enregistre que les réglages d'encodeur (le HDR reste celui de la source).

Source HDR vers un codec sans HDR (H.264…) : sortie SDR par défaut (tone mapping coché d'office, comme dans le panneau ; `--video-set tonemap.enabled=false` l'empêche). Au retour sur un codec HDR, les options HDR10, Dolby Vision et HDR10+ retirées pour ce codec sont rétablies.

## Extraire des pistes et des couches

```bash
Muxiveo-cli extract -i film.mkv --track a:0 --output-dir pistes/          # TrueHD → .thd
Muxiveo-cli extract -i film.mkv --track 3 --format mkv -o vf.mka          # piste en Matroska
Muxiveo-cli extract -i film.mkv --track v:0 --layer el -o film.el.hevc    # couche FEL / MEL d'un profil 7
Muxiveo-cli extract -i film.mkv --track v:0 --layer rpu --track v:0 --layer hdr10plus
Muxiveo-cli extract -i film.mkv --attachment cover.jpg --output-dir .
Muxiveo-cli extract -i film.mkv --all --output-dir film/ --dry-run
Muxiveo-cli bluray-titles /disques/FILM --min-duration 600
```

Flux élémentaire par défaut (HEVC / H.264 en Annex B, TrueHD, E-AC-3, DTS, FLAC, SRT, PGS…), Matroska avec `--format mkv`. Les couches `el` / `bl` sont réservées au Dolby Vision profil 7. Chaque sortie est écrite dans un fichier `.partial` puis publiée : un échec ou un Ctrl+C ne laisse rien derrière.
