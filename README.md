# Collector.shop — POC

Prototype (POC) de Collector.shop, place de marché d'objets de collection entre particuliers.
Projet individuel réalisé dans le cadre de l'évaluation CESI MAALSI « Superviser et assurer le développement des applications logicielles ».

> **Statut : phase 0 (cadrage).** Aucun code applicatif pour l'instant.

## Parcours démontré

Un vendeur dépose un article → contrôle automatique asynchrone (champs, photo, absence d'email/téléphone, prix cohérent) → publication, refus motivé ou « à vérifier » → affichage dans le catalogue public → notification des acheteurs intéressés.

## Pile technique (cible du POC)

Angular 22 · .NET 10 (`catalog-api`, `moderation-worker`, `notification-api`) · RabbitMQ · PostgreSQL · Keycloak (OIDC) · Kubernetes k3d · Traefik + cert-manager · Prometheus/Grafana · GitHub Actions + GHCR · k6.
Versions et sources : [docs/versions.md](docs/versions.md).

## Arborescence

| Dossier | Contenu |
|---|---|
| `src/` | code du front-end et des services |
| `tests/` | tests d'acceptation et de charge |
| `deploy/` | manifestes Kubernetes |
| `experimentations/` | programmes des expérimentations en bac à sable |
| `docs/` | décisions (ADR), schémas, synthèses, fiches de compréhension |
| `preuves/` | sorties brutes datées des commandes (mesures, tests) |

## Lancer le POC

*À compléter en phase 4 : prérequis, démarrage en une commande, comptes de démonstration, tests, dépannage, arrêt.*

## Usage de l'IA

Ce projet est réalisé avec l'assistance de Claude Code (Anthropic). Chaque apport de l'IA et chaque décision humaine sont tracés dans [docs/journal-ia.md](docs/journal-ia.md).
