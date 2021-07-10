# Data types

## Task (type of documents in "tasks" collection)
```
interface Task {
  // ...existing fields

  plannedDates: Date[];

  schedule?: Schedule;
  endDate?: Date; // only used when schedule is present

  origin?: string; // id in the tasks collection
}
```

A `Task` can now have multiple planned dates. The `plannedDates` Date array replaces the previous `plannedDate` Date, and explicitly lists a finite number of dates that the task occurs. Furthermore, the optional `schedule` field implicitly specifies further occurrences after the latest one in the `plannedDates` array occurring on a regular schedule (potentially infinitely). See [below](#Schedule) for details. **Recurring tasks** are tasks whose `schedule` is specified. If `schedule` is specified, an optional `endDate` specifies when the occurrences end (inclusive).

Some "tasks" documents may be created as a result of [editing an occurrence of a recurring task](#editing-an-occurrence-of-a-recurring-task). When this happens, the new "tasks" document's `origin` is set to the id of the recurring task that caused it to be created. Even though this task can no longer be determined from the original recurring task's document, it is still considered an occurrence of it. Only non-recurring tasks can have a `origin`, and only recurring tasks can be the `origin` of another task.

## Schedule
A "schedule" is a way of determining when the next occurrences of a recurring task are, starting from the latest Date in `plannedDates`. There are various types of schedules:
```
type Schedule = DailySchedule | WeeklySchedule | /* ... the rest of them */;

interface DailySchedule {
  type: "DailySchedule";
  cycleLength?: number; // default 1
}

interface WeeklySchedule {
  type: "WeeklySchedule";
  cycleLength?: number; // default 1
}

interface WeeklyMutlipleSchedule {
  type: "WeeklyMutlipleSchedule";
  daysOfWeek?: (0 | 1 | 2 | 3 | 4 | 5 | 6)[]; // 0 means Sunday
}

interface MonthlySchedule {
  type: "MonthlySchedule";
  cycleLength?: number; // default 1
}

interface MonthlyOnDayOfIndexedWeekSchedule {
  type: "MonthlyOnDayOfIndexedWeekSchedule";
  cycleLength?: number; // default 1
}

interface MonthlyOnDayOfReverseIndexedWeekSchedule {
  type: "MonthlyOnDayOfReverseIndexedWeekSchedule";
  cycleLength?: number; // default 1
}
```

Here are some examples of schedules, assuming that the latest entry in `plannedDates` is 2021-05-12 23:24, which falls into the second of four Wednesdays in May 2021.
* `{ type: "DailySchedule" }` means repeat every day at 23:24.
* `{ type: "DailySchedule", cycleLength: 3 }` means repeat every 3 days at 23:24.
* `{ type: "WeeklySchedule" }` means repeat every Wednesday at 23:24.
* `{ type: "WeeklySchedule", cycleLength: 3 }` means repeat every 3 Wednesdays at 23:24.
* `{ type: "WeeklyMultipleSchedule", daysOfWeek: [1, 3, 6] }` means repeat every Monday, Wednesday, and Saturday at 23:24.
* `{ type: "MonthlySchedule" }` means repeat on the 12th of every month at 23:24.
* `{ type: "MonthlySchedule", cycleLength: 3 }` means repeat on the 12th of the month every 3 months at 23:24.
* `{ type: "MonthlyOnDayOfIndexedWeekSchedule" }` means repeat on the second Wednesday of every month at 23:24.
* `{ type: "MonthlyOnDayOfIndexedWeekSchedule", cycleLength: 3 }` means repeat on the second Wednesday of the month every 3 months at 23:24.
* `{ type: "MonthlyOnDayOfReverseIndexedWeekSchedule" }` means repeat on the third-to-last Wednesday of every month at 23:24.
* `{ type: "MonthlyOnDayOfReverseIndexedWeekSchedule", cycleLength: 3 }` means repeat on the third-to-last Wednesday of the month every 3 months at 23:24.

# Interactions involving recurring tasks

## Creating a task
The user can create non-recurring tasks as before. When a non-recurring task is created, the new "tasks" document will have a 1-element array as `plannedDates`, holding the date given by the user. In the New Task form, there is a checkbox for the user to indicate that they want to create a recurring task. When the checkbox is activated, new controls appear allowing the user to configure the schedule and the optional end date. When the form is submitted, a new "tasks" document is created using this information.

## Viewing occurrences of recurring tasks
The tasks view is capable of showing all occurrences of recurring tasks as separate task list items. It calculates when each occurrence would be, and shows a task list item for each one, which appear alongside the ones for non-recurring tasks. Since there could be infinitely many of these, the view only calculates and displays as many as can fit on the page (plus some buffer). As the user scrolls down, the view shows more tasks, which might require it to calculate further occurrences of recurring tasks.

## Editing an occurrence of a recurring task

Each occurrence of a recurring task can be selected for editing. The client state will now need to include a way to identify which occurrence of the task is selected, along with the selected task ID.

### Editing the planned date

If this occurrence corresponds to one of the entries in the planned date array, editing the planned date of this occurrence will edit that array entry. (TODO: What happens if this edit causes the array to stop being sorted? Maybe the entries that the current planned date passes by should be removed?) If this entry was the latest planned date, the next planned date is calculated using the schedule, and added to the planned dates array before the current occurrence's planned date is edited. This ensures that the future extrapolated planned dates remain unchanged.

If this occurrence's planned date was calculated by extrapolating the latest explicit planned date, editing the planned date causes all the planned dates up to the occurrence after the current occurrence to be calculated and added to the planned dates array. Then, the planned date corresponding to the current occurrence is edited.

### Editing other fields, such as the name and state

First, the recurring task is edited such that it no longer implies the presence of this occurrence, like so:
- If this occurrence corresponds to one of the entries in the planned date array, editing a field of this occurrence will remove that array entry.  If this entry was the latest planned date, the next planned date is calculated using the schedule, and added to the planned dates array before the current occurrence's planned date is edited.
- If this occurrence's planned date was calculated by extrapolating the latest explicit planned date, editing the planned date causes all the planned dates up to the occurrence after the current occurrence to be calculated and added to the planned dates array, except for the current occurrence. Then, the planned date corresponding to the current occurrence is edited.

Then, to replace it, a new Task is added to the "tasks" collection, with an `origin` set to the original recurring task. The other fields of the new Task are copied from the recurring task. Then, the edits are applied to the newly created Task.

## Turning a non-recurring task into a recurring task
(TODO)