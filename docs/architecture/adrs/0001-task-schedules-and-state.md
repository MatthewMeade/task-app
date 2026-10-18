# 1. Task schedules

Date: 2026-10-18

## Status

Accepted

## Context

Every recurring task needs a schedule. The use cases need very different kinds of schedule:

- Chores done some time after the last one: clean the bathroom every 2 days.
- Several times per period, in any order: gym 3 times a week, water 5 times a day.
- Fixed calendar dates: bins every Tuesday.
- Sub-day intervals: medication every 4 hours.

Existing products split these up. Todoist, Things and TickTick support fixed schedules and "after completion" repeats on tasks, but "N times per period" only appears in separate habit features (TickTick habits, Loop Habit Tracker). We want one task type to cover all of them, with state and streaks that behave the same way everywhere.

This ADR covers how schedules are defined. Units and rounding are in ADR 2, the RRULE library in ADR 3, and how state is derived from a schedule in ADR 4.

## Decision

There are two schedule types. They share the same units, states, "overdue at" timestamp and streak rule. Only how each finds its window differs.

| Type | Count | Window | Examples |
|---|---|---|---|
| **Once every X since last done** | Always 1 | Slides with the current time: "done within the last X?" | Bathroom every 2 days, medication every 4 hours |
| **N times per period** | Any | Fixed on the calendar or an RRULE | Gym 3 times a week, water 5 times a day, bins every Tuesday |

- The type is an explicit choice, worded as a sentence in the UI: "every 7 days since I last did it" vs "1 time per week". It is never implied by the unit: "1 week" and "7 days" are the same length.
- The task form shows a live "next due" preview.
- "Since last done" only needs the time of the most recent completion. Completing early simply moves the next due date earlier.
- Calendar windows work for any length. Weeks and months start on a natural boundary: the week start day from the workspace or user locale, or the 1st of the month. Other lengths ("1 time per 4 days") repeat from a start date, which defaults to the task's creation date.
- Calendar windows don't have to cover all time. Bins open a one-day window each Tuesday, and the task is good in between.
- Completions only count toward the calendar window they fall in. Extras don't carry over to the next one.
- RRULE dates are either **"on"** or **"by"**, chosen in the form. "On" means the window is that day: bins on Tuesday, call Mum on her birthday. "By" means the window runs from the previous date up to this one: rent by the 1st, renew the registration by 3 March.
- A **one-off task with a date** ("file taxes by April 30") is a per-period schedule with a single window, from when the task is created up to the date.
- A task with **no schedule** has no window, and is never due or overdue (ADR 4).

## Alternatives considered

- **Three separate schedule types** (fixed calendar, after completion, N per period), each with its own state logic. Rejected: fixed calendar dates are just a per-period window with an RRULE, so two types with shared rules cover all three with less complexity.
- **Sliding windows with a count above 1** ("at least 3 in the last 7 days", recounted continuously). Rejected: they force you to repeat the pattern you started with. Three sessions on Monday to Wednesday makes the task due on each of those days the next week. It should not matter whether you bunch completions or spread them out. Sliding windows are kept for a count of 1, where this can't happen.
- **Windows that open when the previous one is met, with any count** (the next window starts at your Nth completion). Rejected: with a count above 1 there is no good moment for due. Either it is due again the moment you meet the window, or it stays good until the window ends and then needs all N completions at once. With a count of 1 it behaves exactly like "since last done", which is simpler to describe.

## Consequences

- "Several times, but at least every X days" (for example, gym 3 times a week with no gap over 4 days) can't be expressed. It would need two schedules on one task.
- Pausing for holidays, "don't do" habits, maximum limits, and "every X, only while awake" are not covered.
- The UI carries real weight: the "since I last did it" vs "per week" wording and the "next due" preview are what keep this model understandable.
