# 🎨 Design System Guide — stockhub_design_system

**Repository** : [github.com/SandrineCipolla/stockhub_design_system](https://github.com/SandrineCipolla/stockhub_design_system)  
**Storybook live** : [Chromatic](https://68f5fbe10f495706cb168751-nufqfdjaoc.chromatic.com/)  
**Package npm** : `@stockhub/design-system` v1.3.2

---

## Vue d'ensemble

Le Design System est un **repository indépendant** publié comme package npm et consommé par le frontend. Il contient **18 Web Components** réutilisables construits avec **Lit Element**, documentés dans Storybook et déployés en continu via Chromatic.

**Pourquoi Web Components avec Lit ?**
- Framework agnostique — fonctionne en React, HTML natif, ou tout autre framework
- Très léger (Lit = ~5KB)
- Isolation via Shadow DOM — pas de fuite de styles
- Standard web natif

---

## Installation & Utilisation

```bash
npm install @stockhub/design-system
```

```typescript
// Dans l'application React
import '@stockhub/design-system/dist/index.js'

// Utilisation JSX
<sh-button variant="primary" iconBefore="Plus">Ajouter</sh-button>
<sh-badge variant="success">En stock</sh-badge>
<sh-status-badge status="critical"></sh-status-badge>
```

---

## Catalogue des composants

### Atoms (5 composants)

| Composant | Description |
|---|---|
| `<sh-badge>` | Badge coloré (success, warning, danger, info) |
| `<sh-icon>` | Icône Lucide (1000+ disponibles, PascalCase) |
| `<sh-input>` | Champ de saisie avec validation |
| `<sh-logo>` | Logo StockHub |
| `<sh-text>` | Typographie (title, body, caption) |

### Molecules (7 composants)

| Composant | Description |
|---|---|
| `<sh-button>` | Bouton (primary, secondary, ghost, danger) avec icônes |
| `<sh-card>` | Carte conteneur avec glassmorphism |
| `<sh-metric-card>` | KPI card avec tendance (↑↓) |
| `<sh-quantity-input>` | Input numérique +/- |
| `<sh-search-input>` | Barre de recherche avec debounce |
| `<sh-stat-card>` | Carte statistique |
| `<sh-status-badge>` | Badge statut stock (5 états) |

### Organisms (6 composants)

| Composant | Description |
|---|---|
| `<sh-header>` | En-tête avec auth, thème toggle |
| `<sh-footer>` | Pied de page |
| `<sh-page-header>` | En-tête de page avec breadcrumb |
| `<sh-ia-alert-banner>` | Bannière alertes IA |
| `<sh-stock-card>` | Carte produit complète avec actions |
| `<sh-stock-prediction-card>` | Prédictions ML rupture de stock |

---

## Système de Design Tokens

Les tokens sont la **source unique de vérité** pour les valeurs visuelles :

```
src/tokens/tokens.json   →   design-tokens.css   →   composants
```

```bash
npm run tokens:generate   # Génère le CSS depuis tokens.json
npm run tokens:watch      # Mode watch
```

**150+ variables CSS disponibles** :
- **Couleurs** : 6 palettes × 9 nuances (primary, success, warning, danger, neutral, info)
- **Spacing** : xs, sm, md, lg, xl, 2xl
- **Typographie** : tailles, poids, hauteurs de ligne
- **Bordures** : radius, épaisseur
- **Ombres** : sm, md, lg, xl

```css
/* Exemple dans un composant Lit */
static styles = css`
  button {
    background: var(--color-primary-500);
    padding: var(--spacing-md);
    border-radius: var(--border-radius-lg);
  }
`;
```

---

## Thèmes Dark / Light

Le Design System supporte les deux thèmes via l'attribut `data-theme` :

```html
<sh-button data-theme="dark">Bouton sombre</sh-button>
<sh-button data-theme="light">Bouton clair</sh-button>
```

Dans Storybook, un **toggle global** synchronise automatiquement tous les composants affichés.

---

## `<sh-status-badge>` — 5 statuts de stock

Composant clé pour la différenciation visuelle des stocks :

```html
<sh-status-badge status="optimal"></sh-status-badge>     <!-- vert, CheckCircle -->
<sh-status-badge status="low"></sh-status-badge>          <!-- orange, AlertCircle -->
<sh-status-badge status="critical"></sh-status-badge>     <!-- rouge + pulse, AlertTriangle -->
<sh-status-badge status="out-of-stock"></sh-status-badge> <!-- gris + pulse, XCircle -->
<sh-status-badge status="overstocked"></sh-status-badge>  <!-- bleu, TrendingUp -->
```

---

## `<sh-stock-prediction-card>` — IA

Carte de prédiction ML pour anticiper les ruptures :

```html
<sh-stock-prediction-card
  stock-name="Café Arabica Bio"
  risk-level="critical"
  days-until-rupture="2"
  confidence="92"
  daily-consumption-rate="15.5"
  current-quantity="31"
  recommended-reorder-quantity="100"
  show-details
></sh-stock-prediction-card>
```

**Niveaux de risque** : `critical` (rouge) · `high` (orange) · `medium` (orange clair) · `low` (vert)

---

## Tests

**9 composants ont des tests d'interaction complets** (44 tests via `@storybook/test`) :

- Tous les événements custom vérifiés avec leur payload
- États : loading, disabled, error, validation, navigation clavier
- Shadow DOM : gestion simple et imbriquée

```bash
npm run storybook
# Naviguer vers les stories "InteractionTest*"
```

---

## CI/CD

```yaml
Workflow GitHub Actions :
├── Build Storybook (artifact partagé)
├── Tests d'interaction (Playwright + Storybook)
├── Visual regression (Chromatic) — sur PR et master
├── Audit conventions de nommage
├── Lighthouse audit (tous les composants) — sur master
└── Deploy rapport GitHub Pages — sur master
```

**Chromatic** : chaque PR génère une URL de preview pour review visuelle.

---

## Développer un nouveau composant

```typescript
// 1. Créer src/components/atoms/mon-composant/sh-mon-composant.ts
import { LitElement, html, css } from 'lit'
import { customElement, property } from 'lit/decorators.js'

@customElement('sh-mon-composant')
export class ShMonComposant extends LitElement {
  @property() variant: 'success' | 'warning' = 'success'

  static styles = css`
    :host { display: inline-block; }
  `

  render() {
    return html`<span class="${this.variant}"><slot></slot></span>`
  }
}

// 2. Créer sh-mon-composant.stories.ts
// IMPORTANT : utiliser template strings simples, pas html de Lit
export const Default: Story = {
  render: () => `<sh-mon-composant variant="success">Contenu</sh-mon-composant>`
}

// 3. Exporter dans src/index.ts
export * from './components/atoms/mon-composant/sh-mon-composant'
```

---

*← [[Frontend-Guide]] · [[Qualite-et-Metriques]] → · [[Home]] →*

---

## Releases automatiques (Release Please)

Depuis mars 2026, le DS utilise **Release Please** pour automatiser les releases.

**Workflow** : `.github/workflows/release-please.yml` sur la branche `master`.

- Chaque merge de Conventional Commit dans `master` → PR de release créée/mise à jour automatiquement
- Merge de la PR de release → tag Git + GitHub Release créés

**Versions publiées** :

| Version | Date | Changements |
|---|---|---|
| v1.3.2 | Mars 2026 | Fix aria-label propagation sh-button, Storybook v10 |
| v1.3.1 | Avant mars 2026 | Version initiale |

---

## Correctifs accessibilité (v1.3.2)

- **`sh-button`** : ajout de `attribute: 'aria-label'` sur le décorateur `@property` — l'attribut HTML `aria-label` est maintenant correctement propagé au `<button>` interne dans le Shadow DOM (fix Lighthouse `button-name`)
- **Issues ouvertes** : #33 (sh-header notifications label mismatch), #34 (button-name persistant)
