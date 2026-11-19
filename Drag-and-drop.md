Inside a calendar, the user can drag entries to another time slot, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) explains.

This page covers drag and drop beyond that: limiting where entries may be dropped, dropping Vaadin components onto the calendar, and dragging entries from one calendar to another.

## Limiting where entries may be dropped

The calendar can limit where the user may drop or resize an entry: by forbidding overlaps, by a time constraint or by a check of your own.

### Overlapping entries

By default, an entry may overlap other entries after a drag or resize. `options().setEntryOverlap(false)` forbids it for all entries.

A single entry can forbid it with `setOverlap(false)`. No other entry may then be dragged or resized over it, and it may not be dragged or resized over others:

```java
calendar.options().setEditable(true); // entries can be dragged and resized

Entry fixed = new Entry();
fixed.setTitle("Fixed slot");
fixed.setOverlap(false); // may not overlap any other entry
```

`options().setEntryOverlap(…)` also takes a JavaScript callback that decides for each pair of entries whether they may overlap. [Options with several forms](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#options-with-several-forms) shows an example.

### Constraints

A constraint lets the user drop or resize an entry only within certain times. The constraint can be:

- the [business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#business-hours) of the calendar
- your own time windows, given as `BusinessHours`
- the time spans of the entries that share a given group id

A constraint can apply to all entries or to a single one. An entry with a constraint of its own must meet both its own constraint and the calendar-wide one:

```java
calendar.options().setEditable(true); // entries can be dragged and resized
calendar.options().setBusinessHours(BusinessHours.businessWeek().start(9).end(17));
calendar.options().setEntryConstraint(ConstraintValue.BUSINESS_HOURS);

Entry meeting = new Entry();
meeting.setTitle("Client meeting");
meeting.setConstraint(ConstraintValue.ofWindows(BusinessHours.businessWeek().start(9).end(12))); // only mornings
```

A single entry can also use the business hours of the calendar as its constraint, with `setConstraint(ConstraintValue.BUSINESS_HOURS)`. The calendar must have business hours set.

A group id (`setGroupId`) marks entries that belong together. With a group id as its constraint, an entry must lie fully within one of the entries of that group.

Show the entries of the group as background entries, so the user sees where such an entry may go. The calendar draws them behind the other entries:

```java
calendar.options().setEditable(true); // entries can be dragged and resized

Entry teamSlot = new Entry();
teamSlot.setStart(LocalDateTime.of(2025, 3, 10, 13, 0));
teamSlot.setEnd(LocalDateTime.of(2025, 3, 10, 17, 0));
teamSlot.setGroupId("team-a");
teamSlot.setDisplayMode(DisplayMode.BACKGROUND);

Entry teamMeeting = new Entry();
teamMeeting.setTitle("Team meeting");
teamMeeting.setStart(LocalDateTime.of(2025, 3, 10, 14, 0));
teamMeeting.setEnd(LocalDateTime.of(2025, 3, 10, 15, 0));
teamMeeting.setConstraint(ConstraintValue.ofGroupId("team-a")); // only within the team-a slots

calendar.getEntryProvider().asInMemory().getItems().addAll(List.of(teamSlot, teamMeeting));
calendar.getEntryProvider().refreshAll();
```

A remote entry source sets a constraint for all its entries with `withConstraint(…)`, which takes the same values.

The constraint methods also take other forms of `ConstraintValue`, such as windows from a recurrence rule or a fixed span. Its Javadoc describes them.

### Custom drop checks

For a rule that the limits above cannot express, there are two ways. The server can check a drop after it has happened, or a JavaScript callback can check each position while the user is still dragging.

The server check can use any data of your application, such as a database. The listener of the `EntryDroppedEvent` or `EntryResizedEvent` applies a change only when the rule allows it. Otherwise the entry jumps back, as [Checking a change before applying it](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#checking-a-change-before-applying-it) explains.

The JavaScript callback forbids a position before the user drops the entry, so nothing jumps back. Set it with `options().setEntryAllow(…)`. In a time grid view such as the week view, this callback lets entries be dropped only into timed slots, not into the all-day row:

```java
calendar.options().setEditable(true); // entries can be dragged and resized
calendar.options().setEntryAllow(JsCallback.of(
        "function(dropInfo, draggedEntry) { return !dropInfo.allDay; }"));
```

The callback returns `true` when the entry may be dropped at the position. It runs in the browser and gets only the drop position and the dragged entry. The library describes the callback and the properties of `dropInfo` in [eventAllow](https://fullcalendar.io/docs/eventAllow).

## Dropping components onto the calendar

The user can drag a Vaadin component onto the calendar, for example an item from a list of tasks, and the drop creates an entry. The calendar then fires an `EntryReceiveEvent`. Add the new entry to your entry provider in the listener:

```java
calendar.options().setDroppable(true); // allows drops from outside the calendar

Div meeting = new Div("New meeting");
Entry meetingData = new Entry();
meetingData.setTitle("New meeting");

calendar.addDraggable(new Draggable(meeting, meetingData));
add(meeting, calendar); // the component must be in the view to be dragged

calendar.addEntryReceiveListener(event -> {
    calendar.getEntryProvider().asInMemory().getItems().add(event.getEntry());
    calendar.getEntryProvider().refreshAll();
});
```

To make a component draggable, wrap it in a `Draggable` and register it with `addDraggable`. The `Entry` you pass to the `Draggable` is a template for the new entry. It holds the values the new entry gets, such as the title.

The calendar does not keep the new entry on its own. Unless the listener adds it to the entry provider, it disappears right after the drop.

`event.getDraggable()` returns the `Draggable` the drop comes from, as an `Optional`. With the `Draggable`, you can, for example, remove the dropped task from its list. The `Optional` is empty when the drop does not come from a `Draggable` registered on this calendar, for example when the user drags an entry over from another calendar.

### Containers with draggable children

A `Draggable` can also make only the children of a container draggable, for example the rows of a task list. `withItemSelector` names the children with a CSS selector. `withEventDataCallback` sets a JavaScript callback that builds the entry data in the browser from the dragged child, here from its text. The `Draggable` then needs no `Entry`:

```java
calendar.options().setDroppable(true);

Div taskList = new Div();
taskList.add(task("Write report"), task("Fix bug #42"), task("Review PR"));

calendar.addDraggable(new Draggable(taskList)
        .withItemSelector(".task-item")
        .withEventDataCallback(JsCallback.of(
                "function(el) { return { title: el.innerText, duration: '01:00' }; }")));
add(taskList, calendar);

// a method of the view
private Div task(String name) {
    Div item = new Div(name);
    item.addClassName("task-item");
    return item;
}
```

The callback returns the data of the new entry in the format of the FullCalendar library. [Event parsing](https://fullcalendar.io/docs/event-parsing) lists the properties.

The drop fires an `EntryReceiveEvent` as above, so the same listener adds the entry to the entry provider.

### Where something was dropped

A drop does not have to create an entry. The user can, for example, drop a person on a day, and the application opens a dialog to plan a meeting with that person. For such a drop, register a `Draggable` without entry data, that is without an `Entry` and without an entry data callback. Its drop fires only a `DropEvent`, which you listen to with `addDropListener`, and no entry appears in the calendar:

```java
calendar.options().setDroppable(true);

Div person = new Div("Anna");
calendar.addDraggable(new Draggable(person)); // no Entry and no callback
add(person, calendar);

calendar.addDropListener(event -> {
    Optional<Component> dropped = event.getDraggable().map(Draggable::getComponent);
    LocalDateTime time = event.getDateTimeWithOffset();
    // ... open a dialog to plan a meeting with the dropped person at this time
});
```

The `DropEvent` fires for every drop from outside the calendar, also for a drop with entry data and for an entry dragged in from another calendar. It provides:

- `getDateTime()` returns the time of the slot or day the element was dropped on, in UTC, the same way entries store their times. In a time grid, that is the time of the slot. For a drop in the all-day area, it is the start of the day.
- `getDateTimeWithOffset()` returns that time in the time zone of the calendar. For a drop in the all-day area, it returns the start of the day unconverted.
- `getDate()` returns only the day, and `isAllDay()` whether the drop was in the all-day area.
- `getCreatedEntry()` returns a new entry. For a `Draggable` with an `Entry` or with an entry data callback, it is built from that data alone, so its start is the start in that data. For other drops, the entry starts at the time of the drop and lasts one hour, or one day for a drop in the all-day area.
- `getDraggable()` returns the `Draggable` the drop comes from, as for the `EntryReceiveEvent`. For a child of a container, it is the `Draggable` of the container.

A drop with entry data and an entry dragged in from another calendar also fire the `EntryReceiveEvent`. The entry that `getCreatedEntry()` returns is not added to your entry provider. Add the new entry in the `EntryReceiveEvent` listener only, so it is not added twice.

## Dragging entries between calendars

The user can drag an entry from one calendar to another. On the drop, the target calendar fires an `EntryReceiveEvent`, as for a component dropped from outside. The source calendar fires an `EntryLeaveEvent`. Move the entry from one entry provider to the other in these listeners:

```java
source.options().setEditable(true);   // entries can be dragged
target.options().setEditable(true);   // both calendars must be editable
target.options().setDroppable(true);  // accepts drops from outside

source.addEntryLeaveListener(event -> {
    source.getEntryProvider().asInMemory().getItems().remove(event.getEntry());
    source.getEntryProvider().refreshAll();
});

target.addEntryReceiveListener(event -> {
    target.getEntryProvider().asInMemory().getItems().add(event.getEntry());
    target.getEntryProvider().refreshAll();
});
```

The entry that the `EntryLeaveEvent` carries comes from the entries the source calendar last loaded from its entry provider. With an in-memory entry provider, that is the same instance as in the provider's list, so `remove` finds it. The entry of the `EntryReceiveEvent` is a new instance, built from the data the browser has about the dragged entry.
