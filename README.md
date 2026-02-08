# Inelys LMNP

Plateforme web pour la gestion LMNP (loueur en meublé non professionnel) : suivi des biens, recettes/charges, amortissements et clôture fiscale.

**Statut :** production  
**Rôle :** Tech lead & développeur full‑stack  
**Public cible :** utilisateurs LMNP (non communiqué plus précisément)  
**Accès production :** `https://app.my-lmnp.fr`
**Site vitrine :** `https://my-lmnp.fr`

## Résumé
**Problème résolu :** gestion des déclarations LMNP et des données associées dans un outil unique.  
**Solution :** application web avec API GraphQL, validations strictes et modules métier dédiés.

## Périmètre MVP (constaté dans le code)
- Authentification et gestion des tokens (accès/refresh/reset/activation/csrf)
- Gestion des biens et investissements
- Recettes et charges
- Amortissements
- Écritures comptables et clôture fiscale
- Analytique et reporting de base

## Architecture
- Backend : architecture modulaire orientée feature (NestJS), avec séparation par module métier et utilitaires partagés.
- Frontend : architecture feature-based (`features/`) + App Router (`app/`).

## Stack
**Backend**
- NestJS 11 (TypeScript strict)
- GraphQL (Apollo)
- TypeORM + PostgreSQL
- Zod (validation)
- Sentry
- Docker (multi-env)

**Frontend**
- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS + Radix UI
- TanStack Query, React Hook Form, Zod
- GraphQL (graphql-request)

**Monitoring**
- Prometheus
- Grafana
- cAdvisor
- Node Exporter

## Tests
**Backend**
- Jest (unitaires)
- Jest e2e (via `test:e2e`)
- Supertest

**Frontend**
- Jest + React Testing Library (unitaires)
- Cypress (E2E)

## Sécurité
- JWT (access/refresh) + tokens dédiés (reset/activation/csrf)
- Hash des mots de passe (bcrypt)
- Rate limiting (NestJS Throttler)
- En-têtes de sécurité (Helmet)
- Protection GraphQL (graphql-armor)

## Structure des dossiers
```
.
├── inelys-lmnp-back/
│   ├── src/
│   │   ├── modules/          # Modules métier (auth, biens, recettes, amortissements, etc.)
│   │   ├── shared/           # Utilitaires partagés
│   │   └── database/         # Migrations et configuration DB
│   ├── docs/                 # Documentation technique
│   └── test/                 # Tests e2e
├── inelys-lmnp-front/
│   ├── app/                  # Routes App Router
│   ├── features/             # Features (feature-based)
│   ├── components/           # UI partagés
│   ├── lib/                  # Utilitaires
│   └── cypress/              # Tests E2E
└── inelys-lmnp-monitoring/
    └── docker-compose.dev.yml
```

## Contexte d’exécution
Projet privé. Aucun code publié.
