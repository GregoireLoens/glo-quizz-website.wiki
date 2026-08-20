# API REST

Tout est préfixé `/api`. Réponses JSON, clés en camelCase côté sortie (le SQL, lui, est en snake_case — la conversion se fait à la main dans chaque router).

## Authentification

Auth « no-KYC » : **pas d'email, pas de mot de passe choisi**. L'inscription rend un code unique `XXXX-XXXX` généré serveur, montré une seule fois, stocké uniquement en bcrypt.

- Token **itsdangerous daté** (`URLSafeTimedSerializer`, sel `midi-quizz-session`), validité 30 jours (`config.TOKEN_MAX_AGE`).
- Transport : `Authorization: Bearer <token>`.
- `security.parse_token` renvoie `None` sur signature invalide **comme** sur token expiré (`SignatureExpired` hérite de `BadSignature`).
- Côté client, le code en clair ne transite que par le state de navigation React — jamais d'URL, jamais de storage, aucun re-fetch possible.

Les codes (utilisateur 8 caractères, partie 6) utilisent l'alphabet sans ambigus `ABCDEFGHJKMNPQRSTUVWXYZ23456789` — ni O/0, ni I/1/L. Toute saisie est normalisée avant comparaison (`normalize_code` : majuscules, tirets et espaces retirés).

## `auth` — `server/app/routers/auth.py`

| Méthode | Chemin | Détail |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Corps `{username}` (3–20 caractères, `[\w-]`). Renvoie `{token, user, code}` — **seule et unique apparition du code**. `409 username_taken` si le pseudo est pris. |
| `POST` | `/api/auth/login` | Corps `{username, code}`. `401 invalid_credentials` si l'un des deux ne correspond pas — jamais de message distinguant les deux cas. |
| `GET` | `/api/auth/me` | Renvoie l'utilisateur du token. |
| `POST` | `/api/auth/avatar` | Corps `{color, symbol}` — marque du joueur. `color` dans les six couleurs de `avatar.COLORS`, `symbol` dans `avatar.SYMBOLS` ou `null` (= initiales) ; toute autre valeur est refusée en `422`. Renvoie l'utilisateur à jour. |

Un utilisateur est toujours servi sous la forme `{id, username, avatarColor, avatarSymbol}` — register, login et `/me` compris. `avatarColor` est attribuée d'office à l'inscription, **dérivée du pseudo** (`avatar.default_color`, hachage déterministe) ; `avatarSymbol` vaut `null` tant que le joueur n'en choisit pas. Voir [[Client-front]] pour l'affichage.

## `quizzes` — `server/app/routers/quizzes.py`

**Catalogue en lecture seule depuis le 06/08/2026.** La création, l'édition et la suppression ont été retirées du site *et* de l'API : le catalogue ne s'alimente plus que par les scripts d'import, qui écrivent directement en base. Voir [[Decisions]].

| Méthode | Chemin | Détail |
| --- | --- | --- |
| `GET` | `/api/categories` | Les 14 catégories de `config.CATEGORIES`, dans l'ordre d'affichage. |
| `GET` | `/api/quizzes` | Catalogue public. Paramètres : `category`, `search` (LIKE échappé — `%` et `_` neutralisés), `sort` (`popular` par défaut, ou `recent`), `limit` (1–50, défaut 12). |

**`sort=popular` sans recherche panache les catégories** (depuis le 20/08/2026) : une fonction de fenêtrage numérote les quiz par popularité *à l'intérieur de chaque catégorie* (`rank_in_category`), et le tri sort d'abord le meilleur de chaque catégorie, puis le deuxième de chaque, etc. Sans ça, `play_count` valant 0 partout sur un catalogue neuf, `created_at` tranchait seul et l'accueil n'affichait que la dernière catégorie importée. La popularité reste respectée : à l'intérieur d'un même tour, le plus joué passe devant.

Deux exceptions volontaires : une **recherche** garde l'ordre « le plus joué d'abord » (panacher mélangerait les catégories au milieu des résultats), et un **filtre par catégorie** rend le panachage inopérant par construction — la fonction de fenêtrage s'applique après le `WHERE`, la partition ne contient alors qu'une catégorie.

Ce que renvoie un résumé de quiz : `id`, `title`, `emoji`, `category`, `questionCount`, `playCount`, `author {id, username, avatarColor, avatarSymbol}`. **Jamais les questions, jamais `correctIndex`.**

## `leaderboard` — `server/app/routers/leaderboard.py`

`GET /api/leaderboard?period=all|week|month&limit=10`

Deux requêtes distinctes, et c'est volontaire :

- **`all`** — le rating Elo courant fait foi : tri sur `users.elo`, seuls les comptes ayant au moins une partie classée apparaissent.
- **`week` / `month`** — un rating instantané n'aurait aucun sens sur une fenêtre ; on classe donc sur la **progression** `SUM(gp.elo_delta)` des parties terminées de la période. Le `WHERE gp.elo_delta IS NOT NULL` écarte d'office les parties solo, non classées.

Chaque entrée porte `rank`, `userId`, `username`, `avatarColor`, `avatarSymbol`, `elo`, `eloDelta`, `gamesPlayed`.

La réponse porte `entries` (tronquée à `limit`) et `me` : la ligne du demandeur **avec son vrai rang**, calculée avant troncature, `null` s'il n'est pas connecté ou n'a jamais joué de partie classée.

## `profile` — `server/app/routers/profile.py`

`GET /api/me?limit=20` — profil du joueur connecté (401 sans token). Ajouté le 20/08/2026 : `game_players` conservait le détail de chaque partie depuis toujours sans que rien ne le relise en dehors de l'agrégat de période du classement.

```json
{
  "elo": 1024, "eloGames": 12,
  "rank": 3, "rankedPlayers": 42,
  "stats": { "games": 15, "wins": 4, "ratedGames": 12, "correctCount": 88, "questionCount": 150 },
  "games": [ { "gameId": 91, "finishedAt": "…", "quizTitle": "Volcans", "quizEmoji": "🌋",
               "rank": 1, "playerCount": 4, "score": 3817, "correctCount": 8,
               "questionCount": 10, "eloBefore": 1000, "eloDelta": 24 } ]
}
```

Trois règles à connaître :

- **`rank` est `null` tant qu'aucune partie classée n'a été jouée**, et suit exactement l'ordre du classement « depuis toujours » : à rating égal, celui qui a joué le moins de parties classées passe devant.
- **Finir premier d'une partie solo n'est pas une victoire** — `wins` exige au moins un adversaire, même règle que l'Elo (voir [[Classement-Elo]]).
- **`quizTitle` est `null`** sur un Mix aléatoire, une partie en Survie, ou une partie dont le quiz a depuis été retiré du catalogue (`games.quiz_id` passe alors à NULL). Rien en base ne permet de distinguer ces trois cas : le client affiche un libellé neutre plutôt que d'inventer.

## `games` — `server/app/routers/games.py`

| Méthode | Chemin | Détail |
| --- | --- | --- |
| `POST` | `/api/games` | Corps `{quizId}` ou `{random: true}`. Crée la ligne `games` **et** la `GameRoom` en mémoire, renvoie `{code}`. `404 quiz_not_found`, `409 no_questions` si le pool est vide. |
| `GET` | `/api/games/{code}` | État public d'un salon : `{code, status, playerCount, joinable}`. Lit la mémoire, pas la base. `404 game_not_found` si le salon n'existe pas ou a été purgé. |

## `GET /api/health`

`{"status": "ok"}` — sonde d'uptime, sans authentification.

## Codes d'erreur

Le corps d'erreur suit FastAPI : `{"detail": "<code>"}`, avec un code stable côté client (`invalid_token`, `username_taken`, `invalid_credentials`, `quiz_not_found`, `no_questions`, `game_not_found`). Le client mappe ces codes sur des messages français (`lib/api.ts` lève une `ApiError` portant `status` et `code`).

## Documentation interactive

`/docs` et `/openapi.json` sont servis en développement et **désactivés en production** (`DOCS_ENABLED=0` dans `deploy/Dockerfile`).

## Pièges

- Le fallback SPA renvoie `index.html` en 200 sur un chemin `/api/` **inexistant** interrogé en GET. Une URL d'API mal orthographiée ne donne donc pas un 404 JSON mais du HTML.
- `POST /api/games` accepte `quizId` **ou** `random`, jamais les deux ; le choix du mode Survie, lui, se fait plus tard, dans le lobby, par message WebSocket.
