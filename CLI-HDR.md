# HDR en CLI

Équivalents headless du [[HDR Studio|HDR-Studio]] : inspection, mesure, recommandations, FEL Analyzer, comparaison, rapport et correction des métadonnées.

## Inspecter

```bash
Muxiveo-cli inspect film.mkv --hdr static                  # en-têtes (instantané)
Muxiveo-cli inspect film.mkv --hdr dynamic                 # + RPU Dolby Vision et HDR10+
Muxiveo-cli inspect film.mkv --hdr measure --hdr-fast      # + mesure rapide de l'image (mvo-fel)
Muxiveo-cli inspect a.mkv b.mkv --hdr dynamic --hdr-compare --hdr-report comparaison.html
Muxiveo-cli inspect film.mkv --hdr dynamic --hdr-fail-on warn   # contrôle qualité (code 3)
Muxiveo-cli inspect a.mkv b.mkv --hdr dynamic --hdr-compare --hdr-track 1 --hdr-compare-track 2
```

Plusieurs pistes vidéo : chaque fichier est analysé sur sa **première piste vidéo** par défaut. `--hdr-track N` choisit
celle de A (et de chaque source hors comparaison), `--hdr-compare-track N` celle de B ; `N` est l'index FFprobe de la
piste, un index absent est refusé.

## Recommandations et simulation TV

`--hdr-advice` ajoute la clé `advice` (et la section « Recommandations » du rapport HTML) : MaxCLL/MaxFALL et écran de mastering proposés, simulation du tone mapping d'une TV sur les valeurs du fichier puis sur les valeurs proposées, propositions de réalignement d'après la mesure.

```bash
Muxiveo-cli inspect film.mkv --hdr measure --hdr-advice --hdr-display-peak 800 --hdr-tv-model maxcll
```

## FEL Analyzer

```bash
Muxiveo-cli inspect film.mkv --hdr-fel --hdr-fel-interval 30 --hdr-fel-min useful
Muxiveo-cli inspect film.mkv --hdr-fel --hdr-fel-survival libx265:35000
Muxiveo-cli inspect film.mkv --hdr-fel --hdr-fel-moments moments/ --hdr-fel-exposure 1
```

`--hdr-fel-moments` écrit, pour chaque moment marqué, trois PNG pleine définition : sans FEL, avec FEL et carte de l'écart (comparateur avant / après du Studio).

## Corriger les métadonnées

`hdr-patch` écrit une copie corrigée (onglet Édition) sans réencodage :

```bash
Muxiveo-cli hdr-patch -i film.mkv -o film.hdrfix.mkv --max-cll 1000 --max-fall 400
Muxiveo-cli hdr-patch -i film.mkv -o fix.mkv --light-levels suggested --mdcv suggested --dry-run
Muxiveo-cli hdr-patch -i film.mkv -o fix.mkv --mdcv "Display P3:0.0001:1000" --l6 1000:0.0001:1000:400
Muxiveo-cli hdr-patch -i film.mkv -o fix.mkv --l5 0,0,276,276 --remove-cmv4
Muxiveo-cli hdr-patch -i film.mkv -o fix.mkv --hdr10plus-cap 4000 --hdr10plus-profile-a
Muxiveo-cli hdr-patch -i film.mkv -o fix.mkv --realign all --measure fast
Muxiveo-cli hdr-patch -i film.mkv -o fix.mkv --hdr10plus-recompute --measure full
```

- **Valeurs proposées** (`suggested`) : MaxCLL/MaxFALL d'après la mesure, sinon le HDR10+, sinon le L1 ; écran de mastering d'après le L6, sinon l'écran du RPU, sinon un écran usuel couvrant le pic.
- **Garder identiques** : sur une source Dolby Vision, le mastering saisi (MDCV, L6 ou écran du RPU) est recopié dans les deux autres ; `--no-mastering-sync` le désactive.
- **Réalignement** : `--realign all|static,mdcv,l6,hdr10plus` retient les propositions comme « Reporter les propositions cochées » ; une valeur saisie reste prioritaire.
- **Mesure** : `--measure cached` (défaut) n'utilise que la mesure en cache ; `fast` / `full` la lancent (extension mvo-fel). Le HDR10+ recalculé exige une mesure complète.
- Le L11 n'est écrit que dans un RPU CM v4.0 (avertissement sinon). `--dry-run` affiche le plan résolu.
