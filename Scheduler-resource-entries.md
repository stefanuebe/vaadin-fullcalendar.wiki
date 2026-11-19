A resource entry is an entry that belongs to one or more resources of a scheduler, for example a meeting in a room.

This page explains how to link entries with resources and how to allow or block moving them between resources. [Scheduler resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources) explains the resources themselves.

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

The user can drag an entry to another resource in the same way as to another time slot. [Dragging entries between resources on Scheduler event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-event-listeners#dragging-entries-between-resources) explains the event a drop fires and how to apply the change.

### Allowing or blocking resource changes

By default, an editable entry can be dragged to other resources as well as to other time slots. To allow dragging between resources but not to another time slot, turn off editing and turn on resource changes:

```java
calendar.options().setEditable(false);
calendar.options().setEntryResourceEditable(true);
```

A single entry can override the calendar setting for resource changes with `ResourceEntry.setResourceEditable(…)`. With `false`, the entry cannot be moved to another resource. Moving it to another time slot still works when entries are editable.
