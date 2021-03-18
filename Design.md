# App design
The app keeps track of the user’s tasks and recurrences.
## Concepts
### Tasks
For each task, the user can optionally specify a planned date, which is when they plan to complete it. This has the granularity of a calendar date, without a time or time zone.
A task may be in these states:

- *Incomplete:* The user hasn’t completed it yet
- *Completed:* The user has completed it
- *Cancelled:* The user no longer plans to complete it

When tasks are created, they are in the “incomplete” state. The user may mark them as “completed” or “cancelled”.

The user may postpone a task with a planned date by specifying a new planned date. The user may optionally enter a reason for the change.

The app enforces the invariant that no incomplete task has a planned date in the past. [TODO: Think about specifically when to consider a date “in the past”, since this can vary by time zone.] If this invariant would be broken by the passage of time, the app must automatically restore it by either marking it “complete”, marking it “cancelled”, or postponing it. The user can configure this behavior on a per-task basis.

### Recurrences
Recurrences are a way for the app to represent a task that recurs according to a schedule. There can be infinitely many of them, so the tasks are not actually created until necessary.

For each recurrence, the user must specify the schedule at which it repeats. For example, “every day”, “every Saturday”, “5th of every month”, etc. [TODO: enumerate all possible types of schedules]

The user can operate on each instance independently. Each instance behaves as though it is a separate one-time incomplete task. The user can override this behavior on a per-instance basis by

- completing or cancelling an instance, in which case the recurrence should represent a state other than “incomplete”
- postponing an instance, in which case the recurrence should represent a different planned date than is determined by the schedule

In addition to being able to configure recurrences to automatically complete, cancel, or postpone their instances as time passes their planned dates, the user can also configure them to postpone instances until they reach the next instance, at which point it will complete/cancel the old instance.

The user can deactivate a recurrence, which will make it go away, except for any completed/cancelled instances.
Subtasks

[TODO: think about this]

## Views

### Day View

The user can select a day (today by default), and then view the tasks planned that day (including instances of recurrences), along with their name, state, and other information.

The user can complete or postpone tasks.

The user can configure tasks (e.g. edit name, or configure what happens when the planned date is passed).

The user can add new tasks.

### Recurrences List View

The user can see all recurrences in this view.

The user can configure each one (e.g. edit name, edit the schedule).

The user can add or deactivate recurrences.

### Recurrence View

The user can see a list of all completed/cancelled instances of a recurrence. This can help the users identify habits that they are good about, and habits that they might want to get better about.
