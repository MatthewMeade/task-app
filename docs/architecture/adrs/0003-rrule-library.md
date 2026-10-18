# 3. RRULE library

Date: 2026-10-18

## Status

Accepted

## Context

Per-period schedules (ADR 1) use RRULE (RFC 5545) for calendar dates: every Tuesday, the second Tuesday of the month, the last business day of the month, weekdays only. The rules must be evaluated in the workspace's time zone and handle DST correctly (ADR 2). Time zones and DST are exactly where recurrence libraries tend to be weakest.

## Decision

Use `rrule-temporal`.

As checked on 2026-10-18:

- Version 2.2.8, actively maintained (last release October 2026), 5 open issues, MIT licence, about 950k weekly downloads.
- Built on the Temporal API and claims full RFC 5545 support.
- Uses native Temporal where available (Node 26+, Chrome 144+, Firefox 139+) and falls back to a bundled polyfill otherwise.

## Alternatives considered

- **`rrule`**, the most widely used package (about 1.75M weekly downloads). Rejected: last release 2.8.1 in November 2023, last commit June 2024, and 217 open issues, about 96 of which mention time zones, DST or TZID.

## Consequences

- RRULE evaluation is built on Temporal, so the rest of the date logic can use the same types.
- On runtimes without native Temporal, the polyfill adds bundle size and some performance cost.
- The library is younger and less widely used than `rrule`. If it's abandoned, its Temporal base makes it easier to fork or replace than a `Date`-based library.
