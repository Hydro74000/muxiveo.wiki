# Licence et Conformité

Muxiveo est un logiciel libre et open source distribué sous licence **GNU General Public License v3.0 ou ultérieure (GPL-3.0-or-later)**.

---

## 1. Muxiveo — GNU GPLv3

Le code source complet de Muxiveo est placé sous licence **GNU GPLv3**. Cette licence garantit les quatre libertés fondamentales du logiciel libre :

1. **La liberté d’exécuter le programme**, pour tous les usages (personnels, professionnels, éducatifs).
2. **La liberté d’étudier le fonctionnement du programme** et de l'adapter à vos besoins (accès au code source complet).
3. **La liberté de redistribuer des copies** pour aider vos proches ou votre communauté.
4. **La liberté d’améliorer le programme** et de diffuser vos améliorations au public.

### Ce que la GPLv3 garantit et protège

* **Protection contre l'appropriation fermée (Réciprocité / Copyleft) :** Quiconque modifie et redistribue Muxiveo est légalement tenu de redistribuer l'intégralité du code source correspondant sous licence GNU GPLv3.
* **Protection contre le verrouillage matériel (Anti-Tivoïsation) :** Si un fabricant intègre Muxiveo dans un matériel dédié, il est tenu de fournir les informations nécessaires à l'installation d'une version modifiée du logiciel.
* **Protection par brevet (Section 11) :** Tout contributeur accorde une licence expresse sur ses brevets nécessaires à l'exécution de sa contribution. Toute action agressive en contrefaçon de brevet entraîne la révocation automatique des droits accordés par la licence.

---

## 2. Protection de la Marque et Identité Visuelle

Conformément à la Section 7(e) de la licence GNU GPLv3 et aux règles du droit de la propriété intellectuelle :

* Le code source de Muxiveo est libre sous GPLv3.
* Le nom **« Muxiveo »**, le logo officiel, l'icône de l'application et la charte graphique restent la propriété intellectuelle exclusive d'**AOTR**.
* Toute redistribution d'une version modifiée ou d'un fork doit retirer la marque et les logos officiels afin d'éviter toute confusion pour les utilisateurs finaux.

---

## 3. Modèle de Distribution

Muxiveo adopte un modèle de distribution transparent et pérenne :

* **Téléchargement Web & Code Source (Gratuit) :** Les paquets d'installation (AppImage Linux, installateur et archive Windows, scripts macOS) ainsi que l'intégralité du code source sont disponibles **gratuitement** sur le [site officiel](https://muxiveo.fr) et sur le [dépôt GitHub](https://github.com/Hydro74000/Muxiveo).
* **Stores Applicatifs (Contribution de soutien) :** Sur certains magasins d'applications officiels (ex. Microsoft Store), une contrepartie financière peut être demandée. Cette contribution sert exclusivement à couvrir les frais d'enregistrement, de publication, de packaging et à soutenir le développement continu de Muxiveo.
* **Dons :** Le projet peut également être soutenu directement via [PayPal](https://paypal.me/muxiveo).

---

## 4. Outils Tiers Embarqués et Convivialité des Licences

La distribution tout-inclus de Muxiveo intègre ou appelle plusieurs outils open source essentiels. Leurs textes intégraux figurent dans le dossier `LICENSES/` du projet et de chaque distribution :

| Outil | Licence | Rôle | Source |
|---|---|---|---|
| **Muxiveo** | **GPL-3.0-or-later** | Application principale (GUI, CLI, logique) | [GitHub Hydro74000/Muxiveo](https://github.com/Hydro74000/Muxiveo) |
| **FFmpeg / FFprobe** | GPL-2.0-or-later | Encodage vidéo/audio, remuxage, analyse de flux | [ffmpeg.org](https://ffmpeg.org/) · [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds) |
| **MediaInfo CLI** | BSD-2-Clause | Détection technique approfondie des métadonnées HDR | [MediaArea/MediaInfo](https://github.com/MediaArea/MediaInfo) |
| **PySide6 / Qt6** | LGPL-3.0-or-later | Framework d'interface graphique (liaison dynamique) | [qt.io](https://www.qt.io/) |
| **dovi_tool** | MIT | Outil d'extraction et édition Dolby Vision | [quietvoid/dovi_tool](https://github.com/quietvoid/dovi_tool) |
| **hdr10plus_tool** | MIT | Outil de métadonnées dynamiques HDR10+ | [quietvoid/hdr10plus_tool](https://github.com/quietvoid/hdr10plus_tool) |
| **NVEncC** | MIT | Encodeur matériel NVIDIA (Windows/Linux) | [rigaya/NVEnc](https://github.com/rigaya/NVEnc) |
| **MVO-RIFE** | MIT | Moteur d'interpolation GPU basé sur ncnn/Vulkan | [Hydro74000/muxiveo-plugins](https://github.com/Hydro74000/muxiveo-plugins) |

---

## 5. Disponibilité du Code Source (Conformité GPL)

Conformément aux exigences de la GNU GPL :
* Le code source de Muxiveo est accessible à tout moment sur GitHub : [https://github.com/Hydro74000/Muxiveo](https://github.com/Hydro74000/Muxiveo).
* Pour les binaires statiques FFmpeg distribués avec les paquets tout-inclus, le code source correspondant exact et les scripts de compilation sont documentés dans le fichier [SOURCES.md](https://github.com/Hydro74000/Muxiveo/blob/main/SOURCES.md) conformément à l'offre écrite requise par la GPL.

---

## 6. Confidentialité

Muxiveo fonctionne localement et n'envoie jamais vos fichiers média. Les seules communications réseau (recherche
TMDB, vérification des mises à jour, flux et téléchargement des extensions, NVEncC) et les réglages qui les
contrôlent sont décrits dans le fichier [PRIVACY](https://github.com/Hydro74000/Muxiveo/blob/main/PRIVACY).
