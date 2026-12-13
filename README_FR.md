🇬🇧 English version (default)  
🇫🇷 [Lire la version française](README_FR.md)


# Orion4D MaskPro

### Nouveauté 1.2 — palettes indépendantes et outils vectoriels

- **Background** : unique image d’entrée ComfyUI, protégée. Elle peut être affichée/masquée et ne contribue pas au masque exporté. Les projets 1.1 sont migrés automatiquement sans perdre les masques.
- **Langue** — Choisissez English, Français, Deutsch, Español ou Italiano dans la barre du haut. L’anglais est la langue initiale. Le navigateur mémorise votre choix et les noms personnalisés des calques restent inchangés.
- **Palettes** : calques repliables à droite de la barre d’outils ; spécifications juste à droite des calques ; Global Tools et AI à droite du canvas, affichables ensemble avec l’icône du haut de la barre d’outils. Un clic sélectionne un outil ; un double-clic ouvre ses réglages ; un autre double-clic les replie sans désactiver l’outil.
- **Calques pixels** : masques indépendants. Le pinceau, les sélections, les traitements et le détourage IA agissent sur le calque pixels actif et visible.
- **Calques Path** — La Plume dessine des courbes de Bézier éditables en SVG. Fermer un tracé laisse son intérieur transparent et ne modifie pas le masque. Les anciens projets conservent leurs remplissages. Pour les retirer, sélectionnez le calque et ouvrez les réglages de la Plume par double-clic.
- **Gestion des calques** : **œil** afficher/masquer, **M** isoler le calque (un second clic rétablit les autres affichages), **P** protéger les zones transparentes, opacité, duplication, suppression, ordre et renommage par double-clic sur le nom d’un calque pixels ou tracé (36 caractères maximum). Entrée valide le nom et Échap annule. **Suppr** supprime le calque actif depuis la palette ; Background reste protégé. La protection P conserve la zone peinte au moment de son activation : on peut modifier le gris ou effacer dedans, mais pas peindre en dehors. Les Paths utilisent un contour de protection vectoriel. L’historique conserve toute la pile (50 étapes).
- **Shape Builder** — Appuyez sur **F** et choisissez **Formes fermées** ou **Régions délimitées** pour les contours ouverts qui délimitent une surface. Cliquez ou glissez pour ajouter des régions, maintenez **Alt** pour en retirer. Réglez le niveau de gris, puis cliquez sur **Créer le masque** ou appuyez sur **Entrée**. Le nouveau calque pixels est indépendant des tracés sources, qui restent modifiables.
- **Save & Close** : compose les masques visibles à la résolution de l’image et envoie le résultat à ComfyUI. Un calque isolé avec M est le seul calque composé. Sauvegarde aussi `project.json` avec les calques éditables, y compris les calques masqués, pour la prochaine ouverture. **Export** produit le même masque en PNG opaque, en niveaux de gris.

Les calques pixels se combinent par éclaircissement (maximum à 100 % d’opacité). Les anciens remplissages vectoriels conservent leur ordre de composition. Les repères de la Plume, de Shape Builder et des sélections sont exclus de l’export.

**Plume** : `P` active la plume. Comme dans Generative Paint, Ctrl active temporairement la sélection directe, Alt la conversion de points, Ctrl+Alt la sélection de segments. La palette propose Plume, Plume +, Plume −, Convertir, Direct, Segment et Path ; l’outil choisi est surligné. Clic pour poser un angle, glisser pour les poignées, premier point pour fermer, Entrée/Échap pour terminer ouvert. Alt pendant le déplacement d’une poignée la rend indépendante ; Maj contraint l’angle par pas de 45°. Les guides restent fins et les points gardent leur taille à tous les zooms. Le survol accroche les points/segments et indique automatiquement Plume +, Plume −, Fermer, Reprendre ou Joindre. Cliquer une extrémité ouverte reprend le tracé ; cliquer une autre extrémité pendant sa construction joint les deux tracés. Convertir/Alt alterne angle et courbe au clic ; glisser crée des poignées lisses. **Nouveau tracé** se trouve dans la palette des calques.

**Sélection de path** : `V` ou la flèche dans la barre d’outils sélectionne un tracé dans n’importe quel calque Path visible et active son calque. Cet outil ne déplie pas les spécifications de la plume. Glissez dans le vide pour sélectionner plusieurs tracés, même sur différents calques. **Maj + clic** ajoute/retire un tracé ; **Maj + glisser** ajoute une sélection rectangulaire. Glissez un tracé sélectionné pour déplacer tout le groupe. Les quatre coins de la boîte commune redimensionnent le groupe ; la poignée ronde au-dessus le fait pivoter. Maj contraint le déplacement horizontal/vertical, conserve les proportions au redimensionnement et impose des pas de 15° en rotation. Suppr retire les tracés sélectionnés ; Échap vide leur sélection. La sélection directe est dans la palette de la plume (`D`), sans icône dédiée dans la barre d’outils.

**Outils pixels** : le pinceau et la gomme partagent la palette Brush ; `X` les intervertit. Le lasso libre et polygonal partagent une icône et une palette (`L`, `K`). La main possède une palette pour ajuster la vue, revenir à 100 % ou recentrer. `H` active la main et Espace l’active temporairement. Ellipse, rectangle, gradient et baguette possèdent leurs palettes de spécifications. `F` active Shape Builder.

**Sélections** — Double-cliquez sur le lasso, le rectangle ou l’ellipse pour afficher les options. Désactivez **Remplissage auto**, puis cochez **Ajouter** pour conserver les zones précédentes à chaque nouvelle sélection. Le lasso polygonal possède son propre réglage. Maintenez Maj pour ajouter ponctuellement ou Ctrl+Maj pour retirer. Sans Ajouter, un clic à l’extérieur désélectionne. **Ctrl+D** désélectionne aussi lorsque Ajouter est actif. Les dégradés linéaires et radiaux respectent la sélection et son contour progressif, même si le geste démarre à l’extérieur.

**Transformation du masque** — Sélectionnez un calque pixels visible et non vide, puis appuyez sur **R**. Faites glisser l’intérieur du cadre pour déplacer tout le masque du calque, un des quatre coins pour le redimensionner ou la poignée ronde pour le faire pivoter. Maj contraint l’axe, conserve les proportions ou impose des pas de 15°. Échap annule le geste en cours. Chaque relâchement valide une étape annulable avec Ctrl+Z. Entrée valide la transformation, ferme le cadre et revient à l’outil précédent. Le masque enregistré est limité aux dimensions de l’image.

**Navigation et affichage** — Les miniatures et le navigateur se trouvent dans le panneau Calques. Cliquez dans le navigateur ou faites glisser sa fenêtre pour déplacer la vue. La molette, les boutons +/−, Ajuster et 100 % règlent le zoom. La grille apparaît à partir de 800 %. Le panneau Affichage permet de désactiver la grille et de personnaliser la couleur et l’opacité de prévisualisation du masque. Ces préférences sont mémorisées dans le navigateur et n’affectent ni le masque exporté ni l’opacité des calques. La barre de raccourcis suit l’outil et la sélection.

La sauvegarde utilise le cache par node existant. Comme dans la version précédente, ce cache est vidé au démarrage de ComfyUI. **Clear Mask** dans le node supprime aussi le projet de calques ; le masque d’entrée peut alors être réimporté à l’ouverture suivante. Paper.js et les fonctions de topologie de Generative Paint sont inclus localement : aucun téléchargement n’est nécessaire pour la plume ou le Shape Builder.

Après mise à jour, redémarrez ComfyUI et rechargez son interface pour charger les nouveaux fichiers.

***Éditeur de masques avancé pour ComfyUI, édition non destructive avec outils de sélection professionnels, pinceaux personnalisés PNG, aperçu embarqué et éditeur plein écran.***

<img width="1541" height="903" alt="image" src="https://github.com/user-attachments/assets/620e654b-7823-4321-8df1-424bf40fbe24" />

---

## ✨ Aperçu

`Orion4D_maskpro` apporte un éditeur de masques complet à ComfyUI avec :

<img width="2546" height="1283" alt="image" src="https://github.com/user-attachments/assets/248722b5-03f6-4557-96a9-182a8fa10c0d" />
<img width="1824" height="1020" alt="image" src="https://github.com/user-attachments/assets/234794d6-5cc9-4cb6-ba28-285e267ab615" />

- **Outils professionnels** : pinceau, lasso, polygone, rectangle, ellipse, dégradé, baguette magique.
- **Pinceaux jusqu'à 2048 px** : support PNG transparent, rotation et lissage de trajectoire.
- **Historique complet** : Undo/Redo illimité ($Ctrl+Z$ / $Ctrl+Y$).
- **Zoom de 10 % à 20 000 %** — Utilisez la molette autour du pointeur, déplacez le curseur progressif ou saisissez un pourcentage et validez avec Entrée.
- **Traitements globaux** : flou de contour, dilatation/érosion, seuillage, détourage IA.
- **Intégration native** : prévisualisation temps réel dans le node (modes Image / Mask / RGBA) et éditeur dédié.

---

## 🚀 Fonctionnalités

### Édition interactive
- **Nouveau :** Prévisualisation dynamique dans le node avec support du ratio d'aspect.
- Inversion du masque à la volée.
- Sélections animées (fourmis marchantes).
- Option **Auto-run** : lance automatiquement le workflow après "Save & Close".

### Outils de sélection avancés
- **Pinceau** : formes personnalisées, dureté, espacement, rotation et **lissage (smoothing)**.
- **Lasso** — Libre (`L`) ou polygonal (`K`). Après trois points, approchez le curseur à 9 pixels du premier sommet marqué par un carré. Un cercle près du pointeur signale que le clic fermera le polygone. Le clic droit fonctionne aussi. Les pointillés noirs et blancs gardent une épaisseur constante à l’écran. `A` remplit la sélection et `Échap` la désélectionne.
- **Formes géométriques** : rectangle (avec rayons d'arrondis), ellipse avec contraintes ($Ctrl$ pour cercle/carré parfait).
- **Dégradés** : linéaire ou radial avec contrôle d'opacité.
- **Baguette magique** : tolérance, moyenne de voisinage ($Average$) et lissage des bords.

### Traitements intelligents (AI)
- **BiRefNet Integration** : Support intégré pour le détourage via les modèles BiRefNet.
- **AI Cutout** : Détection automatique du sujet. Option pour fusionner le résultat avec le masque existant.
- **Rembg Support** : Support classique via `rembg`.
- **Morphologie** : dilatation, érosion, lissage global.

---

## 📦 Installation

```bash
cd ComfyUI/custom_nodes
git clone [https://github.com/orion4d/Orion4D_maskpro.git](https://github.com/orion4d/Orion4D_maskpro.git)
# Redémarrer ComfyUI
```

**Dépendances :**
- Pour BiRefNet : Assurez-vous d'avoir les modèles dans `models/BiRefNet`. (dossier par défaut, vous pouvez modifier l'emplacement dans models)
- Licence BiRefNet : https://raw.githubusercontent.com/fal-ai/realtime-birefnet/refs/heads/main/LICENCE.txt
- Téléchargement (safetensors) : https://huggingface.co/1038lab/BiRefNet/tree/main
---

## 🔌 Entrées / Sorties

### Entrées
- `image` — IMAGE (optionnel) : image de référence.
- `mask` — MASK (optionnel) : masque initial à éditer.
- `invert_mask` — BOOLEAN : inversion du masque de sortie.

### Sorties
- `mask` — MASK : (0..1, **blanc = zone conservée**).
- `image` — IMAGE : Passthrough de l'image originale.
- `image_rgba` — IMAGE : Image avec le masque appliqué en canal alpha.

---

## ⌨️ Raccourcis clavier

### Navigation & Sélection
| Touche | Action |
|--------|--------|
| **Molette** | Zoom centré sur le curseur |
| **Z** | Outil Zoom (Alt = dézoom) |
| **H** | Activer la Main |
| **Espace** (maintenir) | Déplacer la vue puis reprendre l’outil courant, y compris entre deux points de Plume |
| **Ctrl+D** | Désélectionner |
| **R** | Transformer le masque du calque pixels actif |
| **Q** (maintenir) | Déplacer la sélection active au curseur |
| **Esc** | Effacer la sélection / Annuler polygone |

### Outils
| Touche | Action |
|--------|--------|
| **B** | Pinceau (Brush) |
| **L** | Lasso libre |
| **K** | Lasso polygonal |
| **W** | Baguette magique (Wand) |
| **G** | Dégradé (Gradient) |
| **X** | Basculer mode Effacement (Erase) |
| **A** | Remplir la sélection (Fill) |
| **I** | Inverser le masque (Invert) |

---

## 🎨 Bibliothèque de pinceaux

L'éditeur inclut désormais une **Grille de Pinceaux (Brush Grid)** :
1. Cliquez sur **Open brush grid** dans les réglages du pinceau.
2. Visualisez et sélectionnez vos brosses PNG instantanément.
3. Ajoutez vos propres fichiers dans `web/brushes/`.

---

## 🔧 Structure technique

Le node utilise un système de cache local pour garantir la persistance :
- `ComfyUI/user/orion4d_cache/maskpro_<NODE_ID>/`
- `image.png` : Référence de travail.
- `mask.png` : Masque haute précision (L 8-bit).

---

<div align="center">

### 🌟 **Soutenez le projet**
Si cet outil vous est utile, n'hésitez pas à laisser une ⭐ sur GitHub !

**Développé avec ❤️ pour la communauté ComfyUI par Orion4D**

<a href="https://ko-fi.com/orion4d">
<img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Buy Me A Coffee" height="41" width="174">
</a>

</div>
