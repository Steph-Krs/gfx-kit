# Kit vidéo — Habillage des finales

Tout ce qui sert **côté vidéo** au module ianseo **Habillage vidéo** (`GFX`) et qui n'a pas sa
place dans un module ianseo : exemples de configuration CasparCG et guides pas à pas pour
l'ordinateur vidéo, Stream Deck et OBS.

Le module lui-même vit dans le dépôt des modules ianseo, dossier `Modules/Custom/GFX/` (voir son
`README_GFX_FR.md`). Le kit ne contient **aucun programme à lancer** : tout se règle depuis
ianseo. L'installation pas à pas de l'ordinateur vidéo, pour chaque système et chaque système
d'exploitation, est dans ianseo lui-même : menu **Modules → Configuration du PC vidéo**, qui
indique aussi les droits ianseo nécessaires à chaque ordinateur. Les guides ci-dessous la
complètent.

## Le principe en une image

```
 Serveur ianseo                        Ordinateur vidéo (Windows ou Mac)
 ┌────────────────────────┐   réseau   ┌──────────────────────────────┐
 │ ianseo + module        │ ─────────▶ │ CasparCG (pages de sortie)   │
 │  · régie (navigateur)  │ ~1 requête │  ├─▶ carte Blackmagic ───────┼─▶ Incrustation TV (fill + key)
 │  · pages de sortie     │  par sec.  │  ├─▶ carte Blackmagic ───────┼─▶ Incrustation sur site (fill + key)
 └────────────────────────┘            │  └─▶ 2ᵉ écran ───────────────┼─▶ Affichage plein écran
        ▲                              │ ou OBS / vMix / navigateur   │
        │ liens des boutons            └──────────────────────────────┘
   Stream Deck / Companion / FreeDeck
```

- **Trois sorties**, chacune avec son lien : l'**incrustation TV** pour l'image télévisée,
  l'**incrustation sur site** pour les écrans du site par-dessus l'image caméra (un bandeau sur le
  tiers bas, plus grand), l'**affichage plein écran** pour un écran sans caméra (sur une couleur,
  une image ou une vidéo). On n'utilise que celles dont on a besoin.
- Par défaut, les deux dernières **suivent l'incrustation TV** : un seul opérateur pilote tout.
  Chacune peut être détachée dans la régie pour avoir son propre opérateur.
- L'ordinateur vidéo n'exécute que CasparCG (ou OBS, vMix, un navigateur), qui affiche des pages
  web : aucune fenêtre de commande, aucun autre service.
- Les images se modifient depuis la page de réglages du module (couleurs, police, logos…).

## Contenu

| Dossier | Contenu |
|---|---|
| [`guides/`](guides/) | pas à pas : ordinateur vidéo, Stream Deck, OBS et réseaux sociaux, check-list du jour J |
| [`casparcg/`](casparcg/) | exemples de `casparcg.config` (carte avec remplissage + découpe, découpe sur un second appareil, trois sorties, fenêtre d'essai) |
| [`linux/`](linux/) | notes pour un ordinateur vidéo sous Linux |

## Par où commencer

1. Installer le module dans ianseo (page de mise à jour d'un autre module → « Autres modules du
   dépôt », ou copie du dossier).
2. Ouvrir une compétition, menu **Modules → Configuration du PC vidéo** : suivre l'onglet du
   système choisi, **télécharger le `casparcg.config`** tout prêt ; puis **Modules → Réglages de
   l'habillage** pour l'apparence.
3. Suivre [`guides/ordinateur-video.md`](guides/ordinateur-video.md).
4. Dans la régie, cocher les sorties utilisées (« Affichages utilisés »), puis faire une
   répétition avec [`guides/jour-j.md`](guides/jour-j.md). La mire **Positions des éléments**
   (onglet « Coin et médias ») montre au réalisateur où se placeront toutes les images.

## Licence

MIT non commerciale : voir [`LICENSE`](LICENSE).
