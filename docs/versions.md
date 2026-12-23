# Versions retenues — vérification du 17/12/2026

Règle : version stable, encore supportée le jour de la soutenance (22/03/2027), licence libre, gratuite pour un dépôt public. Deux exceptions assumées, gratuites pour notre usage : Docker Desktop et le moteur CodeQL ne sont pas libres.
Chaque version sera **figée** (numéro exact ou empreinte) au moment de l'installation, puis confirmée par une commande dans `preuves/`.

| Brique | Version retenue | Support | Licence | Source (consultée le 17/12/2026) |
|---|---|---|---|---|
| SDK .NET | SDK 10.0.405, runtime 10.0.16 (8/12/2026) — installés, preuve `04` | jusqu'à nov. 2028. NB : .NET 11 (STS, nov. 2026) est aussi supporté 24 mois ; choix de la LTS pour la maturité de l'écosystème | MIT | [Blog .NET, déc. 2026](https://devblogs.microsoft.com/dotnet/dotnet-and-dotnet-framework-december-2026-servicing-updates/), [Politique de support](https://dotnet.microsoft.com/platform/support/policy/dotnet-core) |
| Angular | 22.x (version active) | actif jusqu'à ~juin 2027 | MIT | [angular.dev/reference/releases](https://angular.dev/reference/releases), [versions](https://angular.dev/reference/versions) |
| Node.js | 26 LTS (26.15.0, paquet winget `OpenJS.NodeJS.LTS`) ; compatible Angular 22 (`^26.0.0`) | LTS active (24 et 22 sont en maintenance) | MIT | [nodejs.org releases](https://nodejs.org/en/about/previous-releases), [compatibilité Angular](https://angular.dev/reference/versions) |
| k3d / k3s | k3d 5.9.0, k3s v1.35.5-k3s1 (confirmé, preuve `02`) | suit k3s 1.35 | MIT / Apache-2.0 | [k3d releases](https://github.com/k3d-io/k3d/releases), [k3s 1.35](https://docs.k3s.io/blog/2026/01/15/K3s-1.35-release) |
| Traefik, metrics-server | inclus dans k3s 1.35 (annoncés : Traefik 3.5.x, metrics-server 0.8.0) ; présence constatée (preuve `03`), versions exactes à relever en phase 3 | suit k3s | MIT / Apache-2.0 | [k3s 1.35](https://docs.k3s.io/blog/2026/01/15/K3s-1.35-release) |
| cert-manager | 1.21 (ou 1.22 si publiée) | jusqu'à la 1.23 | Apache-2.0 | [cert-manager releases](https://cert-manager.io/docs/releases/) |
| Keycloak | 26.8.3 (15/12/2026) | branche courante | Apache-2.0 | [GitHub Keycloak](https://github.com/keycloak/keycloak/releases), [Téléchargements](https://www.keycloak.org/downloads) |
| RabbitMQ | 4.4.x | communauté jusqu'au 31/07/2027 | MPL-2.0 | [Release information](https://www.rabbitmq.com/release-information) |
| PostgreSQL | 18.7 (12/11/2026) | jusqu'au 14/11/2030 | PostgreSQL License | [Versioning policy](https://www.postgresql.org/support/versioning/) |
| Prometheus + Grafana | chart kube-prometheus-stack 96.3.1, configuration allégée | branche courante | Apache-2.0 / AGPL-3.0 | [Artifact Hub](https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack) |
| k6 | 2.4.0 | branche courante | AGPL-3.0 (usage local : sans contrainte) | [k6 releases](https://github.com/grafana/k6/releases) |
| Trivy | 0.77.0 ; action fixée par SHA | branche courante | Apache-2.0 | [Trivy releases](https://github.com/aquasecurity/trivy/releases) |
| kubectl | 1.34.1 (fourni par Docker Desktop) | écart d'une version mineure avec k3s 1.35 : toléré par la politique Kubernetes (± 1) | Apache-2.0 | [Version skew policy](https://kubernetes.io/releases/version-skew-policy/) |
| Helm | 4.3.1 | branche courante | Apache-2.0 | `helm version` (preuve `02`) |
| Docker Desktop | 4.50.0 (moteur 28.5.1) ; VM limitée à 7,7 Go | gratuit pour l'usage personnel et éducatif | licence Docker | preuve `04` |

## Outils de test et d'analyse — vérification du 23/12/2026

Dernières versions publiées sur GitHub. Elles seront figées et confirmées à l'installation (phases 4 et 5).

| Outil | Version | Licence | Source |
|---|---|---|---|
| xUnit | v3 4.0.4 | Apache-2.0 | [xunit](https://github.com/xunit/xunit/releases) |
| Coverlet | 10.1.1 (paquet `coverlet.MTP` avec Microsoft Testing Platform) | MIT | [coverlet](https://github.com/coverlet-coverage/coverlet) |
| Testcontainers .NET | 4.17.0 | MIT | [testcontainers-dotnet](https://github.com/testcontainers/testcontainers-dotnet/releases) |
| Vitest | 5.1.2 ; compatibilité avec Angular 22 à confirmer en phase 4 | MIT | [vitest](https://github.com/vitest-dev/vitest/releases) |
| Playwright | 1.66.1 | Apache-2.0 | [playwright](https://github.com/microsoft/playwright/releases) |
| axe-core | 4.14.1 | MPL-2.0 | [axe-core](https://github.com/dequelabs/axe-core/releases) |
| Gitleaks | 8.30.1 | MIT | [gitleaks](https://github.com/gitleaks/gitleaks/releases) |
| ZAP | 2.17.1 | Apache-2.0 | [zaproxy](https://github.com/zaproxy/zaproxy/releases) |
| CodeQL | bundle 2.27.7 ; gratuit pour un dépôt public | action MIT, moteur sous conditions GitHub | [codeql-action](https://github.com/github/codeql-action/releases) |
| Stryker.NET (cible) | 5.2.0 | Apache-2.0 | [stryker-net](https://github.com/stryker-mutator/stryker-net/releases) |

SonarQube Cloud : l'offre « OSS », gratuite pour les dépôts publics, permet aussi des contrôles qualité personnalisés ; l'offre « Free » ne le permet pas ([offres](https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-subscription/subscription-plans)).

## Faits du prompt vérifiés

- **Retrait d'ingress-nginx** : annoncé en novembre 2025, effectif en mars 2026 (plus de correctifs de sécurité). Confirmé : [kubernetes.io](https://www.kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/), [déclaration du 29/01/2026](https://www.kubernetes.io/blog/2026/01/29/ingress-nginx-statement/).
- **Détournement des étiquettes de trivy-action** (19-20/03/2026) : 76 étiquettes sur 77 redirigées vers du code malveillant qui volait les secrets du pipeline. Confirmé : [avis GHSA-69fq-xp46-6x23](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23), [Aqua Security](https://www.aquasec.com/blog/trivy-supply-chain-attack-what-you-need-to-know/). D'où la règle : toute action GitHub est fixée par SHA complet.
- **.NET 9** : fin de support le 10/11/2026 ([annonce](https://devblogs.microsoft.com/dotnet/dotnet-8-9-end-of-support/)). Le SDK 9.0.306 du PC n'est plus supporté.

## GitHub et outils en ligne (dépôt public, Student Pack = GitHub Pro)

| Point | Constat | Source |
|---|---|---|
| Serveur d'exécution standard Linux | dépôt public : 4 vCPU, 16 Go, minutes illimitées ; dépôt privé : 2 vCPU, 8 Go | [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) |
| Détection de secrets | gratuite sur dépôt public | [Security features](https://docs.github.com/en/code-security/getting-started/github-security-features) |
| Blocage des secrets à l'envoi (push protection) | **activé** le 17/12/2026 (preuve `06-reglages-depot.json`) | [Managing security settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-security-and-analysis-settings-for-your-repository) |
| Student Pack | GitHub Pro gratuit pendant les études | [education.github.com/pack](https://education.github.com/pack) |
| SonarQube Cloud | projets publics illimités ; offre visée : « OSS », gratuite | [Subscription plans](https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-subscription/subscription-plans) |

## Écarts avec le PC actuel

| Outil | Installé | Requis | Action |
|---|---|---|---|
| SDK .NET | 9.0.306 | SDK 10.0.405 (winget `Microsoft.DotNet.SDK.10`) | installé (le 9 reste) |
| Node.js | 22.15.0 | 26 LTS (Angular 22 exige Node `^22.22.3`, `^24.15.0` ou `^26.0.0` — [tableau de compatibilité](https://angular.dev/reference/versions)) | mis à jour : 26.15.0 |
| Angular CLI | 21.2.15 | 22.x | mis à jour : 22.3.2 |
| k3d | absent | 5.9.0 | installé |
| k6 | absent | 2.4.0 | installé |
| Trivy local | absent | facultatif | non (il tourne dans le pipeline) |
