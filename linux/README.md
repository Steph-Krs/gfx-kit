# Ordinateur vidéo sous Linux

Possible, mais à réserver à qui connaît Linux : l'objectif du module est justement de se passer
de la ligne de commande.

- **CasparCG 2.4** publie des paquets pour Ubuntu (page *Releases* du projet sur GitHub). Le
  `casparcg.config` est le même que sous Windows.
- **Blackmagic Desktop Video** existe pour Linux (paquets `.deb`) ; l'outil graphique
  *Desktop Video Setup* y est fourni.
- Le navigateur intégré de CasparCG a besoin d'une session graphique (pas d'un serveur « sans
  écran »).

## Le serveur ianseo sous Ubuntu

Le serveur ianseo n'a **rien** à installer pour l'habillage : le module est un module ianseo
ordinaire (PHP + MySQL/MariaDB). Ne pas faire tourner CasparCG sur le serveur ianseo lui-même :
il faut une carte vidéo et une carte Blackmagic, et une compétition ne doit pas dépendre de la
charge du rendu vidéo.

Réseau : l'ordinateur vidéo interroge le serveur environ une fois par seconde par sortie
(quelques dizaines d'octets quand rien ne change). Aucun port à ouvrir en plus de celui d'ianseo.
