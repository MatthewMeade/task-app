# 6. Repo layout

Date: 2026-10-18

## Status

Accepted

## Context

The app has a React frontend and a NestJS backend, both in TypeScript. Both need the same task-state calculation (ADR 4): the server to serve and store state, and the client to show optimistic updates before the server responds. That code has to be shared, not copied.

## Decision

One repository, with plain top-level folders:

- `frontend/`: the React app
- `backend/`: the NestJS app
- `shared/`: code used by both, starting with the task-state calculation

No monorepo tooling (Turborepo, Nx and similar) until a concrete need appears.

Each folder has its own `package.json` declaring its own dependencies. A root `package.json` lists them as Bun workspaces, so one `bun install` installs everything to the root and `shared/` can resolve its own dependencies.

`frontend/` and `backend/` import shared code through a TypeScript path alias: `@shared/...` maps to `shared/...` in `tsconfig`.

## Alternatives considered

- **Separate repositories** for frontend, backend and shared code. Rejected: the shared state calculation would need publishing and versioning, and a change to it would span several repos.
- **Monorepo tooling from the start.** Rejected for now: it adds setup and concepts before there's a problem for it to solve.
- **One root `package.json` for everything.** Rejected: frontend and backend dependencies would be mixed (the backend's production install would include React), and it would be unclear what `shared/` depends on.
- **One package per shared library.** Rejected for now: too much ceremony while there's one shared library.

## Consequences

- A change to the state calculation and its uses on both sides can land in one commit.
- Without tooling, there's no task caching or dependency-aware builds. CI runs everything on every change until that becomes too slow.
- Adding tooling later is an additive change that supersedes this ADR.
- Every tool that resolves imports has to know the alias. Bun reads `tsconfig` paths itself, but Vite needs its own alias config (or a plugin that reads `tsconfig`), and so does any other bundler or test runner added later.
