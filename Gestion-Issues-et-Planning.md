# Gestion des Issues et Planning

> Ce guide couvre les conventions de priorité, les champs du GitHub Project board, et la méthode d'estimation utilisée sur StockHub V2.

---

## Labels de priorité (P0–P4)

Chaque issue doit recevoir **un label de priorité** en plus des labels scope et type.

| Label | Description | Critères d'attribution |
|-------|-------------|------------------------|
| **P0** | Bloquant / Très urgente | Production inaccessible, fuite de données, vulnérabilité critique exploitée, CI cassée bloquant tout merge |
| **P1** | Priorité haute | Fonctionnalité principale cassée sans workaround, régression prod, blocage démonstration RNCP |
| **P2** | Priorité moyenne | Bug avec workaround acceptable, feature importante du sprint courant, dette technique impactant la productivité |
| **P3** | Priorité basse | Amélioration UX, polish, feature secondaire, documentation manquante non urgente |
| **P4** | Priorité très basse | Nice-to-have hors scope soutenance, feature post-RNCP, refactoring cosmétique |

```bash
# Ajouter un label de priorité
gh issue edit <numero> --repo SandrineCipolla/stockhub_back --add-label "P1"
```

---

## Champs du GitHub Project board

Le board dispose de deux champs liés à la priorité et à l'estimation.

### Champ "Priorité"

Champ single-select sur le board. Suit la même échelle que les labels P0–P4 :

| Valeur board | Label issue | Usage |
|---|---|---|
| 🔴 Très haute | P0 | Bloquant, à traiter immédiatement |
| 🟠 Haute | P1 | Sprint courant, prioritaire |
| 🟡 Moyenne | P2 | À planifier dans le sprint |
| 🟢 Basse | P3 | Backlog, quand le temps le permet |
| ⚪ Très basse | P4 | Hors scope, post-soutenance |

**Label vs champ board** : les labels P0–P4 classifient l'issue de façon statique (visible depuis la liste GitHub). Le champ "Priorité" du board peut être ajusté au fil du planning sans toucher l'issue — utile pour reprioriser entre deux sprints.

### Champ "Estimation"

Format : **`taille (plage heures)`**, ex. `M (3-7h)`.

| Taille | Plage | Exemples StockHub |
|--------|-------|-------------------|
| **XS** | ≤ 1h | Config, hotfix ponctuel, branch protection |
| **S** | 1–3h | Endpoint simple, fix isolé, migration Prisma mineure |
| **M** | 3–7h | Feature complète avec tests, refactoring ciblé |
| **L** | 7–15h | Feature complexe multi-couches DDD, intégration Azure |
| **XL** | 15h+ | Spike IA, architecture transverse, bloc RNCP complet |

> Les estimations sont des ordres de grandeur, pas des engagements. Elles supposent des sessions focalisées sans interruption. Les plages horaires du `docs/ROADMAP-GLOBAL.md` et du GitHub Project utilisent le même référentiel.

---

## Règle de complétude d'une issue

Avant de soumettre une issue, vérifier que le board dispose de :

| Champ | Obligatoire |
|-------|-------------|
| Label scope (`back`) | ✅ |
| Label type (`bug`, `enhancement`, etc.) | ✅ |
| Label priorité (P0–P4) | ✅ |
| Champ "Priorité" du board | ✅ |
| Champ "Estimation" du board | ✅ |
| Association au GitHub Project | ✅ |
| Milestone (si applicable) | Selon la phase |
