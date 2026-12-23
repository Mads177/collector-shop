# Comprendre la phase 1 — processus de développement

Cette phase décrit **comment** on travaille. Rien n'est encore codé ni mesuré : les documents fixent les règles, les phases 4 à 6 apporteront les preuves.

## Le rôle de chaque document

| Fichier | À quoi il sert | L'idée à retenir |
|---|---|---|
| `docs/qualite/indicateurs.md` | Dire comment on mesure la qualité | 5 mesures, chacune avec un seuil et une action |
| `docs/qualite/politique-de-tests.md` | Dire qui teste quoi, avec quel outil, et quand | Un test par risque, au niveau le plus bas possible |
| `docs/qualite/processus-ci-cd.md` | Décrire le chemin du code jusqu'à la production | On construit une fois, on livre la même image |
| `docs/securite/cycle-devsecops.md` | Placer la sécurité dans chaque étape | La sécurité n'est pas un contrôle final |
| `docs/competences/cartographie.md` | Montrer ce que l'équipe sait faire et ce qui manque | Kubernetes est le manque le plus critique |
| `docs/competences/action-de-formation-kubernetes.md` | Combler ce manque | On prouve le progrès par une épreuve avant et après |
| `docs/schemas/*.mmd` | Sources des schémas | On modifie la source, jamais l'image |

## Le fil logique, à savoir raconter

1. L'ISO 25010 dit **quelles qualités** regarder.
2. Les indicateurs disent **comment les mesurer**.
3. Les tests et les analyses **produisent** ces mesures.
4. Le pipeline lance **automatiquement** les tests et les analyses. Il bloque sur I1, la duplication, I4 et I5 ; le ratio de dette et I3 sont suivis, sans blocage.
5. Les compétences permettent à l'équipe de **tenir** ce processus.

## Termes à savoir expliquer

- **Dette technique** : travail repoussé qui rendra chaque changement futur plus lent. Comme un emprunt, elle a des intérêts.
- **p95** : 95 % des requêtes sont plus rapides que cette valeur. Plus honnête qu'une moyenne, qui cache les requêtes lentes.
- **Couverture** : part du code exécutée par les tests. Elle dit ce qui n'est pas testé, pas si les tests sont bons.
- **Test unitaire / intégration / acceptation** : une règle seule / un service avec sa base et son broker / le parcours complet vu par l'utilisateur.
- **Test de non-régression** : rejouer les tests existants pour vérifier qu'un changement n'a rien cassé. C'est un usage des tests, pas un outil de plus.
- **SAST / SCA / DAST** : analyse du code source (CodeQL) / des dépendances (Trivy) / de l'application en marche (ZAP).
- **SBOM** : liste des composants d'une image.
- **Livraison continue / déploiement continu** : la version est toujours prête, un humain décide / tout part en production sans décision humaine. Nous faisons la première.
- **GHCR** : registre d'images de GitHub.

## Questions que le jury peut poser

1. **Pourquoi 80 % de couverture et pas 100 % ?** → Les derniers pourcents coûtent cher et testent du code sans risque. Le seuil porte sur le code métier. C'est aussi la valeur par défaut de SonarQube Cloud.
2. **80 % de couverture prouve-t-il que les tests sont bons ?** → Non. Un test sans assertion couvre du code. D'où la relecture et, en cible, les tests de mutation : on introduit une erreur et on vérifie qu'un test échoue.
3. **Comment vos indicateurs réduisent-ils la dette ?** → Trois moyens : ne pas en ajouter (seuils bloquants sur le nouveau code), la voir (bilan par phase), la rembourser (issue et temps réservé).
4. **D'où vient votre seuil de 500 ms ?** → C'est un choix du projet, pas une norme. Il sera confirmé ou corrigé après l'expérimentation de la phase 3.
5. **Pourquoi construire l'image une seule fois ?** → Si on reconstruit, une dépendance peut avoir changé : on livrerait autre chose que ce qui a été testé.
6. **Pourquoi le test de charge est-il hors du pipeline ?** → Les machines GitHub sont partagées, les temps varient. On obtiendrait des échecs sans rapport avec le code.
7. **Comment revient-on en arrière si la base de données a changé ?** → Chaque migration reste compatible avec la version précédente : on ajoute d'abord, on supprime plus tard.
8. **Qui approuve, puisque vous êtes seule ?** → Moi, et c'est une limite que je reconnais. En entreprise, l'auteur n'approuve pas son propre changement.
9. **D'où viennent les niveaux de compétences ?** → Ce sont des hypothèses, l'équipe est fictive. En vrai : auto-évaluation, puis entretien.
10. **Pourquoi former et recruter à la fois ?** → Recruter seul crée une dépendance à une personne. Former seul prend du temps et ne donne pas d'expérience de production.
11. **Comment savez-vous que la formation a marché ?** → Un exercice témoin de même format avant et après, une épreuve finale de 3 h, puis une observation à 3 mois.

12. **Avec 100 % des critères exigés, comment fusionner la première pull request ?** → Le blocage porte sur les critères déjà livrés. L'avancement sur tous les critères prioritaires est suivi à part, sans bloquer.
13. **Vous testez une image en pull request, puis une autre sur `main` : où est la construction unique ?** → Le squash crée un nouveau commit. L'image de référence est celle de `main` : elle est retestée, puis seulement renommée pour la version.
14. **Si le p95 baisse grâce à l'autoscaling, quelle dette avez-vous remboursée ?** → Aucune : c'est un gain d'infrastructure. Une correction de code est mesurée à part.

## Points faibles à reconnaître

- Aucun indicateur n'est mesuré à ce stade.
- Les étapes de préproduction et de production sont décrites, pas démontrées.
- Je joue tous les rôles : la séparation des tâches est théorique.
