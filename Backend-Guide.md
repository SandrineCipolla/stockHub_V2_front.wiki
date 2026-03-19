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
│   └── authorization/         # Entités famille, rôles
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
GET    /api/v2/stocks                          → Liste des stocks de l'utilisateur
GET    /api/v2/stocks/:stockId                 → Détail d'un stock
POST   /api/v2/stocks                          → Créer un stock
PATCH  /api/v2/stocks/:stockId                 → Modifier un stock
DELETE /api/v2/stocks/:stockId                 → Supprimer un stock (+ ses items)
GET    /api/v2/stocks/:stockId/items           → Items d'un stock
POST   /api/v2/stocks/:stockId/items           → Ajouter un item
PATCH  /api/v2/stocks/:stockId/items/:itemId   → Modifier un item (label, description, minimumStock, quantity — tous optionnels)
```

Catégories valides : `alimentation` | `hygiene` | `artistique`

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

```
users    → id, email
stocks   → id, label, description, category, userId
items    → id, label, description, quantity, minimumStock, stockId
```

**Relations** :
- `users (1) → (N) stocks`
- `stocks (1) → (N) items` (cascade delete)

### Migrations Prisma

```bash
npx prisma migrate dev      # Développement (crée une migration)
npx prisma migrate deploy   # Production (applique les migrations)
npx prisma studio           # Interface visuelle
npm run db:seed             # Peupler la base avec des données de test
```

---

## Tests

```bash
npm run test:unit        # 159 tests unitaires (Jest)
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
