# Comprendre la phase 0 — cadrage

## Ce qui a été mis en place, et pourquoi

| Élément | Rôle | Pourquoi ce choix |
|---|---|---|
| `docs/versions.md` | Liste des versions retenues, avec source et date | Prouver qu'on a choisi des versions **supportées** le jour de la soutenance (ex. .NET 9 n'est plus supporté depuis le 10/11/2026 → .NET 10 LTS) |
| `preuves/` | Sorties brutes datées des commandes | Règle « rien d'inventé » : chaque chiffre de l'oral renvoie à une preuve |
| `.gitignore` | Fichiers exclus de Git | Ne jamais publier les documents du CESI ni des secrets (`.env`, clés, kubeconfig) |
| `.gitattributes` | Fins de ligne normalisées (LF) | Éviter les faux changements entre Windows (CRLF) et les conteneurs Linux (LF) |
| `SECURITY.md` | Comment signaler une faille | Une faille ne se décrit pas dans une issue publique : on passe par un avis privé |
| `CONTRIBUTING.md` | Règles de travail : issue → branche → PR → squash | Rendre le processus traçable : exigence → issue → code → tests → déploiement |
| `LICENSE` (MIT) | Droits de réutilisation | Dépôt public : sans licence, personne n'a le droit de réutiliser le code |
| Ruleset `protection-main` | PR obligatoire, push forcé et suppression interdits, squash seul | `main` reste toujours déployable ; une PR = un commit. Exception : la PR #1 a été fusionnée (11:25) **avant** la création du ruleset (11:29), d'où un commit de fusion `efd3ec0` — preuve : `preuves/phase-0/05-ruleset-main.json` |
| Dependabot | Alerte et propose une mise à jour quand une dépendance a une faille connue (CVE) | Sécurité de la chaîne d'approvisionnement, dès le début |
| Détection + blocage des secrets | Refuse un `git push` contenant un jeton ou un mot de passe reconnu | Une fuite de secret est souvent irréversible (historique public) |
| Modèles d'issues et de PR | Structure identique pour chaque demande | Critères d'acceptation et « définition de terminé » toujours présents |
| Étiquettes, 9 jalons, tableau Projects | Suivi visuel : À faire → En cours → En relecture → Terminé | Traçabilité exigence → issue → code → tests (tableau actuellement privé : à rendre public pour le jury) |
| `CLAUDE.md` | Règles lues automatiquement par l'IA à chaque session | Garder les mêmes règles d'une session à l'autre |
| `.claude/agents/` | 5 sous-agents spécialisés (développeur, devops, testeur, auditeur, jury) | Séparer les rôles ; l'auditeur et le jury n'ont pas le droit de modifier les fichiers |

## Termes à savoir expliquer

- **LTS** (*Long Term Support*) : version maintenue longtemps (3 ans pour .NET 10, jusqu'en novembre 2028).
- **k3d** : outil qui lance un cluster Kubernetes léger (**k3s**) dans des conteneurs Docker. Kubernetes = orchestrateur : il démarre, surveille, redémarre et réplique les conteneurs.
- **API Kubernetes / kubeconfig** : `kubectl` parle au cluster via une API HTTPS ; l'adresse de cette API est dans le fichier kubeconfig.
- **SHA d'un commit** : empreinte unique et non modifiable d'un commit. Une étiquette (`v1`) peut être déplacée, un SHA non.
- **Squash** : fusionner tous les commits d'une PR en un seul commit sur `main`.
- **Ruleset** : règles GitHub appliquées à une branche (ici `main`).

## La difficulté réelle de la phase 0

`kubectl` n'arrivait pas à joindre le premier cluster k3d (délai dépassé).
- **Cause** : Docker Desktop écrit dans le fichier `hosts` de Windows que `host.docker.internal` = l'IP Wi-Fi du PC. k3d met ce nom dans le kubeconfig ; la connexion via l'interface Wi-Fi échoue.
- **Correctif** : `k3d cluster create … --api-port 127.0.0.1:6550` → l'API est jointe par la boucle locale.
- **Preuves** : `preuves/phase-0/03-memoire-reference.txt` (échec puis succès) et `04-preuves-complementaires.txt` (ligne du fichier `hosts`, résolution DNS et IP Wi-Fi identiques).

## Point à préparer : « environnement managé » (critère 5)

La grille exige un POC exécuté dans un « environnement managé ». Les consignes acceptent « un orchestrateur ou un fournisseur cloud » et citent Minikube en exemple : k3d est du même type. Argument : ce n'est pas une exécution « en local sur l'hôte », car Kubernetes gère le cycle de vie des conteneurs (redémarrage, réplication, autoscaling, réseau). Une fiche de décision (ADR) comparera k3d à un cluster cloud gratuit en phase 2.

## Questions que le jury peut poser

1. Pourquoi .NET 10 et pas .NET 11, plus récent ? → Attention : depuis 2025 les versions STS sont supportées 24 mois, donc .NET 11 et .NET 10 finissent tous deux vers novembre 2028 ; l'argument de durée ne tient pas. Les vrais arguments : .NET 10 a un an de correctifs (10.0.16), les bibliothèques utilisées (Npgsql, client RabbitMQ, authentification JWT) sont éprouvées dessus, et la LTS est le standard des entreprises.
2. Pourquoi épingler les actions GitHub par SHA ? → En mars 2026, les étiquettes de `trivy-action` ont été déplacées vers du code malveillant qui volait les secrets des pipelines ; un SHA ne peut pas être déplacé.
3. Comment empêchez-vous un secret d'arriver dans Git ? → `.gitignore`, blocage des secrets à l'envoi par GitHub, puis scan de secrets dans le pipeline (phase 5).
4. Pourquoi k3d plutôt que Minikube ou un cloud ? → Léger : le nœud k3s d'un cluster vide utilise 702 Mi (`kubectl top node`) ; côté Windows, la VM Docker passe de 578 Mo à 2 979 Mo et la RAM libre de 4,04 à 2,9 Go (cache compris) — il faut savoir distinguer ces chiffres. Gratuit, multi-nœuds possible, Traefik et metrics-server inclus. Limite : tout tourne sur un seul PC.
5. Pourquoi un dépôt public ? → Serveurs d'exécution GitHub plus puissants (4 vCPU / 16 Go), minutes illimitées, outils de sécurité et SonarQube Cloud gratuits.
