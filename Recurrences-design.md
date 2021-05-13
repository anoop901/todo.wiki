# Recurrences collection

The "recurrences" collection holds information about the schedules of recurring tasks. It contains one document corresponding to each recurring task.
```
interface Recurrence {
  name: string;
  schedule: Schedule;
  initialPlannedDate: Date;
}
```

There are various types of schedules:
```
type Schedule = DailySchedule | WeeklySchedule |;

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
