# 01. Prove the data model: progress

## Tasks

- [ ] Create the scaffold
    - [ ] Init monorepo, create shared/ workspace
    - [ ] Simple entrypoint, tests
- [ ] Define interfaces
    - [ ] Tasks
    - [ ] Events (completion, updates)
    - [ ] History
    - [ ] Resolved Task Output
    - [ ] History Method
    - [ ] Resolve state method
- [ ] Build the history walker
    - [ ] Build windows: Start/end, completions per window
        - [ ] Frequency: Every `n` days
        - [ ] Changing schedule event
        - [ ] Frequency: Every `n` hours
        - [ ] Per calendar period: `X times per day/week/`
        - [ ] Per period custom size/start: `Every n days starting today`
        - [ ] Per period on a date `every thursday`
        - [ ] Per period _by_ a date `Complete by the 1st`
        - [ ] One off with due date
        - [ ] No Schedule
    - [ ] completedCount (in Window, overall)
    - [ ] workflowStatus (todo/in progress/done)
    - [ ] dueState (good/due/overdue, next due date, overdue at)
    - [ ] streaks
    - [ ] Edge cases
        - [ ] DST
        - [ ] Month ends
        - [ ] Leap years
- [ ] Build the end state resolver (workflowStatus, dueState, current streak) head of history walker



## Notes

## Where I left off
