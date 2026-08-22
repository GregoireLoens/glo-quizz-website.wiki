# Décisions

Journal des arbitrages, avec leur date et leur raison. **Une décision inscrite ici ne se re-litige pas** sans que glo revienne dessus : elle a déjà été pesée. Toute nouvelle décision produit ou technique s'ajoute en tête.

## 2026-08-22 — Une suppression de compte emporte ses lignes de parties

La suppression du 20/08 avait laissé les lignes `game_players` orphelines (choix de glo, contre la
recommandation d'anonymiser). **Constat 48 h plus tard** : SQLite recycle les ids (`INTEGER PRIMARY
KEY` sans `AUTOINCREMENT`), un nouveau compte a hérité de l'id supprimé et **adopté tout
l'historique orphelin** dans son profil — 26 parties affichées, 3 réelles.

**Nouvel arbitrage de glo, appliqué à la seconde suppression : compte ET lignes supprimés.** Parties
des autres joueurs conservées, coquilles vides supprimées, `host_id` réaffecté à un joueur restant,
`foreign_key_check` à zéro violation en sortie. Détail et procédure dans [[Modele-de-donnees]].

## 2026-08-21 — Braquage : la vie est sauve si le vol aboutit, et le butin se braque

Retour des premières vraies parties : « le braquage enlève des cœurs quoi qu'il arrive », et le cas
du braqueur braqué n'était pas arbitré. Reproduits tous les deux avant correction — et aucun n'était
un bug du transfert.

**Le problème des cœurs était structurel** : le braquage ne paie que si on a répondu faux, et une
mauvaise réponse coûte un cœur en Survie. Chaque braquage coûtait donc une vie, succès compris — le
joker se punissait lui-même. **Arbitrage de glo : un braquage qui aboutit sauve la vie de la mauvaise
réponse** (on finit la question une bonne réponse en main), résurrection comprise si l'élimination
datait du même tour. Le surcoût d'un pari Double perdu reste dû. Écarté : rembourser aussi le pari
(combo quasi sans risque), et le statu quo (joker mort-né en Survie).

**Le braqueur braqué : arbitrage « le butin se braque ».** A braque B qui braque C → la bonne
réponse file au dernier voleur, en chaîne. Écarté : « une réponse volée ne se revole pas » (B
repartait avec un butin que A avait explicitement tenté de prendre — illisible à la table) et
l'interdiction de viser un braqueur (protégeait paradoxalement l'attaquant). Pas de boucle possible :
on ne vole qu'en ayant faux soi-même.

**Au passage, un vrai manque d'affichage** : un braquage qui ne se déclenchait pas ne disait rien —
c'est ce silence qui faisait conclure au joker cassé. Le reveal annonce désormais toujours le sort du
braquage (`stealMissed`). Détail dans [[Moteur-de-jeu]].

## 2026-08-20 — Un quatrième joker : le bouclier, et il est secret

Demande de glo : « le tour où on l'active, les jokers joués sur nous s'annulent, mais la personne qui
l'a joué le perd quand même ; usage unique ».

**Le bouclier est la seule exception à « tout le monde voit qui dépense quoi »**, règle posée le
20/08 avec les jokers. La raison est dans la demande elle-même : « il le perd quand même » ne peut
arriver que si l'assaillant **ne savait pas**. Annoncé, le bouclier ne serait qu'un panneau « ne
m'attaquez pas » — l'attaque ne partirait pas et personne n'y perdrait rien. Il reste donc tu jusqu'au
décompte, où `broadcast_players()` resynchronise la table.

Corollaire découvert en vérifiant : ne rien diffuser du tout privait aussi **le porteur** de
l'information, qui voyait son bouclier encore en main et pouvait le rejouer. Il reçoit donc son
`joker_used` **et** une liste de joueurs à jour, en privé.

Posé pour rien, le bouclier est perdu — c'est un pari sur le moment où l'on va être visé, pas une
défense gratuite. Détail dans [[Moteur-de-jeu]].

## 2026-08-20 — Le brouillage est remplacé par le braquage

Après une vraie partie, glo : « je n'aime pas la fonctionnalité brouillage ». Trois remplaçants ont
été proposés (Duel symétrique, Braquage, Double ou rien imposé) ; **le braquage est retenu**.

**Ce qui n'allait pas** — et c'était un défaut de conception, pas de réglage : le brouillage agissait
sur **l'interface** de la cible, pas sur le score. D'où trois faiblesses en cascade. Il fallait le
poser avant que la cible réponde, soit une fenêtre de quelques secondes en duel. Il ne laissait aucune
trace dans les résultats. Et il produisait de la gêne plutôt que de la tactique.

**Le braquage :** tu désignes un adversaire ; au décompte, s'il a trouvé et pas toi, sa bonne réponse
change de camp. S'il s'est trompé, ou si tu avais trouvé aussi, le joker est perdu. C'est un pari à
l'envers — on parie que l'autre sait et que soi non.

**La règle de conception qui en sort, et qui vaut pour tout joker d'agression futur :** il doit se
résoudre **au décompte**, jamais à l'instant où il est joué. C'est ce qui le rend jouable à n'importe
quel moment de la question, y compris après avoir validé sa propre réponse et sur quelqu'un qui a déjà
répondu. Détail dans [[Moteur-de-jeu]].

## 2026-08-20 — On reste sur SQLite, pas de PostgreSQL

Question posée par glo en prévision de la croissance du site : passer sur un conteneur PostgreSQL
sur Coolify, en gardant la sauvegarde vers R2. **Écarté après mesure**, et c'est une décision, pas
un report.

**Les chiffres :** la base fait **1,5 Mo**, dont l'essentiel est le corpus statique (241 quiz,
7 512 questions). Les écritures n'ont lieu qu'en fin de partie (`_persist_results`) : une ligne
`games` et une par joueur, de l'ordre du kilo-octet. À 100 parties par jour, 36 Mo par an ; à 1 000
par jour, 360 Mo. SQLite est très loin de la gêne.

**La raison de fond :** on quitte SQLite quand plusieurs processus écrivent en concurrence, ou quand
plusieurs instances partagent la base. Ce projet ne peut pas être dans ce cas — un seul worker
uvicorn, état des parties en mémoire (décision du 21/07). **Le principal argument pour PostgreSQL
est neutralisé par un choix déjà tranché.**

**Ce qui cédera vraiment en grossissant, et que PostgreSQL ne règle pas :** le worker unique qui
porte toutes les WebSockets *et* l'API, et le fait qu'un déploiement tue les parties en cours
(message `game_interrupted`).

**Ce que ça aurait coûté :** 13 fichiers touchent la base, 69 `execute()`, 183 placeholders, 27
références `sqlite3.*`, 10 `lastrowid`. Surtout, deux points structurants — `_migrate()` est bâti
sur `PRAGMA table_info` et c'est le seul mécanisme de migration du projet, et la sauvegarde R2
passerait d'un fichier unique et cohérent (`VACUUM INTO`) à un `pg_dump` avec répétition de
restauration à faire. La sauvegarde deviendrait **plus fragile, pas équivalente**.

**Ce qui rouvrirait le sujet :** vouloir plusieurs instances de l'app (pour déployer sans couper les
parties), ou interroger les données depuis l'extérieur (analytics). Dans le premier cas, PostgreSQL
serait la *conséquence* du vrai chantier — sortir l'état des parties de la mémoire — et pas la cause.

## 2026-08-20 — Trois jokers, un de chaque, pour donner de la stratégie aux parties

glo voulait « un vrai côté stratégie et compétitif entre joueurs ». Trois exemplaires du même joker
ne poseraient que la question « quand » ; **un de chaque** pose « lequel, quand, et contre qui » —
même coût de développement, bien plus de profondeur. D'où le triangle sûreté / risque / agression :
🎯 Moitié-moitié, 🎲 Double ou rien, 💥 Brouillage. Détail dans [[Moteur-de-jeu]].

**Arbitrages de glo :**

- **On doit pouvoir jouer avec et sans** — réglage de salon, `true` par défaut.
- **Le joker d'agression est retenu**, malgré le risque qu'il fasse râler.
- **Un pari perdu coûte deux vies en Survie**, pas une.
- **Une partie avec jokers est une partie classée.** Pas d'exception pour l'Elo : le stock est
  identique pour tout le monde et remis à neuf à chaque manche, donc la symétrie tient.
- **Les règles vivent sur une page consultable**, ouverte dans un nouvel onglet par défaut, avec un
  résumé de l'effet au survol dans la partie.

**Trois contraintes ont dessiné les jokers autant que l'envie :**

1. *Le classement se joue aux bonnes réponses, pas aux points* (décision du 28/07). Un joker
   « points doublés » n'aurait aucun poids : il ne peut pas faire passer devant quelqu'un qui a
   réussi une question de plus. Les trois jokers agissent donc sur `correct_count`, ou sur la
   capacité d'un adversaire à trouver la bonne réponse.
2. *La boucle `run()` révèle pour tout le monde au même instant.* Un joker de temps individuel
   obligerait les autres joueurs à patienter devant un écran mort — écarté d'office.
3. *`correct_index` ne sort jamais avant le reveal.* Le moitié-moitié est donc calculé serveur et
   ne nomme que **deux mauvaises** réponses : savoir que deux réponses sont fausses ne dit pas
   laquelle est juste.

**Point tranché en cours de route :** le malus du Double ou rien **n'est pas plafonné à zéro**. Avec
un plancher, parier dès la première question serait gratuit et la stratégie dominante serait de le
dépenser immédiatement — ce qui supprimerait la décision. Un total de bonnes réponses peut donc être
négatif, et le podium l'affiche tel quel.

## 2026-08-20 — La vitrine panache les catégories, la recherche non

« Quizz populaires » triait sur `play_count` puis `created_at`. Tous les compteurs valant 0, c'était
l'ordre d'import qui décidait : douze cartes « Jeux vidéo » en dev, six sur douze en prod.

**Décision de glo :** la vitrine doit ressembler au catalogue. Le tri par défaut sort d'abord le
meilleur de chaque catégorie, puis le deuxième de chaque — la popularité départage à l'intérieur de
chaque tour, donc rien n'est perdu quand les compteurs se rempliront. **Une recherche garde l'ancien
ordre** : on y attend le plus joué en premier, pas un panachage. Détail dans [[API-REST]].

Corollaire : la carte n'affiche plus « 0 partie ». Un zéro sur chaque carte d'un catalogue neuf
n'informe de rien et fait vide.

## 2026-08-20 — Une page de profil, parce que l'historique existait déjà

`game_players` stocke le score, le rang, `elo_before` et `elo_delta` de **chaque** partie depuis la
mise en service, et rien ne le relisait en dehors de l'agrégat de période du classement. On gagnait
un Elo sans pouvoir le consulter nulle part.

**Décision de glo :** une page `/me` — rating, rang général, statistiques, courbe de progression et
dernières parties. Aucune écriture nouvelle, aucun changement de schéma : uniquement de la lecture.
Deux règles arbitrées au passage : **finir premier d'une partie solo n'est pas une victoire** (même
règle que l'Elo), et un quiz absent (`quiz_id` à NULL) reçoit un libellé neutre plutôt qu'une
supposition — rien en base ne distingue un Mix aléatoire, une Survie et un quiz retiré du catalogue.

## 2026-08-20 — La catégorie People disparaît du site

Les 39 quiz people du corpus OpenQuizzDB (1 169 questions) sont supprimés et la catégorie sort de
`config.CATEGORIES`. **Pourquoi :** décision de glo sur le contenu — l'actualité des célébrités
vieillit mal (la moitié de ces quiz datent de 2015-2018) et ne correspond pas à ce que le site veut
proposer.

**Comment :** manifeste d'import purgé pour empêcher la résurrection, et `db.RETIRED_CATEGORIES`
+ `_purge_retired_categories()` pour que la base de prod se nettoie au premier démarrage, sans
opération manuelle sur le VPS. Les parties déjà jouées sur ces quiz sont conservées (`quiz_id` à
NULL) : ni historique ni Elo n'est réécrit. Procédure généralisée dans [[Corpus-de-questions]].

## 2026-08-20 — L'Elo de tous les joueurs sur l'écran de fin de partie

Le podium n'affichait la variation d'Elo que pour soi ; les autres joueurs n'avaient que leurs points.
Le serveur envoyait pourtant déjà `eloBefore` / `eloDelta` pour tout le classement — c'était un manque
d'affichage, pas de protocole.

**Décision de glo :** montrer le rating d'après-partie **et** sa variation pour chaque joueur, podium
comme lignes suivantes, pour qu'on voie qui monte et qui descend. Rendu dans [[Client-front]], règles
de calcul inchangées ([[Classement-Elo]]).

## 2026-08-06 — Les lauriers se voient partout, seuil du système écarté

Le design system ne dessine la couronne de laurier qu'à partir de **44 px** : en dessous, les feuilles se referment en bouillie et l'anneau de médaille est censé porter seul le classement. **glo veut la couronne partout** — nav, carte quiz, ligne de classement comprises.

**Décision :** le seuil disparaît du composant. La réserve du système a été dite avant de le faire (à 28 px, la couronne tient plus du halo doré que du dessin lisible) ; glo a tranché sur pièce.

**Ce que ça coûte :** chaque conteneur doit réserver 25 % du diamètre de l'avatar tout autour. La pastille de la nav descend de 32 à 28 px pour que la couronne ne croise pas la bordure de sa pilule, le pied des cartes quiz et les lignes de classement s'aèrent, et le bandeau d'avatars de la partie passe à 24 px d'écart. Le détail est dans [[Client-front]].

## 2026-08-06 — Avatar : deux axes choisis, un gagné

Le design system passe l'avatar en **marque du joueur** : une couleur choisie parmi six, un symbole facultatif à la place des initiales, et l'anneau or/argent/bronze du top 3 qui, lui, se gagne — avec, à partir de 44 px, la couronne de laurier de la même couleur (le fanion d'angle de la première version du système a été remplacé par les lauriers le jour même). Un seul composant sert désormais la nav, le salon, la partie, le classement, le podium et les cartes quiz.

**Arbitrages de glo :**

- **Le choix se fait à l'inscription** (étape entre le pseudo et le code unique), puis se modifie par un panneau « Mon avatar » dans le menu de la nav. Pas de page de profil dédiée : rien d'autre n'aurait de quoi la remplir, et c'est une route de moins à couvrir côté méta et sitemap.
- **La couleur par défaut est dérivée du pseudo** (hachage déterministe), pour les nouveaux comptes comme pour tous les comptes existants, repassés par la migration. Un salon est varié et lisible sans que personne n'ait eu à régler quoi que ce soit ; tout mettre en citron aurait rendu le choix plus visible mais les salons monochromes.

**Effet de bord accepté :** l'avatar est lu en base à la connexion WebSocket ; en changer pendant une partie ne se voit qu'à la socket suivante.

## 2026-08-06 — Catalogue en lecture seule, API comprise

La création et l'édition de quiz disparaissent **du site et de l'API** : plus de page « Mes quizz », plus d'éditeur, et suppression de `POST/PUT/DELETE /api/quizzes`, `GET /quizzes/mine`, `GET /quizzes/{id}`.

**Pourquoi :** glo alimente le contenu par les imports de corpus qu'il fournit lui-même ; l'éditeur en ligne ne servait plus et encombrait l'interface. La justification gardée en juillet pour conserver `POST` (« il sert à l'import ») était **fausse** — les deux importeurs écrivent en base par `INSERT` direct.

**Effet recherché :** un compte connecté pouvait publier un quiz dans le catalogue public par simple appel curl, `GET /api/quizzes` listant tout le monde. Ce n'est plus possible.

**Décision de forme prise dans la foulée, à confirmer :** la nav basse mobile tombe à trois entrées et « Multijoueur » reprend la place centrale surélevée laissée par « Créer ».

## 2026-08-06 — Instructions du dépôt en `AGENTS.md`

`CLAUDE.md` devient un simple `@AGENTS.md`. **Pourquoi :** format agnostique, lisible par n'importe quel agent de code, plus rien de propre à un outil. Toute consigne se modifie désormais dans `AGENTS.md`.

## 2026-08-04 — Fusions et attribution du corpus maison

Les quiz de moins d'une dizaine de questions sont **fusionnés** (Metroid dans « Nintendo : Mario, Kirby et Metroid » ; cinq séries dans « Shōnen modernes »). Les questions Pokémon maison sont **ajoutées au quiz « Pokemon » d'OpenQuizzDB** plutôt que de créer un doublon — d'où le mécanisme `MERGE_INTO`.

**Effet de bord signalé et accepté :** ces questions maison s'affichent sous l'auteur OpenQuizzDB.

Le plafond de 50 questions par quiz coupe désormais les questions les plus difficiles **en le disant** : plus de troncature silencieuse.

## 2026-08-03 — Déploiement par Coolify

Le reverse proxy monté à la main disparaît avec l'ancienne stack. Routage et en-têtes passent dans les « custom labels » de l'application Coolify, `deploy/Dockerfile` et `docker-compose.prod.yml` sont versionnés pour que Coolify puisse construire depuis GitHub. Voir [[Deploiement-et-exploitation]].

## 2026-08-01 — Bascule sur `midi-quizz.glocorp.fr`

Coupure nette depuis `gloens.fr`, sans redirection. Décision de glo.

## 2026-07-28 — Le classement durable est l'Elo

Le cumul de points est remplacé par un classement Elo (`server/app/elo.py`). Les points restent la mécanique interne d'une partie. Deux invariants posés en contrainte : **une partie à moins de 2 joueurs n'est jamais classée**, et **l'ordre d'arrivée dans le salon ne départage jamais l'Elo** (vrais ex æquo = nul). Voir [[Classement-Elo]].

**Historique non rejoué :** un `backfill_elo()` écrit et testé a été retiré à la demande de glo — tout le monde repart de 1000. Les parties antérieures gardent scores et rangs, `elo_delta` à `NULL`.

## 2026-07-28 — Points ≠ classement dans une partie

Le rang se joue **d'abord au nombre de bonnes réponses** ; les points (bonus de vitesse) ne départagent que les ex æquo. **Pourquoi :** la rapidité ne doit jamais faire passer devant quelqu'un qui a réussi plus de questions.

## 2026-07-28 — Demander la version avant chaque déploiement

Avant de poser le tag, jamais après. Proposer un numéro, mais **c'est glo qui tranche**. Le tag matérialise l'accord : c'est pourquoi le workflow ne se déclenche que sur `v*`, et jamais sur un push `main`.

## 2026-07-26 — Mode Survie

Dernier debout, trois vies, questions aléatoires par lots inédits. Classement : survie, puis longévité, puis score. Voir [[Moteur-de-jeu]].

## 2026-07-26 — Import complet du corpus OpenQuizzDB

246 quiz, 7 379 questions, 14 catégories à l'époque, pilotés par manifeste. Sujet clos. Pistes jamais tranchées : OpenTDB (anglais, à traduire), Wikidata (CC0), packs rédigés.

## 2026-07-22 — Rate limiting côté Cloudflare

Plutôt qu'un middleware applicatif : la protection doit être en amont du serveur, et le plan gratuit suffit. Règle créée au dashboard, le token OAuth du MCP Cloudflare étant en lecture seule sur le WAF. **Ne jamais sortir du plan gratuit.**

## 2026-07-21 — Un seul worker uvicorn, définitivement

L'état des parties vit en mémoire. Pas de Redis, pas de scale horizontal : la cible est un VPS personnel. Contrainte assumée, pas subie. Voir [[Architecture]].

## Fondations (v1, juillet 2026)

- **Auth no-KYC** : pseudo + code `XXXX-XXXX` généré serveur, montré **une seule fois**, stocké en bcrypt. Pas d'email, donc aucune récupération possible — c'est le prix assumé de l'absence de compte à créer.
- **Anti-triche serveur** : `correct_index` ne quitte jamais le serveur avant `reveal`, le chronométrage fait foi côté serveur, toute validation hôte est revérifiée.
- **`front/` est la référence design et ne se modifie pas.**
- **Tout en Docker**, rien sur la machine hôte.
- **FastAPI plutôt que Node**, choix de glo malgré la recommandation initiale.
