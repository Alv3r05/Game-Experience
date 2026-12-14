# GameExperience

GameExperience is a planned platform for evaluating, understanding, and comparing video game experiences using structured player feedback and external game reviews.

## Technology stack

- Web: React, Vite, TypeScript, Tailwind CSS, React Router, TanStack Query, and Zustand.
- API: Node.js, Express, TypeScript, Prisma, MySQL, and JWT authentication.
- Workspace: pnpm Workspaces.

## Repository structure

- `apps/web`: feature-oriented web application.
- `apps/api`: domain-oriented API. Modules are organized under `src/modules`; controllers handle requests, services contain business logic, and repositories handle database access.
- `packages/contracts`: API contracts, DTOs, and validation schemas only when shared by applications.
- `docs`: product, methodology, architecture, database, API, and design documentation.
- `.github`: future GitHub configuration.

## Development status

Initial workspace configuration only. Application features, API endpoints, authentication, and database models are not implemented. Empty directories are not tracked by Git and will be added to version control when they contain real files.

## Getting started

Use Node.js 22.12 or newer and pnpm 12.16.1.

```sh
pnpm install
pnpm -r list --depth -1
```

The second command lists the workspace packages. Build, test, and development scripts will be added when application source code exists.
