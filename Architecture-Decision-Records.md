# 📋 Architecture Decision Records — StockHub V2

Les ADR documentent les décisions techniques significatives prises pendant le projet, leur contexte et les alternatives considérées. Ce journal est précieux pour la certification RNCP (Bloc 2 — Solutions techniques).

## Index

| # | Décision | Date | Statut |
|---|---|---|---|
| [ADR-001](#adr-001--séparation-du-design-system-en-repository-indépendant) | Séparation du Design System en repository indépendant | Oct 2025 | ✅ |
| [ADR-002](#adr-002--web-components-lit-plutôt-que-composants-react-purs) | Web Components Lit plutôt que composants React purs | Oct 2025 | ✅ |
| [ADR-003](#adr-003--architecture-ddd--cqrs-pour-le-backend) | Architecture DDD + CQRS pour le backend | Automne 2025 | ✅ |
| [ADR-004](#adr-004--types-typescript-centralisés-dans-srctypes) | Types TypeScript centralisés dans src/types/ | Oct 2025 | ✅ |
| [ADR-005](#adr-005--fixtures-de-test-centralisées-dans-testfixtures) | Fixtures de test centralisées dans test/fixtures/ | Oct 2025 | ✅ |
| [ADR-006](#adr-006--déploiement-frontend-sur-vercel-plutôt-quazure-static-web-apps) | Déploiement frontend sur Vercel plutôt qu'Azure Static Web Apps | Automne 2025 | ✅ |
| [ADR-007](#adr-007--coexistence-api-v1-et-v2) | Coexistence API V1 et V2 | Automne 2025 | ✅ |
| [ADR-008](#adr-008--choix-du-framework-frontend--react-19) | Choix du framework frontend : React 19 | Avr 2025 | ✅ |
| [ADR-009](#adr-009--vite-comme-build-tool-plutôt-que-create-react-app--webpack) | Vite comme build tool plutôt que Create React App / Webpack | Avr 2025 | ✅ |
| [ADR-010](#adr-010--css-moderne--container-queries-et-has) | CSS moderne : Container Queries et :has() | Fév 2026 | ✅ |
| [ADR-011](#adr-011--dual-view-responsive-items-mobile-cards--desktop-table) | Dual-view responsive items : mobile cards + desktop table | Juin 2026 | ✅ |
| [ADR-012](#adr-012--playwright-avec-auth-interactive-réelle-plutôt-que-mockée-pour-les-e2e-frontend) | Playwright avec auth interactive réelle (plutôt que mockée) pour les E2E frontend | Juil 2026 | ✅ |
| [ADR-013](#adr-013-backend--provider-llm--ollama-local-vs-openrouter-cloud) | (Backend) Provider LLM — Ollama local vs OpenRouter cloud | Mars 2026 | ✅ |
| [ADR-014](#adr-014-backend--prédictions-de-stock--algorithmes-déterministes) | (Backend) Prédictions de stock — algorithmes déterministes | Mars 2026 | ✅ |
| [ADR-015](#adr-015-backend--openrouter--mistral-comme-provider-llm-pour-laiservice) | (Backend) OpenRouter + Mistral comme provider LLM | Mars 2026 | ✅ |
| [ADR-016](#adr-016-backend--style-dapi--rest) | (Backend) Style d'API — REST | Avril 2026 | ✅ |
| [ADR-017](#adr-017-backend--framework-http--express) | (Backend) Framework HTTP — Express | Avril 2026 | ✅ |
| [ADR-018](#adr-018-backend--stratégie-de-branches--github-flow) | (Backend) Stratégie de branches — GitHub Flow | Avril 2026 | ✅ |
| [ADR-019](#adr-019-backend--middleware-dautorisation-http-en-couches-classiques-exception-hexagonale) | (Backend) Middleware d'autorisation HTTP en couches classiques | Août 2026 | ✅ |

> Les ADR marquées **(Backend)** sont détaillées dans `stockhub_back/docs/adr/` ; seul un résumé avec lien vers la référence complète figure ici.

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

## ADR-008 — Choix du framework frontend : React 19

**Date** : Avril 2025
**Statut** : ✅ Accepté

**Contexte**
Choix du framework principal pour StockHub V2, avec deux contraintes réelles :
employabilité (projet RNCP visant une insertion professionnelle) et stratégie
cross-platform (app mobile envisagée en V3).

**Décision**
React 19 + TypeScript 5.8 + Vite 6.

**Raisons**
**Employabilité** — React représente 44.7% d'utilisation professionnelle
(Stack Overflow Developer Survey 2025) et domine les offres d'emploi et
d'alternance en France. Pour un projet de certification visant l'insertion
professionnelle, choisir une technologie représentative du marché est une
décision d'architecture à part entière.

**Stratégie cross-platform** — React Native partage les mêmes paradigmes
(composants, hooks, TypeScript). Une V3 mobile de StockHub pourrait réutiliser
la logique métier (hooks, types, services) sans repartir de zéro. Le Design
System en Web Components reste framework-agnostique et compatible avec
React Native Web si nécessaire.

**React 19 spécifiquement** — Les nouvelles primitives (Actions, `useOptimistic`)
simplifient la gestion des états asynchrones. Meilleure interopérabilité native
avec les Web Components — critique pour l'intégration du design system Lit.

**Alternatives non retenues**
Vue 3, Svelte, Next.js, Angular ont été identifiés mais non évalués en
profondeur — le rapport coût/bénéfice ne justifiait pas une investigation
poussée étant donné les contraintes de temps (développement solo, ~1 jour/semaine)
et la clarté des critères de choix.

**Pourquoi pas Next.js** — StockHub est une SPA entièrement authentifiée
derrière Azure B2C. Le SSR de Next.js n'apporte aucune valeur sur des pages
privées, et ajoute une complexité de déploiement inutile.

**Conscience des tendances**
Tendances suivies mais non retenues pour ce projet :

- **Signals** (Solid.js, Vue) — réactivité fine-grained plus performante que le VDOM
- **Server Components** — pertinents pour apps publiques avec SEO, sans valeur pour une SPA authentifiée
- **Islands Architecture** (Astro) — optimal pour sites majoritairement statiques

---

## ADR-009 — Vite comme build tool plutôt que Create React App / Webpack

**Date** : Avril 2025
**Statut** : ✅ Accepté

**Contexte**
Choix de l'outil de build pour le frontend React 19 + TypeScript.
Create React App (CRA) était le standard historique mais est officiellement
déprécié depuis 2023.

**Décision**
Vite 6 avec le plugin `@vitejs/plugin-react`.

**Raisons**
CRA est déprécié — la documentation React officielle ne le recommande plus
depuis 2023. Vite offre un démarrage quasi-instantané (HMR < 100ms vs
plusieurs secondes avec Webpack) grâce aux ES modules natifs en développement.
La configuration TypeScript et les alias de chemins (`@/`) sont nativement
supportés sans éjection. Vite est recommandé par l'écosystème React (Vite,
Remix, Next.js ont tous migré vers des bundlers modernes).

**Alternatives non retenues**
- Create React App : déprécié officiellement, non maintenu
- Webpack standalone : complexité de configuration injustifiée pour un projet solo
- Parcel : moins adopté en entreprise, écosystème plus restreint
- Turbopack (Next.js) : lié à Next.js, non applicable à une SPA Vite

**Résultats mesurés**
Build de production : 113.99 KB gzippé.
Lighthouse Performance : 99/100.

---

## ADR-010 — CSS moderne : Container Queries et :has()

**Date** : Février 2026
**Statut** : ✅ Accepté

**Contexte**
StockHub V2 utilise TailwindCSS avec des breakpoints viewport (`@media`) pour les layouts responsives. Deux fonctionnalités CSS modernes — `@container` et `:has()` — offrent des capacités complémentaires non disponibles via Tailwind seul.

**Décision**
Adopter `@container` pour les grilles de composants réutilisables et `:has()` pour la différenciation visuelle basée sur le contenu, dans `src/styles/index.css`.

**Raisons — @container plutôt que @media pour StockGrid**
`StockGrid` utilise des breakpoints viewport Tailwind (`lg:grid-cols-2`, `xl:grid-cols-3`). Ces breakpoints fonctionnent correctement sur le Dashboard actuel, mais échoueraient si le composant était embarqué dans une sidebar ou une modal plus étroite que le viewport. `@container` répond à la largeur du **conteneur immédiat** (`stock-grid-container`), garantissant un comportement cohérent dans n'importe quel contexte d'insertion. Les breakpoints sont définis en rem du conteneur (560px → 2 colonnes, 900px → 3 colonnes).

**Raisons — :has() pour la mise en évidence des stocks en alerte**
React pourrait gérer la mise en évidence via un state (`hasCritical`) et des classes conditionnelles, mais cela implique un re-render. `:has()` permet au CSS de détecter l'attribut `[status]` posé sur `<sh-stock-card>` (Web Component) et d'appliquer un outline discret sur le conteneur parent, de façon déclarative et synchrone. Zéro JavaScript, zéro re-render, toujours en phase avec le DOM.

**Compatibilité**
`@container` : Chrome 105+, Firefox 110+, Safari 16+ ✅
`:has()` : Chrome 105+, Firefox 121+, Safari 15.4+ ✅
Ces fonctionnalités couvrent 95%+ des navigateurs modernes (caniuse.com, Q1 2026).

**Alternatives non retenues**
- Plugin `tailwindcss-container-queries` : ajoute une dépendance pour ce qui peut être fait en CSS natif
- State React + className conditionnels pour `:has()` : re-render inutile pour une information purement visuelle
- `ResizeObserver` + JS pour `@container` : complexité injustifiée

---

---

## ADR-011 — Dual-view responsive items : mobile cards + desktop table

**Date** : Juin 2026
**Statut** : ✅ Accepté
**Issue** : #165

**Contexte**
La page `StockDetailPage` affichait les items dans un tableau HTML. Sur mobile, ce tableau était illisible et les boutons d'action (masqués derrière un `opacity-0 group-hover:opacity-100`) étaient inaccessibles sur écran tactile.

**Décision**
Approche **dual-view CSS** : deux sections coexistent dans le DOM, visibilité alternée via Tailwind :
- `md:hidden` → `ItemMobileCard` (vue cards empilées, mobile)
- `hidden md:block` → tableau HTML (vue desktop, inchangée)

Les deux vues partagent le même state parent (`editingQuantityId`, `inlineQuantityValue`) et les mêmes callbacks.

**Contrainte critique découverte : conflit `autoFocus`**
Quand `editingQuantityId` est défini, les deux vues rendent simultanément un `<input autoFocus>`. Dans jsdom (tests) et dans les navigateurs, deux éléments avec `autoFocus` déclenchent un cycle focus/blur immédiat : le second focus déclenche le `onBlur` du premier qui remet `editingQuantityId = null` — l'input se ferme aussitôt. **Fix** : `autoFocus` retiré de `ItemMobileCard` uniquement (l'input desktop le conserve pour l'UX clavier).

**Impact tests**
jsdom ne filtre pas le CSS — les deux vues sont visibles simultanément. `getByText('Tomates')` trouvait deux éléments. Solution : `data-testid="qty-edit-span-{id}"` et `data-testid="qty-input-{id}"` sur les éléments du tableau desktop, utilisés pour cibler précisément la vue desktop dans les tests.

**Alternatives écartées**
- `overflow-x-scroll` seul : UX dégradée, navigation difficile
- Composant DS `<sh-stock-item-card>` : props insuffisants (pas de rôles, pas d'inline edit)
- State local dans `ItemMobileCard` : désynchronisation entre les deux vues

**ADR local** : `docs/adr/ADR-001-items-responsive-dual-view.md`

---

## ADR-012 — Playwright avec auth interactive réelle (plutôt que mockée) pour les E2E frontend

**Date** : Juillet 2026
**Statut** : ✅ Accepté
**Issues** : #101, #66

**Contexte**
Le backend dispose déjà de tests E2E via ROPC (`acquireTokenByUsernamePassword`,
`@azure/msal-node`, policy `B2C_1_ROPC`) — rapides mais non-interactifs : ils
testent l'API REST, jamais l'écran de login réellement affiché à
l'utilisateur. Pour valider le parcours frontend complet (clic "Se
connecter" → redirection Azure AD B2C → saisie identifiants → retour sur
l'app → dashboard), il fallait une approche différente.

**Décision**
Playwright avec authentification **interactive réelle** contre la policy
`B2C_1_signupsignin` (celle utilisée en production par l'app), et non un
mock d'auth ou un contournement ROPC côté frontend. Session capturée une
fois via un projet `setup` puis réutilisée par `storageState` pour les
tests suivants.

**Raisons**
- Un mock d'authentification ne valide rien du vrai risque : la policy
  `signupsignin` aurait pu avoir un MFA/code de vérification bloquant
  l'automatisation — seul un run réel le confirme ou l'infirme (confirmé
  absent après un run CI réussi).
- Réutilise le compte de test déjà provisionné pour le backend
  (`sandrine.cipolla@gmail.com`) plutôt que d'investir dans un nouveau
  compte B2C dédié — la création programmatique avait déjà échoué à
  plusieurs reprises côté backend (voir
  `stockhub_back/docs/troubleshooting/e2e-azure-ropc-issues.md`).

**Piège découvert en cours de route**
MSAL est configuré en `cacheLocation: 'sessionStorage'`
(`src/config/authConfig.ts`). `storageState()` de Playwright ne capture que
cookies + localStorage, jamais le sessionStorage — sans contournement,
chaque test réutilisant la session perdait l'auth. Fix : sérialisation
manuelle du sessionStorage après login (`auth.setup.ts`), réinjection via
`context.addInitScript()` dans un fixture partagé (`tests/e2e-frontend/fixtures.ts`)
avant l'exécution du code de l'app. Documenté en détail dans
`docs/E2E_TESTS_GUIDE.md` du repo Front — piège généralisable à tout projet
MSAL + Playwright.

**CI** : workflow séparé (`e2e-frontend.yml`), déclenché manuellement ou
chaque lundi — volontairement **pas** sur chaque push/PR, pour ne pas
rendre la CI principale dépendante d'un login réseau réel contre Azure B2C
(latence, flakiness potentielle, credentials réels en jeu).

**Conséquences positives**
- Couvre un risque que les tests unitaires (mockés) et les tests E2E
  backend (ROPC) ne peuvent pas couvrir : le vrai parcours de login tel que
  vécu par l'utilisateur
- Réutilise l'infrastructure existante (compte de test, secrets GitHub déjà
  configurés côté backend)

**Conséquences négatives**
- Dépendance à un compte réel personnel plutôt qu'un compte de test dédié
  — accepté par défaut faute d'alternative viable (cf. échecs de
  provisioning programmatique)
- Tests plus lents et plus fragiles qu'un mock (réseau réel vers
  `b2clogin.com`) — compensé par l'exécution hors du flux CI principal

**Alternatives non retenues**
- Mock complet de l'auth (MSAL stubbé) : ne teste jamais le vrai risque
  (MFA, changement de policy B2C, régression de l'écran de login)
- ROPC côté frontend comme le backend : non représentatif, ROPC est conçu
  pour des clients de confiance (API), pas pour simuler un utilisateur
  cliquant dans une UI

**Bénéfice concret confirmé (24/07/2026)** : le premier test de workflow
réel (#66, création de stock) a révélé un **incident de production**
totalement indépendant du test lui-même — `GET`/`POST /api/v2/stocks`
renvoyaient 500 pour tout le monde à cause de 6 migrations Prisma jamais
appliquées à la prod (détail :
`stockhub_back/docs/troubleshooting/prod-migration-drift.md`). Un test E2E
contre l'app et l'API réelles aurait détecté ce problème dès le premier
run — un mock complet ne l'aurait jamais vu. Illustration directe de la
raison d'être de cette décision.

**Piège de sélecteur découvert au passage** : les Web Components Lit
n'exposent pas forcément leurs props React comme attributs HTML reflétés
(`sh-stock-card[name="..."]` ne matchait jamais malgré un élément bien
présent et visible). Préférer `getByRole()` (rôle accessible réel) aux
sélecteurs CSS d'attribut pour ces composants — voir
`tests/e2e-frontend/workflows/stock-creation.e2e.test.ts`.

**Clôture (24/07/2026)** : les 3 workflows restants de #66 (gestion
d'items, mise à jour de quantité) ajoutés et validés — **5/5 tests E2E
verts en CI**. Un second piège de sélecteur trouvé au passage :
`getByLabel('Nom', { exact: true })` bloquait 30s sur le formulaire
d'ajout d'item — le `<label>` contient le texte "Nom" + un
`<span aria-hidden="true">*</span>` pour l'astérisque de champ requis, et
c'est ce texte brut (avec le `*`) que `getByLabel` matche, pas
l'accessible name calculée pour le textbox associé (qui exclut bien le
`*`). Les deux valeurs divergent silencieusement. Fix : sélecteurs par
`id`, plus robustes que `getByLabel` face à ce genre de marquage
required-field. Détail : `tests/e2e-frontend/helpers/item-actions.ts`.

---

*← [[CICD-et-Deploiement]] · [[Home]] →*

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
