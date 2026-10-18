# 01. Prove the data model: requirements

## Goal

Prove that the task model in ADRs 0001–0005 works: given a task's events, the app can say what the task looks like at any moment, and what its history looked like over any period, including across schedule changes.

## Scope

### In

A pure TypeScript package in `shared/` (ADR 0006), run with Bun (ADR 0007), using Temporal for all date math (ADR 0008).

- **Inputs:** a task's events (completions, reopens, workflow status changes, schedule changes with effective times), a moment, and the workspace time zone.
- **State at a moment:** schedule state (good / due / overdue), "overdue at", next due, progress ("1/3"), streak, workflow status (To do / In progress / Done).
- **History over a period:** the windows and their states across a date range, for calendar and streak views.
- Both schedule types: since last done, and per period (calendar windows and RRULE "on" / "by" dates via `rrule-temporal`, ADR 0003).
- One-off tasks with a date, and tasks with no schedule.
- Units and rounding per ADR 0002: whole days in the workspace time zone, hours and minutes exact.
- Schedule changes never rewrite history: evaluating a past moment uses the schedule in effect then.

### Out

- Storage, database, and how events are persisted
- API, UI, live updates
- Recalculating state as time passes, scheduling, notifications
- Pausing, "don't do" habits, "only while awake", "don't show before" dates
- Quick-add text syntax

## Done criteria
The module is completed with comprehensive testing with many use-case and edge-case examples. For all task types, and the current state and history resolver

Passing tests cover at least:

- Each task type: since last done, per period, RRULE "on" and "by" dates, one-off with a date, no schedule
- A schedule change partway through history
- DST transitions, month ends, leap years
- Missed and late completions, including catching up on missed "by" windows
- Current state and history agree: history for a past day matches the state at that moment