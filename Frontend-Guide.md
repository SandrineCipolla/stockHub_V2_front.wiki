# ⚛️ Frontend Guide — stockHub_V2_front

**Repository** : [github.com/SandrineCipolla/stockHub_V2_front](https://github.com/SandrineCipolla/stockHub_V2_front)  
**Demo live** : [stock-hub-v2-front.vercel.app](https://stock-hub-v2-front.vercel.app)

---

## Prérequis & Installation

```bash
# Prérequis
Node.js >= 18.0.0
npm >= 8.0.0

# Clone et installation
git clone https://github.com/SandrineCipolla/stockHub_V2_front.git
cd stockHub_V2_front
npm install

# Variables d'environnement
cp .env.example .env.local
# Configurer VITE_API_URL, VITE_AZURE_CLIENT_ID, etc.

# Démarrage dev
npm run dev   # http://localhost:5173
```

---

## Structure du projet

```
stockHub_V2_front/
├── src/
│   ├── components/        # Composants réutilisables
│   ├── contexts/          # ThemeContext, AuthContext
│   ├── data/              # Données statiques / mocks
│   ├── hooks/             # useStocks, useTheme, useFrontendState...
│   ├── pages/             # LandingPage (public), Dashboard, StockDetailPage, Analytics, Privacy
│   ├── types/             # Types TypeScript centralisés
│   │   ├── index.ts       # Types métier (Stock, StockItem, StockStatus...)
│   │   ├── components.ts  # Props des composants
│   │   └── error.ts       # FrontendError, LoadingState
│   └── utils/             # Utilitaires purs
├── test/
│   └── fixtures/          # Mocks centralisés (stock, metric, user...)
├── documentation/         # Docs techniques internes
├── audits/scripts/        # Scripts Lighthouse, accessibilité, FPS
└── scripts/               # generate-sitemap.ts, etc.
```

---

## Authentification Azure AD B2C

L'authentification repose sur **MSAL Browser** (`@azure/msal-browser`) et **MSAL React** (`@azure/msal-react`).

### Fichiers clés

| Fichier | Rôle |
|---|---|
| `src/config/authConfig.ts` | Config MSAL : clientId, authority B2C, scopes, policies |
| `src/config/msalInstance.ts` | Singleton `PublicClientApplication` partagé |
| `src/main.tsx` | Initialisation MSAL + `MsalProvider` |
| `src/App.tsx` | Guard d'authentification (`useIsAuthenticated`) |
| `src/services/api/ConfigManager.ts` | Injection du Bearer token dans chaque requête API |

### Pattern singleton MSAL

L'instance MSAL est créée une seule fois dans `src/config/msalInstance.ts` et importée partout où elle est nécessaire. Cela garantit qu'il n'y a qu'une seule instance dans l'application (le système de modules ES assure le singleton naturellement).

```typescript
// src/config/msalInstance.ts
import { PublicClientApplication } from '@azure/msal-browser';
import { msalConfig } from './authConfig';

export const msalInstance = new PublicClientApplication(msalConfig);
```

### Flux d'authentification

```
Utilisateur non connecté
        │
        ▼
  <LoginScreen>  →  instance.loginRedirect(loginRequest)
                              │
                              ▼
                    Azure AD B2C (redirect)
                              │
                              ▼
                  Retour app → MSAL setActiveAccount
                              │
                              ▼
              useIsAuthenticated() → true → <Routes>
```

### Acquisition du token pour les appels API

`ConfigManager.getToken()` appelle `acquireTokenSilent` directement via le singleton, sans passer par `localStorage` :

```typescript
// src/services/api/ConfigManager.ts
const getToken = async (): Promise<string | null> => {
  const account = msalInstance.getActiveAccount();
  if (!account) return null;

  try {
    const response = await msalInstance.acquireTokenSilent({
      ...loginRequest,
      account,
    });
    return response.accessToken;
  } catch (error) {
    // Session B2C expirée → relance une authentification interactive
    if (error instanceof InteractionRequiredAuthError) {
      await msalInstance.acquireTokenRedirect({ ...loginRequest, account });
    }
    return null;
  }
};
```

Le token est automatiquement renouvelé par MSAL si nécessaire. Si la session B2C est expirée et que le renouvellement silencieux est impossible, `acquireTokenRedirect` redirige vers B2C.

### Guard d'authentification dans App.tsx

```tsx
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { instance, inProgress } = useMsal();
  const isAuthenticated = useIsAuthenticated();

  // Attendre la fin de l'initialisation MSAL (ex: restauration de session au refresh)
  if (inProgress !== InteractionStatus.None) {
    return <LoadingFallback />;
  }

  if (!isAuthenticated) {
    return (
      <LoginScreen
        onLogin={() => instance.loginRedirect(loginRequest)}
      />
    );
  }

  return <>{children}</>;
}
```

> **Pourquoi `inProgress` ?** Au refresh de page, MSAL restaure la session de façon asynchrone. Pendant ce temps, `useIsAuthenticated()` retourne temporairement `false` et provoquait une redirection vers le login. Le guard sur `inProgress !== InteractionStatus.None` attend la fin de l'initialisation avant de décider.

---
## Scripts disponibles

```bash
# Développement
npm run dev              # Serveur dev HMR
npm run build            # Build production
npm run preview          # Preview du build

# Qualité
npm run lint             # ESLint
npm run lint:fix         # Correction automatique
npm run format           # Prettier
npm run type-check       # TypeScript sans compilation

# Tests
npm run test             # Mode watch
npm run test:run         # Une passe
npm run test:coverage    # Coverage + rapport HTML

# CI (pipeline complet)
npm run ci:check         # quality + tests + build
npm run ci:quality       # TypeScript + ESLint + Knip
npm run ci:test          # Tests pour CI
npm run ci:build         # Build pour CI

# Audits
npm run audit:full       # Lighthouse + FPS + A11y + WCAG
npm run audit:a11y       # Accessibilité (Reduced Motion)
npm run audit:fps        # Performance animations 60fps
npm run audit:daltonisme # Tests daltonisme
```

---

## Gestion des données — Règles importantes

### Pas de données mockées en fallback

`useStocks.ts` communique **uniquement avec le backend réel** via `StocksAPI`. Il n'y a aucune donnée fictive utilisée comme fallback silencieux.

**Comportement attendu selon l'état de la BDD :**

| État | Comportement UI |
|---|---|
| BDD avec données | Dashboard affiche les stocks |
| BDD vide | Dashboard affiche une liste vide |
| API inaccessible | Erreur explicite remontée à l'UI |

### Ce qui a été supprimé (et pourquoi)

Avant la PR `feat/backend-integration`, deux problèmes existaient dans `useStocks.ts` :

**1. Données mockées comme valeur initiale**
```ts
// ❌ Avant — 7 stocks fictifs s'affichaient au chargement
useLocalStorageState<Stock[]>('stocks', stockData)

// ✅ Après — état vide, les vraies données viennent de l'API
useLocalStorageState<Stock[]>('stocks', [])
```

**2. Fallback silencieux sur les mocks**
```ts
// ❌ Avant — l'erreur API était avalée, les mocks s'affichaient
if (stocks && stocks.length > 0) {
  return stocks; // retournait stockData sans aucune erreur visible
}

// ✅ Après — l'erreur remonte proprement
throw createFrontendError('network', 'Impossible de charger les stocks depuis le serveur');
```

Le fichier `src/data/stockData.ts` (7 stocks de peinture/couture) a été supprimé.

### Données de test — Seeds Prisma (à venir)

Pour disposer de données réalistes sans saisie manuelle, des seeds Prisma seront mis en place dans le cadre de l'environnement staging (issue #93) :

```bash
npx prisma db seed   # peuple la BDD avec des données de test
```

Voir issue [#93 — feat: mettre en place un environnement staging](https://github.com/SandrineCipolla/stockHub_V2_front/issues/93).

---

## Gestion des items — StockDetailPage

### Vue détaillée d'un stock

La page `StockDetailPage` (`src/pages/StockDetailPage.tsx`) affiche le détail d'un stock et permet de gérer ses items.

Elle combine deux hooks :
- `useStockDetail(stockId)` — chargement des données du stock + items agrégés
- `useItems(stockId)` — mutations CRUD sur les items (add, update, delete)

### Vue responsive : cards mobile + tableau desktop

Depuis juin 2026, la page utilise un **dual-view CSS** :

- **Mobile (`< md`)** : `ItemMobileCard` — cards empilées avec actions visibles directement (pas de hover requis)
- **Desktop (`≥ md`)** : tableau HTML paginé — conservé intact

Le switch est purement CSS (`md:hidden` / `hidden md:block`). Les deux vues partagent le même state `editingQuantityId`.

```tsx
// src/components/items/ItemMobileCard.tsx
<ItemMobileCard
  item={item}
  myRole={myRole}
  editingQuantityId={editingQuantityId}
  setEditingQuantityId={setEditingQuantityId}
  onUpdateQuantity={handleUpdateQuantity}
  onEdit={setEditingItem}
  onDelete={handleDeleteItem}
  onContribute={setContributingItem}
  ...
/>
```

Voir [ADR-010](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-010-items-responsive-dual-view.md) pour les détails et contraintes.

### Fonctionnalités

| Feature | Détail |
|---|---|
| Table paginée (desktop) | 20 items par page, navigation Précédent/Suivant |
| Cards empilées (mobile) | `ItemMobileCard` — un item = une card avec toutes les infos et actions |
| Filter chips | Tous / Rupture / Critique / Stock bas / OK |
| Edition inline | Clic/tap sur la quantité → input ; blur/Entrée → `updateItem` ; Escape → annule |
| ItemFormModal | Modale create (avec quantité initiale) ou edit (sans quantité) |
| Prédictions IA | Section accordéon repliée par défaut, affiche le count d'alertes |
| Colonne "Mise à jour" | Date relative de la dernière modif par item (heure si J+0 / Hier / Il y a X j) |
| Bannière lecture seule | Affichée pour le rôle VIEWER — informe qu'il n'a pas les droits de modification |
| Actions par rôle | VIEWER → lecture seule · VIEWER_CONTRIBUTOR → bouton "Signaler" · OWNER/EDITOR → +/- inline |

### Logique de statut des items

Le statut est calculé côté client par `getItemStatus(item)` :

| Condition | Statut |
|---|---|
| `quantity > minimumStock` | OK (optimal) |
| `quantity === minimumStock` | Stock bas — à la limite, une utilisation = rupture |
| `0 < quantity < minimumStock` | Critique — en-dessous du minimum |
| `quantity === 0` | Rupture |

### Composants

- `src/components/items/ItemMobileCard.tsx` — card mobile pour un item (vue responsive, juin 2026)
- `src/components/items/ItemFormModal.tsx` — modale create/edit item (label, description, stock minimum, quantité initiale en create)
- `src/components/stocks/StockFormModal.tsx` — modale create/edit stock (label, description, catégorie)

### API Items

Endpoints : `GET|POST /api/v2/stocks/:stockId/items` et `PATCH|DELETE /api/v2/stocks/:stockId/items/:itemId`

```typescript
// UpdateItemData — tous les champs sont optionnels
interface UpdateItemData {
  quantity?: number;
  label?: string;
  description?: string;
  minimumStock?: number;
}
```

---

## Tests

### Métriques & Qualité
Les métriques de couverture, nombre de tests et résultats d'exécution sont mis à jour dynamiquement à chaque push sur la CI. Voir les badges sur [README.md](https://github.com/SandrineCipolla/stockHub_V2_front#readme).

### Architecture des tests

```
test/
├── fixtures/
│   ├── stock.ts          # Mocks stocks (createMockStock, stockHubUseCases)
│   ├── metric.ts         # Métriques dashboard
│   ├── badge.ts          # Variantes badges
│   ├── button.ts         # Cas d'usage boutons
│   ├── card.ts           # Cartes conteneurs
│   ├── input.ts          # Champs, validation
│   ├── navigation.ts     # Liens, breadcrumb
│   ├── user.ts           # Données utilisateur
│   ├── notification.ts   # Notifications
│   ├── localStorage.ts   # createLocalStorageMock()
│   └── hooks.ts          # createMockUseStocks, createMockUseTheme...
```

Les tests suivent la convention **BDD** (Given/When/Then) et utilisent les fixtures pour éviter toute duplication.

```typescript
// Exemple de test avec fixture
import { createMockStock } from '../fixtures/stock'

describe('StockCard', () => {
  it('affiche le statut critical en rouge', () => {
    const stock = createMockStock({ status: 'critical', quantity: 0 })
    render(<StockCard stock={stock} />)
    expect(screen.getByTestId('status-badge')).toHaveClass('critical')
  })
})
```

### Git Hooks (Husky)

**Pre-commit (~10s)** : Prettier + ESLint sur fichiers modifiés + TypeScript  
**Pre-push (~20s)** : Vitest + Knip (code mort) + Build

---

## Collaboration & Rôles (Avril 2026)

### Accès partagé

Les utilisateurs invités via `stock_collaborators` peuvent accéder à la page de détail du stock. L'accès est contrôlé par le rôle :

| Rôle | Droits |
|---|---|
| `OWNER` | Lecture + modification + suppression + gestion collaborateurs |
| `EDITOR` | Lecture + modification des items |
| `VIEWER` | Lecture seule — bannière informative affichée |
| `VIEWER_CONTRIBUTOR` | Lecture + soumission de contributions (suggestions de quantité) |

### Notifications

Le composant `<HeaderWrapper notificationCount={n} />` affiche un badge sur la cloche avec le nombre de contributions PENDING concernant l'utilisateur (hook `usePendingContributionsCount`).

**Scope du compteur** : contributions en attente sur les stocks dont l'utilisateur est OWNER + contributions que l'utilisateur a lui-même soumises.

**Endpoint** : `GET /api/v2/contributions/pending-count` → `{ count: number }`

### Navigation par carte

Les cards de stock (`<sh-stock-card>`) sont cliquables dans leur ensemble pour naviguer vers le détail. Le bouton "Détails" a été supprimé (design system v1.3.3, prop `hide-details`).

---

## Fonctionnalités principales

### Système de statuts de stock (5 états)
| Statut | Couleur | Icône | Comportement |
|---|---|---|---|
| `optimal` | Vert | CheckCircle | — |
| `low` | Orange | AlertCircle | — |
| `critical` | Rouge | AlertTriangle | Animation pulse |
| `out-of-stock` | Gris | XCircle | Animation pulse |
| `overstocked` | Bleu | TrendingUp | — |

### IA Business Intelligence
- **SmartSuggestions** : Recommandations basées sur l'historique
- **Prédictions ML** : Alertes de rupture avec niveau de confiance
- **Niveaux de risque** : Critical / Low / Optimal avec codes couleur


---

## Prédictions & Historique Backend (Mars 2026)

### Contexte

La `StockDetailPage` intègre les endpoints backend de prédiction et d'historique de consommation. Si le backend est disponible, les prédictions utilisent des données réelles (taux de consommation journalier, recommandation de réapprovisionnement). Sinon, une simulation locale est utilisée en silencieux avec un message d'avertissement UX.

### Endpoints consommés

| Endpoint | Méthode | Description |
|---|---|---|
| `/api/v2/stocks/:stockId/items/:itemId/prediction` | GET | Prédiction IA pour un article |
| `/api/v2/stocks/:stockId/items/:itemId/history?days=90` | GET | Historique de consommation (90j par défaut) |
| `/api/v2/stocks/:stockId/suggestions` | GET | Suggestions IA (LLM ou déterministes) pour un stock |

### Service API — `PredictionsAPI`

`src/services/api/predictionsAPI.ts`

```typescript
export interface ItemPrediction {
  itemId: number;
  stockId: number;
  daysUntilEmpty: number;
  trend: 'INCREASING' | 'STABLE' | 'DECREASING';
  avgDailyConsumption: number;
  recommendedRestock: number;
  computedAt: string;
}

export interface ItemHistory {
  itemId: number;
  days: number;
  entries: HistoryEntry[];
}

export interface BackendSuggestion {
  itemId: number;
  type: 'RESTOCK' | 'OVERSTOCK' | 'TREND_ALERT' | 'EXPIRY_ALERT' | 'OPTIMIZATION';
  priority: 'high' | 'medium' | 'low';
  title: string;
  description: string;
  source: 'llm' | 'deterministic';
}

export class PredictionsAPI {
  static async fetchItemPrediction(stockId, itemId): Promise<ItemPrediction>
  static async fetchItemHistory(stockId, itemId, days?): Promise<ItemHistory>
  static async getStockSuggestions(stockId): Promise<BackendSuggestion[]>
}
```

### Hook — `usePredictions`

`src/hooks/usePredictions.ts` — suit le pattern `useAsyncAction` du projet (pas React Query).

```typescript
const { loadPrediction, loadHistory, isLoading, errors, resetErrors } =
  usePredictions(stockId, itemId);

// isLoading.prediction | isLoading.history
// errors.prediction    | errors.history
// resetErrors.prediction() | resetErrors.history()
```

### Hook — `useSuggestions`

`src/hooks/useSuggestions.ts` — pattern `useAsyncAction`, pour les suggestions IA du stock.

```typescript
const { loadSuggestions, isLoading, error, resetError } = useSuggestions(stockId);
// Retourne BackendSuggestion[] — chaque suggestion a un champ source: 'llm' | 'deterministic'
```

> **Note** : dans `StockDetailPage`, l'appel est fait directement via `PredictionsAPI.getStockSuggestions()` dans un `useEffect` (évite une boucle infinie due au changement de référence du hook). `useSuggestions` reste disponible pour d'autres composants.

### Utilitaire — `computePredictions`

`src/utils/stockPredictions.ts` — accepte un `predictionMap` optionnel :

```typescript
computePredictions(items, predictionMap?: Record<number, ItemPrediction>)
```

| Source | `avgDailyConsumption` | `recommendedRestock` | `simulatedFallback` |
|---|---|---|---|
| API (backend) | `apiPrediction.avgDailyConsumption` | `apiPrediction.recommendedRestock` | `false` |
| Simulation locale | 10% de `quantity` (min 1) | `max(10, minimumStock * 3)` | `true` |

### UX — `simulatedFallback`

Quand au moins une prédiction est simulée (backend indisponible ou article sans historique) :

```tsx
{hasSimulatedFallback && (
  <p>Données insuffisantes — estimation approximative</p>
)}
```

Aucune erreur visible : la dégradation est silencieuse sauf pour ce message.

### UX — Distinction LLM vs déterministe (`AIAlertBannerWrapper`)

Le composant affiche une distinction visuelle selon le `source` des suggestions :

| Source | Badge | Footer |
|---|---|---|
| `'llm'` | `<Sparkles>` IA (violet) | "Propulsé par IA • Mistral via OpenRouter" |
| `'deterministic'` | `<TrendingDown>` Calcul (gris) | "Suggestions basées sur vos données" |

- **Skeleton loading** : affiché pendant l'appel LLM (`isLoading={true}`)
- **Dashboard** : toutes les suggestions locales ont `source: 'deterministic'` → footer automatique
- **StockDetailPage** : suggestions backend avec badges selon leur source réelle

### Tests

| Fichier | Tests | Ce qui est couvert |
|---|---|---|
| `src/services/api/__tests__/predictionsAPI.test.ts` | 13 | URL correcte, réponses parsées, IDs string/number, erreurs 404/500/403 |
| `src/hooks/__tests__/usePredictions.test.ts` | 15 | loadPrediction, loadHistory, isLoading, errors, resetErrors, états indépendants |
| `src/hooks/__tests__/useSuggestions.test.ts` | 10 | loadSuggestions, source llm/deterministic, erreurs, resetError, état initial |
| `src/utils/__tests__/stockPredictions.test.ts` | 13 | Filtrage items, fallback simulé, données API, risk levels, out-of-stock edge case |
| `src/components/ai/__tests__/AIAlertBannerWrapper.test.tsx` | 40 | Badges LLM/Calcul, skeleton loading, footer source, priorités, rendu web component |

### Mode Loisirs/Créatif
7 unités flexibles : `%`, `ml`, `m`, `tubes`, `portions`, `pelotes`, `feuilles`

### Accessibilité
- **100% WCAG 2.1 Level AA** (auditée novembre 2025)
- Navigation clavier complète, focus visible
- Support `prefers-reduced-motion`
- Tests daltonisme (protanopie, deutéranopie, tritanopie, achromatopsie)
- Screen readers validés (NVDA, JAWS)

---

## CSS Moderne — Container Queries & :has()

### Compatibilité navigateurs

| Fonctionnalité | Chrome | Firefox | Safari | Support |
|---|---|---|---|---|
| `@container` | 105+ | 110+ | 16+ | ✅ Tous navigateurs modernes |
| `:has()` | 105+ | 121+ | 15.4+ | ✅ Tous navigateurs modernes |

### @container — Grille de stocks

Le composant `StockGrid` utilise `@container` plutôt que `@media` pour son layout responsive. La grille répond à la largeur de **son conteneur** (`stock-grid-container`), pas du viewport.

```css
/* src/styles/index.css */
.stock-grid-container {
  container-type: inline-size;
  container-name: stock-list;
}

/* 1 colonne par défaut → 2 à 560px container → 3 à 900px container */
@container stock-list (min-width: 560px) {
  .stock-grid { grid-template-columns: repeat(2, 1fr); }
}
@container stock-list (min-width: 900px) {
  .stock-grid { grid-template-columns: repeat(3, 1fr); }
}
```

**Pourquoi pas `@media` ?** Si le composant est un jour embarqué dans une sidebar ou une modal, les breakpoints viewport (lg, xl) ne reflètent pas sa largeur réelle. `@container` garantit un comportement cohérent quel que soit le contexte d'insertion.

### :has() — Indicateur visuel de stocks en alerte

`:has()` permet de styler le **conteneur parent** en fonction du **statut de ses enfants** (Web Components), sans JavaScript ni re-render React.

```css
/* Outline rouge discret si la grille contient des stocks critiques ou en rupture */
.stock-grid-container:has(sh-stock-card[status='critical']),
.stock-grid-container:has(sh-stock-card[status='out-of-stock']) {
  outline: 1px solid rgb(239 68 68 / 0.3);
  outline-offset: 6px;
}

/* Outline jaune pour les stocks faibles */
.stock-grid-container:has(sh-stock-card[status='low']) {
  outline: 1px solid rgb(234 179 8 / 0.3);
  outline-offset: 6px;
}
```

**Pourquoi :has() plutôt que JS ?** Zéro re-render, déclaratif, toujours synchrone avec le DOM. Le CSS détecte l'attribut `status` posé sur `<sh-stock-card>` par React et applique le style immédiatement.

---

## Intégration du Design System

```typescript
// Import du package npm
import '@stockhub/design-system/dist/index.js'

// Utilisation en JSX (React + Web Components)
function StockCard({ stock }) {
  return (
    <sh-stock-card>
      <sh-status-badge status={stock.status} />
      <sh-metric-card
        icon="Package"
        label={stock.label}
        value={stock.quantity}
        variant="success"
      />
    </sh-stock-card>
  )
}
```

Les wrappers React pour Web Components sont testés séparément (dédiés).

---

## CI/CD

Le pipeline GitHub Actions sur chaque push :

```yaml
# .github/workflows/
├── ci.yml          # quality + tests + build
├── deploy.yml      # Déploiement Vercel (main branch)
└── lighthouse.yml  # Audit Lighthouse CI
```

- **Branche main** → déploiement automatique sur Vercel
- **Pull Requests** → vérification complète (lint + tests + build)
- **Lighthouse CI** → score performance surveillé (seuil : 90+)

---

*← [[Architecture-Globale]] · [[Design-System-Guide]] → · [[Backend-Guide]] →*

---

## Landing Page publique

`src/pages/LandingPage.tsx` — accessible sans authentification à la route `/`.

**Sections** : Hero (stats clés), Features (6 cartes Lucide), Démo IA (DEMO_PREDICTIONS statiques), Tech Stack, CTA.

**DEMO_PREDICTIONS** : tableau statique codé en dur dans `LandingPage.tsx` — sert uniquement à illustrer le composant `StockPrediction` en démo visuelle. Ces données ne viennent pas du backend.

**Routes** :

| Route | Composant | Accès |
|---|---|---|
| `/` | `LandingPage` | Public (non authentifié) |
| `/dashboard` | `Dashboard` | Authentifié |
| `/stocks/:id` | `StockDetailPage` | Authentifié |
| `/analytics` | `Analytics` | Authentifié |
| `/privacy` | `Privacy` | Public |

**SEO/GEO** : `index.html` contient JSON-LD SoftwareApplication, OG tags, canonical. `public/llms.txt` pour les crawlers IA.
