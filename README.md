# EvenementsCampus

Plateforme de gestion et de participation aux événements universitaires : une API (NestJS + Prisma/PostgreSQL), une application web d'administration (React + Vite), une application mobile étudiant et une application mobile admin (React Native / Expo).

Le cahier des charges fait foi : `docs/cahier-des-charges/Cahier_des_charges_EvenementsCampus_v1.1.pdf`.

## État du dépôt

À ce stade, le dépôt ne contient que **la structure des dossiers** (un `.gitkeep` par dossier terminal), le `.gitignore` et ce README. Le socle technique (workspace pnpm, `package.json` racine, `tsconfig.base.json`, schéma Prisma, première application) arrive à l'étape 1 du planning.

## Arborescence

```
evenements-campus/
├── apps/
│   ├── api/                        # Back NestJS
│   │   ├── prisma/
│   │   │   └── migrations/
│   │   └── src/
│   │       ├── common/             # guards, decorators, filters, pipes
│   │       ├── config/
│   │       ├── prisma/             # service Prisma
│   │       └── modules/
│   │           ├── auth/
│   │           ├── users/
│   │           ├── events/
│   │           ├── registrations/
│   │           ├── community/      # adhésion au chat d'un événement
│   │           ├── chat/           # gateway WebSocket + messages
│   │           └── notifications/
│   ├── web/                        # React + Vite (admin)
│   │   └── src/
│   │       ├── assets/
│   │       ├── components/
│   │       ├── features/
│   │       │   ├── auth/
│   │       │   ├── events/
│   │       │   └── registrations/
│   │       ├── hooks/
│   │       ├── layouts/
│   │       ├── lib/
│   │       ├── pages/
│   │       └── routes/
│   ├── mobile-etudiant/            # Expo (React Native)
│   │   ├── assets/
│   │   └── src/
│   │       ├── components/
│   │       ├── features/
│   │       │   ├── auth/
│   │       │   ├── events/
│   │       │   ├── registrations/
│   │       │   └── chat/
│   │       ├── hooks/
│   │       ├── navigation/
│   │       ├── screens/
│   │       └── services/
│   └── mobile-admin/               # Expo (React Native)
│       ├── assets/
│       └── src/
│           ├── components/
│           ├── features/
│           │   ├── auth/
│           │   └── events/
│           ├── hooks/
│           ├── navigation/
│           ├── screens/
│           └── services/
├── packages/
│   ├── shared/                     # types, enums, schémas de validation
│   │   └── src/
│   │       ├── types/
│   │       ├── schemas/
│   │       └── constants/
│   ├── api-client/                 # client HTTP typé, réutilisé par web et mobiles
│   │   └── src/
│   └── config/                     # configs partagées (tsconfig, eslint, prettier)
├── docs/
│   ├── cahier-des-charges/
│   ├── conception/                 # MCD, diagrammes UML, architecture
│   └── maquettes/
└── scripts/                        # scripts utilitaires (seed, setup...)
```

## Rôle des dossiers

| Dossier | Rôle |
|---|---|
| `apps/api` | API REST + WebSocket (NestJS, TypeScript). Un module NestJS par domaine sous `src/modules/`. |
| `apps/api/prisma` | `schema.prisma` et `migrations/` versionnées. |
| `apps/api/src/common` | Guards (rôles ETUDIANT / ADMIN), décorateurs, filtres d'erreurs, pipes. |
| `apps/api/src/config` | Lecture et validation des variables d'environnement. |
| `apps/api/src/prisma` | `PrismaService` (connexion à la base). |
| `apps/web` | Tableau de bord d'administration (React + Vite + Tailwind + shadcn/ui). |
| `apps/mobile-etudiant` | Application mobile étudiante (Expo) : événements, inscription, communauté, chat. |
| `apps/mobile-admin` | Application mobile admin (Expo) : consultation, création, inscrits, modération. |
| `packages/shared` | Types, enums, schémas de validation, constantes partagés. Aucune dépendance vers NestJS ou Prisma. |
| `packages/api-client` | Client HTTP typé et gestion des jetons, consommé par le web et les deux mobiles. |
| `packages/config` | Configurations partagées (tsconfig, ESLint, Prettier). |
| `docs` | Livrables : cahier des charges, conception (MCD, UML), maquettes. |
| `scripts` | Scripts utilitaires (initialisation, données de démonstration). |

## Prérequis

Versions relevées sur le poste de référence :

| Outil | Version |
|---|---|
| Node.js | 24.22.1 |
| pnpm | 12.15.0 |
| Git | 2.56.1 |

Base de données : PostgreSQL hébergé (Neon ou Supabase, offre gratuite) — aucun PostgreSQL local n'est installé sur le poste de référence. Les secrets vont dans un fichier `.env` local, jamais dans Git ; un `.env.example` sera fourni à l'étape 1.

Les commandes d'installation et de lancement seront ajoutées ici à mesure que les applications sont créées (étape 1 : socle).

## Conventions

- **Branches** : `main` (stable, étiquetée à chaque jalon), `develop` (intégration), `feature/<étape>` créée depuis `develop` et fusionnée par pull request ou merge `--no-ff`.
- **Commits** : `type(scope): sujet à l'impératif` (72 caractères maximum), puis un corps en puces par bloc fonctionnel.
- **Code** : TypeScript, ESLint / Prettier fournis par `packages/config`.
- **API** : un module NestJS par domaine dans `apps/api/src/modules/` ; routes et règles de gestion selon les sections 3, 6 et 7 du cahier des charges.
- **Web et mobile** : une feature par domaine dans `src/features/`.
- **Dépendances entre paquets** : `apps/*` dépend de `packages/api-client` et `packages/shared` ; `packages/api-client` dépend de `packages/shared` ; jamais l'inverse.

## Documentation

| Document | Chemin |
|---|---|
| Cahier des charges (v1.1) | `docs/cahier-des-charges/Cahier_des_charges_EvenementsCampus_v1.1.pdf` |
| MCD et diagrammes | `docs/conception/` (à produire) |
| Maquettes | `docs/maquettes/` (à produire) |
| Documentation de l'API | Swagger, exposé par l'API (à produire) |

## Équipe

| Membre | Part |
|---|---|
| à compléter | à compléter |
