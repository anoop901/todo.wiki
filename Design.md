# Tasks
For each task, the user can optionally specify a planned date, which is when they plan to complete it. This has the granularity of a calendar date, without a time or time zone.
A task may be in these states:

- *Pending:* The user hasn’t completed it yet
- *Complete:* The user has completed it
- *Dropped:* The user no longer plans to complete it

When tasks are created, they are in the “pending” state. The user may mark them as “complete” or “dropped”.

The user may postpone a task with a planned date by specifying a new planned date. The user may optionally enter a reason for the change.

The app enforces the invariant that no pending task has a planned date in the past. [TODO: Think about specifically when to consider a date “in the past”, since this can vary by time zone.] If this invariant would be broken by the passage of time, the app must automatically restore it by either marking it “complete”, marking it “dropped”, or postponing it. The user can configure this behavior on a per-task basis.

# Recurrences

[[Recurring tasks design]]

# Subtasks

[TODO: think about this]

# Views

[[ Views design ]]
