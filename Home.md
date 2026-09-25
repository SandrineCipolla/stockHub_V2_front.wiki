# 🏭 StockHub V2 — Documentation Projet

> Plateforme intelligente de gestion d'inventaire familial  
> **Projet RNCP Niveau 7** : Expert en Architecture et Développement Logiciel, formation Ada Tech School, certification INGETIS

---

## 🔗 Liens Rapides

| Ressource | Lien |
|---|---|
| 🚀 Application live | [Production Azure](https://brave-field-03611eb03.5.azurestaticapps.net) |
| 📖 Storybook Design System | [Chromatic](https://68f5fbe10f495706cb168751-nufqfdjaoc.chromatic.com/) |
| 📁 Frontend V2 | [stockHub_V2_front](https://github.com/SandrineCipolla/stockHub_V2_front) |
| ⚙️ Backend | [stockhub_back](https://github.com/SandrineCipolla/stockhub_back) |
| 🎨 Design System | [stockhub_design_system](https://github.com/SandrineCipolla/stockhub_design_system) |
| 📊 GitHub Project (Kanban) | [Tableau de bord](https://github.com/users/SandrineCipolla/projects/3/views/2) |

---

## 📐 Vue d'ensemble du projet

StockHub V2 est une application web moderne permettant aux familles de gérer leur inventaire domestique (alimentation, matériel créatif, hygiène...). Elle intègre des fonctionnalités d'intelligence artificielle pour anticiper les ruptures de stock et optimiser les réapprovisionnements.

Le projet est structuré en **trois repositories** interconnectés :

```
StockHub V2
├── stockHub_V2_front     → Interface React 19 + TypeScript
├── stockhub_back         → API Node.js/Express + DDD + Prisma
└── stockhub_design_system → 18 Web Components Lit + Storybook
```

---

## 📚 Navigation du Wiki

### Architecture & Technique
- [[Architecture-Globale]] — Vue système, choix technologiques, décisions d'architecture
- [[Architecture-Decision-Records]] — Journal des décisions techniques (ADR)

### Guides par composant
- [[Frontend-Guide]] — React 19, TypeScript, tests, CI/CD
- [[Backend-Guide]] — Node.js, Express, DDD, Prisma, Azure
- [[Design-System-Guide]] — Lit Web Components, Atomic Design, Storybook

### Qualité & Déploiement
- [[Qualite-et-Metriques]] — Scores Lighthouse, coverage tests, accessibilité
- [[CICD-et-Deploiement]] — GitHub Actions, Azure, Vercel

---

## 🎯 Métriques & Qualité

Les métriques en temps réel (couverture de code, audits d'accessibilité, résultats de build) sont suivies automatiquement par la CI/CD :

| Indicateur | Source de Vérité |
|---|---|
| **Build & Tests CI** | [GitHub Actions Workflows](https://github.com/SandrineCipolla/stockHub_V2_front/actions) |
| **Couverture de tests** | [Codecov Dashboard](https://codecov.io/gh/SandrineCipolla/stockHub_V2_front) |
| **Accessibilité & Storybook** | [Chromatic Storybook](https://68f5fbe10f495706cb168751-nufqfdjaoc.chromatic.com/) |
| **Audits Sécurité** | [GitHub Security Audit](https://github.com/SandrineCipolla/stockHub_V2_front/actions/workflows/security-audit.yml) |

---

## 🗓️ Contexte RNCP

**Certification visée** : RNCP Niveau 7 : Expert en Architecture et Développement Logiciel  
**École** : Ada Tech School  
**Organisme certificateur** : INGETIS  
**Soutenance** : Mars 2027  
**4 Blocs évalués** : Planification · Solutions techniques · Mise en production · Management

---


---

## 🗂️ Workflow & Planning

- [[Gestion-Issues-et-Planning]] — Priorités (P0–P4), champs board (Priorité, Estimation), méthode de chiffrage
