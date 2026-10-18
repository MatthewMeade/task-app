# 2. Time units and rounding

Date: 2026-10-18

## Status

Accepted

## Context

Schedules (ADR 1) are measured in minutes, hours, days, weeks or months. Two things must hold:

- Sub-day schedules need real precision: medication every 4 hours, every 13 hours.
- Day-based schedules must not creep. Clean the toilet at 4pm, and next week it should not have to be done before 4pm, then before 3pm the week after, and so on.

Day boundaries also depend on a time zone, and shared workspaces can have members in different time zones.

## Decision

- Completion times are stored as exact UTC instants.
- Windows measured in days, weeks or months are rounded to whole days in the workspace's time zone. Clean at 4pm Monday with a weekly window, and it is due all of next Monday. The time of day never carries forward.
- Windows measured in hours or minutes are exact. Every 13 hours from 8:13am is due at 9:13pm, and crossing midnight doesn't matter.
- The time zone is a workspace setting. There is no per-task override.
- "24 hours" and "1 day" therefore behave differently on purpose. The task form makes the difference visible as you type ("due tomorrow" vs "due tomorrow at 8:13am").
- Day arithmetic is done in calendar terms (adding 2 days keeps the same clock time), so DST changes don't move day boundaries.

## Alternatives considered

- **Exact durations for every unit** (store windows as milliseconds). Rejected: the schedule creeps by hours. "Per day" resets, DST, and months also don't fit fixed durations: a month is 28 to 31 days.
- **Exact time with calendar arithmetic for days** (cleaned Monday 10pm, due Wednesday 10pm). Rejected: people think of chores as "due Wednesday", a "due today" list should be stable for the day, and the moment you happened to tap complete shouldn't shift the schedule.
- **Per-task time zone, or a workspace default with a per-task override.** Rejected as clunky. One workspace setting is simpler.

## Consequences

- A member in another time zone sees days end at the workspace's midnight, not their own.
- Hour-based schedules can still creep by minutes if completed early. That's intended: for sub-day tasks, the time since the last completion is the point.
- Changing the workspace time zone moves day boundaries. It must not shift past history, which the storage decision has to handle.
