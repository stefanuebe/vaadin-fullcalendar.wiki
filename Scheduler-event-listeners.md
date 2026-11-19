A scheduler fires the same events as a calendar, which [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes. For clicks on time slots, selections and drops, it fires a scheduler variant of the calendar event, which also tells which resource the user worked with.

This page explains how to react when the user clicks or selects time slots of a resource or drags an entry to another resource, and how to allow or block such drags.

## Clicking and selecting time slots

When the user clicks or selects time slots in the row or column of a resource, your listener can create an entry for that resource.

### Clicking a time slot

A listener added with `addTimeslotClickedSchedulerListener` receives the clicked time and the resource of the slot:

```java
calendar.addTimeslotClickedSchedulerListener(event -> {
    ResourceEntry entry = new ResourceEntry();
    entry.setStart(event.getDateTime());
    entry.setEnd(event.getDateTime().plusHours(1));
    event.getResource().ifPresent(resource -> entry.addResources(resource));

    // ... show an editor for the new entry
});
```

`getResource()` returns the resource as an `Optional`, which is empty in a view without resources.

The plain `addTimeslotClickedListener` also works on the scheduler, but its event has no resource getter.

### Selecting time slots

A listener added with `addTimeslotsSelectedSchedulerListener` receives the selected range and the resource of the selection:

```java
calendar.options().setSelectable(true); // the user can select time slots

calendar.addTimeslotsSelectedSchedulerListener(event -> {
    ResourceEntry entry = new ResourceEntry();
    entry.setStart(event.getStart());
    entry.setEnd(event.getEnd());
    event.getResource().ifPresent(resource -> entry.addResources(resource));

    // ... show an editor for the new entry
});
```

The plain `addTimeslotsSelectedListener` also works on the scheduler, but its event has no resource getter.

While the calendar is selectable, a click also counts as a selection, so the clicked listener and the selected listener both fire. [Selecting time slots on Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#selecting-time-slots) explains how to get only one of the two events.

## Dragging entries between resources

The user can drag an entry to another resource in the same way as to another time slot. When the user drops an entry, the scheduler fires an `EntryDroppedSchedulerEvent`. Besides the new times, the event says which resource the entry moved to:

```java
calendar.options().setEditable(true); // entries can be dragged and resized

calendar.addEntryDroppedSchedulerListener(event -> {
    event.getNewResource().ifPresent(room -> Notification.show("Moved to " + room.getTitle()));
    event.applyChangesOnEntry();

    // ... save the entry in your backend
});
```

`getNewResource()` returns the resource the entry was dropped on, and `getOldResource()` the one it was dragged from. Both return an empty `Optional` when the drop changed only the time, or when the view has no resources.

`applyChangesOnEntry()` applies the new times and moves the entry to the new resource. [Applying changes and auto-revert](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#applying-changes-and-auto-revert) explains what happens when no listener applies the change.

The plain `addEntryDroppedListener` also works on the scheduler, but its event has no resource getters. Its `applyChangesOnEntry()` still moves the entry to the new resource.

### Allowing or blocking resource changes

By default, an editable entry can be dragged to other resources as well as to other time slots. To allow dragging between resources but not to another time slot, turn off editing and turn on resource changes:

```java
calendar.options().setEditable(false);
calendar.options().setEntryResourceEditable(true);
```

A single entry can override the calendar setting for resource changes with `ResourceEntry.setResourceEditable(…)`. With `false`, the entry cannot be moved to another resource. Moving it to another time slot still works when entries are editable.
