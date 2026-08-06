# Architecture

Un seul processus sert tout : l'API REST, le WebSocket de jeu et le build du client. En développement, deux conteneurs (Vite d'un côté, uvicorn de l'autre, Vite proxifiant `/api` et `/ws`) ; en production, une seule image multi-stage où uvicorn sert aussi les fichiers statiques.

```
navigateur
   │  HTTPS  /            → index.html + /assets/*   (SPA React)
   │  HTTPS  /api/*       → FastAPI (endpoints REST synchrones)
   │  WSS    /ws/game/XXX → FastAPI WebSocket (temps réel)
   ▼
uvicorn — 1 worker
   ├── routers/         auth · quizzes · leaderboard · games
   ├── game/manager.py  dict {code → GameRoom}, en mémoire
   ├── game/room.py     boucle asyncio autoritaire par partie
   └── db.py            sqlite3 stdlib, une connexion par requête
                            ▼
                        SQLite (fichier, mode WAL)
```

## Les trois choix qui structurent tout

### 1. Un seul worker uvicorn, toujours

L'état des parties en cours vit **en mémoire**, dans `game/manager.py` (`manager.rooms`, un simple `dict`). Deux workers, ce serait deux dictionnaires distincts : un joueur routé sur le mauvais process ne trouverait pas le salon. D'où la règle, non négociable : jamais `--workers N`, pas de Redis, pas de scale horizontal. La cible est un VPS personnel — la contrainte est assumée, pas subie.

Conséquence directe : **un redémarrage perd les parties en cours** (les salons, pas les données — les scores ne sont persistés qu'en fin de partie). C'est acceptable pour l'usage visé et ça évite toute machinerie de reprise.

### 2. SQLite sans ORM

`sqlite3` de la stdlib, requêtes écrites à la main, schéma dans `server/app/schema.sql`. Pas de SQLAlchemy, pas d'Alembic : la base tient dans un fichier et le schéma dans 58 lignes. Voir [[Modele-de-donnees]] pour les migrations, qui reposent sur un unique mécanisme maison.

### 3. Endpoints REST synchrones, jeu asynchrone

Les routers sont déclarés en `def` (pas `async def`) : FastAPI les exécute dans un threadpool, ce qui rend l'accès SQLite bloquant inoffensif. À l'inverse, le moteur de jeu vit dans la boucle asyncio ; **tout accès base depuis le jeu passe donc par `asyncio.to_thread`** (voir les fonctions `_load_*` en bas de `game/room.py`). Mélanger les deux — un `conn.execute()` direct dans la boucle — bloquerait toutes les parties simultanément.

## Cycle de vie d'une requête REST

1. `main.py` monte les routers sous le préfixe `/api`.
2. `deps.get_current_user` lit l'en-tête `Authorization: Bearer …`, décode le token itsdangerous daté (`security.parse_token`) et charge l'utilisateur. Token absent, illisible ou vieux de plus de 30 jours → `401 invalid_token`.
3. `db.get_db` ouvre une connexion pour la requête et la referme (`yield` dans un `finally`).

## Cycle de vie d'une partie

1. `POST /api/games` crée une ligne `games` **et** une `GameRoom` en mémoire (`manager.create_room`). Le code à 6 caractères est unique parmi les salons actifs, pas en base.
2. Chaque joueur ouvre `/ws/game/{code}` ; la connexion vaut inscription au salon (voir [[Protocole-WebSocket]]).
3. L'hôte lance : `GameRoom.run()` démarre, une tâche asyncio par partie (voir [[Moteur-de-jeu]]).
4. En fin de partie, `_persist_results()` écrit scores, rangs et Elo **dans une seule transaction**, puis diffuse `game_over`.
5. `manager.purge_loop()` (toutes les 60 s) supprime les salons finis depuis plus de 2 min ou inactifs depuis plus de 30 min, en fermant les sockets avec le code 4005.

## Démarrage

`main.py` utilise un `lifespan` : `init_db()` (schéma + migrations, idempotent) puis lancement de la boucle de purge. Les imports de corpus, eux, **ne tournent jamais au démarrage** — ils se lancent à la main (voir [[Corpus-de-questions]]).

## Fichiers à connaître

| Fichier | Rôle |
| --- | --- |
| `server/app/main.py` | Application FastAPI, lifespan, statiques SPA, en-têtes de cache |
| `server/app/config.py` | Toutes les constantes de réglage (durées, tailles, Elo, TTL) |
| `server/app/db.py` | Connexion, `init_db()`, `_migrate()` |
| `server/app/security.py` | Codes, bcrypt, tokens datés |
| `server/app/deps.py` | Dépendances d'authentification |
| `server/app/game/manager.py` | Registre des salons, purge |
| `server/app/game/room.py` | Cœur du temps réel — 785 lignes, le fichier le plus dense du projet |
| `server/app/game/ws.py` | Point d'entrée WebSocket |

## Le fallback SPA, et son effet de bord

En production, `main.py` monte `/assets` en statique et ajoute une route attrape-tout en GET/HEAD qui renvoie `index.html` pour tout chemin inconnu — c'est ce qui permet au routage React de fonctionner sur un rechargement.

Effet de bord à connaître : **un GET sur un chemin `/api/` inexistant renvoie la page HTML en 200**, pas un 404 JSON. Les méthodes d'écriture, elles, répondent bien `405`. Sans impact sur la sécurité, mais déroutant quand on teste une URL d'API à la main.
