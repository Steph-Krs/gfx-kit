# Préparer l'ordinateur vidéo

Aucune ligne de commande. Compter 20 minutes la première fois.

## Ce qu'il faut

- Un ordinateur **Windows 10/11 ou Mac** (un portable récent suffit : il n'affiche qu'une page web).
- La carte ou le boîtier **Blackmagic** (DeckLink, UltraStudio en Thunderbolt…), branché.
- Le réseau vers le serveur ianseo (câble de préférence).

## 1. Pilote Blackmagic

1. Installer **Blackmagic Desktop Video** (site Blackmagic Design, rubrique Support), version la
   plus récente pour le système.
2. Redémarrer.
3. Ouvrir **Desktop Video Setup** : la carte apparaît. Régler le format de sortie comme le
   mélangeur du car (souvent 1080i50).

## 2. CasparCG

### Windows

1. Télécharger **CasparCG Server 2.4** (page *Releases* du projet CasparCG sur GitHub), archive
   Windows. La décompresser dans un dossier dédié (par exemple `C:\CasparCG`).
2. Le lanceur graphique **CasparLauncher** (facultatif, distribué à part de CasparCG)
   se place dans le même dossier : il démarre et redémarre CasparCG sans fenêtre de commande.

### Mac

CasparCG ne publie pas de version macOS. Deux voies :
- **OBS** (gratuit, macOS) avec une *source navigateur* pointant sur la page de sortie : voir
  [`obs-reseaux-sociaux.md`](obs-reseaux-sociaux.md). La sortie Blackmagic d'OBS ne sait faire
  la découpe qu'avec certaines cartes et versions : pour le remplissage + découpe SDI, CasparCG
  reste la voie éprouvée ;
- **Windows sur le Mac** : déconseillé.

## 3. Le fichier de configuration

1. Dans ianseo, ouvrir la compétition, menu **Modules → Configuration du PC vidéo**.
2. Bloc **Étape 1 : joindre ianseo depuis l'ordinateur vidéo** : vérifier le champ **Adresse
   d'ianseo vue du PC vidéo** (par exemple `192.168.1.10`, jamais `localhost` si ianseo est sur
   une autre machine), puis ouvrir le lien de test sur l'ordinateur vidéo.
3. Onglet **CasparCG (TV, SDI)**, bloc **Pour cette compétition** : choisir la carte, le mode de
   découpe et les sorties voulues (incrustation TV, incrustation sur site, affichage plein écran),
   puis **Télécharger casparcg.config**.

L'ordinateur vidéo n'a besoin d'aucun compte ni d'aucun droit ianseo : le lien secret suffit.
Seul l'ordinateur de la régie a besoin du droit **Sorties** en accès complet (avec les droits par
adresse : *Compétition → Protection Ianseo → Conditions d'accès au réseau*).
4. Placer le fichier à côté de `casparcg.exe` (voir [`../casparcg/README.md`](../casparcg/README.md)).

## 4. Premier essai

1. Lancer CasparLauncher. Dans la régie du module, la pastille **Incrustation TV : connectée** passe au vert
   en quelques secondes.
2. Onglet **Coin et médias** → **Mire de couleurs** à l'antenne : elle doit apparaître sur le moniteur de
   remplissage, et en blanc sur le moniteur de découpe.
3. Retirer la mire, mettre une **barre de score** : vérifier les bords (marges réglables sur la
   page de réglages si l'image est rognée par le mélangeur).

## Si rien ne s'affiche

| Symptôme | À vérifier |
|---|---|
| Pastille « non connectée » | l'adresse du serveur dans le fichier ; ouvrir le lien de sortie dans un navigateur de l'ordinateur vidéo |
| Page « lien plus valide » | la clé a été renouvelée : retélécharger le fichier |
| Noir sur la découpe | essayer l'autre mode de découpe (voir `casparcg/README.md`) |
| Image saccadée | `enable-gpu` à `false` dans le fichier, ou machine trop faible |
