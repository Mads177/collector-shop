# Politique de tests

> Statut : politique définie en phase 1. **Aucun test n'est encore écrit.** « POC » signifie prévu dans le prototype, pas déjà réalisé.

## Principes

1. **Tester au niveau le plus bas possible.** Beaucoup de tests unitaires rapides, moins de tests d'intégration, peu de tests de bout en bout.
2. **Vraies dépendances en intégration.** PostgreSQL et RabbitMQ tournent dans des conteneurs ; pas de base simulée en mémoire.
3. **Un défaut corrigé = un test ajouté**, écrit avant le correctif et d'abord en échec.
4. **Un test instable est un défaut.** Pas de relance automatique qui masque le problème : une issue est ouverte et le test est corrigé.
5. **Données fictives uniquement.** Aucune donnée personnelle réelle dans les tests.

## Rôles

| Rôle | Dans l'entreprise | Dans ce projet individuel |
|---|---|---|
| Direction (maîtrise d'ouvrage) | Valide les critères d'acceptation | Rôle simulé |
| Lead developer | Définit la politique, tranche les exceptions | Moi |
| Développeurs | Écrivent et maintiennent les tests | Moi, avec l'IA |
| Ingénieur QA (à recruter) | Conçoit les tests d'acceptation et les campagnes de charge | Moi, avec l'IA |
| Ingénieur DevOps (à recruter) | Maintient l'environnement de test et le pipeline | Moi, avec l'IA |
| Responsable communication | Relit la clarté des écrans et l'accessibilité | Rôle simulé |
| Prestataire de paiement (cible) | Fournit l'environnement de test et son attestation | Absent du POC |
| Référent RGPD : responsable administratif et RH, avec un conseil externe | Valide les tests de conformité | Rôle simulé |

## Types de tests

| Type | Objectif | Outil | Moment | Responsable | Parties prenantes | Sortie attendue | Statut |
|---|---|---|---|---|---|---|---|
| **Unitaires** | Vérifier une règle métier isolée (détection d'un email, prix cohérent) | xUnit et Coverlet (.NET), Vitest (Angular) | Poste, puis chaque pull request | Développeur | Lead developer | Rapport de résultats, couverture ≥ 80 % (I1) | POC |
| **Intégration** | Vérifier un service avec sa base et le broker : message en double, message en erreur, droits d'accès | xUnit, Testcontainers | Chaque pull request | Développeur | Lead developer, DevOps | Rapport de résultats, 0 échec | POC |
| **Fonctionnels (acceptation)** | Prouver les critères « Étant donné / Quand / Alors » du parcours de publication | Playwright | Chaque pull request, sur un cluster k3d temporaire | Développeur | Direction, lead developer | Rapport HTML, traces en cas d'échec, 100 % des critères livrés (I5) | POC |
| **Non-régression** | Vérifier que l'existant marche toujours | Ensemble des suites ci-dessus | Chaque pull request et chaque fusion sur `main` | Lead developer | Toute l'équipe | Pipeline vert obligatoire pour fusionner | POC |
| **Performance** | Mesurer p95 et erreurs, observer la montée en charge | k6, Prometheus, Grafana | Campagne en phase 6 ; cible : avant chaque mise en production | Lead developer ; QA en cible | DevOps, direction | Rapport k6, p95 < 500 ms, erreurs < 1 % (I3) | POC |
| **Sécurité** | Trouver secrets, failles du code, dépendances et images vulnérables, erreurs d'accès | Gitleaks, CodeQL, Trivy ; ZAP sur l'application locale | Chaque pull request ; ZAP en phase 6 | Lead developer | Développeurs, DevOps | Rapports d'analyse, 0 faille critique ou haute corrigeable (I4) | POC |
| **Conformité : accessibilité** | Respecter WCAG 2.2 niveau AA sur les écrans du parcours | axe-core avec Playwright, puis contrôle manuel au clavier | Chaque pull request ; manuel à chaque version | Développeur front | Communication, direction | 0 violation automatique critique ou sérieuse, grille manuelle remplie | POC |
| **Conformité : RGPD** | Vérifier que l'API publique et les journaux n'exposent ni email ni téléphone | Tests d'intégration dédiés | Chaque pull request | Développeur | Référent RGPD | 0 donnée personnelle exposée | POC |
| **Conformité : droits RGPD** | Vérifier export et effacement d'un compte, durées de conservation | Tests d'intégration et procédure | Avant ouverture au public | Lead developer | Référent RGPD | Procédure testée, trace d'exécution | Cible |
| **Conformité : paiement** | Vérifier qu'aucune donnée de carte ne passe par nos services | Environnement de test du prestataire de paiement | Avant ouverture du paiement | Lead developer | Prestataire, direction | Attestation du prestataire, tests du parcours | Cible |
| **Reprise** | Restaurer une sauvegarde et mesurer le temps de retour | Procédure de restauration | Chaque trimestre | DevOps | Lead developer | Compte rendu daté | Cible |

### Pourquoi l'accessibilité est testée

Le contexte l'exige. La loi aussi, en principe : les services de commerce en ligne sont concernés depuis le 28 juin 2025. Une exemption existe pour les entreprises de moins de 10 salariés dont le chiffre d'affaires ou le bilan est inférieur à 2 millions d'euros ([service-public.gouv.fr](https://entreprendre.service-public.gouv.fr/actualites/A18669)). Collector pourrait en bénéficier aujourd'hui, mais des embauches sont prévues : nous n'en dépendons pas.
Limite : un outil automatique ne détecte qu'une partie des défauts, d'où le contrôle manuel.

## Où s'exécutent les tests

| Moment | Tests | Bloquant |
|---|---|---|
| Poste du développeur | Unitaires ; intégration selon le besoin | Non |
| Pull request | Unitaires, intégration, sécurité, acceptation, accessibilité, RGPD (données exposées) | **Oui** |
| Fusion sur `main` | Unitaires, intégration, RGPD et sécurité sur le code ; puis acceptation et accessibilité sur l'image publiée | **Oui**, pour la livraison |
| Campagne dédiée (phase 6) | Performance, ZAP, disponibilité | Non : produit un rapport et des issues |

Dans le POC, performance et ZAP restent hors du pipeline : une machine partagée donne des temps variables, et ces tests sont longs. En cible, ils s'exécutent en préproduction, sur un environnement dédié.

## Critères d'entrée et de sortie

- **Avant de développer** : critères d'acceptation écrits et relus.
- **Avant de fusionner** : toutes les suites bloquantes vertes, contrôle qualité SonarQube vert, relecture faite.
- **Avant de livrer une version** : tests d'acceptation verts sur l'image publiée, aucune faille critique ou haute corrigeable ouverte.
- **Avant de mettre en production (cible)** : campagne de performance conforme aux seuils.

## Lien avec les indicateurs

| Tests | Indicateur alimenté |
|---|---|
| Unitaires, intégration | I1 Couverture |
| Performance | I3 p95 et taux d'erreur |
| Sécurité | I4 Vulnérabilités |
| Fonctionnels | I5 Critères d'acceptation |

I2 (dette et duplication) vient de l'analyse statique du code, pas des tests.
Définitions et seuils : [indicateurs de qualité](indicateurs.md).

## En cas d'échec

1. La pull request reste bloquée. Personne ne désactive un test pour passer.
2. L'auteur corrige en priorité ; si `main` est rouge, la correction passe avant tout autre travail.
3. Une exception est écrite dans l'issue par le lead developer : raison, risque, date de fin.
