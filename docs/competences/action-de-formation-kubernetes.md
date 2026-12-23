# Action de formation : déployer et exploiter un service .NET sur Kubernetes

> Statut : proposition complète, phase 1. La formation n'a pas eu lieu ; les effets attendus sont des objectifs, pas des résultats.

**Kubernetes** : orchestrateur de conteneurs. Il démarre, surveille, remplace et multiplie les conteneurs de l'application.

## Fiche

| Élément | Choix |
|---|---|
| Besoin | Première priorité de la [cartographie](cartographie.md) : plateforme critique, personne d'autonome |
| Public | Lead developer, dév. A et dév. B (3 personnes) |
| Prérequis | Docker niveau 2, ligne de commande, une API .NET déjà conteneurisée |
| Format | Présentiel, groupe de 3 : 30 % d'apports, 70 % de pratique sur le projet Collector |
| Durée | 21 h par personne : 6 demi-journées de 3 h 30 sur 3 semaines |
| Charge totale | 63 h pour l'équipe, plus 3 h de suivi collectif |
| Formateur | Externe, certifié Kubernetes (CKA ou CKAD), avec expérience de production |
| Budget | Pas de contrainte dans le sujet ; devis à demander à trois organismes |
| Environnement | Un cluster k3d local par personne, jetable. Aucun accès à la production |
| Responsable du suivi | Lead developer |

## Objectifs mesurables

À la fin, chaque participant sait :

1. déployer un service avec sondes de santé, limites de ressources et configuration externe, en moins de 45 minutes ;
2. diagnostiquer deux pannes tirées au sort parmi quatre (image introuvable, sonde en échec, mémoire dépassée, secret absent), en 15 minutes au plus chacune ;
3. mettre en place un autoscaling et le démontrer sous charge ;
4. revenir à la version précédente en moins de 5 minutes ;
5. appliquer trois règles de sécurité : conteneur sans droits root, secret hors de l'image, règle réseau limitant les accès.

| Profil | Niveau visé | Objectifs évalués | Conditions |
|---|---|---|---|
| Lead dev, dév. A | 3 (autonome) | 1 à 5 | Seul, sans aide |
| Dév. B | 2 (avec aide) | 1, 2 et 4 | Aide ponctuelle du formateur autorisée |

## Programme

| Séance | Contenu | Travail pratique sur Collector | Objectif |
|---|---|---|---|
| 1 | Rôle d'un orchestrateur ; pod, Deployment, Service | Déployer une première API et la joindre | 1 |
| 2 | Configuration, secrets, sondes, ressources | Ajouter sondes et limites, observer un redémarrage | 1 |
| 3 | Exposition, HTTPS, règles réseau, droits | Publier l'API en HTTPS, bloquer un accès interdit | 5 |
| 4 | Diagnostic : événements, journaux, métriques ; initiation à Prometheus et Grafana | Résoudre des pannes préparées | 2 |
| 5 | Mise à jour progressive, retour arrière, autoscaling | Livrer une version défectueuse puis revenir en arrière ; monter en charge avec k6 | 3, 4 |
| 6 | Évaluation finale et correction | Épreuve pratique individuelle de 3 h, puis correction de 30 min | Tous |

Le programme couvre des thèmes de la certification [CKAD](https://www.cncf.io/training/certification/ckad/) (conception, déploiement, observabilité, configuration et sécurité, réseau). La certification n'est pas un objectif : elle reste possible ensuite pour un volontaire.

## Calendrier

| Moment | Action |
|---|---|
| Semaine 0 | Évaluation initiale, préparation des postes, choix du service support |
| Semaines 1 à 3 | Deux demi-journées par semaine, le matin ; le développement continue l'après-midi |
| Semaine 3 | Évaluation finale à la séance 6 |
| Semaines 4 à 6 | Mise en pratique : chacun mène un déploiement réel en binôme ; 1 h de suivi collectif par semaine |
| Mois 3 | Évaluation à froid |

La formation se place **avant** la première mise en production, idéalement après l'arrivée de l'ingénieur DevOps, qui prend le relais du formateur.

## Évaluation

| Moment | Méthode | Seuil de réussite |
|---|---|---|
| Avant | Auto-évaluation, puis exercice témoin de 30 minutes : déployer un service fourni et trouver une panne, noté sur 10 | Aucun : point de départ |
| Fin, témoin | Exercice de même format et de même difficulté, noté sur 10 : **seule comparaison avant / après** | Progression d'au moins 3 points |
| Fin, épreuve | Épreuve de 3 h (exercice témoin inclus), notée sur 20 | Lead dev et dév. A : 14/20. Dév. B : 9/13 sur ses trois objectifs |
| À chaud | Questionnaire de satisfaction | 4/5 en moyenne |
| À 3 mois | Observation d'un déploiement et d'un diagnostic en situation réelle | Fait seul, sans aide (dév. B : avec une aide ponctuelle) |

**Grille sur 20** : déploiement 5, diagnostic 5, autoscaling 3, retour arrière 3, sécurité 4. Pour le dév. B : 5 + 5 + 3 = 13 points.
**Temps prévu** : témoin 30 min, déploiement 45 min, diagnostic 30 min, autoscaling 30 min, retour arrière 5 min, sécurité 30 min, soit 2 h 50.
**En cas d'échec** : séance de rattrapage de 3 h 30 ciblée sur les objectifs manqués, puis nouvelle épreuve.

## Effets attendus sur la qualité

| Effet | Indicateur | Comment le vérifier |
|---|---|---|
| Limites et autoscaling bien réglés | [I3](../qualite/indicateurs.md) : p95 et taux d'erreur sous charge | Comparer deux campagnes k6 identiques |
| Moins d'images et de configurations vulnérables | I4 : vulnérabilités ouvertes et délai de correction | Comparer les scans avant et après |
| Moins de dépendance à une seule personne | Nombre de personnes autonomes : 0 → 2 | Matrice mise à jour à 3 mois |

D'autres causes peuvent faire varier ces valeurs. L'épreuve pratique reste donc la preuve principale de l'efficacité de la formation.

## Risques

| Risque | Réponse |
|---|---|
| Le projet ralentit pendant 3 semaines | Demi-journées, travaux pratiques utiles au projet |
| Oubli faute de pratique | Binômes et suivi en semaines 4 à 6 |
| Postes trop justes en mémoire | Cluster k3d allégé, mémoire vérifiée en semaine 0 |

## Alternatives écartées

| Option | Raison |
|---|---|
| Cours en ligne seul | Peu coûteux, mais pas de diagnostic accompagné ni de lien avec le projet |
| Recruter sans former | L'équipe resterait dépendante d'une seule personne |
| Former une seule personne | Même dépendance |
