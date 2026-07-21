# ⚙️ Backend Guide — stockhub_back

**Repository** : [github.com/SandrineCipolla/stockhub_back](https://github.com/SandrineCipolla/stockhub_back)

---

## Prérequis & Installation

```bash
# Clone
git clone https://github.com/SandrineCipolla/stockhub_back.git
cd stockhub_back

# Installation
npm install
```

### Lancer en local (Docker — recommandé)

```bash
# Créer .env.docker (gitignored) avec les variables Azure B2C
# Voir docs/technical/environments-setup.md pour les valeurs

# Démarrer MySQL + API
docker compose up -d

# Seeder la base (première fois)
docker compose exec api sh -c "SEED_OWNER_EMAIL=ton.email@b2c.com npm run db:seed"

# API disponible sur http://localhost:3006
```

> Pour le détail complet de la configuration locale et des autres environnements (staging, prod), voir **[docs/technical/environments-setup.md](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/technical/environments-setup.md)**.

### Lancer sans Docker (dev direct)

```bash
# Copier .env.example → .env et renseigner les variables
npm run start:dev   # localhost:3006 avec hot reload
```

---

## Architecture DDD/CQRS

Le backend implémente le **Domain-Driven Design** avec séparation stricte des couches :

```
src/
├── domain/
│   ├── stock-management/
│   │   ├── manipulation/      # Command side (CQRS — Write)
│   │   └── visualization/     # Query side (CQRS — Read)
│   ├── authorization/         # Entités famille, rôles
│   └── prediction/            # Interfaces prédiction IA (IItemHistoryRepository, IPredictionRepository)
├── infrastructure/             # Repositories Prisma
├── api/                        # Controllers, routes, DTOs
├── authentication/             # Azure AD B2C (Passport Bearer)
├── authorization/              # Middleware autorisation stocks
└── config/
```

**Règle absolue** : domain → infrastructure → api (jamais l'inverse)

### Entités métier

**`Quantity` (Value Object)** : Valeur numérique avec validation (rejette les négatifs)

**`StockItem`** :
- `isOutOfStock()` : `quantity === 0`
- `isLowStock()` : `quantity < minimumStock`

**`Stock` (Aggregate Root)** :
- `getTotalItems()` : nombre d'items
- `getTotalQuantity()` : somme des quantités

---

## API REST

### Sécurité

Toutes les routes sont protégées par le middleware Azure Bearer Token :

```typescript
app.use("/api/v2", authenticationMiddleware, stockRoutesV2)
```

Chaque requête nécessite : `Authorization: Bearer <JWT_TOKEN>`

### Endpoints V2

```
GET    /api/v2/stocks                                        → Liste des stocks (id, label, category, totalItems, totalQuantity, criticalItemsCount, status agrégé)
GET    /api/v2/stocks/:stockId                               → Détail d'un stock
POST   /api/v2/stocks                                        → Créer un stock
PATCH  /api/v2/stocks/:stockId                               → Modifier un stock
DELETE /api/v2/stocks/:stockId                               → Supprimer un stock (+ ses items)
GET    /api/v2/stocks/:stockId/items                         → Items d'un stock
POST   /api/v2/stocks/:stockId/items                         → Ajouter un item
PATCH  /api/v2/stocks/:stockId/items/:itemId                 → Modifier un item (label, description, minimumStock, quantity, note — tous optionnels)
DELETE /api/v2/stocks/:stockId/items/:itemId                 → Supprimer un item

# Prédictions & Suggestions IA
GET    /api/v2/stocks/:stockId/items/:itemId/history         → Historique de consommation (?days=90)
GET    /api/v2/stocks/:stockId/items/:itemId/prediction      → Prédiction de stock (daysUntilEmpty, trend, recommendedRestock) — 400 si itemId invalide, 404 si historique insuffisant
GET    /api/v2/stocks/:stockId/suggestions                   → Suggestions IA pour tous les items du stock (cache 24h, LLM Mistral via OpenRouter ou fallback déterministe)

# Contributions (VIEWER_CONTRIBUTOR workflow)
POST   /api/v2/stocks/:stockId/items/:itemId/contributions    → Soumettre une contribution (quantité proposée) — VIEWER_CONTRIBUTOR+
GET    /api/v2/stocks/:stockId/contributions                  → Lister les contributions PENDING — tous collaborateurs
PATCH  /api/v2/stocks/:stockId/contributions/:contributionId  → Approuver ou rejeter — OWNER/EDITOR
GET    /api/v2/contributions/pending-count                    → Nombre de contributions PENDING concernant l'utilisateur connecté (owners + contributeurs)

# Gestion des collaborateurs
GET    /api/v2/stocks/:stockId/collaborators                       → Lister les collaborateurs (tous rôles)
POST   /api/v2/stocks/:stockId/collaborators                       → Ajouter un collaborateur (OWNER/EDITOR, hiérarchie)
PATCH  /api/v2/stocks/:stockId/collaborators/:collaboratorId       → Modifier le rôle d un collaborateur
DELETE /api/v2/stocks/:stockId/collaborators/:collaboratorId       → Retirer un collaborateur
```

Catégories valides : `alimentation` | `hygiene` | `artistique`

### Documentation Swagger

La documentation interactive est disponible à :
- **Local** : http://localhost:3006/api-docs
- **Prod** : https://stockhub-back-bqf8e6fbf6dzd6gs.westeurope-01.azurewebsites.net/api-docs
- **Spec JSON** : `/api-docs.json`
- **Spec YAML** : `/api-docs.yaml`

Le fichier source est `docs/openapi.yaml` — à mettre à jour manuellement à chaque modification d'endpoint.

### Test avec Postman

Importer depuis le repo :
- `Stockhub_V2.postman_collection.json`
- `postman/Stockhub_Local.postman_environment.json`
- `postman/Stockhub_Staging.postman_environment.json`
- `postman/Stockhub_Prod.postman_environment.json`

L'authentification utilise le flow **ROPC** Azure B2C — lancer `🔑 Get Token` pour obtenir automatiquement un token Bearer.

---

## Base de données

### Schéma (Prisma)

📖 **[Diagramme ERD complet](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/database-schema.md)** — Mermaid avec toutes les tables, relations et justifications de modélisation

```
users               → id, email
stocks              → id, label, description, category, userId
items               → id, label, description, note, quantity, minimumStock, expiresAt, updatedAt, stockId
item_history        → id, itemId, oldQuantity, newQuantity, changeType, changedBy, changedAt
stock_prediction    → id, itemId, daysUntilEmpty, avgDailyConsumption, trend, recommendedRestock,
                       simulatedFallback, generatedAt, aiSuggestions (JSON cache), aiGeneratedAt
families            → id, name, createdAt
family_members      → id, familyId, userId, role (ADMIN/MEMBER), joinedAt
stock_collaborators → id, stockId, userId, role (OWNER/EDITOR/VIEWER/VIEWER_CONTRIBUTOR), grantedAt, grantedBy
```

**Relations** :
- `users (1) → (N) stocks`
- `stocks (1) → (N) items` (cascade delete)
- `items (1) → (N) item_history`
- `items (1) → (1) stock_prediction`
- `users ↔ families` via `family_members`
- `users ↔ stocks` via `stock_collaborators` (partage avec rôles)

### Historique & Prédictions

Chaque action sur un item (ajout, modification de quantité) enregistre automatiquement un `ItemHistory` avec le type de changement (`CONSUMPTION`, `RESTOCK`, `ADJUSTMENT`).

Le `StockPredictionService` calcule des prédictions déterministes à partir des 90 derniers jours d'historique. Voir [ADR-014](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-014-stock-prediction-deterministic.md).

### Migrations Prisma

```bash
npx prisma migrate dev      # Développement (crée une migration)
npx prisma migrate deploy   # Production (applique les migrations)
npx prisma studio           # Interface visuelle
npm run db:seed             # Peupler la base (bloqué si NODE_ENV=production)
```

---

## Tests

```bash
npm run test:unit        # 318 tests unitaires (Jest)
npm run test:integration # Tests d'intégration (TestContainers MySQL)
npm run test:e2e         # Tests E2E (Playwright + Azure B2C ROPC)
npm run test:coverage    # Rapport de couverture
```

---

## Déploiement

| Environnement | URL | Déploiement |
|---|---|---|
| **Local** | `http://localhost:3006` | `docker compose up -d` |
| **Staging** | Render.com (branche `staging`) | Auto sur push `staging` |
| **Production** | Azure App Service | Auto sur push `main` |

> ⚠️ **Azure App Service plan F1** : quota 60 min CPU/jour.
> Utiliser `npm run azure:stop` après les tests et `npm run azure:start` avant.

Pour le détail complet : **[docs/technical/environments-setup.md](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/technical/environments-setup.md)**

---

*← [[Architecture-Globale]] · [[Design-System-Guide]] → · [[CICD-et-Deploiement]] →*
