# Client (front)

React 19 + Vite + TypeScript strict + Tailwind v4 + Zustand. `client/src/`.

## Routes — `App.tsx`

| Route | Page | Auth |
| --- | --- | --- |
| `/` | `HomePage` — catalogue, recherche, filtres, Mix aléatoire | non |
| `/register` → `/register/code` | inscription puis **affichage unique du code** | non |
| `/login` | connexion pseudo + code | non |
| `/leaderboard` | classement Elo, onglets semaine / mois / toujours | non |
| `/join` | rejoindre par code | oui |
| `/game/:code` | **toute la partie** | oui |

Tout chemin inconnu redirige sur `/`.

> **`/game/:code` est une route unique** qui rend `LobbyView`, `PlayingView` ou `ResultsView` selon la `phase` poussée par le serveur. Ne pas introduire de navigation entre ces états : la phase vient du serveur, elle n'est pas une affaire d'URL — et une reconnexion doit retomber sur le bon écran sans redirection.

Il n'existe **ni page « Mes quiz » ni éditeur** : retirés le 06/08/2026, côté site comme côté API.

## Stores Zustand

| Store | Rôle |
| --- | --- |
| `authStore` | session persistée en localStorage sous la clé **`midi-quizz-auth`** (format zustand persist) |
| `gameStore` | miroir client de l'état de partie |
| `leadersStore` | top 3 général, pour les médailles affichées sur les avatars de tout le site |

### `gameStore.apply(msg)` — la seule porte d'entrée

Le store se met à jour **exclusivement** par `apply()`, un `switch` sur le type de message, façon reducer. `lib/ws.ts` ne fait qu'y déverser ce qui arrive. Écrire l'état depuis un composant, c'est se garantir une divergence avec le serveur au premier cas limite.

Détail utile : `questionStartedAt` est reconstitué à la reconnexion à partir de l'`elapsed` envoyé par le serveur (`Date.now() - elapsed * 1000`), ce qui resynchronise le timer d'affichage sans lui donner la moindre autorité.

## Client WebSocket — `lib/ws.ts`

Singleton `gameSocket`. Reconnexion automatique en backoff 500 ms → 5 s, sauf sur les codes fatals (4001, 4003, 4004, 4005) et sur 4000, ignoré volontairement (socket remplacée par un autre onglet). Le token est envoyé en **premier message**, jamais dans l'URL. Voir [[Protocole-WebSocket]].

## Client REST — `lib/api.ts`

`api.get` et `api.post` uniquement — l'API n'expose plus ni PUT ni DELETE. Le token est injecté depuis `authStore` ; un `401` sur autre chose que le login déclenche un `logout()` automatique. Les erreurs lèvent une `ApiError` portant `status` et `code`.

## Design system

`front/Quizz Material 3.dc.html` est la **maquette de référence** : on ne la modifie pas. Les tokens réels sont déclarés dans `client/src/index.css` (`@theme` Tailwind v4) — **les réutiliser, jamais de couleur en dur**.

| Token | Valeur | Usage |
| --- | --- | --- |
| `--color-ink` | `#14120d` | fond de page |
| `--color-ink-2` | `#1c1913` | puits : champs, segmented, tuiles de code |
| `--color-card` | `#262218` | cartes |
| `--color-card-2` | `#302b1f` | survol de carte |
| `--color-line` / `--color-line-strong` | crème à 8 % / 16 % | filet de carte / bordure de contrôle |
| `--color-cream` | `#f7f5ee` | texte principal |
| `--color-cream-soft` | `#d6d1c1` | texte secondaire |
| `--color-muted` · `-soft` · `-deep` | `#a29c8b` · `#948e7f` · `#7e7868` | trois gris mesurés — `muted-deep` (3,6:1) est réservé aux placeholders et au chrome, **jamais à une information** |
| `--color-citron` · `--color-violet` · `--color-coral` | `#c9f45e` · `#aa9cff` · `#ff5f41` | les trois accents |
| `--color-gold` · `silver` · `bronze` | | podium et anneaux de rang |
| `--color-av-*` | citron, jade, lagon, violet, rose, abricot | palette d'avatar, choisie par le joueur — **ni or, ni argent, ni bronze** |

Typo : **Fredoka** pour les titres (`font-display`), **Inter** pour l'UI (`font-sans`), auto-hébergées via `@fontsource` — ce qui a permis d'activer une CSP stricte. Huit marches de taille (`--text-xs` … `--text-4xl`), quatre rayons (`--radius-sm` … `--radius-xl`).

Règles de forme :

- **Pilules (`rounded-full`) réservées aux contrôles** ; les cartes utilisent les rayons 22–28 px.
- **Aucune ombre portée.** `shadow-*` est proscrit — la profondeur vient du contraste fond/carte et des halos flous (`GlowBackdrop`).

## Composants

`AnswerCard`, `Avatar`, `AvatarPicker`, `BottomNav`, `Button`, `Card`, `Chip`, `EloDelta`, `Field`, `GlowBackdrop`, `Icon`, `KeyHint`, `LeaderboardRow`, `NavBar`, `PlayerBubble`, `Podium`, `ProgressBar`, `QuizCard`, `SegmentedControl`, `SettingRow`, `SurvivalBadge`, `Timer`.

## Avatar — la marque du joueur

Depuis le 06/08/2026, `Avatar` est la **source unique** de la marque d'un joueur : nav, salon, partie, ligne de classement, podium et carte quiz montaient jusque-là chacun leur propre pastille d'initiales, avec sa propre couleur tirée d'un hachage du pseudo.

Trois axes, dont deux seulement se choisissent :

- **`color`** — six teintes de luminosité voisine (`citron, jade, lagon, violet, rose, abricot`), pour qu'aucune ne crie plus fort qu'une autre dans une liste de vingt.
- **`symbol`** — une icône du jeu maison (`trophee, vie, serie, minuteur, jouer, clavier`) à la place des initiales, ou `null`.
- **`rank`** — **se gagne** : 1, 2 ou 3 posent l'anneau d'or, d'argent ou de bronze sur le disque, et la **couronne de laurier** de la même couleur autour. Ces trois couleurs sont volontairement absentes de la palette d'avatar : un anneau doré ne peut vouloir dire qu'une chose.

**Les lauriers se dessinent à toutes les tailles** — arbitrage de glo, contre la règle du design system, qui les coupait sous 44 px. Voir [[Decisions]]. La pastille pleine (`solid`) reste réservée au joueur connecté dans sa propre barre de navigation.

La couronne déborde de **25 % du diamètre de chaque côté** : c'est la place que doivent réserver les conteneurs, et elle a été prise partout où l'avatar en porte une —

| Surface | Taille | Place faite |
| --- | --- | --- |
| `NavBar` | 28 px (32 avant) | pilule montée à `h-12`, `pl-3` — la couronne ne devait pas croiser la bordure |
| `QuizCard` | 28 px | pied de carte en `gap-4 pt-5` : la couronne passait sur le filet |
| `LeaderboardRow` | 38 px | ligne en `gap-6 px-3 py-4` |
| `PlayingView` | 44 px | bandeau en `gap-6` — 22 px entre deux avatars, sinon les couronnes se chevauchent |
| `PlayerBubble` (salon) | 76 px | rien à faire : la bulle mesure déjà `size + 40` |
| `Podium` | 84 · 68 · 62 px | rien à faire |

`wreath={false}` existe toujours pour couper la couronne, mais plus aucun appel ne s'en sert.

### L'Elo de tout le monde en fin de partie (20/08/2026)

`Podium` accepte un slot facultatif `elo: { rating, delta } | null` par joueur, rendu sous les points :
le rating d'après-partie en `text-muted-soft`, puis une pastille `EloDelta`. Une marche qui porte l'Elo
**s'allonge** (206 / 156 / 120 px au lieu de 172 / 130 / 100) pour que le chiffre de rang garde sa place
— la colonne ne fait que 110 px sur mobile, l'information s'empile, elle ne s'aligne pas.

`EloDelta` gagne deux axes : la taille `sm` (`h-6`, 13 px) et `unit={false}`, qui coupe le suffixe
« Elo » de la pastille. Sur le podium la ligne juste au-dessus dit déjà « 1 024 Elo » ; répéter l'unité
dans la pastille en ferait un doublon dans 110 px de large. Partout ailleurs (`md`, `lg`) l'unité reste.

Le reste du classement passe par `LeaderboardRow` sans changement de contrat : l'Elo s'ajoute à la
`meta` fournie par l'appelant, la pastille de delta était déjà là.

D'où vient le `rank` : du classement de la liste affichée (podium, fin de partie) ou, hors classement, du top 3 général de `leadersStore` — c'est ce qui met une couronne sur le meilleur joueur jusque dans un salon.

> **Les tokens `--color-av-*` vivent dans un bloc `@theme static` à part.** Ils ne sont jamais employés par une classe utilitaire — la couleur d'un joueur se lit à l'exécution, en `var()` dans un style inline — et Tailwind v4 n'émet que les variables de `@theme` qu'il voit utilisées. Sans `static`, elles disparaissent de la feuille compilée et **tous les avatars sortent transparents** (constaté à l'implémentation).

### Où le joueur choisit

`AvatarPicker` (couleur + symbole + aperçu) est monté à deux endroits, et deux seulement :

1. **Étape 2 de l'inscription** (`/register`), après le pseudo et **avant** l'affichage du code unique. Le compte est créé dès l'étape 1 — un « pseudo déjà pris » ne doit jamais tomber après un choix de couleur — et l'étape se saute (« Plus tard »).
2. **Panneau « Mon avatar »** du menu de profil de la `NavBar`, à tout moment.

Les deux enregistrent par `POST /api/auth/avatar` et rafraîchissent `authStore.setUser`. `App.tsx` resynchronise aussi le profil persisté depuis `/api/auth/me` au chargement : une session localStorage d'avant l'avatar récupère ainsi sa couleur.

## Mobile

Sous 768 px, les liens de la barre haute cèdent la place à `BottomNav`, fixe en bas, **trois entrées** (Explorer, Multijoueur, Classement), « Multijoueur » occupant la place centrale surélevée. `index.css` réserve les 72 px correspondants en `padding-bottom` du body, pour que le bas des pages ne passe jamais sous la barre. Tout le site est vérifié de 320 à 390 px, sans débordement horizontal.

## Répondre : deux clics

Dans `PlayingView`, **cliquer une carte ne fait que sélectionner** ; seul « Valider → » envoie la réponse au serveur. C'est le piège n° 1 des tests E2E : un script qui ne clique que les cartes n'envoie rien, toutes les questions partent au timeout et les scores restent à zéro.
