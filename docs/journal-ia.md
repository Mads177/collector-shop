# Journal d'usage de l'IA

Outil : Claude Code (Anthropic), modèles Claude Opus 5.5, puis 5.6 à partir du 23/12/2026.
Règle de l'école retenue : l'IA peut écrire un **premier jet** des textes ; je les réécris avec mes mots.

| Date | Tâche | Apport de l'IA | Ce que j'ai décidé ou modifié |
|---|---|---|---|
| 2026-12-23 | Phase 1 : processus de développement | Premier jet des six documents (indicateurs, tests, CI/CD, DevSecOps, compétences, formation), trois schémas Mermaid, vérification des sources. Agent `jury` : 24 défauts relevés, dont 2 bloquants (indicateur I5, évaluation de la formation) ; corrigés avant envoi | Accord pour démarrer la phase 1 ; commits et titres de PR en anglais. Relecture : à compléter |
| 2026-12-23 | Suivi du projet | Deck de suivi (bilan de la phase 0), création des 7 issues, tableau rendu public | Demande d'un suivi en slides à chaque phase et de schémas en Mermaid |
| 2026-12-17 | Lecture du sujet et cadrage | Synthèse des consignes, du contexte et de la grille ; liste des risques ; plan de la phase 0 | Choix : dépôt public `collector-shop`, dossier Word réalisé, premier jet IA autorisé, pas de calendrier imposé |
| 2026-12-17 | Vérification des versions | Recherche sur les sources officielles, rédaction de `docs/versions.md` | Validation des versions et des installations |
| 2026-12-17 | Installation et mesure mémoire | Installation par winget (.NET 10, k3d, k6, Node 26, Angular CLI 22), mesure d'un cluster k3d vide, diagnostic de l'échec `kubectl` (`host.docker.internal`) | Accord donné pour les installations ; masquage de l'IP et des noms de conteneurs demandé. Relecture : à compléter |
| 2026-12-17 | Revue jury phase 0 | Agent `jury` : 13 incohérences relevées, 11 corrigées, 2 en attente de décision (journal IA, résumé de la grille) ; un constat du tableau était faux (les dossiers existent) | Recommandations demandées avant de trancher ; accord pour créer les issues, rendre le tableau public et retirer le suivi de la grille. Relecture : à compléter |
| 2026-12-17 | Organisation et structure | Étiquettes, 9 jalons, tableau Projects, modèles d'issues et de PR, arborescence, `CLAUDE.md`, 5 sous-agents, suivi de grille, fiche de compréhension | PR #3 fusionnée. Relecture : à compléter |
| 2026-12-17 | Réglages et licence | Application des réglages GitHub (règle sur `main`, squash, Dependabot, secrets, signalement privé), ajout de la licence | Choix de la licence MIT ; retrait de la mention IA du README ; PR courtes sans mention IA |
| 2026-12-17 | Initialisation du dépôt | Rédaction de README, SECURITY, CONTRIBUTING, CHANGELOG, `.gitignore`, `.gitattributes` | Accord donné pour créer le dépôt public. Relecture : à compléter |
