# CLAUDE.md — règles du projet Collector.shop

Projet individuel d'évaluation CESI MAALSI « Superviser et assurer le développement des applications logicielles ».
POC de Collector.shop. Soutenance : 22/03/2027, 20 min + 15 min, devant des spécialistes du développement.

Le prompt complet est dans `PROMPT_COLLECTOR.md` (local, non publié). Les documents du CESI (consignes, contexte, grille) font autorité sur le prompt et ne sont **jamais** publiés, même résumés. Le suivi de l'évaluation reste local : `.claude/suivi-grille-local.md`.

## Règles non négociables

1. **Rien d'inventé.** Toute mesure, capture, difficulté ou résultat vient d'une exécution réelle, avec sa preuve datée dans `preuves/` (commande, date, sortie brute). Sinon : « à mesurer ».
2. **Validation à chaque étape.** Fin de phase : bilan d'une page (fait + preuves, incertain, note du `jury`, 3 questions de compréhension, décisions attendues), puis attendre un accord explicite.
3. **Tout doit être explicable** par l'utilisatrice : pour chaque choix, pourquoi, alternatives, limites. Sinon on simplifie.
4. **Simplicité d'abord.** Chaque brique répond à une exigence du sujet.
5. **Réel et cible séparés** dans tous les schémas et documents (fait dans le POC / prévu en production).
6. **Français, phrases courtes**, terme technique défini à sa première apparition. Documents pour le jury : vocabulaire technique précis.
7. **Versions vérifiées** sur la documentation officielle avant adoption (version, support, licence, gratuité). Voir `docs/versions.md`.
8. **Actions sensibles** : demander avant de publier, supprimer, modifier Windows, créer le dépôt, changer ses réglages ou sa visibilité, fusionner, publier une version. Aucun secret dans Git ; masquer jetons et données personnelles dans `preuves/`.

## Rôle de l'IA

- L'IA réalise le maximum (code, infrastructure, tests, mesures, schémas, diaporama) ; l'utilisatrice relit, teste, modifie et décide.
- Textes du dossier et de l'oral : l'IA écrit un **premier jet**, l'utilisatrice réécrit.
- Après chaque lot : une fiche simple dans `docs/comprendre/` (rôle des fichiers, pourquoi, questions possibles du jury).
- Tenir `.claude/journal-ia-local.md` à jour (date, tâche, apport de l'IA, décision humaine). Fichier personnel, jamais publié.
- Architecture, périmètre et arbitrages ne se délèguent pas aux sous-agents.
- **Bilans et remarques de chaque phase** (jury compris) : ajoutés au deck de suivi unique (slides Claude), à chaque fin de phase.
- **Tous les schémas en Mermaid**, sources dans `docs/schemas/`.

## Git et GitHub

- `main` toujours déployable, protégée : pull request obligatoire, fusion en squash, push forcé interdit. **C'est l'utilisatrice qui fusionne.**
- Une issue par user story, tâche, expérimentation, bug ou remédiation ; une branche courte par issue (`feat/12-depot-article`) ; une PR par lot cohérent, qui peut fermer plusieurs issues (`Closes #12`, `Closes #13`).
- Commits Conventional Commits (`feat`, `fix`, `test`, `docs`, `ci`, `chore`), petits et cohérents. **Messages de commit et titres de PR en anglais** ; descriptions de PR, issues et documents en français.
- **Avant de créer une PR** : montrer à l'utilisatrice le contenu, le découpage et la description, puis attendre son accord.
- **Descriptions de PR courtes, sans mention « généré par Claude »**, sans rubrique vide ou évidente (« Tests effectués » et « Impact sécurité » seulement s'il y a quelque chose à dire).
- Deux issues « En cours » au maximum sur le tableau Projects.
- Faille exploitable : avis de sécurité privé, jamais d'issue publique détaillée.
- Actions GitHub fixées par **SHA complet** (incident trivy-action, mars 2026). Droits minimaux du pipeline.
- Historique authentique : pas de dates modifiées, de faux contributeurs ni de fausses relectures.

## Environnement

- Windows 11, 16 Go de RAM ; Docker Desktop (VM limitée à ~7,7 Go).
- Créer les clusters k3d avec `--api-port 127.0.0.1:<port>` : `host.docker.internal` pointe vers l'IP Wi-Fi et l'API devient injoignable (voir `preuves/phase-0/03-memoire-reference.txt`).
- Mesurer la mémoire à chaque nouvelle brique ; au-delà d'environ 10 Go au total, proposer un allègement avant de continuer.

## Arborescence

`src/` (frontend, catalog-api, moderation-worker, notification-api) · `tests/` (acceptance, load) · `deploy/` · `experimentations/` · `docs/` (adr, comprendre, experimentations, schemas, qualite, securite, competences, versions.md) · `preuves/` · `livrables/` (dossier, diaporama).
