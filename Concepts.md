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

Recurrences are a way for the app to represent a task that recurs according to a schedule. There can be infinitely many of them, so the tasks are not actually created until necessary.

For each recurrence, the user must specify the schedule at which it repeats. For example, “every day”, “every Saturday”, “5th of every month”, etc. [TODO: enumerate all possible types of schedules]

The user can operate on each instance independently. Each instance behaves as though it is a separate one-time pending task. The user can override this behavior on a per-instance basis by

- completing or dropping an instance, in which case the recurrence should represent a state other than “pending”
- postponing an instance, in which case the recurrence should represent a different planned date than is determined by the schedule

In addition to being able to configure recurrences to automatically complete, drop, or postpone their instances as time passes their planned dates, the user can also configure them to postpone instances until they reach the next instance, at which point it will complete/drop the old instance.

The user can deactivate a recurrence, which will make it go away, except for any complete/dropped instances.

# Subtasks

[TODO: think about this]
