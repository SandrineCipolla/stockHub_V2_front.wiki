# 🌍 Environnements — StockHub V2

> Architecture des environnements de déploiement frontend et backend.

---

## Vue d'ensemble

| Environnement | Frontend | Backend | Base de données |
|---|---|---|---|
| **Local** | `localhost:5173` | `localhost:3006` (Docker) | MySQL Docker (port 3308) |
| **Staging** | Vercel — branche `staging` | Render.com | Aiven MySQL (free tier) |
| **Production** | Azure Static Web Apps | Azure App Service | Azure MySQL Flexible Server |

---

## Local

| Service | URL | Démarrage |
|---|---|---|
| Frontend | `http://localhost:5173` | `npm run dev` |
| Backend | `http://localhost:3006` | Docker Compose |
| Base de données | `localhost:3308` | Docker Compose |

Variables frontend : `.env.local`
Variables backend : `.env` (voir `docs/technical/environments-setup.md`)

---

## Staging

### Frontend — Vercel

- **URL fixe** : `https://stock-hub-v2-front-git-staging-sandrinecipollas-projects.vercel.app/`
- **Branche déployée** : `staging`
- **Intégration** : GitHub native (pas de workflow GitHub Actions)
- **Déclenchement** : push sur `staging` → redéploiement automatique

Variables configurées dans le dashboard Vercel (branche Preview) :

| Variable | Valeur |
|---|---|
| `VITE_API_SERVER_URL` | `https://stockhub-back.onrender.com/api` |
| `VITE_CLIENT_ID` | Azure B2C — même app que prod |
| `VITE_FORGOT_PASSWORD_POLICY` | `B2C_1_passwordreset` |
| `VITE_SIGN_UP_SIGN_IN_POLICY` | `B2C_1_signupsignin` |

Référence complète : `.env.staging.example` à la racine du repo frontend.

### Backend — Render.com

- **URL** : `https://stockhub-back.onrender.com`
- **Branche déployée** : `staging`
- **Déclenchement** : workflow dispatch (`deploy-to-staging`) ou push sur `staging`

> ⚠️ Render.com (free tier) : cold start ~30s après inactivité.

### Azure AD B2C — Redirect URIs staging

Configuré dans Azure Portal → App Registration → Authentication (Single-page application) :
- `https://stock-hub-v2-front-git-staging-sandrinecipollas-projects.vercel.app/` ✅

---

## Production

### Frontend — Azure Static Web Apps

- **Ressource** : `stockhub-front` (West Europe)
- **URL** : `https://brave-field-03611eb03.5.azurestaticapps.net`
- **Tier** : Free (F1)
- **Branche déployée** : `main`
- **Déclenchement** : workflow GitHub Actions `azure-static-web-apps-deploy.yml`

> Azure SWA gère nativement le routing SPA (fallback sur `index.html`) — pas de configuration supplémentaire.

### Backend — Azure App Service

- **URL** : `https://stockhub-back-bqf8e6fbf6dzd6gs.westeurope-01.azurewebsites.net`
- **Plan** : F1 (quota 60 min CPU/jour)

> ⚠️ Arrêter le service après les tests : `npm run azure:stop`
> Redémarrer avant utilisation : `npm run azure:start`

### Infrastructure production

| Service | Usage |
|---|---|
| Azure Static Web Apps F1 | Frontend React (build Vite) |
| Azure App Service F1 | Backend Node.js |
| Azure MySQL Flexible Server | Base de données |
| Azure AD B2C | Authentification OAuth2 (PKCE + ROPC) |
| Application Insights | Monitoring et logs |

---

## Stratégie de branches

| Branche | Environnement | Déploiement automatique |
|---|---|---|
| `main` | Production | ✅ Azure SWA (frontend) + Azure App Service (backend) |
| `staging` | Staging | ✅ Vercel (frontend) + Render.com (backend) |
| `feat-issue-XX-*` | Preview | ✅ Vercel preview par PR |
| `fix-issue-XX-*` | Preview | ✅ Vercel preview par PR |

---

## Variables d'environnement — Référence

| Fichier | Usage |
|---|---|
| `.env.example` | Template toutes variables VITE_* (frontend) |
| `.env.staging.example` | Template variables staging (frontend) |
| `.env.local` | Valeurs locales (gitignorées) |
| `docs/technical/environments-setup.md` | Variables backend par environnement |

---

*← [[CICD-et-Deploiement]] · [[Home]]*
