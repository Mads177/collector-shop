# Cycle de développement sécurisé (DevSecOps)

> Statut : processus défini en phase 1. Colonne « Où » : **POC** = prévu dans le prototype ; **Cible** = prévu pour une vraie production. Déjà actif : règles de `main`, blocage des secrets à l'envoi, alertes Dependabot, signalement privé (preuves : [règles de `main`](../../preuves/phase-0/05-ruleset-main.json), [réglages de sécurité](../../preuves/phase-1/01-securite-depot.txt)).

**DevSecOps** : la sécurité est traitée à chaque étape, par l'équipe de développement, et non par un audit final isolé.

![Cycle DevSecOps en huit étapes](../schemas/cycle-devsecops.png)

*Bleu-vert : dans le POC. Orange pointillé : en partie ou totalement en cible. Source : [cycle-devsecops.mmd](../schemas/cycle-devsecops.mmd).*

Références : [NIST SP 800-218, SSDF 1.1](https://csrc.nist.gov/projects/ssdf) (pratiques de développement sécurisé) et [OWASP Top 10:2025](https://owasp.org/Top10/2025/) (risques web les plus courants).

## Les huit étapes

| Étape | Activités | Mesures de sécurité | Outils | Responsable | Critère de passage | Où |
|---|---|---|---|---|---|---|
| **1. Planifier** | Écrire les user stories et leurs critères | Exigence de sécurité dans chaque story sensible ; données personnelles repérées | GitHub Issues et Projects | Lead developer, avec la direction | Critères d'acceptation et de sécurité relus | POC |
| **2. Concevoir** | Architecture, fiches de décision | Analyse de menaces STRIDE sur le parcours de publication ; moindre privilège ; zones réseau | ADR, Mermaid | Lead developer | Chaque menace haute a une réponse : réduire, accepter ou transférer | POC |
| **3. Coder** | Développer sur une branche courte | Autorisations vérifiées côté serveur ; entrées validées ; aucun secret dans le code ; relecture | Analyseurs .NET, ESLint, blocage des secrets GitHub | Développeur | Compilation sans avertissement de sécurité, relecture faite | POC |
| **4. Construire** | Compiler, construire l'image | Analyse du code, des dépendances et des secrets ; actions fixées par SHA ; versions verrouillées | CodeQL, SonarQube Cloud, Trivy, Gitleaks, Dependabot | Développeur ; DevOps pour le pipeline | 0 faille critique ou haute corrigeable, contrôle qualité vert | POC |
| **5. Tester** | Tests automatisés | Tests des refus 401 et 403, de la modification de l'article d'un autre vendeur, des fichiers piégés ; données fictives | xUnit, Testcontainers, Playwright ; ZAP en campagne | Développeur | Toutes les suites bloquantes vertes | POC |
| **6. Livrer** | Publier l'image et la version | Image sans droits root, scannée ; inventaire des composants (SBOM) ; image identifiée par le commit | Trivy, GitHub Container Registry | DevOps | Image scannée, SBOM joint | POC ; signature de l'image en cible |
| **7. Déployer** | Installer dans Kubernetes | HTTPS, secrets hors du code, règles réseau, limites de ressources ; approbation manuelle ; retour arrière | k3d, cert-manager ; environnements GitHub en cible | DevOps ; approbation : lead developer | Sondes de santé correctes, tests d'acceptation verts | POC sur k3d ; production en cible |
| **8. Exploiter** | Surveiller, corriger, apprendre | Métriques et alertes ; analyse régulière des images ; gestion des incidents ; sauvegardes | Prometheus, Grafana, Dependabot | DevOps, lead developer | Délais de correction tenus, bilan après incident | Métriques et alertes Dependabot dans le POC ; analyse régulière des images, alertes de production, astreinte et sauvegardes en cible |

**SBOM** (*Software Bill of Materials*) : liste de tous les composants d'une image. Quand une faille est publiée, elle dit tout de suite si l'on est concerné.
**STRIDE** : méthode qui classe les menaces en six familles (usurpation, altération, répudiation, fuite, déni de service, élévation de privilèges). Elle sera appliquée en phase 2.

## Politique de sécurité du développement

1. **Accès** : authentification à deux facteurs sur GitHub, droits minimaux, retrait des accès le jour d'un départ.
2. **Secrets** : jamais dans Git. Un secret exposé est révoqué d'abord, puis l'incident est analysé. Le supprimer du code ne suffit pas.
3. **Dépendances** : seulement si elles sont maintenues, avec une licence compatible et une version verrouillée.
4. **Correction des failles** : critique sous 2 jours, haute sous 7 jours, moyenne sous 30 jours (indicateur [I4](../qualite/indicateurs.md)).
5. **Exceptions** : écrites, justifiées, avec protection temporaire et date de fin. Décision du lead developer.
6. **Signalement** : avis privé GitHub, jamais d'issue publique détaillée ([SECURITY.md](../../SECURITY.md)).
7. **Données personnelles** : données fictives hors production, rien de personnel dans les journaux.
8. **Paiement** : délégué à un prestataire certifié PCI DSS. Aucune donnée de carte dans nos services (cible).

## Réponse à une faille

1. **Signaler** : alerte d'un outil ou avis privé.
2. **Évaluer** : gravité, exposition réelle, données touchées.
3. **Contenir** : révoquer un secret, bloquer une route, revenir à l'image précédente.
4. **Corriger** : test qui reproduit la faille, correctif, passage par le pipeline complet.
5. **Apprendre** : bilan sans recherche de coupable, action ajoutée au backlog.
6. **Déclarer** : une violation de données personnelles à risque se notifie à la CNIL sous 72 heures (article 33 du RGPD).

## Limites

- Ce document décrit un processus. Il ne remplace pas le plan de remédiation priorisé du système d'information, prévu en phase 6.
- Je tiens tous les rôles : la séparation des tâches (qui écrit, qui relit, qui approuve) n'est pas démontrée. En entreprise, l'auteur d'un changement ne l'approuve pas.
- Les outils automatiques ne voient pas les erreurs de logique métier. L'analyse de menaces et l'audit de la phase 6 complètent.
