# Tasks View

[[https://github.com/anoop901/todo-app/blob/main/diagrams/Tasks view initial.png]]

The user can view tasks (including instances of recurrences), along with their name, state, and other information.

The user can complete tasks by clicking the circle on the left. The user can drop or delete tasks by hovering over a task list item, and clicking the buttons that appear (desktop only).

[TODO: think about how to display recurrences, which may have a large or infinite number of instances]

[TODO: group and sort by planned-date]

[TODO: filter out completed/dropped tasks by default, but somehow still let the user see them if they want]

## Creating tasks

[[https://github.com/anoop901/todo-app/blob/main/diagrams/Tasks view create task menu.png]]

When the user clicks on the create task button, the create task menu appears. On mobile, it is fullscreen. On desktop, it is in a sidebar.

The Create button creates a task and makes the sidebar disappear.

The X button makes the sidebar disappear without creating a task. It should give the user an “are you sure?” message before proceeding.

When the user clicks on a task, the task details menu appears. or postpone tasks.

## Viewing and editing task details

[[https://github.com/anoop901/todo-app/blob/main/diagrams/Tasks view task details menu.png]]

The user can configure tasks (e.g. edit name, or configure what happens when the planned date is passed).

# Recurrences List View

The user can see all recurrences in this view.

The user can configure each one (e.g. edit name, edit the schedule).

The user can add or deactivate recurrences.

# Recurrence View

The user can see a list of all completed/cancelled instances of a recurrence. This can help the users identify habits that they are good about, and habits that they might want to get better about. This might work as a sub-view or sidebar of the Recurrences List view.
