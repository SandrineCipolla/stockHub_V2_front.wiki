# Architecture Decision Records

Les ADR documentent les décisions techniques significatives du projet StockHub V2, leur contexte et les alternatives écartées.

Cette page est une **table de correspondance** entre les dépôts. Le texte complet de chaque décision vit dans le fichier de son repo, qui en est la seule source de vérité. Rien n'est recopié ici : une décision décrite à deux endroits finit par diverger.

## Convention de numérotation

Chaque repo numérote ses ADR **localement, à partir de 001, sans trou**. Les séquences sont indépendantes : l'ADR-005 du front (déploiement Vercel) et l'ADR-005 du back (versioning API) sont deux décisions sans rapport.

Une référence croisée entre repos se fait toujours par lien explicite vers le fichier, jamais par numéro seul.

## Frontend (`stockHub_V2_front`)

Index du repo : [`docs/adr/INDEX.md`](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/INDEX.md)

| #                                                                                                                 | Titre                                                            | Date    | Statut  |
| ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------- | ------- |
| [ADR-001](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-001-separation-design-system.md) | Séparation du Design System en repository indépendant            | 2025-10 | Accepté |
| [ADR-002](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-002-web-components-lit.md)       | Web Components (Lit) plutôt que composants React purs            | 2025-10 | Accepté |
| [ADR-003](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-003-types-centralises.md)        | Types TypeScript centralisés dans `src/types/`                   | 2025-10 | Accepté |
| [ADR-004](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-004-fixtures-centralisees.md)    | Fixtures de test centralisées                                    | 2025-10 | Accepté |
| [ADR-005](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-005-deploiement-vercel.md)       | Déploiement frontend sur Vercel plutôt qu'Azure Static Web Apps  | 2025    | Accepté |
| [ADR-006](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-006-coexistence-api-v1-v2.md)    | Coexistence des API V1 et V2 côté consommation frontend          | 2025    | Accepté |
| [ADR-007](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-007-react-19.md)                 | Choix du framework frontend : React 19                           | 2025-04 | Accepté |
| [ADR-008](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-008-vite-build-tool.md)          | Vite comme build tool plutôt que CRA ou Webpack                  | 2025-04 | Accepté |
| [ADR-009](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-009-css-moderne-container-has.md) | CSS moderne : Container Queries et `:has()`                      | 2026-02 | Accepté |
| [ADR-010](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-010-items-responsive-dual-view.md) | Dual-view responsive items : mobile cards et desktop table       | 2026-06 | Accepté |
| [ADR-011](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-011-playwright-auth-reelle.md)   | Playwright avec authentification interactive réelle pour les E2E | 2026-07 | Accepté |
| [ADR-012](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-012-fetch-natif-plutot-quaxios.md) | `fetch` natif plutôt qu'un client HTTP dédié (Axios, ky)         | 2026-09 | Accepté |

## Backend (`stockhub_back`)

Index du repo : [`docs/adr/INDEX.md`](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/INDEX.md)

| #                                                                                                                    | Titre                                                                     | Date       | Statut  |
| -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- | ---------- | ------- |
| [ADR-001](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-001-migration-ddd-cqrs.md)          | Migration vers DDD/CQRS                                                   | 2025-11-25 | Accepté |
| [ADR-002](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-002-choix-prisma-orm.md)            | Choix de Prisma comme ORM                                                 | 2025-11-28 | Accepté |
| [ADR-003](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-003-azure-ad-b2c-authentication.md) | Azure AD B2C pour l'authentification                                      | 2025-11-30 | Accepté |
| [ADR-004](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-004-tests-value-objects-entities.md) | Tests sur Value Objects et Entities                                       | 2025-12-02 | Accepté |
| [ADR-005](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-005-api-versioning-v2.md)           | Versioning API, démarrage en V2                                           | 2025-12-05 | Accepté |
| [ADR-006](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-006-mysql-azure-cloud.md)           | MySQL sur Azure Cloud                                                     | 2025-12-08 | Accepté |
| [ADR-007](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-007-code-quality-enforcement.md)    | Application stricte des standards de qualité                              | 2025-12-19 | Accepté |
| [ADR-008](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-008-typescript-request-type-aliases.md) | Type aliases pour les requêtes Express                                    | 2025-12-26 | Accepté |
| [ADR-009](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-009-resource-based-authorization.md) | Système d'autorisation hybride                                            | 2025-12-27 | Accepté |
| [ADR-010](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-010-ci-cd-pipeline-optimization.md) | Optimisation du pipeline CI/CD GitHub Actions                             | 2025-12-27 | Accepté |
| [ADR-011](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-011-staging-render-aiven.md)        | Staging sur Render.com et Aiven MySQL                                     | 2026-01-15 | Accepté |
| [ADR-012](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-012-upgrade-node-22.md)             | Migration vers Node.js 22 LTS                                             | 2026-03-10 | Accepté |
| [ADR-013](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-013-llm-provider-local-vs-cloud.md) | Provider LLM, Ollama local contre OpenRouter cloud                        | 2026-03-25 | Accepté |
| [ADR-014](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-014-stock-prediction-deterministic.md) | Prédictions de stock par algorithmes déterministes                        | 2026-03-25 | Accepté |
| [ADR-015](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-015-openrouter-mistral-ai-service.md) | OpenRouter et Mistral comme provider LLM                                  | 2026-03-27 | Accepté |
| [ADR-016](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-016-rest-api-style.md)              | Style d'API REST                                                          | 2026-04-08 | Accepté |
| [ADR-017](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-017-express-framework.md)           | Framework HTTP Express                                                    | 2026-04-08 | Accepté |
| [ADR-018](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-018-github-flow.md)                 | Stratégie de branches GitHub Flow                                         | 2026-04-08 | Accepté |
| [ADR-019](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-019-authorize-middleware-couches-classiques.md) | Middleware d'autorisation en couches classiques, exception hexagonale     | 2026-08-31 | Accepté |
| [ADR-020](https://github.com/SandrineCipolla/stockhub_back/blob/main/docs/adr/ADR-020-conversion-hexagonale-authorize-middleware.md) | Conversion hexagonale du middleware d'autorisation, alternative à ADR-019 | 2026-09-09 | Proposé |

## Design System (`stockhub_design_system`)

Ce repo n'a pas d'ADR à ce jour. Les décisions qui le concernent sont documentées côté front : [ADR-001](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-001-separation-design-system.md) pour la séparation en repo indépendant, [ADR-002](https://github.com/SandrineCipolla/stockHub_V2_front/blob/main/docs/adr/ADR-002-web-components-lit.md) pour le choix de Lit.

## Ajouter une ADR

1. Créer le fichier dans le `docs/adr/` du repo concerné, à partir de son `TEMPLATE.md`
2. Prendre le numéro qui suit le plus grand de ce repo
3. Ajouter la ligne dans l'`INDEX.md` du repo
4. Ajouter la ligne dans le tableau correspondant de cette page
