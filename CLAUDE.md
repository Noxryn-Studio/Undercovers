# CLAUDE.md — Undercover

> Ce dépôt est **public** : ne rien écrire ici de secret (code admin, mots de passe, clés autres que la configuration publique de Firebase déjà dans le jeu).

## Le projet en bref
- **Undercover** : jeu de bluff et de déduction entre amis, dans le navigateur (3 à 20 joueurs), version anime. Les Civils ont le même personnage, l'Undercover un personnage proche, Mr White n'en a pas.
- Modes : **1 téléphone**, **en ligne** (salon à code, Firebase, géré par un ami du propriétaire) et **code hors ligne**.
- Publié sur GitHub Pages depuis ce dépôt : https://noxryn-studio.github.io/Undercovers/ (organisation Noxryn Studio). Appli installable (PWA) qui se met à jour depuis GitHub.
- Tout est décrit dans `README.md`.

## Règles du propriétaire
- Ce dépôt **est** le jeu en ligne : tout ce qui est poussé ici est publié aussitôt. Ne pousser que quand il le dit (« vas-y », « fais la maj »).
- Ne rien modifier sans qu'il le demande, sauf les bugs : les corriger directement et optimiser.
- Quand un changement touche une autre partie (modes 1 téléphone, en ligne, code hors ligne), mettre à jour le reste, ainsi que `maj.json` (Nouveautés) et le numéro de version.
- Éléments libres de droits, **sauf les personnages** des catégories (Animé, Films/Marvel…) : on n'y touche pas sans lui.
- Catégorie Animé : il fournit les listes de duos par série ; Claude les classe par difficulté selon la notoriété (très connus = Facile, niche = Extrême) et écrit les descriptions.
- Ne jamais casser les parties en ligne ni les réglages et pseudos mémorisés des joueurs.
- Pas de fichiers zip : les fichiers un par un.

## Où trouver quoi
| Fichier | Contenu |
|---|---|
| `index.html` | Tout le jeu (un seul fichier) |
| `duos.json` | Liste des personnages, lue au lancement (local et en ligne) |
| `maj.json` | Nouveautés affichées dans le jeu (`news`) et idées prévues (`soon`) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Application installable |
| `online.html` | Ancien lien, redirige vers `index.html` |

## Où on en est
- Version actuelle : **2.27** (Défis du tour), publiée le 04/12/2026.
- Prévu (voir `soon` dans `maj.json`) : vote par éliminations en ligne ; idées : nouvelles catégories, ambiance sonore.
- Projet : publication sur itch.io avec Brumeria, une page par jeu, faite par le propriétaire.
- À la fin de chaque séance : mettre à jour cette section.
