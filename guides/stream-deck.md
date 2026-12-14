# Stream Deck, Companion, FreeDeck

Les boutons se préparent dans la **régie**, onglet **Boutons** :

1. Préparer dans l'aperçu ce que le bouton doit afficher (par exemple la barre de score du match
   en cours, ou les noms + la barre de score) ;
2. Onglet **Boutons** : choisir un numéro, un libellé, et ce que fait l'appui —
   *met à l'antenne, ou retire* (idéal pour la barre de score), *met à l'antenne*, ou
   *prépare dans l'aperçu* ;
3. **Enregistrer comme bouton**, puis **Copier** son lien.

Un bouton créé avec « match en cours » choisi suit le match en cours toute la journée : c'est ce
qu'on veut presque toujours. Des **actions fixes** ont aussi leur lien : ENVOYER, tout retirer,
vider l'aperçu, retirer la barre de score, le bandeau ou le plein écran, lever les drapeaux.

## Stream Deck (logiciel Elgato)

1. Glisser l'action **Système → Site web** (*Website*) sur une touche.
2. Coller le lien du bouton dans l'adresse.
3. Cocher l'option de **requête GET en arrière-plan** : sinon une fenêtre de navigateur s'ouvre
   à chaque appui.
4. Donner à la touche le titre ou l'icône de votre choix.

Le Stream Deck peut être branché sur **n'importe quel ordinateur** qui joint le serveur ianseo :
la régie, l'ordinateur vidéo, ou un portable à côté du réalisateur.

## Bitfocus Companion

Pour qui pilote déjà le car (mélangeur, caméras) avec Companion :

1. Ajouter la connexion **Generic HTTP**.
2. Sur chaque bouton, une action **GET** avec le lien.
3. Retour visuel (bouton allumé quand l'image est à l'antenne) : le lien « État des boutons »
   renvoie, pour chaque bouton, `on: true/false` — à brancher sur une interrogation périodique
   si votre version de Companion sait lire une réponse JSON.

## FreeDeck, pavé numérique, raccourcis clavier

Sur la page de régie, les touches **1 à 9 et 0** appuient sur les boutons **1 à 10**, et :
**Entrée** = ENVOYER, **Échap** = vider l'aperçu, **Maj + Échap** = tout retirer de l'antenne.
Un FreeDeck (ou un Stream Deck réglé en *raccourci clavier*) envoie ces touches : la page de régie
doit alors être **la fenêtre active**. Les liens, eux, marchent même quand la régie est fermée.

## Sécurité

Quiconque a un lien de bouton peut changer ce qui est à l'antenne. Les liens de boutons ont leur
**propre clé**, différente de celle des pages de sortie (qui traîne dans les configurations
CasparCG/OBS). En cas de doute — un opérateur parti, un lien diffusé — onglet Boutons →
**Créer une nouvelle clé**, puis recoller les liens.
