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

# Variables d'environnement
DATABASE_URL="mysql://user:pass@host/db"
AZURE_CLIENT_ID="..."
ALLOWED_ORIGINS="http://localhost:5173,https://..."

# Démarrer la base MySQL Azure (dev)
.\start_mysql.ps1

# Lancer le serveur
npm run dev   # localhost:3000
```

---

## Architecture DDD

Le backend implémente le **Domain-Driven Design** avec séparation stricte des couches :

```
src/
├── domain/
│   ├── entities/
│   │   ├── Stock.ts           # Entité racine (aggregate root)
│   │   ├── StockItem.ts       # Entité item avec isOutOfStock(), isLowStock()
│   │   └── Quantity.ts        # Value Object — valeurs invalides interdites
│   └── services/
│       └── StockVisualizationService.ts
├── application/
│   ├── commands/              # Mutations (CQRS - Write side)
│   └── queries/               # Lectures (CQRS - Read side)
├── infrastructure/
│   ├── repositories/          # Prisma MySQL
│   └── auth/                  # Azure B2C middleware
└── api/
    ├── controllers/
    └── routes/
        ├── stockRoutes.ts     # /api/v1 — classique
        └── stockRoutesV2.ts   # /api/v2 — DDD
```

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
app.use("/api/v1", authenticationMiddleware, stockRoutes)
```

Chaque requête nécessite : `Authorization: Bearer <JWT_TOKEN>`

### Endpoints V2 (DDD)

```
GET  /api/v2/stocks                        → Liste des stocks
GET  /api/v2/stocks/:stockId               → Détail d'un stock + items
GET  /api/v2/stocks/:stockId/items/:itemId → Détail d'un item
```

### Endpoints V1 (Classique)

```
POST /api/v1/stocks          → Créer un stock
GET  /api/v1/stocks          → Liste
PUT  /api/v1/stocks/:id      → Modifier
DELETE /api/v1/stocks/:id    → Supprimer
```

### Exemple de réponse V2

```json
{
  "id": 1,
  "label": "Cuisine",
  "description": "Stock alimentaire",
  "category": "alimentation",
  "items": [
    {
      "label": "Pâtes",
      "quantity": { "value": 5 },
      "minimumStock": 2
    }
  ]
}
```

---

## Base de données

### Schéma

```sql
users(ID, EMAIL)
stocks(ID, LABEL, DESCRIPTION, USER_ID)
items(ID, LABEL, DESCRIPTION, QUANTITY, STOCK_ID)
```

**Relations** :
- `users (1) → (N) stocks` : Un utilisateur possède plusieurs stocks
- `stocks (1) → (N) items` : Un stock contient plusieurs items
- Clés étrangères avec index SQL pour optimiser les lectures

### Migrations Prisma

```bash
npx prisma migrate dev   # Développement
npx prisma migrate deploy # Production
npx prisma studio        # Interface visuelle
```

---

## Tests (TDD)

L'approche **Test-Driven Development** est appliquée sur toutes les entités métier.

```bash
npm run test              # Tests unitaires (Jest)
npm run test:integration  # Tests d'intégration (supertest)
npm run test:ci           # CI pipeline
```

**Couverture des tests** :
- `Quantity` : valeurs invalides interdites
- `StockItem` : `isOutOfStock()`, `isLowStock()`
- `Stock` : `getTotalItems()`, `getTotalQuantity()`
- `StockVisualizationService` : cas vide, stocks présents, 404

---

## Déploiement Azure

### Infrastructure

| Service | Usage |
|---|---|
| Azure App Service | Backend Node.js (container Docker) |
| Azure MySQL Flexible Server | Base de données |
| Azure AD B2C | Authentification OAuth2 |
| Application Insights | Monitoring et logs |

### Gestion des coûts (développement)

Le serveur MySQL Azure coûte ~15-20€/mois actif. Pour économiser :

```powershell
# Démarrer avant de développer
.\start_mysql.ps1

# Arrêter après
.\stop_mysql.ps1
```

---

## Collection Postman

Le fichier `Stockhub_V2.postman_collection.json` à la racine du repo contient tous les endpoints préconfigurés pour tester l'API en développement.

---

*← [[Architecture-Globale]] · [[Design-System-Guide]] → · [[CICD-et-Deploiement]] →*
