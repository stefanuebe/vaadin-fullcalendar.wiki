A resource entry is an entry that belongs to one or more resources of a [scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler).

This page explains how to link entries with resources, how the user drags them between resources and which events carry the resource. [Scheduler resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources) explains the resources themselves.

## Linking entries with resources

To link an entry with a resource, use `ResourceEntry`, a subclass of `Entry`, and add the resource to the entry with `entry.addResources(…)`. The sample in [Creating a scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-basics#creating-a-scheduler) links a meeting with a room.

An entry can belong to several resources. It is then shown once for each of them.

`getResourcesOrEmpty()` returns the resources of an entry, and `removeResources` and `removeAllResources` unlink the entry from them. `getEntries()` of a resource returns the entries linked with it.

After linking or unlinking resources in your own code, refresh the entry in the entry provider, as [Changing an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changing-an-entry) explains.

With an in-memory entry provider, removing a resource from the calendar also unlinks the entries from that resource.

A resource entry can also be a [background entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries). In the views with resources, it is drawn only in the row or column of its resources, for example to mark a time when a room is not available:

```java
ResourceEntry maintenance = new ResourceEntry();
maintenance.setStart(LocalDateTime.of(2025, 1, 15, 13, 0));
maintenance.setEnd(LocalDateTime.of(2025, 1, 15, 17, 0));
maintenance.setDisplayMode(DisplayMode.BACKGROUND);
maintenance.addResources(roomB); // roomB from the sample on the Scheduler basics page
```

## Dragging entries between resources

The user can drag an entry to another resource in the same way as to another time. The calendar allows it when entries are editable (`options().setEditable(true)`).

To allow dragging between resources but not to another time, keep entries non-editable and allow only resource changes:

```java
calendar.options().setEditable(false);
calendar.options().setEntryResourceEditable(true);
```

A single entry can override the calendar setting for resource changes (`ResourceEntry.setResourceEditable(…)`). With `false`, the entry stays on its resources. If it is editable, the user can still drag it to another time.

## Events with resources

The scheduler fires variants of some calendar events that also carry the resource. [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes the events of the calendar.

The plain listeners, such as `addTimeslotClickedListener`, also work on the scheduler, but their event type has no resource getter.

### Clicking a time slot of a resource

A listener for clicks on a time slot of a resource can create an entry for that resource. `getResource()` returns the resource of the clicked slot as an `Optional`, which is empty in a view without resources:

```java
calendar.addTimeslotClickedSchedulerListener(event -> {
    ResourceEntry entry = new ResourceEntry();
    entry.setStart(event.getDateTime());
    entry.setEnd(event.getDateTime().plusHours(1));
    event.getResource().ifPresent(resource -> entry.addResources(resource));

    // ... show an editor for the new entry
});
```

A selection works the same way with `addTimeslotsSelectedSchedulerListener`, whose event returns the resource of the selection.

### Dropping an entry onto another resource

When the user drops an entry, the scheduler fires an `EntryDroppedSchedulerEvent`. A listener added with `addEntryDroppedListener` receives the same event. When the entry lands on another resource, its `applyChangesOnEntry()` also moves the entry there:

```java
calendar.options().setEditable(true); // allows dragging and resizing entries

calendar.addEntryDroppedSchedulerListener(event -> {
    event.applyChangesOnEntry();

    // ... save the entry in your backend
});
```

`getOldResource()` and `getNewResource()` return the resources the entry was dragged from and to. Both are empty when the entry stayed on its resource or the view has no resources.
