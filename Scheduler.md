The Scheduler extension shows entries per resource. A resource is anything entries can be booked on, such as a room, a person or a machine. This page explains how to create a scheduler, choose its views, add resources, link entries with them and set how the entries of a resource look and behave.

## Creating a scheduler

The scheduler is a calendar with resources. To use it, add the `fullcalendar2-scheduler` dependency as [Getting Started](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Getting-Started#scheduler-extension-optional) shows. Then create a `FullCalendarScheduler` instead of a `FullCalendar`.

`FullCalendarScheduler` has all features of `FullCalendar`, so the other pages of this wiki apply to it too. It uses the same entry providers as `FullCalendar` to hold its entries. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) explains them.

The scheduler builds on the FullCalendar Scheduler library, which has its own license. The library needs a license key, set with `options().setSchedulerLicenseKey(…)`. Without a valid key, the library shows a warning on the calendar. The sample below uses `Scheduler.DEVELOPER_LICENSE_KEY`, the key for development and non-commercial use. [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license) explains when the library is free and which key to use.

The following scheduler shows two rooms as rows and a meeting in the first room:

```java
FullCalendarScheduler calendar = new FullCalendarScheduler();
calendar.options().setSchedulerLicenseKey(Scheduler.DEVELOPER_LICENSE_KEY);
calendar.options().setInitialView(SchedulerView.RESOURCE_TIMELINE_WEEK);

Resource roomA = new Resource("room-a", "Room A", null);
Resource roomB = new Resource("room-b", "Room B", null);
calendar.addResources(roomA, roomB);

ResourceEntry meeting = new ResourceEntry();
meeting.setTitle("Team meeting");
meeting.setStart(LocalDateTime.of(2025, 1, 15, 9, 0));
meeting.setEnd(LocalDateTime.of(2025, 1, 15, 10, 0));
meeting.addResources(roomA);

calendar.getEntryProvider().asInMemory().setItems(meeting);
```

## Scheduler views

Most views of the scheduler show the resources beside the dates. `changeView` and `options().setInitialView(…)` take the scheduler views like any other view. `SchedulerView` lists the views of the scheduler:

| Views | Layout |
|---|---|
| `RESOURCE_TIMELINE_DAY`, `_WEEK`, `_MONTH`, `_YEAR` | A timeline with the resources as rows and the time on a horizontal axis. |
| `RESOURCE_TIME_GRID_DAY`, `_WEEK` | A time grid with a column for each resource. |
| `TIMELINE_DAY`, `_WEEK`, `_MONTH`, `_YEAR` | A timeline without resources. All entries share the rows below the time axis. |

In the resource time grid, the resources are shown above the dates. To show the dates above the resources instead, set `options().setDatesAboveResources(true)`.

By default, the area with the resource titles takes 30% of the width of a resource timeline. `options().setResourceColumnsWidth(…)` sets another width, in pixels or as a percentage (`WidthValue.ofPercent(…)`).

The area can show more columns than the title, for example a role or a Vaadin component for each resource. [Scheduler resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-columns) explains how.

The library documentation describes the views in detail: [Timeline view](https://fullcalendar.io/docs/timeline-view) and [Vertical resource view](https://fullcalendar.io/docs/vertical-resource-view).

## Resources

A resource has an id, a title and an optional color for its entries. `new Resource(id, title, color)` creates one. Without an id (`null` or `new Resource()`), the resource gets a generated one. The id has to be unique in the calendar.

`addResource` and `addResources` add resources to the calendar. `removeResource`, `removeResources` and `removeAllResources` remove them. `getResources()` returns all resources of the calendar, and `getResourceById` finds one by its id.

### Hierarchical resources

A resource can have child resources, for example the rooms of a building. In a timeline view, the user can expand and collapse a parent to show or hide its children.

The children are expanded when the view loads. To start with them collapsed, set `options().setResourcesInitiallyExpanded(false)`.

When a parent is added to the calendar, the children it already has are added with it:

```java
Resource building = new Resource("building-1", "Building 1", null);
building.addChildren(
        new Resource("room-101", "Room 101", null),
        new Resource("room-102", "Room 102", null));

calendar.addResource(building); // adds the children too
```

When you add a child to a parent that is already in the calendar, add the child to the calendar too. When you remove the child, remove it from both:

```java
Resource room = new Resource("room-103", "Room 103", null);
building.addChild(room);
calendar.addResource(room);

calendar.removeResource(room);
building.removeChild(room);
```

### Grouping and ordering resources

Resources can be grouped by a value they share, such as a department. Store the value as an extended prop of each resource and name the prop with `options().setResourceGroupField(…)`. The timeline view then shows a header row above each group:

```java
Resource anna = new Resource("anna", "Anna", null);
anna.setExtendedProp("department", "Sales");
Resource ben = new Resource("ben", "Ben", null);
ben.setExtendedProp("department", "Support");
calendar.addResources(anna, ben);

calendar.options().setResourceGroupField("department");
```

By default, the resources are ordered by id, then by title. `options().setResourceOrder(…)` takes the names of the resource properties to order by, for example `setResourceOrder("title")`, or `"-title"` for descending order.

## Resource entries

To link an entry with a resource, use `ResourceEntry`, a subclass of `Entry`, and add the resource to the entry with `entry.addResources(…)`. An entry can belong to several resources. It is then shown once for each of them.

`getResourcesOrEmpty()` returns the resources of an entry, and `removeResources` and `removeAllResources` unlink the entry from them. `getEntries()` of a resource returns the entries linked with it.

After linking or unlinking resources in your own code, refresh the entry in the entry provider, as [Changing an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changing-an-entry) explains.

With an in-memory entry provider, removing a resource from the calendar also unlinks the entries from that resource.

A resource entry can also be a [background entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries). In the views with resources, it is drawn only in the row or column of its resources, for example to mark a time when a room is not available:

```java
ResourceEntry maintenance = new ResourceEntry();
maintenance.setStart(LocalDateTime.of(2025, 1, 15, 13, 0));
maintenance.setEnd(LocalDateTime.of(2025, 1, 15, 17, 0));
maintenance.setDisplayMode(DisplayMode.BACKGROUND);
maintenance.addResources(roomB);
```

## Dragging entries between resources

The user can drag an entry to another resource in the same way as to another time. The calendar allows it when entries are editable (`options().setEditable(true)`).

To allow dragging between resources but not to another time, keep entries non-editable and allow only resource changes:

```java
calendar.options().setEditable(false);
calendar.options().setEntryResourceEditable(true);
```

A single entry can override the calendar setting for resource changes (`ResourceEntry.setResourceEditable(…)`). With `false`, the entry stays on its resources. If it is editable, the user can still drag it to another time.

[Scheduler events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#scheduler-events) explains how a drop listener reads the old and the new resource and applies the change to the entry.

## Settings per resource

A resource can set how its entries look and behave, for example a color for all entries of a room. An entry's own color wins over the color of its resource, and the color of the resource wins over the color the calendar sets for all entries.

| Setting | What it does |
|---|---|
| `setColor` | The color of the entries. |
| `setEntryContrastColor` | The color of text and other content drawn on the entry color. |
| `setEntryClassNames` | CSS class names added to the entries. |
| `setEntryOverlap` | Whether the entries may overlap other entries while the user drags or resizes them. |
| `setEntryConstraint` | Where the user may drop or resize the entries, for example `"businessHours"`. |
| `setEntryAllow` | A JavaScript function that decides whether a drop is allowed. |

```java
Resource roomA = new Resource("room-a", "Room A", "#4caf50");
roomA.setEntryContrastColor("#ffffff");

Resource roomB = new Resource("room-b", "Room B", null);
roomB.setEntryOverlap(false); // entries in room B cannot be dropped or resized onto other entries

calendar.addResources(roomA, roomB);
```

A resource can also have its own [business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#business-hours). They can only be passed to the constructor, as the last argument after the color and the child resources. They replace the business hours of the calendar in the row or column of this resource:

```java
Resource roomC = new Resource("room-c", "Room C", null, null, // no color, no children
        BusinessHours.businessWeek().start(8).end(12));
```

## Changing a resource

The title, the color, the extended props and the other entry settings of a resource can change after the resource is added to the calendar. When the title, the color or the extended props change, the calendar shows the change right away. The other settings take effect after a call to `updateResource`:

```java
roomA.setTitle("Room A (large)"); // shows right away

roomA.setEntryClassNames(Set.of("large-room"));
calendar.updateResource(roomA);
```

## Many resources

A timeline with very many resources can get slow, because the browser renders every row. With `options().setVirtualization(true)`, the timeline renders only the visible rows and the others as the user scrolls to them.

Another way to shorten a long list is to show only the resources that have entries. To do so, set `options().setFilterResourcesWithEntries(true)`. A resource then appears once its entries are loaded.

## Printing

When the browser prints the calendar, the scheduler switches to a layout for printing.

- `options().setEntryPrintLayout(…)` sets how the time grid views lay out entries on paper. `EntryPrintLayout.STACK` lists them one below the other. `GRID` keeps the grid. The default, `AUTO`, stacks them in Firefox and keeps the grid in other browsers.
- A printed timeline has at most 1000 rows. `options().setPrintMaxRows(…)` sets another limit.
