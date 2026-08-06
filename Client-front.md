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
| `--color-gold` · `silver` · `bronze` | | podium |

Typo : **Fredoka** pour les titres (`font-display`), **Inter** pour l'UI (`font-sans`), auto-hébergées via `@fontsource` — ce qui a permis d'activer une CSP stricte. Huit marches de taille (`--text-xs` … `--text-4xl`), quatre rayons (`--radius-sm` … `--radius-xl`).

Règles de forme :

- **Pilules (`rounded-full`) réservées aux contrôles** ; les cartes utilisent les rayons 22–28 px.
- **Aucune ombre portée.** `shadow-*` est proscrit — la profondeur vient du contraste fond/carte et des halos flous (`GlowBackdrop`).

## Composants

`AnswerCard`, `Avatar`, `BottomNav`, `Button`, `Card`, `Chip`, `EloDelta`, `Field`, `GlowBackdrop`, `Icon`, `KeyHint`, `LeaderboardRow`, `NavBar`, `PlayerBubble`, `Podium`, `ProgressBar`, `QuizCard`, `SegmentedControl`, `SettingRow`, `SurvivalBadge`, `Timer`.

## Mobile

Sous 768 px, les liens de la barre haute cèdent la place à `BottomNav`, fixe en bas, **trois entrées** (Explorer, Multijoueur, Classement), « Multijoueur » occupant la place centrale surélevée. `index.css` réserve les 72 px correspondants en `padding-bottom` du body, pour que le bas des pages ne passe jamais sous la barre. Tout le site est vérifié de 320 à 390 px, sans débordement horizontal.

## Répondre : deux clics

Dans `PlayingView`, **cliquer une carte ne fait que sélectionner** ; seul « Valider → » envoie la réponse au serveur. C'est le piège n° 1 des tests E2E : un script qui ne clique que les cartes n'envoie rien, toutes les questions partent au timeout et les scores restent à zéro.
