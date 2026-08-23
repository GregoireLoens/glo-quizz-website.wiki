# Tests et vérifications

**Rien ne s'installe sur la machine hôte.** Pas de `npm`, pas de `pip`, pas de navigateur local : toute commande passe par `docker compose exec` ou par un conteneur jetable.

## Les deux verrous

```bash
docker compose exec server python -m pytest        # doit rester vert
docker compose exec client npx tsc --noEmit        # zéro erreur exigé
```

100 tests au 23/08/2026 : auth, catalogue, scoring/classement, Elo, profil, SEO, jokers et
flux WebSocket complet.

> **Ne jamais lancer pytest sans être sûr que `tests/conftest.py` force `DB_PATH`** vers une base jetable. Le fichier le fait dès l'import, avant toute importation de `app` — sinon les tests écrasent la base de développement.

### Peupler la base dans un test

L'API de création n'existe plus. Les tests écrivent en base comme le font les imports, via `conftest.create_quiz()` :

```python
quiz_id = create_quiz(session, title="Quiz sciences", questions=[...])
```

## Vérification multijoueur

Le typecheck et pytest ne prouvent pas qu'une partie se joue. **Un test à deux contextes navigateur est exigé** avant de conclure.

```bash
docker run --rm --network glo-quizz-website_default \
  -e BASE=http://<ip-du-conteneur-client>:5173 \
  -e NODE_PATH=/usr/src/app/node_modules \
  -v "$PWD/scripts:/work" --entrypoint node \
  zenika/alpine-chrome:with-puppeteer /work/e2e-random.js
```

Scripts versionnés dans `scripts/` :

- **`e2e-random.js`** — partie complète à 2 joueurs jusqu'au podium (Mix aléatoire).
- **`e2e-four-players.js`** — recette générale à 4 joueurs sur deux manches : jokers,
  reconnexion, ordre des réponses, Elo/profil, rejeu et mobile.
- **`e2e-survival.js`** — partie Survie complète, dont un joueur en viewport mobile.
- **`e2e-elo.js`** — partie classée, partie solo et classement général.
- **`e2e-themes.js`** — recherche, filtres et restriction de thèmes en Mix.
- **`e2e-autosubmit.js`** — envoi automatique d'une réponse sélectionnée au chronomètre.

Pour de simples captures, l'image `zenika/alpine-chrome` (sans puppeteer) suffit.

## Les pièges, tous rencontrés au moins une fois

1. **Répondre = deux clics.** La carte sélectionne, seul « Valider → » envoie. Un script qui ne clique que les cartes n'envoie rien : questions au timeout, scores à zéro.
2. **`document.body.innerText` subit `text-transform: uppercase`.** Toute comparaison de texte se fait en insensible à la casse.
3. **Sélecteurs par texte, jamais par classe CSS.** Les classes Tailwind changent au moindre ajustement de design.
4. **Couper animations et filtres** dans le navigateur headless (`*{animation:none!important;transition:none!important;filter:none!important}`) : les halos flous gèlent la page.
5. **Réseau compose, pas `--network host`.** Sur le PC de développement (Fedora), l'accès hôte → conteneur est cassé : passer par le réseau compose et l'IP du conteneur client.
   ```bash
   docker inspect glo-quizz-website-client-1 \
     --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
   ```
6. **Races WebSocket** : les états initiaux sont rediffusés ; attendre le message voulu plutôt qu'un délai fixe. Attention aux rectangles 0×0 sur un élément pas encore peint.

## Après une vérification navigateur

Consigne de glo, systématique :

```bash
docker rmi zenika/alpine-chrome:with-puppeteer zenika/alpine-chrome
```

…et **purger les comptes et parties de test de la base de développement**. Ne garder que ce qui sert.

## La liste avant de conclure

1. `pytest` vert.
2. `tsc --noEmit` sans erreur.
3. Partie complète à plusieurs joueurs si le temps réel est touché ; utiliser la recette à 4
   dès que les jokers, la reconnexion, le rejeu ou l'Elo changent.
4. Captures 320–390 px si le front est touché — zéro débordement horizontal.
5. Images de test supprimées, données de test purgées.
6. **Pages du wiki mises à jour** si un contrat a bougé (protocole, schéma, endpoints, règles, déploiement) — voir [[Home]].
