# 🚀 CI/CD & Déploiement — StockHub V2

## Vue d'ensemble des pipelines

Chaque repository dispose de son propre pipeline GitHub Actions, et tous partagent la même philosophie : **aucun code ne peut atterrir en production sans passer par une série de vérifications automatisées**.

---

## Frontend — stockHub_V2_front

### Workflow CI (chaque PR et push)

```yaml
Jobs :
├── quality        # TypeScript + ESLint + Knip
├── test           # Tests Vitest
├── build          # Build Vite de production
└── lighthouse-ci  # Score performance surveillé (seuil 90+)
```

### Déploiement (branche main)

```
git push main
    ↓
GitHub Actions : quality + test + build ✅
    ↓
Azure Static Web Apps : déploiement automatique
    ↓
https://brave-field-03611eb03.5.azurestaticapps.net ✅
```

### Workflow E2E Playwright (séparé, pas sur chaque push)

```yaml
.github/workflows/e2e-frontend.yml
Déclenchement : workflow_dispatch (manuel) OU cron lundi 6h UTC
Cible : staging Vercel (branche `staging`, backend de test), jamais la production
Étapes :
├── npx playwright install --with-deps chromium
└── npm run test:e2e   # login réel Azure B2C + workflows (voir docs/E2E_TESTS_GUIDE.md)
Secrets requis : AZURE_TEST_USERNAME, AZURE_TEST_PASSWORD
```

Volontairement hors du pipeline CI principal — un vrai login réseau contre
Azure B2C sur chaque PR ajouterait latence et fragilité. Voir [ADR-011](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-011-playwright-auth-reelle.md).

### Git Hooks locaux (Husky)

```bash
# Pre-commit (~10s)
lint-staged    # Prettier + ESLint sur fichiers modifiés uniquement
tsc --noEmit   # Vérification TypeScript

# Pre-push (~20s)
vitest run     # Vitest
knip           # Code mort
vite build     # Build vérifié
```

---

## Design System — stockhub_design_system

### Workflow CI

```
feature branch push → Build + Tests Playwright + Audit conventions
        ↓
    Ouvre PR      → + Chromatic visual regression
        ↓
  Merge master    → + Lighthouse audit (24+ stories)
                       + Update badge accessibilité automatique
                       + Deploy GitHub Pages (rapport Lighthouse)
```

---

## Backend — stockhub_back

### Workflow CI (4 jobs)

```
continuous-integration  → toutes les branches (push + PR)
    ├── tsc --noEmit
    ├── npm run lint
    └── npm run test:unit (Jest)

security-audit          → toutes les branches (push + PR)
    └── npm audit --audit-level=high (bloque si high/critical)

e2e-tests               → workflow_dispatch + cron hebdomadaire (lundi 6h UTC)
    ├── MySQL 8.0 sidecar
    ├── prisma migrate deploy + npm run db:seed
    ├── npm run build (Webpack → dist/index.js)
    ├── node dist/index.js &
    ├── wait-on /api-docs.json (60s)
    └── npm run test:e2e (Playwright + Azure B2C ROPC)

deploy-to-staging       → workflow_dispatch uniquement
    └── curl Render deploy hook

build-and-deploy        → push sur main uniquement (concurrence sérialisée — pas de 409 Azure)
    └── Azure App Service (zip deploy)
```

### Déploiement Backend

```
git push main
    ↓
continuous-integration ✅
    ↓
npm run build (Webpack)
    ↓
zip release (dist/ + node_modules/ + prisma/)
    ↓
Azure App Service — deploy
    ↓
https://stockhub-back-bqf8e6fbf6dzd6gs.westeurope-01.azurewebsites.net ✅
```

---

## Environnements

> Documentation complète : **[[Environnements]]**

| Environnement | Frontend | Backend |
|---|---|---|
| **Local** | `localhost:5173` | `localhost:3006` (Docker) |
| **Staging** | Vercel — branche `staging` | Render.com |
| **Production** | Azure Static Web Apps | Azure App Service |

### Infrastructure Backend

| Service | Usage |
|---|---|
| Azure App Service F1 | Backend Node.js (zip deploy) |
| Azure MySQL Flexible Server | Base de données production |
| Azure AD B2C | Authentification OAuth2 (PKCE + ROPC) |
| Application Insights | Monitoring et logs |
| Render.com | Backend staging (branche `staging`) |
| Aiven MySQL | Base de données staging |

> ⚠️ **Azure App Service plan F1** : quota 60 min CPU/jour.
> `npm run azure:stop` après les tests, `npm run azure:start` avant.

### Variables d'environnement

**Frontend** (`.env.local`) :
```env
VITE_API_URL=https://...azurewebsites.net
VITE_AZURE_CLIENT_ID=...
VITE_AZURE_TENANT_ID=...
```

**Backend** — voir `docs/technical/environments-setup.md` pour la liste complète par environnement.

---

## Stratégie de branches

| Branche | Usage | Déploiement |
|---|---|---|
| `main` | Code stable, production | ✅ Auto (Azure Static Web Apps et Azure App Service) |
| `staging` | Validation pre-prod | Front : Vercel, en réparation (#314). Le backend de test Render suit `main` |
| `feat/XX-description` | Développement | ❌ |
| `fix/XX-description` | Corrections | ❌ |

---

## Sécurité des dépendances

**Dependabot** est activé sur le repo backend (depuis juin 2026). Il ouvre automatiquement des PRs de sécurité quand une vulnérabilité est détectée dans une dépendance directe ou transitive.

- Alertes et PRs auto : `Settings → Security → Dependabot`
- Le job `security-audit` dans la CI (`npm audit --audit-level=high`) bloque tout merge si une vulnérabilité high ou critical est présente

---

## Release et versioning

**Frontend** : Release Please automatique génère les releases GitHub et met à jour `CHANGELOG.md` à chaque merge sur main.

**Backend** : Release Please — version actuelle `v2.11.0`

**Design System** : Release Please automatique (depuis mars 2026, branche `master`) — version courante consultable dans le [CHANGELOG du DS](https://github.com/SandrineCipolla/stockhub_design_system/blob/master/CHANGELOG.md)

---

## Monitoring Production

| Service | Usage |
|---|---|
| Azure Application Insights | Logs backend, traces, erreurs |
| Vercel Analytics | Performance frontend, visites |
| Lighthouse CI | Score performance automatique |
| Chromatic | Régression visuelle Design System |

---

*← [[Qualite-et-Metriques]] · [[Architecture-Decision-Records]] → · [[Home]] →*
