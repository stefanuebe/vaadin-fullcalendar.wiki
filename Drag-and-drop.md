Inside a calendar, the user can drag entries to another time, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) explains. This page covers drag and drop beyond that: dropping Vaadin components onto the calendar, dragging entries from one calendar to another, and limiting where entries may be dropped.

> **Note:** The FullCalendar library calls entries "events". Its documentation, linked on this page, uses that term.

## Dropping components onto the calendar

The user can drag a Vaadin component onto the calendar, for example an item from a list of tasks, and the drop creates an entry.

The calendar must allow drops from outside with `options().setDroppable(true)`. Wrap the component in a `Draggable` and register it with `addDraggable`. The `Draggable` can carry an `Entry` as a template for the new entry, for example with its title.

When the drop has created an entry, the calendar fires an `EntryReceiveEvent`. The calendar does not add the new entry to your entry provider. To keep it, add it in an entry-receive listener and refresh:

```java
calendar.options().setDroppable(true);

Div meeting = new Div("New meeting");
Entry meetingData = new Entry();
meetingData.setTitle("New meeting");

calendar.addDraggable(new Draggable(meeting, meetingData));

calendar.addEntryReceiveListener(event -> {
    calendar.getEntryProvider().asInMemory().getItems().add(event.getEntry());
    calendar.getEntryProvider().refreshAll();
});
```

`event.getDraggable()` returns the `Draggable` the drop comes from, as an `Optional`.

### Containers with draggable children

A `Draggable` can also make only the children of a container draggable, for example the rows of a task list. `withItemSelector` names the children with a CSS selector. `withEventDataCallback` sets a JavaScript callback that builds the entry data in the browser from the dragged child, here from its text:

```java
Div taskList = new Div();
taskList.add(task("Write report"), task("Fix bug #42"), task("Review PR"));

calendar.addDraggable(new Draggable(taskList)
        .withItemSelector(".task-item")
        .withEventDataCallback(JsCallback.of(
                "function(el) { return { title: el.innerText, duration: '01:00' }; }")));

private Div task(String name) {
    Div item = new Div(name);
    item.addClassName("task-item");
    return item;
}
```

The callback returns the data of the new entry in the format of the library. [Event parsing](https://fullcalendar.io/docs/event-parsing) lists its properties.

### Reacting to every drop

A `DropEvent` fires for every drop from outside the calendar, including the drop of a component without entry data. For a component with entry data, both events fire, so handle the new entry in the `EntryReceiveEvent`.

The listener of the `DropEvent` is added with `addDropListener`. The event provides:

- `getDate()` returns the day the component was dropped on, and `isAllDay()` whether it was dropped in the all-day area.
- `getCreatedEntry()` returns a new entry. It takes the entry data of the component or, if there is none, the day of the drop. It is not added to your entry provider.
- `getDraggable()` returns the `Draggable` the drop comes from, as an `Optional`. It is empty when the drop does not come from a `Draggable` registered on this calendar.

## Dragging entries between calendars

The user can drag an entry from one calendar to another. The source calendar needs editable entries (`options().setEditable(true)`), and the target calendar needs `options().setDroppable(true)`.

On the drop, the target calendar fires an `EntryReceiveEvent`, as for a component dropped from outside. The source calendar fires an `EntryLeaveEvent`. Move the entry from one entry provider to the other in these listeners:

```java
source.addEntryLeaveListener(event -> {
    source.getEntryProvider().asInMemory().getItems().remove(event.getEntry());
    source.getEntryProvider().refreshAll();
});

target.addEntryReceiveListener(event -> {
    target.getEntryProvider().asInMemory().getItems().add(event.getEntry());
    target.getEntryProvider().refreshAll();
});
```

The entry of the `EntryReceiveEvent` is a new instance, built from the data the browser has about the dragged entry. The entry of the `EntryLeaveEvent` is the instance the source calendar got from its entry provider.

## Limiting where entries may be dropped

The calendar can limit where the user may drop or resize an entry.

### Overlapping entries

By default, an entry may be dropped onto other entries. `options().setEntryOverlap(false)` forbids it for all entries. A single entry can override the calendar setting with `setOverlap(…)`:

```java
calendar.options().setEntryOverlap(false);

Entry flexible = new Entry();
flexible.setTitle("Flexible slot");
flexible.setOverlap(true); // may overlap other entries
```

The calendar setting can also be a JavaScript callback that decides for each pair of entries. [Options with several forms](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#options-with-several-forms) shows an example.

### Constraints

A constraint limits an entry to certain times. An entry with a constraint can only be dropped or resized within it. The constraint can be:

- the [business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#business-hours) of the calendar,
- your own time windows, given as `BusinessHours`,
- the time spans of the entries that share a given group id. A dragged entry must then lie fully within one of them.

`options().setEntryConstraint(…)` sets a constraint for all entries, for example `ConstraintValue.BUSINESS_HOURS`. `Entry.setConstraint(…)` sets one for a single entry, and `setConstraintToBusinessHours()` limits a single entry to the business hours. The entry's own constraint wins:

```java
calendar.options().setEntryConstraint(ConstraintValue.BUSINESS_HOURS);

Entry meeting = new Entry();
meeting.setTitle("Client meeting");
meeting.setConstraint(BusinessHours.businessWeek().start(9).end(12)); // only mornings
```

Background entries fit well to mark the time spans of a group. They are only drawn behind the other entries:

```java
Entry teamSlot = new Entry();
teamSlot.setGroupId("team-a");
teamSlot.setDisplayMode(DisplayMode.BACKGROUND);

Entry teamMeeting = new Entry();
teamMeeting.setConstraint("team-a"); // only within the team-a slots
```

`ConstraintValue` has further forms, such as windows from a recurrence rule or a fixed span. Its Javadoc describes them.

### Checks of your own

For a check that the limits above cannot express, the server can check the drop afterwards and revert it, as [Checking a change before applying it](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#checking-a-change-before-applying-it) explains. To decide in the browser while the user drags, set a JavaScript callback with `options().setEntryAllow(…)`. The library describes it in [eventAllow](https://fullcalendar.io/docs/eventAllow).
