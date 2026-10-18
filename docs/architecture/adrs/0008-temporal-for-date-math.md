# 8. Temporal for date math

Date: 2026-10-18

## Status

Accepted

## Context

Task state (ADR 4) is mostly date math: rounding windows to whole days in the workspace's time zone, adding calendar days so DST doesn't move day boundaries, and exact durations for hour-based windows (ADR 2). JavaScript's `Date` has no time-zone-aware arithmetic. `rrule-temporal` (ADR 3) already uses Temporal for RRULE evaluation.

## Decision

Use the Temporal API for all date math, in `shared/`, the backend and the frontend. No `Date`-based date libraries.

- Exact moments are `Temporal.Instant`. Day-based calculations use `Temporal.ZonedDateTime` in the workspace's time zone. Window lengths are `Temporal.Duration`.
- The server uses Bun's built-in Temporal (ADR 7).
- The frontend uses built-in Temporal where the browser has it, and `temporal-polyfill` where it doesn't.

## Alternatives considered

- **Temporal only inside the RRULE library, with `Date` (or a `Date`-based library) elsewhere.** Rejected: most of the state calculation is time-zone-aware calendar arithmetic, which is what Temporal provides and `Date` doesn't. Two date models would also need converting between at every boundary with the RRULE code.

## Consequences

- Safari, and therefore every browser on iOS, had not shipped Temporal as of mid-2026. Those users download the polyfill, about 20 KB.
- The state calculation's types and API use Temporal types, so anything calling it does too.
- Database and API boundaries need conversions between Temporal types and their stored or serialized forms.
