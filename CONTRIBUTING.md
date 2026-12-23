# Contribuer

1. **Une issue d'abord.** Tout travail part d'une issue (user story, tâche technique, expérimentation, bug).
2. **Une branche courte par issue** : `<type>/<numéro>-<sujet>`, par exemple `feat/12-depot-article`.
3. **Commits au format Conventional Commits** : `feat`, `fix`, `test`, `docs`, `ci`, `chore`. Petits commits cohérents. Les messages de commit et les titres de pull request sont rédigés en anglais.
4. **Une pull request par lot cohérent**, avec le modèle fourni et `Closes #<numéro>` pour chaque issue traitée.
5. **Fusion** en mode « squash », après auto-relecture par la responsable du projet (projet individuel : aucune relecture tierce). Dès que le pipeline existe, ses contrôles deviennent obligatoires avant fusion. La branche est ensuite supprimée automatiquement.
6. **`main` reste toujours déployable** : aucun commit direct.
7. **Aucun secret dans Git.** Utiliser des variables d'environnement ou des secrets Kubernetes ; un fichier `.env.example` documente les variables attendues.
