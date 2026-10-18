# 7. Runtime: Bun

Date: 2026-10-18

## Status

Accepted

## Context

The backend and the shared code need a JavaScript runtime for running, testing and tooling. Date handling relies on Temporal (ADR 8), so built-in Temporal support matters.

## Decision

Use Bun as the runtime, for its performance and because it runs TypeScript directly, with no separate compile step.

- Bun has Temporal built in, so the server needs no polyfill. Confirmed 2026-10-18 on the development machine: `typeof Temporal` is `object`.

## Alternatives considered

- **Node.js 26**, which also has Temporal built in. Rejected in favor of Bun's performance and direct TypeScript support.

## Consequences

- `rrule-temporal` (ADR 3) uses Bun's built-in Temporal on the server.
- NestJS on Bun is not yet verified. NestJS relies on decorators and decorator metadata, which need checking before the backend milestone.
