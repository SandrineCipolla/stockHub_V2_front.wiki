# 📋 Architecture Decision Records — StockHub V2 (Matrice Tri-Repos)

Les ADR documentent les décisions techniques significatives prises sur les trois dépôts du projet (`stockhub_back`, `stockHub_V2_front`, `stockhub_design_system`), leur contexte et les alternatives considérées.

> ℹ️ **Convention de numérotation** : Chaque repository conserve sa **numérotation locale propre** dans son sous-dossier `docs/adr/`. Le tableau ci-dessous constitue la **table de correspondance explicite** entre les trois séquences (Front ↔ Back ↔ DS).

## 🗺️ Matrice de correspondance Tri-Repos

### 🖥️ Frontend (`stockHub_V2_front`)

| ADR Local | Titre | Date | Statut | Source de Vérité |
|---|---|---|---|---|
| **ADR-001** | Séparation du Design System en repository indépendant | Oct 2025 | ✅ Accepté | [`docs/adr/ADR-001-separation-design-system.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-001-separation-design-system.md) |
| **ADR-002** | Web Components Lit plutôt que composants React purs | Oct 2025 | ✅ Accepté | [`docs/adr/ADR-002-web-components-lit.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-002-web-components-lit.md) |
| **ADR-004** | Types TypeScript centralisés dans `src/types/` | Oct 2025 | ✅ Accepté | [`docs/adr/ADR-004-types-centralises.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-004-types-centralises.md) |
| **ADR-005** | Fixtures de test centralisées dans `test/fixtures/` | Oct 2025 | ✅ Accepté | [`docs/adr/ADR-005-fixtures-centralisees.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-005-fixtures-centralisees.md) |
| **ADR-006** | Déploiement frontend sur Vercel plutôt qu'Azure Static Web Apps | Automne 2025 | ✅ Accepté | [`docs/adr/ADR-006-deploiement-vercel.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-006-deploiement-vercel.md) |
| **ADR-007** | Coexistence API V1 et V2 | Automne 2025 | ✅ Accepté | [`docs/adr/ADR-007-coexistence-api-v1-v2.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-007-coexistence-api-v1-v2.md) |
| **ADR-008** | Choix du framework frontend : React 19 | Avr 2025 | ✅ Accepté | [`docs/adr/ADR-008-react-19.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-008-react-19.md) |
| **ADR-009** | Vite comme build tool plutôt que Create React App / Webpack | Avr 2025 | ✅ Accepté | [`docs/adr/ADR-009-vite-build-tool.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-009-vite-build-tool.md) |
| **ADR-010** | CSS moderne : Container Queries et `:has()` | Fév 2026 | ✅ Accepté | [`docs/adr/ADR-010-css-moderne-container-has.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-010-css-moderne-container-has.md) |
| **ADR-011** | Dual-view responsive items : mobile cards + desktop table | Juin 2026 | ✅ Accepté | [`docs/adr/ADR-011-items-responsive-dual-view.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-011-items-responsive-dual-view.md) |
| **ADR-012** | Playwright avec auth interactive réelle pour les E2E frontend | Juil 2026 | ✅ Accepté | [`docs/adr/ADR-012-playwright-auth-reelle.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-012-playwright-auth-reelle.md) |
| **ADR-020** | `fetch` natif plutôt qu'un client HTTP dédié (Axios / ky) | Sept 2026 | ✅ Accepté | [`docs/adr/ADR-020-fetch-natif-plutot-quaxios.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-020-fetch-natif-plutot-quaxios.md) |

### ⚙️ Backend (`stockhub_back`)

| ADR Local | Titre | Date | Statut | Source de Vérité |
|---|---|---|---|---|
| **ADR-001** à **ADR-018** | DDD/CQRS, Prisma ORM, B2C, REST, Express, GitHub Flow... | 2025-2026 | ✅ Accepté | [`stockhub_back/docs/adr/`](https://github.com/SandrineCipolla/stockhub_back/tree/main/docs/adr) |
| **ADR-019** | Middleware d'autorisation HTTP en couches classiques | Août 2026 | ✅ Accepté | [`stockhub_back/docs/adr/ADR-019-authorize-middleware-couches-classiques.md`](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-019-authorize-middleware-couches-classiques.md) |
| **ADR-020** | Conversion hexagonale du middleware d'autorisation (alternative) | Sept 2026 | 📝 Proposé | [`stockhub_back/docs/adr/ADR-020-conversion-hexagonale-authorize-middleware.md`](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-020-conversion-hexagonale-authorize-middleware.md) |

---

## ADR-001 (Front) — Séparation du Design System en repository indépendant

**Date** : Octobre 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-001 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-001-separation-design-system.md)

**Contexte**
Le frontend V2 avait initialement des composants UI directement dans le repo. La démultiplication des composants et le besoin de les documenter de façon interactive ont posé la question de leur organisation.

**Décision**
Extraire les composants UI dans un repository séparé `stockhub_design_system`, publié comme package npm `@stockhub/design-system`.

**Raisons clés**
- Documentation Storybook indépendante, déployée en continu (Chromatic)
- Réutilisabilité future (mobile, autres projets)
- Monorepo écarté : tooling disproportionné pour un projet solo

---

## ADR-002 (Front) — Web Components Lit plutôt que composants React purs

**Date** : Octobre 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-002 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-002-web-components-lit.md)

**Contexte**
Le Design System devait être utilisable par le frontend React mais potentiellement par d'autres surfaces (mobile, autres frameworks).

**Décision**
Construire les composants avec **Lit Element** (Web Components natifs) plutôt que des composants React.

**Raisons clés**
- Framework-agnostique, standard web W3C, très léger (~5KB)
- Compromis accepté : wrappers React nécessaires pour `ref`/événements (234 tests dédiés)

---

## ADR-003 — Architecture DDD + CQRS pour le backend

**Date** : Automne 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-001 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-001-migration-ddd-cqrs.md)

**Contexte**
Le backend avait une V1 en architecture classique MVC. La montée en compétences RNCP nécessitait de démontrer des patterns d'architecture avancés.

**Décision**
Implémenter une V2 en **Domain-Driven Design** avec séparation **CQRS**, en parallèle de la V1 existante.

**Raisons clés**
- Démontre la maîtrise des patterns architecturaux avancés (Bloc 2 RNCP)
- Migration progressive sans réécrire tous les endpoints (voir ADR-007 ci-dessous)

---

## ADR-004 (Front) — Types TypeScript centralisés dans `src/types/`

**Date** : Octobre 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-004 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-004-types-centralises.md)

**Contexte**
Plusieurs interfaces TypeScript étaient dupliquées entre composants, hooks et fichiers de tests.

**Décision**
Centraliser tous les types dans `src/types/` (`index.ts`, `components.ts`, `error.ts`), supprimer les interfaces locales.

**Résultat**
Architecture types 100% DRY, zéro duplication.

---

## ADR-005 (Front) — Fixtures de test centralisées dans `test/fixtures/`

**Date** : Octobre 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-005 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-005-fixtures-centralisees.md)

**Contexte**
Les tests créaient des données mock directement dans chaque fichier, générant duplication et fragilité.

**Décision**
Factories typées centralisées dans `test/fixtures/` (ex : `createMockStock`).

**Résultat**
Tests 100% DRY, lisibles, maintenables.

---

## ADR-006 (Front) — Déploiement frontend sur Vercel plutôt qu'Azure Static Web Apps

**Date** : Automne 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-006 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-006-deploiement-vercel.md)

**Contexte**
Le backend est sur Azure, mais le frontend nécessite une plateforme adaptée aux SPA React.

**Décision**
Frontend sur **Vercel** (plan gratuit), backend sur **Azure App Service**.

**Raisons clés**
- Preview URLs automatiques par PR, intégration Vite/React native, coût 0€
- Azure Static Web Apps écarté : DX moins fluide pour Vite au moment du choix

---

## ADR-007 (Front) — Coexistence API V1 et V2

**Date** : Automne 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-007 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-007-coexistence-api-v1-v2.md)

**Contexte**
Passer en DDD (ADR-003) aurait nécessité de réécrire tous les endpoints, risquant des régressions.

**Décision**
Le frontend consomme `/api/v1` (écriture, CRUD complet) et `/api/v2` (lecture, DDD) simultanément le temps de la migration.

**Bénéfice**
Migration progressive sans bloquer les livraisons frontend.

---

## ADR-008 (Front) — Choix du framework frontend : React 19

**Date** : Avril 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-008 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-008-react-19.md)

**Contexte**
Choix du framework principal, avec deux contraintes réelles : employabilité (projet RNCP visant l'insertion professionnelle) et stratégie cross-platform (app mobile envisagée en V3).

**Décision**
React 19 + TypeScript 5.8 + Vite 6.

**Raisons clés**
- Employabilité : 44,7% d'utilisation professionnelle (Stack Overflow Developer Survey 2025)
- Cross-platform : React Native partage les mêmes paradigmes pour une V3 mobile
- Next.js écarté : SSR sans valeur sur une SPA entièrement authentifiée derrière Azure B2C

---

## ADR-009 (Front) — Vite comme build tool plutôt que Create React App / Webpack

**Date** : Avril 2025
**Statut** : ✅ Accepté
**Référence complète** : [ADR-009 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-009-vite-build-tool.md)

**Contexte**
Create React App (CRA) est officiellement déprécié depuis 2023.

**Décision**
Vite 6 avec `@vitejs/plugin-react`.

**Résultats mesurés**
Build de production : 113,99 KB gzippé. Lighthouse Performance : 99/100.

---

## ADR-010 (Front) — CSS moderne : Container Queries et `:has()`

**Date** : Février 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-010 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-010-css-moderne-container-has.md)

**Contexte**
TailwindCSS avec breakpoints viewport (`@media`) ne suffit pas pour des composants réutilisables dans des contextes d'insertion variables.

**Décision**
`@container` pour les grilles de composants réutilisables, `:has()` pour la différenciation visuelle basée sur le contenu.

**Raisons clés**
- `@container` répond à la largeur du conteneur immédiat, pas du viewport
- `:has()` évite un re-render React pour une information purement visuelle
- Compatibilité 95%+ des navigateurs modernes (caniuse.com, Q1 2026)

---

## ADR-011 (Front) — Dual-view responsive items : mobile cards + desktop table

**Date** : Juin 2026
**Statut** : ✅ Accepté
**Issue** : #165
**Référence complète** : [ADR-011 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-011-items-responsive-dual-view.md)

**Contexte**
La page `StockDetailPage` affichait les items dans un tableau HTML illisible sur mobile, avec des boutons d'action inaccessibles sur écran tactile.

**Décision**
Dual-view CSS : deux sections coexistent dans le DOM, visibilité alternée via Tailwind (`md:hidden` / `hidden md:block`).

**Piège découvert**
Conflit `autoFocus` entre les deux vues (le focus de l'input mobile déclenchait le `onBlur` du desktop, fermant l'éditeur) — corrigé en retirant `autoFocus` de la vue mobile uniquement.

---

## ADR-012 (Front) — Playwright avec auth interactive réelle (plutôt que mockée) pour les E2E frontend

**Date** : Juillet 2026
**Statut** : ✅ Accepté
**Issues** : #101, #66
**Référence complète** : [ADR-012 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-012-playwright-auth-reelle.md)

**Contexte**
Les tests E2E backend (ROPC) testent l'API mais jamais l'écran de login réellement affiché à l'utilisateur.

**Décision**
Playwright avec authentification interactive réelle contre la policy `B2C_1_signupsignin` (celle de production), session capturée une fois via `storageState`.

**Bénéfice concret confirmé (24/07/2026)**
Le premier test de workflow réel a révélé un incident de production indépendant du test lui-même (migrations Prisma jamais appliquées en prod) — un mock complet ne l'aurait jamais vu.

---

## ADR-013 (Backend) — Provider LLM : Ollama local vs OpenRouter cloud

**Date** : Mars 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-013 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-013-llm-provider-local-vs-cloud.md)

**Contexte**
Évaluation du provider LLM pour le module IA StockHub (profil consommateur, suggestions de réapprovisionnement). Spike conduit en deux phases avec données synthétiques 90 jours (critère RNCP C2.5).

**Décision**
**OpenRouter** (`openrouter/free`) retenu pour dev et production. Ollama écarté définitivement.

**Raisons clés**
- Latence ~2.5s vs ~30s local — seuil cible < 3s respecté
- Ollama sature sur payload réaliste : tronque l'input, hallucine, ignore des stocks entiers
- Ollama non déployable sur Azure App Service (pas de GPU)
- OpenRouter détecte les patterns de consommation et produit des recommandations actionnables


---

## ADR-014 (Backend) — Prédictions de stock : algorithmes déterministes

**Date** : Mars 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-014 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-014-stock-prediction-deterministic.md)

**Contexte**
StockHub doit prédire quand un stock va s'épuiser et recommander des réassorts. Deux approches évaluées : algorithmes déterministes sur l'historique de consommation vs modèles ML.

**Décision**
**Algorithmes déterministes** basés sur les 90 derniers jours d'`ItemHistory`. ML écarté pour cette phase.

**Raisons clés**
- Données insuffisantes pour entraîner un modèle ML fiable
- Algorithmes lisibles, testables unitairement, sans dépendance externe
- Azure App Service F1 : ressources incompatibles avec du ML embarqué
- Architecture extensible : les interfaces `IItemHistoryRepository` / `IPredictionRepository` permettront un swap ML ultérieur sans toucher aux couches supérieures

**Stratégie de cache**
`GET /prediction` retourne la dernière prédiction sauvegardée si elle existe. Un cron job quotidien (ticket #135) assurera la fraîcheur des données.


---

## ADR-015 (Backend) — OpenRouter + Mistral comme provider LLM pour l'AIService

**Date** : Mars 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-015 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-015-openrouter-mistral-ai-service.md)

**Contexte**
Le module IA de StockHub V2 requiert un LLM pour transformer les prédictions déterministes (`daysUntilEmpty`, `trend`, `avgDailyConsumption`) en suggestions textuelles lisibles, avec un budget limité, pas de données personnelles envoyées à un tiers, et un fonctionnement garanti même sans clé API configurée.

**Décision**
**OpenRouter** comme gateway provider-agnostic, avec **Mistral Small 3.1** comme modèle par défaut, via `fetch` natif (Node 18+). Suggestions mises en cache 24h dans `stock_predictions` (`aiSuggestions`, `aiGeneratedAt`).

**Raisons clés**
- OpenRouter permet de changer de modèle via une simple variable d'environnement (`AI_MODEL`), sans modifier le code
- `fetch` natif : zéro dépendance externe supplémentaire
- Cache DB (MySQL déjà en place) plutôt que Redis : le coût réel à éviter est l'appel LLM (~500ms + tokens), pas la lecture DB (~5-20ms)
- Fallback déterministe automatique : l'app reste 100% fonctionnelle sans clé OpenRouter

---

## ADR-016 (Backend) — Style d'API : REST

**Date** : Avril 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-016 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-016-rest-api-style.md)

**Contexte**
Choix du style d'API pour exposer les ressources StockHub (stocks, items, contributions, collaborateurs) à la SPA React.

**Décision**
**REST avec versioning URL** (`/api/v2/...`) retenu.

**Raisons clés**
- Ressources naturellement hiérarchiques : la structure URL reflète directement le modèle de données
- Un seul client (SPA React) — le sur-fetching que GraphQL résout n'est pas un problème réel
- Testabilité directe via navigateur/curl sans connaissance du schéma
- GraphQL : complexité (resolvers, DataLoader, schéma SDL) sans bénéfice sur un CRUD à client unique
- gRPC : non natif navigateur, nécessiterait proxy Envoy — disproportionné

---

## ADR-017 (Backend) — Framework HTTP : Express

**Date** : Avril 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-017 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-017-express-framework.md)

**Contexte**
Choix du framework HTTP Node.js pour l'API StockHub, sachant que l'architecture DDD/CQRS est déjà définie.

**Décision**
**Express 4** retenu comme framework HTTP.

**Raisons clés**
- Minimal par conception : le framework gère le transport, le domaine gère la logique — séparation nette
- NestJS impose ses propres modules, DI et décorateurs qui créent une superposition sur l'architecture DDD/CQRS déjà implémentée
- Fastify : gains de performance (~2x) sans impact mesurable à l'échelle de StockHub (~10 utilisateurs)
- Écosystème mature pour Passport Bearer, CORS, body-parser sans friction

---

## ADR-018 (Backend) — Stratégie de branches : GitHub Flow

**Date** : Avril 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-018 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-018-github-flow.md)

**Contexte**
Choix de la stratégie de branches Git pour StockHub, développé en solo avec CI/CD automatisé (Release Please, GitHub Actions).

**Décision**
**GitHub Flow** retenu : `main` toujours déployable + branches de feature par ticket + PR.

**Raisons clés**
- Release Please gère les releases automatiquement — les branches `release/*` de GitFlow sont inutiles
- Pas de versions parallèles en production — les branches `develop` et `hotfix/*` de GitFlow n'ont pas de raison d'être
- GitFlow est conçu pour des équipes à releases planifiées, pas pour du déploiement continu solo
- Trunk-Based Development écarté : requiert des feature flags et des pipelines très rapides, incompatibles avec les hooks pre-push existants

---

## ADR-019 (Backend) — Middleware d'autorisation HTTP en couches classiques (exception hexagonale)

**Date** : Août 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-019 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-019-authorize-middleware-couches-classiques.md)

**Contexte**
Un audit de l'architecture backend a confirmé que le domaine métier (stock-management, prediction, user, authorization/collaboration, ai) suit une véritable architecture hexagonale : les ports (`IStockCommandRepository`, `ICollaboratorRepository`, `IAIService`, etc.) sont définis dans `domain/`, les adaptateurs Prisma/HTTP dans `infrastructure/`, avec injection de dépendance depuis la composition root des routes. `src/authorization/authorizeMiddleware.ts` et son `AuthorizationRepository` font exception : ils importent `PrismaClient` directement, sans port ni interface, et vivent hors de la séparation `domain/`/`infrastructure/` du reste du projet.

**Décision**
**Accepter cette exception** : le middleware d'autorisation HTTP (cross-cutting concern Express) reste en couches classiques (middleware → repository → Prisma direct) plutôt que d'être converti en port/adapter hexagonal.

**Raisons clés**
- Middleware Express générique, pas un cas d'usage métier CQRS — la frontière domain/infrastructure y est intrinsèquement moins nette
- Risque limité : requêtes déjà isolées dans une classe dédiée, testable par injection du `PrismaClient`
- Rapport effort/valeur insuffisant pour prioriser cette conversion avant la soutenance RNCP (mars 2027)

**Conversion hexagonale évaluée mais non retenue pour l'instant**
Faisabilité confirmée, effort faible (quelques heures, aucune migration DB) : définir un port `IAuthorizationRepository` côté domaine, déplacer `AuthorizationRepository` vers `infrastructure/authorization/`, et injecter via la composition root — en suivant le pattern déjà utilisé pour `ICollaboratorRepository`/`PrismaCollaboratorRepository`. Documentée comme piste d'amélioration technique plutôt qu'exécutée immédiatement.

**Effet de bord identifié au passage** : les trois middlewares (`authorizeStockRead`, `authorizeStockWrite`, `authorizeStockContribute`) créent chacun leur propre `new PrismaClient()` au chargement du module, faute de composition root — corrigé automatiquement par la conversion proposée ci-dessus si elle est réalisée.

---

## ADR-020 (Front) — fetch natif plutôt qu'un client HTTP dédié (Axios / ky)

**Date** : Septembre 2026
**Statut** : ✅ Accepté
**Référence complète** : [ADR-020 dans le repo frontend](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-020-fetch-natif-plutot-quaxios.md)

**Contexte**
Le frontend appelle l'API StockHub depuis plusieurs points du code via `fetch()` natif. Aucune dépendance HTTP (`axios`, `ky`...) n'est installée, aucun wrapper centralisé n'existe, et ce choix n'avait jamais été documenté.

**Décision**
Continuer avec **`fetch` natif**. Ne pas introduire Axios ni un wrapper dédié tant que le besoin réel (intercepteurs, retry automatique) ne s'en fait pas sentir.

**Raisons clés**
- Aucune fonctionnalité avancée non couverte par `fetch` observée dans le code actuel
- Zéro dépendance supplémentaire à auditer pour un projet solo
- Cohérent avec le choix backend REST simple (ADR-016)

**Conséquence négative assumée** : gestion JSON/erreurs dupliquée dans chaque call site (5 aujourd'hui), pas d'intercepteur centralisé pour un futur refresh token — seuil de réexamen documenté dans l'ADR complet.

---

## ADR-021 (Backend) — Conversion hexagonale du middleware d'autorisation (alternative à ADR-019)

**Date** : Septembre 2026
**Statut** : 📝 Proposé (pas encore accepté)
**Référence complète** : [ADR-021 dans le repo backend](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-021-conversion-hexagonale-authorize-middleware.md)

**Contexte**
[ADR-019](#adr-019-backend--middleware-dautorisation-http-en-couches-classiques-exception-hexagonale) accepte que le middleware d'autorisation reste en couches classiques (exception à l'architecture hexagonale du reste du domaine), tout en notant la conversion comme faisable à faible effort. Cet ADR instruit formellement cette alternative, comme le demande l'atelier "justifier ses propres choix techniques" (étape 6 : proposer une alternative à un choix existant).

**Décision proposée**
Définir un port `IAuthorizationRepository` côté domaine, déplacer l'implémentation Prisma vers `infrastructure/authorization/`, injecter via la composition root — en reprenant le pattern déjà utilisé pour `ICollaboratorRepository`.

**Migration décomposée**
Aucune conversion de données (pas de schéma modifié) ; adaptation du code estimée à ~2-3h ; tests à adapter ~1h ; aucun impact déploiement ; retour arrière trivial.

**Conditions d'abandon**
Si un essai chronométré dépasse largement l'estimation, ou si la conversion introduit une régression sur l'autorisation (risque sécurité prioritaire sur la cohérence architecturale).
