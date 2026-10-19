# Thèmes et localisation

## Thèmes

L'application supporte deux thèmes visuels, sélectionnables dans le panneau Paramètres :

| Thème | Description |
|-------|-------------|
| `dark` (défaut) | fond sombre, accents bleus |
| `light` | fond clair, contrastes adaptés |

Le nouveau thème est chargé à l’enregistrement. Un redémarrage est recommandé pour recolorer tous les panneaux déjà ouverts.

Le réglage **Échelle de l’interface (%)** adapte la taille des éléments, de 50 à 200 %. Il est appliqué autant que possible immédiatement ; un redémarrage peut être proposé pour uniformiser l’affichage. Le menu latéral peut aussi démarrer en mode compact, et le journal être ouvert dès le lancement.

## Localisation

L'interface est traduite en **français** et **anglais**. La langue active est détectée automatiquement depuis la locale système au premier lancement, puis peut être modifiée dans le panneau Paramètres.

Les textes de l'application sont centralisés dans `locales.json`.

Les tags de langue saisis (pistes audio, sous-titres) utilisent des codes RFC 5646 / BCP47 (ex. `fr`, `fr-FR`, `en-US`). Les libellés non standards comme `French` ne sont pas acceptés.
