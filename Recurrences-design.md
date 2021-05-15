# Data types

## Recurrence
The "recurrences" collection contains documents holding information about recurring tasks. There could be infinitely many occurrences of a recurring task, so they are not all stored in the "tasks" collection. Instead, the presence of a document in the "recurrences" collection implies the existence of these occurrences of recurring tasks. All these occurrences are implicitly in the pending state. A "recurrences" document contains enough information to automatically create documents in the "tasks" collection, each with a different `plannedDate`, as they are needed.
```
interface Recurrence {
  recurringTaskTemplate: RecurringTaskTemplate;
  schedule: Schedule;
  initialPlannedDate: Date;
  endDate?: Date;
}
```

## RecurringTaskTemplate
Information needed to automatically create occurrences of recurring tasks when needed.
```
interface RecurringTaskTemplate {
  name: string;
  // ...anything else needed to create a task other than the planned date
}
```

## Schedule
A "schedule" is a way of determining when the next occurrences of a recurring task are, given a starting point. There are various types of schedules:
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

Here are some examples of schedules, assuming that `initialPlannedDate` is 2021-05-12 23:24, which falls into the second of four Wednesdays in May 2021.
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

## Task
```
interface Task {
  // ...existing fields
  recurrence?: string; // id in recurrences collection
}
```

Non-recurring tasks omit the recurrence field. Recurring task occurrences set the recurrence field to the id of whichever recurrence they were created from. The planned dates and other fields of these tasks might differ from when they were originally created.

# Interactions involving recurring tasks

## Creating a recurring task
In the New Task form, there is a checkbox for the user to indicate that they want to create a recurring task. When the checkbox is activated, new controls appear allowing the user to configure the schedule and the end date. When the form is submitted, a new "recurrence" document is created using this information. The `initialPlannedDate` comes from the same control that would have specified the planned date for non-recurring tasks, and the rest of the controls that would have been used for non-recurring tasks determine the recurring task template. (No "tasks" documents are created.)

## Viewing occurrences of recurring tasks
The tasks view is capable of showing all occurrences of recurring tasks. It calculates when each occurrence would be, and shows a task list item for each one, which appear alongside the ones for non-recurring tasks. Since there could be infinitely many of these, the view only calculates and displays as many as can fit on the page (plus some buffer). As the user scrolls down, the view shows more tasks, which might require it to calculate further occurrences of recurring tasks.

## Editing an occurrence of a recurring task
[TODO]

## Turning a non-recurring task into a recurring task
[TODO]