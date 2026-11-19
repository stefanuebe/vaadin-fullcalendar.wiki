A resource entry is an entry that belongs to one or more resources of a scheduler, for example a meeting in a room.

This page explains how to link entries with resources, how the user moves them between resources and how to create an entry for the resource the user clicked or selected. [Scheduler resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources) explains the resources themselves.

## Linking entries with resources

To show an entry in the row or column of a resource, create a `ResourceEntry`, a subclass of `Entry`, and add the resource to it with `addResources(…)`:

```java
ResourceEntry meeting = new ResourceEntry();
meeting.setTitle("Team meeting");
meeting.setStart(LocalDateTime.of(2025, 1, 15, 9, 0));
meeting.setEnd(LocalDateTime.of(2025, 1, 15, 10, 0));
meeting.addResources(roomA); // a resource of the calendar

calendar.getEntryProvider().asInMemory().setItems(meeting);
```

`getResourcesOrEmpty()` returns the resources of an entry. `resource.getEntries()` returns the entries linked with a resource.

### Several resources

An entry can belong to several resources, for example a meeting that needs a room and a projector, both resources of the calendar. It is then shown once for each of them.

Pass all resources to `addResources(…)`, as in `meeting.addResources(roomA, projector)`.

### Background entries for a resource

A resource entry can also be a [background entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries). In the views with resources, it is shown only in the row or column of its resources, for example to mark a time when a room is not available:

```java
ResourceEntry maintenance = new ResourceEntry();
maintenance.setStart(LocalDateTime.of(2025, 1, 15, 13, 0));
maintenance.setEnd(LocalDateTime.of(2025, 1, 15, 17, 0));
maintenance.setDisplayMode(DisplayMode.BACKGROUND);
maintenance.addResources(roomB);
```

### Changing the resources of an entry

To move an entry to another resource in your own code, unlink it from the old resource, link it with the new one and refresh it in the entry provider, as [Changing an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changing-an-entry) explains:

```java
meeting.removeResources(roomA);
meeting.addResources(roomB);

calendar.getEntryProvider().refreshItem(meeting);
```

`removeAllResources()` unlinks the entry from all its resources.

## Dragging entries between resources

The user can drag an entry to another resource in the same way as to another time slot. When the user drops an entry, the scheduler fires an `EntryDroppedSchedulerEvent`. Besides the new times, it says which resource the entry moved to:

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

A listener added with `addEntryDroppedListener` receives the same event, typed as the plain `EntryDroppedEvent`, which has no resource getters. Its `applyChangesOnEntry()` still moves the entry to the new resource.

### Allowing or blocking resource changes

By default, an editable entry can be dragged to other resources as well as to other time slots. To allow dragging between resources but not to another time slot, turn off editing and turn on resource changes:

```java
calendar.options().setEditable(false);
calendar.options().setEntryResourceEditable(true);
```

A single entry can override the calendar setting for resource changes with `ResourceEntry.setResourceEditable(…)`. With `false`, the entry cannot be moved to another resource. Moving it to another time slot still works when entries are editable.

## Creating entries for a resource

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
