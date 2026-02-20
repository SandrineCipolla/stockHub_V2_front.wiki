# 🏗️ Architecture Globale — StockHub V2

## Vue d'ensemble du système

StockHub V2 est une application **full-stack** décomposée en trois repositories distincts qui communiquent via une API REST sécurisée.

```
┌─────────────────────────────────────────────────────┐
│                   Utilisateur                       │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS
┌──────────────────────▼──────────────────────────────┐
│          Frontend React 19 (Vercel)                  │
│   stockHub_V2_front  ·  TypeScript 5.8               │
│   TailwindCSS · Framer Motion · React Router         │
│   @stockhub/design-system v1.3.1                     │
└──────────────────────┬──────────────────────────────┘
                       │ REST API (Bearer JWT)
┌──────────────────────▼──────────────────────────────┐
│          Backend Node.js (Azure App Service)          │
│   stockhub_back  ·  Express · TypeScript              │
│   DDD + CQRS · Prisma ORM                            │
│   Azure B2C Authentication                           │
└──────────────────────┬──────────────────────────────┘
                       │ Prisma
┌──────────────────────▼──────────────────────────────┐
│        Azure MySQL Flexible Server                   │
│   users · stocks · items                            │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│         Design System (npm package)                  │
│   stockhub_design_system · Lit Element               │
│   18 Web Components · Storybook (Chromatic)          │
│   @stockhub/design-system                           │
└─────────────────────────────────────────────────────┘
```

---

## Stack technique

### Frontend
| Couche | Technologie | Version |
|---|---|---|
| Framework UI | React | 19.1.0 |
| Typage | TypeScript | 5.8.3 |
| Build | Vite | 6.4.1 |
| Styling | TailwindCSS | 3.4.1 |
| Animations | Framer Motion | 12.23.24 |
| Routing | React Router DOM | 7.9.5 |
| Design System | @stockhub/design-system | 1.3.1 |
| Tests | Vitest + Testing Library | — |
| Icônes | Lucide React | 0.517.0 |

### Backend
| Couche | Technologie |
|---|---|
| Runtime | Node.js + TypeScript |
| Framework | Express |
| ORM | Prisma |
| Base de données | MySQL (Azure) |
| Auth | Azure AD B2C (OAuth2 JWT) |
| Tests | Jest (TDD) |
| Conteneur | Docker |

### Design System
| Élément | Technologie |
|---|---|
| Web Components | Lit Element 5KB |
| Documentation | Storybook (Chromatic) |
| Tokens CSS | 150+ variables CSS |
| Tests visuels | Chromatic |
| CI/CD | GitHub Actions |

---

## Architecture Backend — Domain-Driven Design

Le backend suit une architecture **DDD (Domain-Driven Design)** avec séparation claire des responsabilités :

```
src/
├── domain/           # Entités métier pures
│   ├── entities/     # Stock, StockItem, Quantity
│   └── services/     # StockVisualizationService
├── application/      # Cas d'usage (CQRS)
│   ├── commands/     # Mutations (création, mise à jour)
│   └── queries/      # Lectures (visualisation)
├── infrastructure/   # Adaptateurs techniques
│   ├── repositories/ # Prisma (MySQL)
│   └── auth/         # Azure B2C middleware
└── api/              # Couche HTTP
    ├── controllers/
    └── routes/       # /api/v1 et /api/v2
```

**Deux versions d'API coexistent** :
- `/api/v1` — Architecture classique (création/mutation de stocks)
- `/api/v2` — Architecture DDD (visualisation, lecture optimisée)

---

## Architecture Frontend — Feature-based

```
src/
├── components/       # Composants réutilisables
├── contexts/         # React Context (Auth, Theme)
├── data/             # Données statiques / mocks
├── hooks/            # Hooks personnalisés (useStocks, useTheme...)
├── pages/            # Pages (Dashboard, StockDetail...)
├── types/            # Types TypeScript centralisés
└── utils/            # Utilitaires
```

**Décisions architecturales notables** :
- Types centralisés dans `src/types/index.ts` (zéro duplication)
- Fixtures de test séparées dans `test/fixtures/`
- Hooks métier isolés et testés indépendamment

---

## Architecture Design System — Atomic Design

```
src/components/
├── atoms/      (5)  → badge, icon, input, logo, text
├── molecules/  (7)  → button, card, metric-card, quantity-input,
│                       search-input, stat-card, status-badge
└── organisms/  (6)  → header, footer, page-header,
                        ia-alert-banner, stock-card, stock-prediction-card
```

Tous les composants utilisent le préfixe `sh-` et sont consommables en React ou en HTML natif via `@stockhub/design-system`.

---

## Sécurité

- **Authentification** : Azure AD B2C avec tokens JWT OAuth2
- **Toutes les routes API** protégées par middleware Bearer Token
- **0 vulnérabilité npm** (audité décembre 2025)
- **HTTPS** sur tous les environnements déployés

---

## Environnements

| Env | Frontend | Backend |
|---|---|---|
| Développement | `localhost:5173` | `localhost:3000` |
| Production | Vercel | Azure App Service |
| Design System | — | Chromatic (Storybook) |

---

*← [[Home]] · [[Frontend-Guide]] → · [[Backend-Guide]] →*
