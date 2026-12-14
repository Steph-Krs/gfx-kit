# Exemples de `casparcg.config` (CasparCG 2.4)

**Le plus simple : ne pas partir de ces fichiers.** La page **Configuration du PC vidéo** du module (onglet CasparCG)
produit le même fichier, déjà rempli avec l'adresse du serveur et la clé de la compétition
(bouton « Télécharger casparcg.config »). Ces exemples servent à comprendre, comparer, ou préparer
une machine sans accès à ianseo.

Pour s'en servir à la main : remplacer `IANSEO-SERVER` par l'adresse du serveur ianseo (celle que
l'ordinateur vidéo peut joindre, pas `localhost` si ianseo est sur une autre machine) et
`YOUR-OUTPUT-KEY` par la clé des liens de sortie (page de réglages, bloc « Liens des sorties », ou onglets de la page de configuration).

| Fichier | Quand l'utiliser |
|---|---|
| `tv-fill-key.config` | carte Blackmagic qui sort remplissage **et** découpe sur ses deux prises SDI (mode `external`) |
| `tv-fill-key-two-devices.config` | carte qui présente la découpe comme un **second appareil** (mode `external_separate_device`) |
| `three-outputs.config` | les trois sorties : incrustation TV et incrustation sur site sur les sorties de la carte (remplissage + découpe), affichage plein écran sur le 2ᵉ moniteur de l'ordinateur |
| `test-window.config` | **sans carte** : l'image dans une fenêtre, pour vérifier que tout s'affiche |

## Mettre le fichier en place

1. S'il existe déjà un `casparcg.config` dans le dossier de CasparCG, en garder une copie sous un
   autre nom (par exemple `casparcg.config.sauvegarde`).
2. Copier le nouveau fichier à côté de `casparcg.exe`, sous le nom `casparcg.config`.
3. Lancer CasparCG (par exemple avec `CasparLauncher.exe`). Les images se chargent seules.

## Remplissage et découpe : quel mode ?

Ça dépend du modèle de carte et de la façon dont le pilote Blackmagic (*Desktop Video*) la
présente. Essayer dans l'ordre, avec la mire du module (onglet « Coin et médias » → « Mire de couleurs ») à
l'antenne et un moniteur sur chaque sortie SDI :

1. `external` (un seul appareil, deux sorties) ;
2. `external_separate_device` (la découpe sur l'appareil suivant) ;
3. `default` si rien ne sort sur la prise de découpe — dans ce cas la carte ne fait pas de
   découpe, voir la notice du modèle.

La sortie de découpe doit montrer du **blanc là où il y a un habillage**, du noir ailleurs.

## Réglages à connaître

- `video-mode` : `1080i5000` pour un car régie européen en 1080i50. À aligner sur le mélangeur.
- Les écrans (`<screen><device>`) sont numérotés **à partir de 1** dans CasparCG 2.4.
- `<html><enable-gpu>true</enable-gpu></html>` : le navigateur intégré dessine avec la carte
  graphique ; animations plus fluides, processeur moins chargé. Si l'image clignote ou reste
  noire sur une machine ancienne, passer à `false`.
- Le calque 10 porte la page ; les autres calques restent libres pour des clips ou un logo lancés
  depuis un autre outil.
