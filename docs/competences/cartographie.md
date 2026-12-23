# Cartographie des compétences

> Statut : première version, phase 1. L'équipe du sujet est fictive : **tous les niveaux sont des hypothèses**, à remplacer par une auto-évaluation suivie d'un entretien.

## Équipe de départ

| Personne | Rôle | Profil supposé |
|---|---|---|
| Lead dev | Lead developer | .NET, conteneurs et pipelines ; découvre Kubernetes, OAuth2 et les brokers |
| Dév. A | Développeur confirmé, 5 ans | Dominante back-end |
| Dév. B | Développeur confirmé, 5 ans | Dominante front-end |

Les deux dirigeants ont été chefs de projet informatique : ils peuvent porter le rôle de maîtrise d'ouvrage. Personne n'a de profil d'exploitation, de sécurité ou de test à plein temps.

## Échelle

| Niveau | Signification | Comment le vérifier |
|---|---|---|
| 0 | Ne connaît pas | – |
| 1 | Notions | Explique le principe |
| 2 | Pratique avec aide | Réalise une tâche simple accompagné |
| 3 | Autonome | Réalise et dépanne seul |
| 4 | Référent | Conçoit, forme et arbitre |

Criticité : 3 = bloque la mise en production ou la sécurité ; 2 = importante ; 1 = utile.

## Matrice compétences × personnes

`1 → **3**` signifie : niveau actuel 1, niveau visé 3 à six mois.

| Domaine | Compétence | Criticité | Lead dev | Dév. A | Dév. B | Autonomes aujourd'hui | Autonomes visés |
|---|---|---|---|---|---|---|---|
| Développement | C# / .NET 10 | 3 | 4 | 4 | 2 | 2 | 2 |
| Développement | Angular / TypeScript | 3 | 3 | 2 | 4 | 2 | 2 |
| Développement | Accessibilité et internationalisation | 2 | 1 → **2** | 1 | 2 → **3** | 0 | 1 |
| Données | PostgreSQL, modélisation, migrations | 2 | 3 | 3 | 2 | 2 | 2 |
| Architecture | Services et communication par événements | 3 | 3 → **4** | 2 → **3** | 1 → **2** | 1 | 2 |
| Architecture | RabbitMQ (persistance, messages en erreur) | 2 | 1 → **3** | 1 → **3** | 0 → **1** | 0 | 2 |
| Sécurité | OAuth2 / OIDC avec Keycloak | 3 | 1 → **3** | 1 → **3** | 1 → **2** | 0 | 2 |
| Sécurité | Sécurité applicative (OWASP, menaces) | 3 | 2 → **3** | 2 → **3** | 1 → **2** | 0 | 2 |
| Exploitation | Docker | 2 | 3 | 3 | 2 | 2 | 2 |
| Exploitation | Kubernetes | 3 | 1 → **3** | 1 → **3** | 0 → **2** | 0 | 2 |
| Exploitation | CI/CD avec GitHub Actions | 3 | 3 | 2 → **3** | 2 | 1 | 2 |
| Exploitation | Observabilité (Prometheus, Grafana) | 2 | 1 → **3** | 1 → **2** | 0 → **1** | 0 | 1 |
| Qualité | Tests automatisés | 3 | 3 | 3 | 2 → **3** | 2 | 3 |
| Qualité | Tests de charge (k6) | 2 | 1 → **2** | 1 → **2** | 0 → **1** | 0 | 0 |
| Métier | RGPD et exigences du paiement en ligne | 3 | 1 → **2** | 1 → **2** | 1 → **2** | 0 | 0 |

**Règle visée** : au moins deux personnes autonomes (niveau 3 ou plus) sur chaque compétence de criticité 3, pour ne pas dépendre d'une seule. Une exception assumée : RGPD et paiement s'appuient sur des experts externes, car viser l'autonomie juridique en interne ne serait pas réaliste.

## Expertises à acquérir, par priorité

Score = écart total de l'équipe × criticité. Il aide à classer, il ne décide pas seul.

| Rang | Compétence à acquérir | Écart total | Criticité | Score | Réponse |
|---|---|---|---|---|---|
| 1 | Kubernetes | 6 | 3 | **18** | **Action de formation prioritaire**, recrutement DevOps |
| 2 | OAuth2 / OIDC avec Keycloak | 5 | 3 | **15** | Expérimentation, puis formation courte |
| 3 | RabbitMQ (persistance, messages en erreur) | 5 | 2 | **10** | Expérimentation en bac à sable, partage interne |
| 4 | Services et communication par événements | 3 | 3 | **9** | Ateliers internes sur les ADR, revue de conception |
| 5 | Sécurité applicative (OWASP, menaces) | 3 | 3 | **9** | Formation OWASP, analyse de menaces en équipe |
| 6 | RGPD et exigences du paiement en ligne | 3 | 3 | **9** | Conseil externe, prestataire de paiement certifié |
| 7 | Observabilité (Prometheus, Grafana) | 4 | 2 | **8** | Initiation en séance 4 de la formation Kubernetes, recrutement DevOps |
| 8 | Tests de charge (k6) | 3 | 2 | **6** | Atelier interne, puis recrutement QA (l'équipe actuelle vise le niveau 2) |
| 9 | Accessibilité et internationalisation | 2 | 2 | **4** | Accompagnement par un prestataire accessibilité |
| 10 | CI/CD avec GitHub Actions | 1 | 3 | **3** | Travail en binôme |
| 11 | Tests automatisés | 1 | 3 | **3** | Travail en binôme, recrutement QA |

**Lecture** : Kubernetes arrive en tête. C'est la plateforme d'exécution de l'application et personne n'y est autonome. C'est donc le sujet de l'[action de formation](action-de-formation-kubernetes.md).

## Recrutements proposés

Des profils ciblés, sans demander à une personne de tout savoir faire.

| Priorité | Profil | Missions | Compétences exigées | Compétences **non** exigées | Moment |
|---|---|---|---|---|---|
| 1 | Ingénieur DevOps confirmé (3 à 5 ans) | Plateforme Kubernetes, pipeline, observabilité, sauvegardes | Kubernetes, CI/CD, Prometheus, scripts | Développement .NET ou Angular | Avant la première mise en production |
| 2 | Ingénieur QA automatisation (2 à 4 ans) | Tests d'acceptation, non-régression, campagnes de charge | Playwright ou équivalent, conception de tests | Administration Kubernetes | Quand plusieurs fonctions sont développées en parallèle |

**Prestations ponctuelles**, car le besoin n'occupe pas un poste : audit de sécurité avant ouverture, audit d'accessibilité, conseil RGPD.

## Suivi

- Auto-évaluation et entretien tous les six mois, matrice mise à jour.
- Partage interne d'une heure toutes les deux semaines, animé à tour de rôle.
- Chaque compétence critique apprise par une personne est transmise à une seconde en binôme.
