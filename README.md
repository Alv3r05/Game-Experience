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

The web application has a minimal entry point, and the API exposes `GET /health`. Product features, authentication, database models, and database connections are not implemented. Empty directories are not tracked by Git and will be added to version control when they contain real files.

## Getting started

Use Node.js 22.12 or newer and pnpm 12.16.1.

```sh
pnpm install
pnpm -r list --depth -1
pnpm dev
```

The second command lists the workspace packages. Run `pnpm dev:web` or `pnpm dev:api` to start either application separately. The API defaults to port 3000; set the `PORT` environment variable to change it.

Use `pnpm typecheck` to check both applications and `pnpm build` to build them. After building, run `pnpm --filter @game-experience/api start` for the API or `pnpm --filter @game-experience/web preview` to preview the web build.

The contracts package has no public contract exports yet. Add exports and workspace dependencies when real shared contracts are introduced.
