# Qualité et dépannage de la synchronisation

La calibration exprime des millisecondes sur la chronologie donneuse :
`t_reference = t_donneur + shift_ms`. Un offset positif insère du silence ; un
offset négatif supprime de l’audio. Les fondus de bord conservent les durées.

Un `CodecDelay` intrinsèque n’est pas un délai utilisateur. Le supprimer peut
casser le décodage. Le contrôle porte sur le signal et ses ancrages, pas sur la
seule présence du champ « Delay » dans MediaInfo.

Un scan ambigu ne doit pas être utilisé comme calibration automatique. Examiner
les actes, employer `sync-scan` et fournir une calibration JSON manuelle si nécessaire.
Les PGS/VobSub à décaler exigent une autre stratégie ; le moteur texte ne fait pas d’OCR.
Les forcés sont inférés seulement avec un comptage connu strictement positif et
inférieur au seuil. La classification SDH reste une heuristique opt-in.

Le remux natif conserve la vidéo sélectionnée sans réencodage. La qualification
Dolby Vision/HDR10+ sur des médias de production reste nécessaire avant une release.
Voir [[Hybridation]] pour le guide complet.
