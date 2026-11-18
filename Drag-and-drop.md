Inside a calendar, the user can drag entries to another time slot, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) explains. This page covers drag and drop beyond that: dropping Vaadin components onto the calendar, dragging entries from one calendar to another, and limiting where entries may be dropped.

## Dropping components onto the calendar

The user can drag a Vaadin component onto the calendar, for example an item from a list of tasks, and the drop creates an entry. The calendar then fires an `EntryReceiveEvent`. Add the new entry to your entry provider in the listener:

```java
calendar.options().setDroppable(true); // allows drops from outside the calendar

Div meeting = new Div("New meeting");
Entry meetingData = new Entry();
meetingData.setTitle("New meeting");

calendar.addDraggable(new Draggable(meeting, meetingData));

calendar.addEntryReceiveListener(event -> {
    calendar.getEntryProvider().asInMemory().getItems().add(event.getEntry());
    calendar.getEntryProvider().refreshAll();
});
```

To make a component draggable, wrap it in a `Draggable` and register it with `addDraggable`. The `Entry` you pass to the `Draggable` holds the entry data, a template for the new entry, for example with its title.

The calendar does not keep the new entry on its own. Unless the listener adds it to the entry provider, it disappears right after the drop.

`event.getDraggable()` returns the `Draggable` the drop comes from, as an `Optional`. Use it, for example, to remove the dropped task from its list.

### Containers with draggable children

A `Draggable` can also make only the children of a container draggable, for example the rows of a task list. `withItemSelector` names the children with a CSS selector. `withEventDataCallback` sets a JavaScript callback that builds the entry data in the browser from the dragged child, here from its text:

```java
calendar.options().setDroppable(true);

Div taskList = new Div();
taskList.add(task("Write report"), task("Fix bug #42"), task("Review PR"));

calendar.addDraggable(new Draggable(taskList)
        .withItemSelector(".task-item")
        .withEventDataCallback(JsCallback.of(
                "function(el) { return { title: el.innerText, duration: '01:00' }; }")));

// a method of the view
private Div task(String name) {
    Div item = new Div(name);
    item.addClassName("task-item");
    return item;
}
```

The drop fires an `EntryReceiveEvent` as above, so the same listener keeps the entry.

The callback returns the data of the new entry in the format of the library. [Event parsing](https://fullcalendar.io/docs/event-parsing) lists its properties.

### Reacting to every drop

A `DropEvent` fires for every accepted drop from outside the calendar, in addition to the `EntryReceiveEvent`. It tells where the component was dropped. Listen to it with `addDropListener`:

```java
calendar.options().setDroppable(true);

calendar.addDropListener(event ->
        Notification.show("Dropped on " + event.getDate()));
```

The `DropEvent` provides:

- `getDate()` returns the day the component was dropped on, and `isAllDay()` whether it was dropped in the all-day area.
- `getCreatedEntry()` returns a new entry. It is built from the entry data of the `Draggable` or, if there is none, starts on the day of the drop and lasts one hour, or one day for a drop in the all-day area. It is not added to your entry provider. Add new entries in the `EntryReceiveEvent` listener only, so they are not added twice.
- `getDraggable()` returns the `Draggable` the drop comes from, as an `Optional`. It is empty when the drop does not come from a `Draggable` registered on this calendar.

## Dragging entries between calendars

The user can drag an entry from one calendar to another. On the drop, the target calendar fires an `EntryReceiveEvent`, as for a component dropped from outside. The source calendar fires an `EntryLeaveEvent`. Move the entry from one entry provider to the other in these listeners:

```java
source.options().setEditable(true);   // entries can be dragged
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

The entry of the `EntryLeaveEvent` comes from the entries the source calendar last loaded from its entry provider. With an in-memory entry provider, that is the instance in its list, so `remove` finds it. The entry of the `EntryReceiveEvent` is a new instance, built from the data the browser has about the dragged entry.

## Limiting where entries may be dropped

The calendar can limit where the user may drop or resize an entry.

### Overlapping entries

By default, an entry may overlap other entries after a drag or resize. `options().setEntryOverlap(false)` forbids it for all entries. A single entry can override the calendar setting with `setOverlap(…)`:

```java
calendar.options().setEditable(true); // entries can be dragged and resized
calendar.options().setEntryOverlap(false);

Entry flexible = new Entry();
flexible.setTitle("Flexible slot");
flexible.setOverlap(true); // may overlap other entries
```

The calendar setting can also be a JavaScript callback that decides for each pair of entries. [Options with several forms](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#options-with-several-forms) shows an example.

### Constraints

A constraint limits an entry to certain times. An entry with a constraint can only be dropped or resized within it. The constraint can be:

- the [business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#business-hours) of the calendar
- your own time windows, given as `BusinessHours`
- the time spans of the entries that share a given group id

A constraint can apply to all entries or to a single one. The entry's own constraint wins:

```java
calendar.options().setEditable(true); // entries can be dragged and resized
calendar.options().setEntryConstraint(ConstraintValue.BUSINESS_HOURS);

Entry meeting = new Entry();
meeting.setTitle("Client meeting");
meeting.setConstraint(BusinessHours.businessWeek().start(9).end(12)); // only mornings
```

For a single entry, `setConstraintToBusinessHours()` is a shortcut for the business hours of the calendar.

A group id (`setGroupId`) marks entries that belong together. With a group id as its constraint, an entry must lie fully within one of the entries of that group.

So that the user sees where such an entry may go, show the entries of the group as background entries. The calendar draws them behind the other entries:

```java
calendar.options().setEditable(true); // entries can be dragged and resized

Entry teamSlot = new Entry();
teamSlot.setStart(LocalDateTime.of(2025, 3, 10, 13, 0));
teamSlot.setEnd(LocalDateTime.of(2025, 3, 10, 17, 0));
teamSlot.setGroupId("team-a");
teamSlot.setDisplayMode(DisplayMode.BACKGROUND);

Entry teamMeeting = new Entry();
teamMeeting.setConstraint("team-a"); // only within the team-a slots
```

`ConstraintValue` has further forms, such as windows from a recurrence rule or a fixed span. Its Javadoc describes them.

### Custom drop checks

For a rule that the limits above cannot express, the server can revert a drop inside the calendar after it happened. The entry then jumps back, as [Checking a change before applying it](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#checking-a-change-before-applying-it) explains. To forbid a drop while the user is still dragging, set a JavaScript callback with `options().setEntryAllow(…)`. The library describes it in [eventAllow](https://fullcalendar.io/docs/eventAllow).
