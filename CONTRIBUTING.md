# Contribuer

1. **Une issue d'abord.** Tout travail part d'une issue (user story, tâche technique, expérimentation, bug).
2. **Une branche courte par issue** : `<type>/<numéro>-<sujet>`, par exemple `feat/12-depot-article`.
3. **Commits au format Conventional Commits** : `feat`, `fix`, `test`, `docs`, `ci`, `chore`. Petits commits cohérents.
4. **Une pull request par issue**, avec le modèle fourni et `Closes #<numéro>`.
5. **Fusion** uniquement si le pipeline est vert, après relecture, en mode « squash ». La branche est ensuite supprimée.
6. **`main` reste toujours déployable** : aucun commit direct.
7. **Aucun secret dans Git.** Utiliser des variables d'environnement ou des secrets Kubernetes ; un fichier `.env.example` documente les variables attendues.
