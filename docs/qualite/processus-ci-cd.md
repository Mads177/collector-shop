# Processus d'intégration et de livraison continues (CI/CD)

> Statut : processus défini en phase 1. **Le pipeline n'existe pas encore** : version minimale en phase 4, complète en phase 5.

- **Intégration continue (CI)** : chaque changement est compilé et testé automatiquement avant la fusion.
- **Livraison continue (CD)** : chaque version validée est prête à partir en production. La mise en production garde une approbation humaine ; ce n'est donc pas du *déploiement* continu.

## Vue d'ensemble

![Vue d'ensemble du CI/CD](../schemas/ci-cd-vue-ensemble.png)

*Bleu-vert : POC. Orange pointillé : cible. Source : [ci-cd-vue-ensemble.mmd](../schemas/ci-cd-vue-ensemble.mmd).*

## Processus détaillé

![Processus CI/CD détaillé](../schemas/ci-cd-detail.png)

*Source : [ci-cd-detail.mmd](../schemas/ci-cd-detail.mmd).*

## Les étapes

| N° | Étape | Outil | Bloque si | Indicateur | Où |
|---|---|---|---|---|---|
| 1 | Format et compilation | `dotnet format`, `dotnet build`, `ng build`, ESLint | Erreur ou mauvais format | – | POC |
| 2 | Tests unitaires et couverture | xUnit, Coverlet, Vitest | Un échec | I1 | POC |
| 3 | Tests d'intégration, dont données personnelles exposées (RGPD) | Testcontainers (PostgreSQL, RabbitMQ) | Un échec | I1 | POC |
| 4 | Contrôle qualité | SonarQube Cloud | Couverture < 80 %, duplication > 3 % ou nouveau problème | I1, I2 | POC |
| 5 | Secrets, code, dépendances | Gitleaks, CodeQL, Trivy | Secret trouvé ; faille critique ou haute corrigeable | I4 | POC |
| 6 | Image, SBOM et scan | Docker, Trivy | Faille critique ou haute corrigeable | I4 | POC |
| 7 | Déploiement dans un k3d temporaire | k3d, manifestes Kubernetes | Un service ne démarre pas | – | POC |
| 8 | Acceptation et accessibilité | Playwright, axe-core | Un critère en échec | I5 | POC |
| 9 | Publication de l'image | GitHub Container Registry | Échec d'une étape précédente | – | POC, `main` seulement |
| 10-11 | Déploiement de l'image publiée, acceptation et accessibilité | k3d, Playwright, axe-core | Un critère en échec | I5 | POC, `main` seulement |
| 12 | Version `vX.Y.Z` | Étiquette Git, notes de version | Étape 11 non verte | – | POC, déclenchement manuel |
| 13-14 | Préproduction, tests de fumée et de charge | k6, ZAP | p95 ou erreurs hors seuil | I3 | Cible |
| 15 | Approbation manuelle | Environnement GitHub protégé | Refus | – | Cible |
| 16-18 | Production, sondes, surveillance | Kubernetes, Prometheus | Sondes ou taux d'erreur incorrects | I3 | Cible |

L'étape 5 tourne en parallèle des étapes 2 à 4 : on connaît tous les problèmes plus vite. Durée visée pour une pull request : 15 minutes au plus (à mesurer en phase 5). Si elle est dépassée : tests d'acceptation essentiels sur la pull request, suite complète sur `main`.

Si une étape échoue sur `main`, aucune version n'est créée. L'image déjà publiée reste identifiée par son commit mais n'est jamais livrée ; la correction passe par une nouvelle pull request.

## Règles

- **Une seule construction par version.** L'image testée est celle qui est livrée ; une version ajoute un nom à cette image, sans la reconstruire. La fusion en squash crée un nouveau commit, donc l'image de référence est celle construite sur `main`.
- **Image identifiée par le SHA du commit**, jamais par `latest` : on sait toujours quel code tourne.
- **Droits minimaux.** Lecture seule par défaut ; seul le travail de publication peut écrire dans le registre.
- **Actions fixées par SHA complet.** Une étiquette peut être déplacée vers du code malveillant, comme pour `trivy-action` en mars 2026.
- **Pas de secret dans une pull request venant d'une copie externe du dépôt.**
- **Échec volontaire vérifié.** En phase 5, nous prouverons que le pipeline bloque vraiment (test cassé, secret factice, dépendance vulnérable).

## Mise en production et retour arrière (cible)

1. Le lead developer approuve. Dans une vraie équipe, l'auteur du changement ne peut pas approuver seul.
2. Kubernetes remplace les pods progressivement (*rolling update*) : un ancien pod n'est retiré que lorsqu'un nouveau est prêt.
3. Si les sondes échouent, le déploiement s'arrête. Si le taux d'erreur monte, on redéploie l'image précédente.
4. **Base de données** : le code revient en arrière facilement, pas les données. Chaque migration reste donc compatible avec la version précédente : on ajoute d'abord, on supprime dans une version ultérieure.

## Choix et alternatives

| Choix | Alternative écartée | Raison |
|---|---|---|
| GitHub Actions | GitLab CI, Jenkins | Intégré au dépôt, gratuit en public, rien à héberger |
| Cluster k3d temporaire | Cluster permanent de recette | Propre à chaque exécution, gratuit ; limite : pas de données réalistes |
| Déploiement poussé par le pipeline | GitOps (Argo CD, Flux) | Une brique de moins à exploiter ; à réexaminer avec plusieurs environnements |
| Trivy pour le scan et le SBOM | Un outil par usage (Grype, Syft) | Un seul outil à maîtriser |

## Limites

- Aucun environnement de production réel : les étapes 13 à 18 sont décrites, pas démontrées.
- Le pipeline dépend de GitHub. En cas de panne, on ne livre plus par cette voie.
