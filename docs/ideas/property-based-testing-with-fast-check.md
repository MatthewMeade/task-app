# Property-based testing with fast-check

**Status:** raw

## Problem

Date bugs in the task-state calculation hide in combinations nobody writes by hand: DST changes during a window, leap years, month ends, unusual time zones (Lord Howe's 30-minute DST, Samoa skipping a day in 2011). Example tests only cover the cases we think of.

## Idea

Add `fast-check` property tests alongside the example tests. State rules that must always hold, and let the library generate random event histories and time zones to try to break them. Failing cases are shrunk to the smallest history that still fails.

Candidate properties:
- Completing a due task makes it good.
- Evaluating a moment before a schedule change gives the same result as if the change never happened.
- Overdue never comes before due.
- "Overdue at" is always after "now" while a task is due.
- A streak never grows without a completion.

Works with `bun test`.

## Open questions

- Building realistic generators for event histories and time zones: how much effort?
- Properties must be relationships, not a reimplementation of the function under test.
- Random runs need the reported seed to reproduce failures; slower than example tests.

Deferred from milestone 01: learning it up front would slow getting started. A time-boxed spike when it's picked up.

## Why declined
