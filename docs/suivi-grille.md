# Suivi de la grille d'évaluation

Barème par critère : 5, 4, 2 ou 1 (pas de 3). Objectif A : moyenne ≥ 4,6, soit au plus 4 points perdus sur 50 (un 4 coûte 1 point, un 2 en coûte 3).

Statuts : ⬜ non commencé · 🟨 en cours · ✅ prouvé · ❌ bloqué.

| # | Critère | À obtenir pour 5/5 | Preuve attendue | Emplacement | Phase | Statut |
|---|---|---|---|---|---|---|
| 1 | Protocole d'expérimentation | Environnement précis, technologies et interactions, étapes reproductibles, difficultés, résultats justifiant l'adoption | 3 synthèses + rejeu sur cluster neuf | `docs/experimentations/`, `preuves/phase-3/` | 3 | ⬜ |
| 2 | Qualité du POC | Découpage, communication interservices, sécurité, hébergement et orchestration validés ; POC documenté | POC déployé dans k3d, README de lancement, ADR | `src/`, `deploy/`, `README.md`, `docs/adr/` | 2, 4 | ⬜ |
| 3 | Fonctionnalité métier | Complète, conforme au besoin, démontrée par des tests d'acceptation | Backlog + tests Playwright verts | issues US, `tests/acceptance/` | 2, 4 | ⬜ |
| 4 | CI/CD | Schéma détaillé du développement à la production ; pipeline réel conforme | Schéma + exécutions GitHub Actions + échec volontaire bloquant | `docs/schemas/`, `.github/workflows/` | 1, 4, 5 | ⬜ |
| 5 | Environnement d'exécution | POC dans Kubernetes ; disponibilité **et** montée en charge démontrées | HPA sous charge, suppression de pod pendant le trafic, Grafana | `preuves/phase-6/` | 3, 6 | ⬜ |
| 6 | Indicateurs | ≥ 4 indicateurs, **mesurés** deux fois, axes d'amélioration réduisant la dette | Fiches indicateurs + mesures avant/après | `docs/qualite/`, `preuves/` | 1, 5, 6 | ⬜ |
| 7 | Tests | Processus formalisé (types, outils, parties prenantes, sorties) ; ≥ 2 types exécutés avec succès | Politique de tests + rapports du pipeline | `docs/qualite/`, pipeline | 1, 4, 5 | ⬜ |
| 8 | Remédiation | Actions priorisées et justifiées sur les risques critiques du parc applicatif du SI ; ≥ 2 bonnes pratiques dans le POC | Rapport d'audit + plan de remédiation + mesures après correction | `docs/securite/`, `preuves/phase-6/` | 6 | ⬜ |
| 9 | Compétences | Compétences recensées, expertises à acquérir, action de formation détaillée | Matrice + fiche de formation complète | `docs/competences/` | 1 | ⬜ |
| 10 | Présentation | Schémas lisibles à l'oral, démo préparée, discours structuré, vocabulaire précis | Diaporama, déroulé de démo, vidéo de secours, 2 répétitions chronométrées | `livrables/` | 7, 8 | ⬜ |

## Socle déjà en place (phase 0)

| Élément | Sert les critères | Preuve |
|---|---|---|
| Outils installés et versions vérifiées | 1, 2 | `docs/versions.md`, `preuves/phase-0/01-installations.txt`, `02-versions-installees.txt` |
| Mesure mémoire de référence : nœud k3s vide 702 Mi ; VM Docker 578 → 2 979 Mo ; RAM libre Windows 4,04 → 2,9 Go | 1, 5 | `preuves/phase-0/03-memoire-reference.txt` |
| Difficulté `host.docker.internal` diagnostiquée et corrigée | 1 | `preuves/phase-0/03-memoire-reference.txt`, `04-preuves-complementaires.txt` |
| Dépôt protégé : PR obligatoire, squash, push forcé interdit, Dependabot, détection et blocage des secrets, signalement privé | 4, 8 | `preuves/phase-0/05-ruleset-main.json`, `06-reglages-depot.json` |

## Écarts connus

- Commit de fusion `efd3ec0` : PR #1 fusionnée à 11:25, ruleset « squash seul » créé à 11:29 (`05-ruleset-main.json`, champ `created_at`).
- PR #2 et #3 fusionnées sans issue : issues créées ensuite pour rétablir la traçabilité.
- Ce tableau résume les attendus de la grille avec nos mots ; le texte officiel n'est pas publié.
