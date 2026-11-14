# API et automatisation

Chaque fonction du CLI est une **opération** : une requête JSON typée, des événements pendant l'exécution, un résultat JSON. Un script, un orchestrateur ou une interface tierce peut piloter Muxiveo par ce contrat, sans analyser les sorties texte.

## Découvrir les opérations

```bash
Muxiveo-cli operations                           # 56 opérations, par famille
Muxiveo-cli operations --describe media.extract  # requête, résultat, erreurs, événements
Muxiveo-cli schema --version api                 # catalogue complet (JSON)
```

Familles : `media.*` (inspection, validation, aperçu, exécution, lots, extraction, titres Blu-ray), `encode.*` / `encode_preset.*`, `hdr.*`, `sync.*` et `calibration.*`, `hybrid.*`, `profile.*`, `tmdb.*`, `system.*`, `config.*`, `workdir.*`, `plugins.*`, `nvencc.*`, `app.update_install`.

## Appeler une opération

```bash
Muxiveo-cli call media.extract --request requete.json
echo '{"inputs": ["film.mkv"]}' | Muxiveo-cli call media.inspect --request -
```

La requête est **stricte**, job et bloc `encode` compris : clé inconnue, type faux, champ requis manquant → erreur `invalid_request` avec le chemin du champ (ex. `job.sources[0].sycn`). Les documents des commandes habituelles (`--config`, `--template`, `--batch`) restent tolérants : une clé hors contrat y est seulement signalée (les objets fermés comme `sync` la refusent, comme avant). Les chemins relatifs partent du dossier du fichier de requête. Réponse sur stdout (JSON indenté) :

```json
{"api_version": 1, "operation": "media.extract", "job": "…", "status": "succeeded", "result": {"outputs": [ … ]}}
```

## Événements

Sur stderr, une ligne JSON par événement : `state`, `log`, `progress` (opérations longues : `pct`, `stage`, `fps`, `eta_s`), `warning`, `artifact` (fichiers produits), `result`, `error`. Toute commande les publie avec `--log-format events`, sa réponse JSON remplaçant alors sa sortie habituelle.

## Lots et annulation

Les lots (`media.batch`, `profile.batch`, `hybrid.run`) créent un job enfant par élément. Le résultat liste chaque élément et vaut `succeeded`, `partial`, `failed` ou `cancelled` : c'est aussi l'état final du lot et le `status` de la réponse, avec le code retour 7 dès qu'il n'est pas `succeeded`. Les collisions de sorties sont refusées avant le premier job. Ctrl+C arrête proprement : processus tués, fichiers `.partial` et dossiers de travail supprimés ; une sortie déjà publiée reste.

## Codes retour

| Code | Sens |
|---:|---|
| 0 | succès |
| 2 | requête ou arguments invalides |
| 3 | refus métier (validation) |
| 4 | outil manquant |
| 5 | sortie existante |
| 6 | échec, ressource occupée ou annulation |
| 7 | lot partiel, en échec ou interrompu |
| 8 | mise à jour disponible (`version --check`) |

Référence détaillée : `docs/cli/api.md` du dépôt.
