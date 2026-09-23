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

> Structure corrigée le 24/09/2026 contre le code réel — l'ancienne version
> de ce bloc (dossiers `entities/`, `application/`) ne correspondait plus
> à l'arborescence actuelle.

Le backend suit une architecture **DDD (Domain-Driven Design)** avec séparation claire des responsabilités, organisée par domaine métier plutôt que par couche CQRS explicite :

```
src/
├── domain/                  # Logique métier pure, par domaine
│   ├── stock-management/    # visualization/ (lecture), manipulation/ (écriture)
│   ├── prediction/          # StockPredictionService, repositories
│   ├── ai/                  # IAIService, prompts
│   ├── user/                # UserService, repositories
│   └── authorization/       # règles d'accès, collaboration
├── infrastructure/          # Adaptateurs techniques (Prisma, HTTP), un dossier par domaine
├── authentication/          # Middleware Azure AD B2C
├── authorization/           # Middleware d'autorisation (voir ADR-019/020)
└── api/
    ├── controllers/
    ├── dto/ (+ mappers/)
    ├── routes/               # /api/v1 et /api/v2
    └── types/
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

## Diagrammes (C4 + UML)

> Ajoutés le 24/09/2026, modélisés à partir du code réel (`prisma/schema.prisma`,
> `src/domain/`, `src/api/controllers/StockSuggestionsController.ts`) — pas
> inventés. Notation [C4](https://mermaid.js.org/syntax/c4.html) pour le
> contexte et les conteneurs, UML classique pour les classes et la séquence.

### Contexte système (C4 niveau 1)

```mermaid
C4Context
  title StockHub — Contexte système
  Person(user, "Utilisateur", "Membre du foyer, gère les stocks familiaux")
  System(stockhub, "StockHub", "Gestion de stock familial : alimentaire + matériel créatif")
  System_Ext(azureb2c, "Azure AD B2C", "Authentification OAuth2 (JWT)")
  System_Ext(openrouter, "OpenRouter / Mistral", "Suggestions IA sur les prédictions de rupture")
  System_Ext(mysql, "Azure MySQL", "Persistance prod, Aiven MySQL en staging")

  Rel(user, stockhub, "Consulte et gère ses stocks", "HTTPS")
  Rel(stockhub, azureb2c, "Authentifie", "OAuth2/JWT")
  Rel(stockhub, openrouter, "Demande des suggestions", "HTTPS/JSON")
  Rel(stockhub, mysql, "Lit/écrit", "Prisma")
```

### Conteneurs (C4 niveau 2)

```mermaid
C4Container
  title StockHub — Conteneurs
  Person(user, "Utilisateur")

  System_Boundary(stockhub, "StockHub") {
    Container(front, "Frontend SPA", "React 19, TypeScript, Vite", "UI, CSR, déployée sur Vercel")
    Container(back, "Backend API", "Node.js, Express, DDD", "REST /api/v1 et /api/v2, déployé sur Azure App Service")
    ContainerDb(db, "Base de données", "MySQL (Azure Flexible Server)", "Stocks, items, historique, prédictions, utilisateurs")
    Container(ds, "Design System", "Lit / Web Components (npm)", "18 composants sh-*, consommé au build par le front")
  }

  System_Ext(azureb2c, "Azure AD B2C")
  System_Ext(openrouter, "OpenRouter / Mistral")

  Rel(user, front, "Utilise", "HTTPS")
  Rel(front, back, "Appelle", "REST, Bearer JWT")
  Rel(front, ds, "Importe les composants", "build-time")
  Rel(front, azureb2c, "Authentifie (MSAL)", "OAuth2 PKCE")
  Rel(back, azureb2c, "Vérifie les tokens", "OAuth2/JWT")
  Rel(back, db, "Lit/écrit", "Prisma")
  Rel(back, openrouter, "Génère des suggestions", "HTTPS/JSON")
```

### Composants backend (C4 niveau 3)

Zoom sur le flux `GET /api/v2/stocks/:stockId/suggestions`, le plus représentatif de la couche domaine :

```mermaid
C4Component
  title StockHub Backend — Composants (flux suggestions IA)
  Container_Boundary(back, "Backend API") {
    Component(controller, "StockSuggestionsController", "api/controllers", "Orchestration HTTP de GET /suggestions")
    Component(userSvc, "UserService", "domain/user/services", "Conversion OID Azure vers userId interne")
    Component(visuRepo, "IStockVisualizationRepository", "domain/stock-management/visualization", "Lecture des items d'un stock")
    Component(predSvc, "StockPredictionService", "domain/prediction/services", "Calcul déterministe : avgDailyConsumption, daysUntilEmpty, trend")
    Component(predRepo, "IPredictionRepository", "domain/prediction/repositories", "Cache des prédictions et suggestions IA (TTL 24h)")
    Component(aiSvc, "IAIService", "domain/ai", "Génération de suggestions via LLM")
  }
  ContainerDb(db, "MySQL", "via Prisma")
  System_Ext(openrouter, "OpenRouter / Mistral")

  Rel(controller, userSvc, "Résout l'utilisateur")
  Rel(controller, visuRepo, "Récupère les items")
  Rel(controller, predRepo, "Lit le cache")
  Rel(controller, predSvc, "Calcule si absent")
  Rel(controller, aiSvc, "Appelle si cache expiré")
  Rel(visuRepo, db, "Prisma")
  Rel(predRepo, db, "Prisma")
  Rel(aiSvc, openrouter, "HTTPS/JSON")
```

### Classes — domaine métier

D'après `prisma/schema.prisma` (`stockhub_back`) :

```mermaid
classDiagram
  class User {
    +int id
    +string email
  }
  class Stock {
    +int id
    +string label
    +string description
    +string category
  }
  class Item {
    +int id
    +string label
    +int quantity
    +int minimumStock
    +DateTime expiresAt
  }
  class ItemHistory {
    +int id
    +int oldQuantity
    +int newQuantity
    +string changeType
    +DateTime changedAt
  }
  class StockPrediction {
    +int id
    +int daysUntilEmpty
    +float avgDailyConsumption
    +string trend
    +int recommendedRestock
    +bool simulatedFallback
    +Json aiSuggestions
  }
  class StockCollaborator {
    +StockRole role
    +DateTime grantedAt
  }
  class ItemContribution {
    +int suggestedQuantity
    +ContributionStatus status
  }
  class Family {
    +int id
    +string name
  }
  class FamilyMember {
    +FamilyRole role
  }

  User "1" --> "*" Stock : owns
  User "1" --> "*" StockCollaborator : collaborates
  User "1" --> "*" FamilyMember : belongs to
  Stock "1" --> "*" Item : contains
  Stock "1" --> "*" StockCollaborator : shared with
  Stock "1" --> "*" ItemContribution : receives
  Item "1" --> "*" ItemHistory : tracks
  Item "1" --> "*" StockPrediction : predicts
  Item "1" --> "*" ItemContribution : suggested for
  Family "1" --> "*" FamilyMember : groups
```

### Séquence — suggestions IA d'un stock

D'après `StockSuggestionsController.getStockSuggestions` (`stockhub_back`) :

```mermaid
sequenceDiagram
  actor U as Utilisateur
  participant F as Frontend (useSuggestions)
  participant C as StockSuggestionsController
  participant US as UserService
  participant VR as VisualizationRepository
  participant PR as PredictionRepository
  participant PS as StockPredictionService
  participant AI as AIService (OpenRouter)

  U->>F: Ouvre le détail d'un stock
  F->>C: GET /api/v2/stocks/:stockId/suggestions
  C->>US: convertOIDtoUserID(OID)
  US-->>C: userId
  C->>VR: getStockItems(stockId, userId)
  VR-->>C: items[]
  C->>C: filtre les items à risque
  alt aucun item à risque
    C-->>F: 200 []
  else items à risque
    loop pour chaque item à risque
      C->>PR: getLatest(itemId)
      alt prédiction absente
        C->>PS: computeAndSave(itemId, quantity, minimumStock)
        PS-->>C: prédiction
      end
      C->>PR: getCachedAISuggestions(itemId)
      PR-->>C: cache ou vide
    end
    alt cache de moins de 24h pour tous les items
      C-->>F: 200 suggestions depuis le cache
    else cache absent ou expiré
      C->>AI: generateSuggestions(contexte)
      AI-->>C: suggestions
      C->>PR: saveAISuggestions(itemId, suggestions)
      C-->>F: 200 suggestions
    end
  end
  F-->>U: Affiche AIAlertBannerWrapper
```

---

## Sécurité

- **Authentification** : Azure AD B2C avec tokens JWT OAuth2
- **Toutes les routes API** protégées par middleware Bearer Token
- **0 vulnérabilité npm** critique sur les dépendances (`security-audit` bloquant en CI)
- **4 alertes CodeQL sévérité haute ouvertes**, non triées depuis février 2026 (`scripts/serve-metrics.mjs`, outillage de reporting, pas le code applicatif) — voir `docs/8-RNCP-CHECKLIST.md` § C2.2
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
