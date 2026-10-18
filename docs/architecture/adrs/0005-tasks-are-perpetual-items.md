# 5. Tasks are perpetual items

Date: 2026-10-18

## Status

Accepted

## Context

Recurring tasks (ADR 1) are done many times. Team work also needs things attached to each round of a task: who is working on it, its workflow status ("In progress"), comments, time logged. For example, "update the docs monthly" is picked up, worked on, and finished each month.

Two ways to model that:

- **One item:** a recurring task is a single item that is completed over and over.
- **Occurrences:** a recurring task produces a separate item for each window, each with its own status, assignee and comments.

## Decision

A task is one perpetual item. Occurrences are never stored or shown as separate items.

- Completing a task ("I completed this") logs a completion. The task comes back either through its schedule (recurring tasks) or through a manual "reopen" (any task). Each of these starts a new round of work.
- Workflow status (To do, In progress, Done) and schedule state (good, due, overdue; ADR 4) are separate concepts. A scheduled task can show both: "In progress · due today". A task with no schedule has only a workflow status.
- Workflow status is never stored on the task. It is worked out from events in the current round:

  | Events in the current round | Status shown |
  |---|---|
  | None | To do |
  | "Started" (or a later status change) | That status, e.g. In progress |
  | A completion | Done |

- Done always means a completion was logged. Users can't set Done directly.
- Recurring tasks reset without any extra step. The bathroom shows Done while it is good, and To do once a new round starts, because the new round has no events yet.
- User-defined workflows fit the same rule: each status change ("moved to Review") is an event, and the status shown is the latest one in the current round.
- Who completed it, time spent and a note are stored on the completion record.
- The assignee can reset on completion, which supports owner rotation.
- Comments accumulate on the task.
- The UI can switch between the current round of work and previous work. "Current" means everything since the last completion, worked out from completion times. Nothing extra is stored.

## Alternatives considered

- **A separate occurrence for each window.** Each occurrence would be an ordinary task with its own status, assignee, comments and time. Rejected: chores and habits would create items nobody needs (water 5 times a day would add one every day), and repeating tasks would appear many times. One task that cycles between to do and done matches how people think about a recurring task.
- **Workflow status stored on the task**, with reaching Done logging a completion. Rejected: two sources of truth for whether a task is done, and recurring tasks would need their status reset by hand or by a rule.
- **Computed occurrences, stored on first write** (as calendar apps do for "edit only this event"). Rejected: still treats each window as its own item, and needs a stable key for each occurrence. For "since last done" schedules that key moves whenever a completion is edited.

## Consequences

- Workflow status changes are task events, so they are event-sourced alongside schedule changes and completions. This gives time in each status for free (started to completed = time in progress).
- A recurring task and a one-off task are the same kind of thing. The only difference is what brings them back after completion.
- Missed "by" dates can't be represented by a separate overdue occurrence, so the schedule rules handle them instead (ADR 4).
- Completions are mutable, so editing a completion's time moves the boundary between rounds of work. A comment can shift from "previous" to "current". This is rare and accepted.
- Per-round data is limited to what fits on the completion record. Anything richer per round, such as subtasks that reset each time, needs its own decision.
