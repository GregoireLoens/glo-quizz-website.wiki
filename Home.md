# Midi Quizz — corpus documentaire

Documentation de référence de **[Midi Quizz](https://midi-quizz.glocorp.fr)**, site de quiz multijoueur temps réel (façon Kahoot). Elle s'adresse d'abord aux **agents de code** qui interviennent sur le dépôt, et à toute personne qui reprend le projet.

## Comment lire ce corpus

- **`AGENTS.md`, à la racine du dépôt, reste la source des consignes de travail** : contraintes non négociables, commandes, façon de vérifier. Il est court et se lit en entier avant d'agir.
- **Ce wiki explique le *pourquoi* et le *comment*** : architecture, protocole, modèle de données, règles de jeu, exploitation. On y va quand il faut comprendre un morceau avant de le toucher.
- **Le code fait foi.** Une page qui contredit le code est une page à corriger, pas une autorité. Chaque page cite les fichiers concernés — les ouvrir plutôt que de faire confiance à une transcription.

## Les pages

| Page | Ce qu'on y trouve |
| --- | --- |
| **[[Architecture]]** | Vue d'ensemble, cycle d'une requête, les trois choix qui structurent tout le reste |
| **[[Modele-de-donnees]]** | Les 5 tables SQLite, les index, le seul mécanisme de migration du projet |
| **[[API-REST]]** | Les endpoints, l'authentification par token, les codes d'erreur |
| **[[Protocole-WebSocket]]** | Handshake, messages serveur/client, codes de fermeture, reconnexion |
| **[[Moteur-de-jeu]]** | La boucle autoritaire, le scoring, les trois modes de jeu, la purge des salons |
| **[[Classement-Elo]]** | Le calcul, ses deux invariants, pourquoi les points ne classent pas |
| **[[Corpus-de-questions]]** | Les deux corpus, les imports pilotés par manifeste, la provenance |
| **[[Client-front]]** | Routes, stores Zustand, design system et ses tokens |
| **[[Deploiement-et-exploitation]]** | Coolify, TLS Cloudflare, sauvegardes, versionnage |
| **[[Tests-et-verifications]]** | pytest, typecheck, E2E navigateur et leurs pièges |
| **[[Decisions]]** | Journal daté des arbitrages produit et technique, avec leur raison |

## Tenir ce corpus à jour

**Une modification du code qui rend une page fausse se corrige dans la même itération que le code.** C'est la règle, elle est rappelée dans `AGENTS.md`. Concrètement :

1. Le wiki est un dépôt git à part : `git clone git@github.com:GregoireLoens/glo-quizz-website.wiki.git wiki` (le dossier `wiki/` est ignoré par le dépôt principal).
2. On modifie la page concernée, on commite, on pousse — le wiki n'a ni build ni revue.
3. Ce qui déclenche une mise à jour : protocole WS, schéma de base, endpoints, règles de jeu ou de classement, procédure de déploiement, décision produit. Un correctif interne qui ne change aucun de ces contrats ne demande rien.
4. Une décision arbitrée par glo va **toujours** dans [[Decisions]], avec sa date et sa raison — c'est ce qui évite de la re-litiger six mois plus tard.

## Ce qui ne va pas dans ce wiki

**Il est public.** N'y écrire aucune adresse de serveur, aucun identifiant d'infrastructure, aucun chemin de fichier de secrets, aucun port d'administration, et **aucune faiblesse connue non corrigée** — une page publique qui liste ce qui n'est pas protégé est une invitation. Ces éléments vivent dans les notes privées d'exploitation (`deploy/`, hors dépôt) et dans la mémoire de travail.

## Repères

- Dépôt : `git@github.com:GregoireLoens/glo-quizz-website.git`, branche `main`.
- Prod : <https://midi-quizz.glocorp.fr> — VPS OVH derrière Cloudflare, déployé par Coolify sur tag `v*`.
- Version publiée : `client/src/lib/version.ts` (`APP_VERSION`), affichée dans le footer, toujours doublée d'un tag git du même nom.
