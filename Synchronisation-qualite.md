# Qualité et réglages de la synchronisation

Muxiveo s'occupe automatiquement du calage du son et des sous-titres. Voici quelques conseils simples pour comprendre comment cela fonctionne et obtenir le meilleur résultat possible.

---

## Comment Muxiveo recale le son ?

Lorsque le son doit être synchronisé :
- **Si le son commence trop tôt :** Muxiveo ajoute un court silence inaudible au tout début du fichier pour le caler sur l'image.
- **Si le son commence trop tard :** Muxiveo retire l'excédent au tout début pour que les premières paroles arrivent pile au bon moment.
- **Des transitions douces :** Un léger fondu (crossfade) est appliqué aux coupures pour éviter tout bruit sec ou claquement désagréable à l'écoute.

Cette méthode physique garantit que votre fichier est parfaitement synchronisé sur n'importe quel téléviseur, box internet ou application de lecture (Plex, Jellyfin, Kodi, VLC...).

---

## Conseils pratiques

### Que faire si deux sources sont très différentes ?
La plupart du temps, l'analyse automatique trouve le décalage instantanément. Cependant, si un film a été entièrement redoublé ou comporte une musique différente :
1. Ouvrez le **Studio d'Hybridation**.
2. Cliquez sur l'épisode ou le film dans le tableau pour afficher les formes d'ondes sonores.
3. Utilisez le bouton **Pré-écoute** pour vérifier à l'oreille.
4. Ajustez manuellement la valeur en millisecondes si besoin (ex: `+150 ms` ou `-200 ms`) jusqu'à ce que les dialogues soient parfaitement calés.

### Les sous-titres
- Les sous-titres textes standards (SRT, ASS, VTT) sont automatiquement déplacés de la même durée que l'audio pour rester parfaitement synchronisés avec les voix.
- Pour les sous-titres images complexes issus de disques Blu-ray (format PGS), il est recommandé d'utiliser des sous-titres au format texte pour bénéficier du recalage automatique.

---

Voir aussi :
- [[Hybridation et synchronisation|Hybridation]]
- [[Sauvegarde et reprise de workflow|Workflows-sauvegarde]]
