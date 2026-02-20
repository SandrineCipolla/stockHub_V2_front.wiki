# 🚀 CI/CD & Déploiement — StockHub V2

## Vue d'ensemble des pipelines

Chaque repository dispose de son propre pipeline GitHub Actions, et tous partagent la même philosophie : **aucun code ne peut atterrir en production sans passer par une série de vérifications automatisées**.

---

## Frontend — stockHub_V2_front

### Workflow CI (chaque PR et push)

```yaml
Jobs :
├── quality        # TypeScript + ESLint + Knip
├── test           # 464 tests Vitest
├── build          # Build Vite de production
└── lighthouse-ci  # Score performance surveillé (seuil 90+)
```

### Déploiement (branche main)

```
git push main
    ↓
GitHub Actions : quality + test + build ✅
    ↓
Vercel : déploiement automatique
    ↓
https://stock-hub-v2-front.vercel.app ✅
```

**Configuration Vercel** (`vercel.json`) :
```json
{
  "rewrites": [{ "source": "/(.*)", "destination": "/" }]
}
```
(SPA routing — toutes les routes renvoient vers `index.html`)

### Git Hooks locaux (Husky)

```bash
# Pre-commit (~10s)
lint-staged    # Prettier + ESLint sur fichiers modifiés uniquement
tsc --noEmit   # Vérification TypeScript

# Pre-push (~20s)
vitest run     # 464 tests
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

**Chromatic** : chaque PR génère une URL de preview pour review visuelle des composants. Détecte automatiquement les changements visuels entre versions.

**GitHub Pages** : rapport Lighthouse public à chaque push sur master.

---

## Backend — stockhub_back

### Workflow CI

```yaml
Jobs :
├── lint         # ESLint TypeScript
├── test         # Jest (TDD)
├── test:integration  # Supertest
└── build        # Compilation TypeScript
```

### Déploiement Azure

```
git push main
    ↓
GitHub Actions : lint + test + build ✅
    ↓
Docker build (Dockerfile)
    ↓
Azure Container Registry
    ↓
Azure App Service (restart automatique)
```

**Infrastructure Azure** :
- **Azure App Service** : Backend Node.js (container Docker)
- **Azure MySQL Flexible Server** : Base de données
- **Azure AD B2C** : Authentification (tokens JWT)
- **Application Insights** : Monitoring, logs, alertes

---

## Environnements

| Environnement | Frontend | Backend | Base de données |
|---|---|---|---|
| **Local** | `localhost:5173` | `localhost:3000` | MySQL Azure (démarrer manuellement) |
| **Production** | Vercel | Azure App Service | Azure MySQL |

### Variables d'environnement

**Frontend** (`.env.local`) :
```env
VITE_API_URL=https://...azurewebsites.net
VITE_AZURE_CLIENT_ID=...
VITE_AZURE_TENANT_ID=...
```

**Backend** (`.env`) :
```env
DATABASE_URL=mysql://user:pass@host/db
AZURE_CLIENT_ID=...
ALLOWED_ORIGINS=http://localhost:5173,...
```

---

## Stratégie de branches

| Branche | Usage | Déploiement |
|---|---|---|
| `main` | Code stable, production | ✅ Auto (Vercel / Azure) |
| `feature/xxx` | Développement | ❌ |
| `fix/xxx` | Corrections | ❌ |

Les PR vers `main` déclenchent le pipeline complet avant merge.

---

## Release et versioning

**Frontend** : Release Please automatique génère les releases GitHub et met à jour `CHANGELOG.md` à chaque merge sur main.

```
v1.5.1 (30 Dec 2025) — dernière release
```

**Design System** : Versioning manuel + `npm version patch|minor|major`

```
v1.3.1 — sh-stat-card UX improvements
```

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

