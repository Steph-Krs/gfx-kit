# OBS et réseaux sociaux

## Ce que les formats changent

Une image TV est large (16:9). Les réseaux sociaux la veulent **verticale** (9:16 : Reels,
TikTok, Shorts, stories), **4:5** (fil Instagram/Facebook) ou **carrée**. Découper une image TV
en vertical garde à peine un tiers de sa largeur : un habillage placé pour la TV (score en bas à
gauche, logo en haut à droite) est **coupé ou perdu**. D'où trois réglages dans le module :

- chaque image existe **mise en page pour chaque format** (pas un recadrage) : lien de sortie avec
  `f=9x16`, `f=4x5` ou `f=1x1` ;
- en vertical, les textes restent hors des zones que les applications couvrent de leurs boutons
  (titre en haut, légende et boutons en bas, colonne d'icônes à droite) ;
- sur la régie, l'option **Repères de recadrage** montre sur l'image TV ce que garde une découpe
  9:16, 4:5 ou 1:1.

## Aujourd'hui : captation TV, reprise pour les réseaux

1. Enregistrer **l'image caméra propre** (sans habillage) en plus du programme — sortie
   *clean* du mélangeur ou enregistreur à part.
2. Au montage, découper en vertical **dans l'image propre**, puis poser l'habillage vertical :
   ouvrir le lien de sortie `f=9x16` dans OBS, enregistrer l'habillage sur fond transparent
   pendant le match, ou faire des captures d'écran des images voulues.

## Demain : captation directe pour les réseaux

1. Dans OBS : **Paramètres → Vidéo**, résolution de base **1080 × 1920**.
2. Ajouter la caméra (recadrée en vertical), puis une **source navigateur** :
   - URL : le lien de sortie **9:16** (page de réglages, bloc « Liens des sorties ») ;
   - largeur 1080, hauteur 1920 ;
   - cocher « Contrôler l'audio via OBS » si un clip a du son.
3. La source navigateur garde la transparence : l'habillage se pose sur la caméra.

On peut avoir **les deux en même temps** : CasparCG sur la sortie TV, et un OBS vertical qui ouvre
le lien 9:16 — la régie pilote les deux à la fois.

## OBS pour la TV, sans CasparCG

Une source navigateur sur le lien 16:9 (1920 × 1080) suffit pour un direct web. Pour une sortie
SDI vers un mélangeur avec **découpe**, préférer CasparCG : la sortie Blackmagic d'OBS ne gère la
découpe qu'avec certaines cartes et versions, à essayer avant le jour J.
