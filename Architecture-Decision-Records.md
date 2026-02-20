# 📋 Architecture Decision Records — StockHub V2

Les ADR documentent les décisions techniques significatives prises pendant le projet, leur contexte et les alternatives considérées. Ce journal est précieux pour la certification RNCP (Bloc 2 — Solutions techniques).

---

## ADR-001 — Séparation du Design System en repository indépendant

**Date** : Octobre 2025  
**Statut** : ✅ Accepté

**Contexte**  
Le frontend V2 avait initialement des composants UI directement dans le repo. La démultiplication des composants et le besoin de les documenter de façon interactive ont posé la question de leur organisation.

**Décision**  
Extraire les composants UI dans un repository séparé `stockhub_design_system`, publié comme package npm `@stockhub/design-system`.

**Conséquences positives**
- Documentation Storybook indépendante et déployée en continu (Chromatic)
- Réutilisabilité future (mobile, autres projets)
- Séparation nette des responsabilités
- Permet la validation indépendante de la qualité des composants (Lighthouse 99/100 DS)

**Conséquences négatives**
- Overhead de maintenance d'un troisième repository
- Nécessite un cycle de release pour propager les changements au frontend

**Alternatives considérées**
- Monorepo (trop complexe pour un projet solo)
- Dossier `packages/` dans le même repo (compromis retenu si à refaire)

---

## ADR-002 — Web Components (Lit) plutôt que composants React purs

**Date** : Octobre 2025  
**Statut** : ✅ Accepté

**Contexte**  
Le Design System devait être utilisable par le frontend React mais potentiellement par d'autres surfaces (mobile, autres frameworks).

**Décision**  
Construire les composants avec **Lit Element** (Web Components natifs) plutôt que des composants React.

**Raisons**
- Framework-agnostique : fonctionne en React, Vue, Angular, HTML natif
- Standard web W3C — durabilité
- Lit est très léger (~5KB), isolation via Shadow DOM
- Compatible avec `lucide-react` du frontend via `lucide` vanilla

**Compromis accepté**  
Les Web Components nécessitent des wrappers React (avec `ref`, `addEventListener`) pour les événements et le binding TypeScript — 234 tests de wrappers spécifiques ont été écrits.

---

## ADR-003 — Architecture DDD + CQRS pour le backend

**Date** : Automne 2025  
**Statut** : ✅ Accepté

**Contexte**  
Le backend avait une V1 en architecture classique MVC. La montée en compétences RNCP nécessitait de démontrer des patterns d'architecture avancés.

**Décision**  
Implémenter une V2 en **Domain-Driven Design** avec séparation **CQRS** (Command Query Responsibility Segregation), en parallèle de la V1 existante.

**Structure choisie**
- `domain/entities/` — Entités pures (Stock, StockItem, Quantity value object)
- `domain/services/` — Services métier
- `application/commands/` — Mutations
- `application/queries/` — Lectures (côté V2)
- `infrastructure/` — Prisma, Azure B2C

**Bénéfice RNCP**  
Démontre la maîtrise des patterns architecturaux avancés (Bloc 2).

---

## ADR-004 — Types TypeScript centralisés dans `src/types/`

**Date** : Octobre 2025  
**Statut** : ✅ Accepté

**Contexte**  
Lors du refactoring des tests (Semaine 2), plusieurs interfaces TypeScript étaient dupliquées entre composants, hooks et fichiers de tests.

**Décision**  
Centraliser **tous** les types dans `src/types/` :
- `index.ts` — Types métier (Stock, StockItem, StockStatus, etc.)
- `components.ts` — Props des composants
- `error.ts` — FrontendError, LoadingState, AsyncFrontendState

Supprimer toutes les interfaces locales dans les composants et hooks.

**Résultat**  
Architecture types 100% DRY, zéro duplication, re-exports pour compatibilité avec les tests.

---

## ADR-005 — Fixtures de test centralisées dans `test/fixtures/`

**Date** : Octobre 2025  
**Statut** : ✅ Accepté

**Contexte**  
Les tests créaient des données mock directement dans chaque fichier de test, générant duplication et fragilité.

**Décision**  
Créer un dossier `test/fixtures/` avec des factories typées pour tous les objets de test :

```typescript
// Exemple
export function createMockStock(overrides?: Partial<Stock>): Stock {
  return {
    id: 1,
    label: 'Stock Cuisine',
    category: 'alimentation',
    status: 'optimal',
    quantity: 10,
    minimumStock: 2,
    ...overrides
  }
}
```

**Résultat**  
Tests 100% DRY, lisibles, maintenables. Facilite l'ajout de nouveaux tests.

---

## ADR-006 — Déploiement frontend sur Vercel plutôt qu'Azure Static Web Apps

**Date** : Automne 2025  
**Statut** : ✅ Accepté

**Contexte**  
Le backend est sur Azure, mais le frontend nécessite une plateforme adaptée aux SPA React.

**Décision**  
Déployer le frontend sur **Vercel** (plan gratuit) et le backend sur **Azure App Service**.

**Raisons**
- Vercel offre preview URLs automatiques par PR
- Intégration Vite/React native
- Coût : 0€ (plan hobby)
- Azure réservé au backend et MySQL (~15-20€/mois)

---

## ADR-007 — Coexistence API V1 et V2

**Date** : Automne 2025  
**Statut** : ✅ Accepté

**Contexte**  
Passer en DDD aurait nécessité de réécrire tous les endpoints, risquant des régressions.

**Décision**  
Maintenir **V1** (architecture classique, CRUD complet) et **V2** (DDD, lecture uniquement) en parallèle.

```
/api/v1/stocks  → Architecture classique (toutes opérations)
/api/v2/stocks  → Architecture DDD (lecture / visualisation)
```

**Bénéfice**  
Démontre la capacité à faire évoluer une architecture existante sans rupture (migration progressive).

---

*← [[CICD-et-Deploiement]] · [[Home]] →*
