# Schémas

Les sources sont en Mermaid (`.mmd`). Les images `.png` sont générées à partir d'elles et ne se modifient jamais à la main.

Régénérer un schéma (mermaid-cli 12.2.0) :

```powershell
npx @mermaid-js/mermaid-cli@12.2.0 -i ci-cd-detail.mmd -o ci-cd-detail.png -b white -s 3
```

| Schéma | Usage |
|---|---|
| `cycle-devsecops` | Cycle de développement sécurisé en huit étapes |
| `ci-cd-vue-ensemble` | CI/CD, version courte pour l'oral |
| `ci-cd-detail` | CI/CD, processus complet |

Convention : bleu-vert, trait plein = dans le POC ; orange, trait pointillé = en partie ou totalement en cible.
