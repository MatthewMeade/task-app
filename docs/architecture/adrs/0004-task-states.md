# 4. Task states

Date: 2026-10-18

## Status

Accepted

## Context

Every task shows a state derived from its schedule (ADR 1) and its completions. The states have to work the same way across both schedule types and across units from minutes to months (ADR 2), and stay simple: no per-task settings for when a task becomes due or overdue.

Streaks are a casual "look how I'm doing" feature, built on the same boundaries.

## Decision

### States

| State | Meaning |
|---|---|
| Good | Nothing needed right now |
| Due | The task needs doing |
| Overdue | A whole window was missed |

- **Since last done:** good if done within the last X, due if not, overdue if not done within the last 2X. A whole extra window has passed: even if it had been done the moment it became due, it would now be due again. Cleaned Monday with every 2 days: good Monday and Tuesday, due Wednesday, overdue from Friday.
- **Per period:** due from the start of the window until the count is met ("not done = due"). What happens when a window ends short depends on the RRULE date type (ADR 1):
  - **"On" dates** and plain periods (per week, per day): the next window opens and the task shows its state. The missed window is not shown as overdue. It shows in history and as a broken streak. A missed bin day is simply gone.
  - **"By" dates:** the missed window stays the current window, and the task is overdue until it is met. Rent unpaid on March 1st stays overdue. Paying on March 5th closes March and opens April.
- **One-off task with a date:** due until done, overdue at the date. Since no next window opens, it stays overdue until done.
- **No schedule:** no state. Never due or overdue, only a workflow status (ADR 5).
- Due tasks show an "overdue at" timestamp. For per-period windows, this is the end of the window.
- Due lists are sorted by "overdue at", so urgency comes from the timestamp, not from the state.
- Tasks show progress toward the count, such as "1/3".

### Streaks

A streak breaks when a whole window is missed, which is the same boundary as overdue. There are no streak settings, and users who time their completions to the limit are welcome to.

## Alternatives considered

- **Lead time and grace period settings** to decide when due and overdue start. Rejected: extra settings on every task. The window boundaries already define both.
- **Due for per-period windows when there's no slack left** (days left no more than the completions still needed), or when behind an even pace. Rejected in favor of "not done = due" with the "overdue at" timestamp. That is simpler, and the timestamp shows urgency directly. Being behind pace can be shown as extra information if wanted, not as a state.
- **Two states only (good and due).** Rejected: overdue on the same boundary as the streak adds no new concept and separates "needs doing" from "neglected" on dashboards.

## Consequences

- A "by" task that is paid late opens its next window late (April's rent window opens on March 5th, not March 1st). The "by" date itself still comes from the RRULE, so April's deadline stays April 1st.
- Per-period tasks with long windows are due for most of the window: the gym is due all week until met. Dashboards and notifications must rely on "overdue at" for urgency, or they will overwhelm users.
- Streaks can be gamed by completing at the last possible moment. This is accepted.
- Both schedule types share one state calculation, which makes it a natural candidate for a shared package used by both server and client (for optimistic updates).
- State changes as time passes, with no event (a task becomes due at midnight). How that is computed or scheduled is still open.
