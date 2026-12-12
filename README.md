# pawfect-match

This is the monorepo for the PawfectMatch platform, where dog owners match their dogs to meet up and to mate.

It is an [Nx](https://nx.dev) workspace using **pnpm**. The APIs use **NestJS** and the web apps use **Next.js**.

## Layout

```
apps/   # deployable apps: NestJS APIs and Next.js frontends
libs/   # shared code: types/DTOs, domain logic, UI components, utils
```

## Getting started

```bash
pnpm install
```

## Generating projects

```bash
# NestJS API
pnpm nx g @nx/nest:app apps/<name>-api

# Next.js frontend
pnpm nx g @nx/next:app apps/<name>-web

# Shared TypeScript library
pnpm nx g @nx/js:lib libs/<name>

# NestJS library (modules/services shared between APIs)
pnpm nx g @nx/nest:lib libs/<name>

# React library (UI shared between frontends)
pnpm nx g @nx/react:lib libs/<name>
```

## Common commands

```bash
pnpm nx serve <api-project>      # run an API in dev mode
pnpm nx dev <web-project>        # run a Next.js app in dev mode
pnpm nx run-many -t build        # build everything
pnpm nx affected -t lint test    # lint/test only what changed
pnpm nx graph                    # visualize the project graph
```
