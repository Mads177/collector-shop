# Indicateurs de qualité logicielle

> Statut : définitions posées en phase 1. **Aucune valeur n'est encore mesurée** : il n'y a pas de code applicatif.

Référence : [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html), modèle de qualité du produit logiciel. Il compte neuf caractéristiques : capacité fonctionnelle, performance, compatibilité, capacité d'interaction, fiabilité, sécurité, maintenabilité, flexibilité, sûreté.
Nous en suivons cinq, choisies selon les risques de Collector.shop (transactions financières, évolution rapide, petite équipe).

## Vue d'ensemble

| N° | Indicateur | Caractéristiques visées | Outil | Seuil | Bloquant |
|---|---|---|---|---|---|
| I1 | Couverture de tests du code métier | Maintenabilité, fiabilité | Coverlet, SonarQube Cloud | ≥ 80 % | Oui, sur le nouveau code |
| I2 | Dette technique et duplication | Maintenabilité | SonarQube Cloud | ratio ≤ 5 % (note A), duplication du nouveau code ≤ 3 % | Duplication : oui. Ratio : suivi |
| I3 | Temps de réponse p95 et taux d'erreur sous charge | Performance, fiabilité | k6, Prometheus | p95 < 500 ms, erreurs < 1 % | Non (campagne dédiée) |
| I4 | Vulnérabilités critiques et hautes ouvertes, délai de correction | Sécurité | Trivy, CodeQL, Dependabot | 0 corrigeable à la livraison ; 2 j (critique), 7 j (haute) | Oui |
| I5 | Critères d'acceptation validés automatiquement | Capacité fonctionnelle | Playwright | 100 % des critères livrés | Oui, sur les critères livrés |

**Origine des seuils**
- 80 % et 3 % : conditions du contrôle qualité par défaut de SonarQube Cloud, [« Sonar way »](https://docs.sonarsource.com/sonarqube-cloud/standards/managing-quality-gates/introduction-to-quality-gates). Les deux autres sont : aucun nouveau problème, et 100 % des points sensibles de sécurité relus.
- 5 % : limite de la note A de maintenabilité ([définitions](https://docs.sonarsource.com/sonarqube-cloud/digging-deeper/metric-definitions)).
- 500 ms, 1 %, 2 j et 7 j : **choix du projet**. Les seuils de I3 seront confirmés ou corrigés après l'expérimentation de montée en charge (phase 3), avant la première mesure officielle.

## I1. Couverture de tests du code métier

- **Définition** : part du code métier exécutée par les tests automatisés. Périmètre : règles de contrôle d'un article, changements de statut, autorisations. Exclus : code généré, migrations, configuration (déclarés dans `sonar.coverage.exclusions`).
- **Formule** : `(conditions évaluées + lignes couvertes) / (conditions + lignes exécutables)`.
- **Fréquence** : chaque pull request.
- **Si le seuil n'est pas respecté** : fusion bloquée ; on ajoute les tests manquants dans la même pull request.
- **Lien avec la dette** : un code non testé coûte plus cher à modifier, car chaque changement impose une vérification manuelle.
- **Limites** : SonarQube Cloud ignore ce contrôle quand un changement compte moins de 20 nouvelles lignes. Et une ligne exécutée n'est pas forcément vérifiée. La relecture contrôle donc que chaque test contient une assertion utile. Cible : tests de mutation (Stryker.NET) sur les règles de contrôle.

## I2. Dette technique et duplication

- **Définition** : effort estimé pour corriger les problèmes de maintenabilité, rapporté au coût de développement.
- **Formules** : `ratio = dette / (30 min × nombre de lignes de code)` ; `duplication = lignes dupliquées / lignes × 100`. Les 30 minutes par ligne sont la valeur par défaut de SonarQube.
- **Fréquence** : chaque pull request (nouveau code), bilan à chaque fin de phase (tout le code).
- **Si le seuil n'est pas respecté** : la duplication bloque la fusion. Si le ratio dépasse 5 %, on crée une issue `type:tache` par cause principale, et 20 % du temps de la phase suivante est réservé au remboursement.
- **Lien avec la dette** : mesure directe.
- **Limite** : l'outil estime la dette du code, pas celle de l'architecture. Cette dernière est suivie dans les fiches de décision (`docs/adr/`).

## I3. Temps de réponse p95 et taux d'erreur sous charge

- **Définition** : p95 = durée sous laquelle passent 95 % des requêtes. Taux d'erreur = part des requêtes en échec (code 5xx ou délai dépassé). Par défaut, k6 compte aussi les codes 4xx comme des échecs : le script règle `http.setResponseCallback` pour suivre notre définition.
- **Formules** : 95ᵉ centile de `http_req_duration` ; `requêtes en échec / requêtes totales × 100`.
- **Conditions** : scénario de consultation du catalogue, montée par paliers. Nombre d'utilisateurs, durée et jeu de données sont fixés avant la mesure et identiques pour les deux mesures.
- **Fréquence** : campagne en phase 6. **Cible** : avant chaque mise en production, et suivi continu par Prometheus.
- **Si le seuil n'est pas respecté** : recherche du composant limitant (CPU, base, réseau), une issue, puis nouvelle mesure dans les mêmes conditions.
- **Lien avec la dette** : révèle les raccourcis de conception (requête non indexée, absence de cache) avant que d'autres fonctions n'en dépendent.
- **Limite** : application et outil de charge partagent un seul PC. Les valeurs servent à comparer avant et après, pas à prédire la production.

## I4. Vulnérabilités ouvertes et délai de correction

- **Définition** : nombre de vulnérabilités de gravité critique ou haute dans le code, les dépendances et les images ; temps entre détection et correction.
- **Formules** : nombre ouvert à une date donnée ; `date de fusion du correctif − date de détection`.
- **Fréquence** : chaque pull request. Cible : analyse quotidienne des images déjà livrées, car une faille peut être publiée après la livraison.
- **Si le seuil n'est pas respecté** : fusion bloquée si un correctif existe. Sinon, exception écrite : raison, protection temporaire, date de fin (30 jours au plus).
- **Lien avec la dette** : une dépendance en retard devient plus coûteuse à mettre à jour à chaque version manquée.
- **Limite** : les outils ne trouvent que des failles connues. Un audit complète la mesure (phase 6).

## I5. Critères d'acceptation validés automatiquement

- **Définition** : part des critères « Étant donné / Quand / Alors » du backlog prouvés par un test Playwright réussi.
- **Formules** :
  - contrôle bloquant : `critères livrés avec test réussi / critères livrés × 100`, attendu 100 %. « Livré » = déjà sur `main` ou inclus dans la pull request ;
  - avancement, non bloquant : `critères livrés avec test réussi / critères prioritaires du POC × 100`.
- **Fréquence** : chaque pull request.
- **Si le seuil n'est pas respecté** : la user story n'est pas « terminée ». On corrige le code, ou on fait valider un changement de critère.
- **Lien avec la dette** : évite la dette fonctionnelle, c'est-à-dire des comportements livrés mais jamais vérifiés.
- **Limite** : dépend de la qualité des critères. Ils sont donc relus avant le développement.

## Calendrier des deux mesures

La mesure 1 est le point de départ, prise telle quelle. Le code n'est jamais dégradé volontairement pour afficher un progrès.

| Indicateur | Mesure 1 (point de départ) | Mesure 2 (après amélioration) | Valeur 1 | Valeur 2 |
|---|---|---|---|---|
| I1 | Première tranche (phase 4) | Fin de phase 5, visée 28/02/2027 | à mesurer | à mesurer |
| I2 | Première analyse SonarQube (phase 4) | Fin de phase 5, visée 28/02/2027 | à mesurer | à mesurer |
| I3 | Début de phase 6 | Fin de phase 6, visée 07/03/2027 | à mesurer | à mesurer |
| I4 | Premier scan complet (phase 5) | Après remédiation, visée 07/03/2027 | à mesurer | à mesurer |
| I5 | Première tranche (phase 4) | Fin de phase 5, visée 28/02/2027 | à mesurer | à mesurer |

Chaque valeur sera accompagnée de sa preuve datée dans `preuves/`.

**Ce que ces mesures prouvent, ou non**
- La réduction de la dette se juge sur **I1, I2 et I4** : une cause, une correction dans le code, un effet mesuré.
- **I3** : le gain dû à l'autoscaling est un gain d'infrastructure, pas un remboursement de dette. Il est mesuré à part d'une correction de code (index, pagination), dans les mêmes conditions.
- **I5** : l'avancement augmente parce que l'on développe. Il montre la conformité au besoin, pas une baisse de la dette.

## Comment ces indicateurs limitent la dette dans le temps

1. **Ne pas en ajouter** : les seuils portent d'abord sur le nouveau code et bloquent la fusion.
2. **La voir** : un bilan à chaque fin de phase compare les valeurs à la mesure précédente.
3. **La rembourser** : tout dépassement devient une issue priorisée, avec un temps réservé.

## Ce qui n'est pas suivi, et pourquoi

- **Indicateurs de livraison DORA** (fréquence de déploiement, délai de livraison…) : ils demandent une vraie production. Prévus en cible.
- **Disponibilité** : mesurée en phase 6 par la suppression d'un pod sous charge, mais sans objectif mensuel, qui n'aurait pas de sens sur un PC.
- **Compatibilité, flexibilité, sûreté** : non prioritaires pour ce périmètre. L'accessibilité (capacité d'interaction) est traitée dans la [politique de tests](politique-de-tests.md).
