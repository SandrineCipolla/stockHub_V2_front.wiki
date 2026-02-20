# 📊 Qualité & Métriques — StockHub V2

## Tableau de bord qualité (Décembre 2025)

| Indicateur | Score | Objectif | Outil |
|---|---|---|---|
| Performance Lighthouse | **99/100** ✅ | > 85 | Lighthouse CI |
| Accessibilité WCAG AA | **96/100** ✅ | > 95 | axe-core |
| SEO Lighthouse | **90+/100** ✅ | > 90 | Lighthouse |
| EcoIndex | **Grade A** ✅ | Grade C+ | GreenIT |
| Couverture tests (global) | **93.3%** ✅ | > 80% | Vitest Coverage |
| Coverage composants | **90-98%** ✅ | — | Vitest |
| Tests passants | **464** ✅ | — | Vitest |
| Vulnérabilités npm | **0** ✅ | 0 critique | npm audit |
| Erreurs TypeScript | **0** ✅ | 0 | tsc --noEmit |
| Bundle size | **113.99 KB** gzippé | — | Vite |
| Build time | **~5s** | — | Vite |
| Tests execution | **~13s** | — | Vitest |

---

## Frontend (stockHub_V2_front)

### Lighthouse (Vercel production)

```
Performance   : 99/100  ⚡
Accessibility : 96/100  ♿
SEO           : 90+/100 🔍
Best Practices: ✅
```

**Rapport GitHub Pages** : [sandrinecipolla.github.io/stockHub_V2_front](https://sandrinecipolla.github.io/stockHub_V2_front/)

### Couverture des tests

```
Global coverage : 93.3%  (objectif 80%, dépassé de +13.3%)
Composants UI   : 90-98%
Hooks           : 97%
Utils           : 96%
```

**Détail par fichier** : `npm run test:coverage` génère un rapport HTML dans `coverage/`

### Accessibilité WCAG 2.1 AA (100% conforme)

- Navigation clavier complète — focus visible sur tous les éléments interactifs
- Contrastes validés (ratio 3.19:1 à 8.76:1)
- Attributs ARIA appropriés sur tous les composants
- Structure HTML sémantique
- Tests daltonisme : protanopie, deutéranopie, tritanopie, achromatopsie
- Support `prefers-reduced-motion` pour les animations Framer Motion
- Screen readers testés : NVDA, JAWS

### Éco-conception

- **Optimisation images** : formats modernes, lazy loading
- **CSS purge** : TailwindCSS élimine les classes inutilisées
- **Tree shaking** : Vite + ESM pour éliminer le code mort
- **Bundle** : 113.99 KB gzippé (score EcoIndex Grade A)

---

## Design System (stockhub_design_system)

| Indicateur | Score |
|---|---|
| Accessibilité Lighthouse | **99/100** |
| WCAG AA | **100% conforme** |
| Tests d'interaction | **44 tests** (9 composants) |
| Composants documentés | **18/18** |

**Rapport Lighthouse DS** : [sandrinecipolla.github.io/stockhub_design_system](https://sandrinecipolla.github.io/stockhub_design_system/)

---

## Backend (stockhub_back)

| Indicateur | Statut |
|---|---|
| Architecture DDD validée | ✅ |
| Tests TDD entités métier | ✅ |
| Sécurité API (0 route non protégée) | ✅ |
| Index SQL optimisés | ✅ |

---

## Commandes d'audit

```bash
# Frontend — audit complet
npm run audit:full           # Lighthouse + FPS + A11y + WCAG

# Tests avec couverture détaillée
npm run test:coverage        # Rapport HTML dans /coverage

# Lighthouse CLI
npm i -g lighthouse
lighthouse http://localhost:5173 --output html --output-path ./report.html

# Analyse bundle Vite
npm run build -- --analyze

# Détection code mort
npm run clean:deadcode       # Knip

# Audit accessibilité spécifique
npm run audit:a11y           # Reduced Motion
npm run audit:daltonisme     # Types de daltonisme
npm run audit:risk-levels    # Contrastes WCAG Risk Levels

# Audit npm security
npm audit                    # 0 vulnérabilité critique attendu
```

---

## Pratiques de qualité

### Code
- **TypeScript strict** : `strict: true`, 0 erreur, 0 `any` non justifié
- **ESLint** : 0 warning, règles TypeScript strictes
- **Prettier** : formatage automatique (pre-commit hook)
- **Knip** : détection et suppression du code mort (pre-push hook)

### Tests
- Structure **BDD** : `describe("Given") / describe("When") / it("Then")`
- **Fixtures centralisées** dans `test/fixtures/` — zéro duplication
- **Factory functions** : `createMockStock()`, `createMockUseStocks()`
- Tests **déterministes** : pas de `Math.random()`, pas de `Date.now()` non mocké

### Process
- **Husky pre-commit** : lint-staged + TypeScript (~10s)
- **Husky pre-push** : tests + Knip + build (~20s)
- **GitHub Actions** : pipeline complet sur chaque PR
- **Conventional Commits** : `feat:`, `fix:`, `docs:`, `refactor:`, `test:`

---

*← [[Frontend-Guide]] · [[CICD-et-Deploiement]] → · [[Home]] →*
