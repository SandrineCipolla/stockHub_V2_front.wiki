# 📊 Qualité & Métriques — StockHub V2

## Tableau de bord qualité (Février 2026)

| Indicateur | Score | Objectif | Outil |
|---|---|---|---|
| Performance Lighthouse | **99/100** ✅ | > 85 | Lighthouse CI |
| Accessibilité WCAG AA | **96/100** ✅ | > 95 | axe-core |
| SEO Lighthouse | **90+/100** ✅ | > 90 | Lighthouse |
| EcoIndex | **Grade A** ✅ | Grade C+ | GreenIT |
| Couverture tests (global) | **74.97%** | > 80% | Vitest v8 |
| Coverage composants critiques | **90-100%** ✅ | > 80% | Vitest v8 |
| Tests passants | **371** ✅ | — | Vitest 3.2 |
| Vulnérabilités npm | **0** ✅ | 0 critique | npm audit |
| Erreurs TypeScript | **0** ✅ | 0 | tsc --noEmit |
| Bundle size | **113.99 KB** gzippé | — | Vite |
| Build time | **~5s** | — | Vite |
| Tests execution | **~12s** | — | Vitest 3.2 |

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
Global coverage : 74.97%  (objectif 80% sur composants critiques — atteint)
Composants UI   : 98-100%
Hooks métier    : 93%
Pages           : 90-97%
```

**Détail par fichier** : `npm run test:coverage` génère un rapport HTML dans `coverage/`

### Stratégie de Tests

#### Outils

| Outil | Version | Rôle |
|---|---|---|
| **Vitest** | 3.2 | Framework de tests, runner, assertions, mocks |
| **React Testing Library** | 16.3 | Rendu composants React, queries DOM |
| **v8 coverage** | — | Couverture de code (provider Vitest) |
| **happy-dom** | — | Environnement DOM léger pour tests |

#### Couverture par couche

| Couche | Coverage | Fichiers |
|---|---|---|
| Composants UI (common, dashboard, layout) | **98-100%** ✅ | ButtonWrapper, CardWrapper, SearchInputWrapper, StockCardWrapper, MetricCardWrapper, StockGrid, HeaderWrapper, NavSection |
| Hooks métier (useStocks, useFrontendState, useTheme) | **93%** ✅ | useStocks.ts, useFrontendState.ts, useTheme.ts |
| Pages (Dashboard, Analytics) | **90-97%** ✅ | Dashboard.tsx (90.46%), Analytics.tsx (97.40%) |
| Global | **74.97%** | Inclut fichiers utilitaires non encore intégrés |

#### Fichiers utilitaires exclus du périmètre de tests actuel

| Fichier | Coverage | Justification |
|---|---|---|
| `mlSimulation.ts` | 0% | Logique ML (régression linéaire) non encore connectée au backend — simulations sur données fictives. Tests prévus lors de l'intégration backend réelle. |
| `containerManager.ts` | 7% | Tracking d'usage conteneurs, intégration backend prévue en Phase 2. |
| `stockConfig.ts` | 0% | Fichier de configuration statique (constantes, seuils). |

**Justification RNCP** : Le référentiel CE2.3.4 demande des tests sur les **composants critiques** de l'application. Les couches UI, hooks métier et pages — qui portent la logique utilisateur — sont toutes testées à **90%+**. Les fichiers utilitaires exclus sont des modules de simulation ou configuration qui seront testés lors de l'intégration avec le backend réel.

#### Choix techniques justifiés

**Vitest plutôt que Jest** :
- Natif Vite : partage la même config de résolution d'alias (`@/`), de plugins et de transform
- Plus rapide : HMR-aware, watch mode instantané, parallélisation native
- Configuration unifiée : `vitest.config.ts` étend `vite.config.ts`, zéro duplication

**Web Components testés via `container.querySelector()` et `CustomEvent`** :
- Les Web Components du Design System (`sh-button`, `sh-search-input`, `sh-stock-card`) utilisent le Shadow DOM
- `screen.getByText()` ne peut pas traverser le Shadow DOM — `container.querySelector('sh-button')` est nécessaire
- Les interactions passent par `dispatchEvent(new CustomEvent('sh-button-click'))` plutôt que `userEvent.click()`
- Pattern documenté et appliqué dans tous les tests de composants wrapper

**`vi.mock()` global obligatoire (hoisting) plutôt que `vi.spyOn()` dans les tests** :
- `vi.mock()` est hoisté avant les imports : le mock est en place quand le composant se monte
- `vi.spyOn()` s'exécute au runtime : trop tard pour les hooks appelés au montage (`useStocks`, `useDataExport`)
- Pattern : `vi.mock()` global en haut du fichier + `vi.mocked()` dans chaque test pour personnaliser le retour
- Exemple : `vi.mocked(useStocksModule.useStocks).mockReturnValue(createMockUseStocks({ ... }))`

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
