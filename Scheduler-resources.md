Resources are what the entries of a [scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler) are booked on, such as rooms, people or machines.

This page explains how to add resources, arrange them in a hierarchy or in groups, set how their entries look and behave, show more columns beside their titles, and keep a timeline with many resources fast. [Scheduler resource entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-entries) explains how to link entries with them.

## Adding and removing resources

A resource has an id, a title and an optional color for its entries. `new Resource(id, title, color)` creates one. Without an id (`null` or `new Resource()`), the resource gets a generated one. The id has to be unique in the calendar.

`addResource` and `addResources` add resources to the calendar. `removeResource`, `removeResources` and `removeAllResources` remove them. `getResources()` returns all resources of the calendar, and `getResourceById` finds one by its id.

## Hierarchical resources

A resource can have child resources, for example the rooms of a building. In a timeline view, the user can expand and collapse a parent to show or hide its children.

The children are expanded when the view loads. To start with them collapsed, set `options().setResourcesInitiallyExpanded(false)`.

Add children with `addChildren(…)` or `addChild(…)`, or pass them to the constructor `new Resource(id, title, color, children)`. When a parent is added to the calendar, the children it already has are added with it:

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

## Grouping and ordering resources

Resources can be grouped by a value they share, such as a department.

Store the value as an extended prop of each resource and name the prop with `options().setResourceGroupField(…)`. The timeline view then shows a header row above each group:

```java
Resource anna = new Resource("anna", "Anna", null);
anna.setExtendedProp("department", "Sales");
Resource ben = new Resource("ben", "Ben", null);
ben.setExtendedProp("department", "Support");
calendar.addResources(anna, ben);

calendar.options().setResourceGroupField("department");
```

By default, the resources are ordered by id, then by title. `options().setResourceOrder(…)` takes the names of the resource properties to order by, for example `setResourceOrder("title")`, or `"-title"` for descending order.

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

## Resource columns

In a resource timeline, the resource area beside the time axis lists the resources. By default, it has one column with their titles. Resource columns show more, such as a role, a department or a Vaadin component in each row.

### Text columns

A `ResourceColumn` shows one property of each resource: the title, the id or an extended prop. The constructor takes the name of the property and the text of the column header. The calendar shows the columns you pass to `options().setResourceColumns(…)`:

```java
calendar.options().setResourceColumns(List.of(
        new ResourceColumn("title", "Name").withWidth(150),
        new ResourceColumn("role", "Role")));

Resource alice = new Resource("alice", "Alice", null);
alice.setExtendedProp("role", "Developer");
calendar.addResources(alice);
```

`withWidth` takes a width in pixels, or a percentage as `WidthValue.ofPercent(…)`.

Each column needs its own property. `setResourceColumns` throws an exception when two columns share a property.

The cells show the current values of the resources. When an extended prop of a resource changes, the cell of that property shows the new value right away, as [Changing a resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources#changing-a-resource) explains.

#### Cell content and render hooks

`withCellContent` replaces the text of a cell, with a fixed text or with a JavaScript callback that builds the content from the resource:

```java
new ResourceColumn("status", "Status")
        .withCellContent(JsCallback.of("""
            function(arg) {
                var status = arg.resource.extendedProps.status;
                return { html: '<span class="status-' + status + '">' + status + '</span>' };
            }"""));
```

Columns also have render hooks for the header and the cells, such as CSS classes and callbacks that run when a cell is added. The Javadoc of `ResourceColumn` and the library documentation of [resourceColumns](https://fullcalendar.io/docs/resourceColumns) describe them.

### Component columns

A `ComponentResourceColumn` shows a Vaadin component in each row, for example a `DatePicker` with a deadline of the resource. It works like the `ComponentColumn` of a Vaadin `Grid`, with a callback that gets the resource and creates its component:

```java
ComponentResourceColumn<DatePicker> deadline = new ComponentResourceColumn<>("deadline-picker", "Deadline",
        resource -> {
            DatePicker picker = new DatePicker((LocalDate) resource.getExtendedProps().get("deadline"));
            picker.addValueChangeListener(event -> {
                // ... save the new deadline of the resource
            });
            return picker;
        });

calendar.options().setResourceColumns(List.of(
        new ResourceColumn("title", "Name"),
        deadline.withWidth(160)));
```

The first argument is a key that identifies the column. It is not a resource property, and the column shows no value of its own, only the component. Its key must differ from the keys and properties of the other columns.

The column creates a component for each resource in the calendar and for each resource added later, and removes it when the resource is removed. A component column can be set on one calendar at a time.

#### Working with the components

`getComponent(resource)` returns the component of a resource as an `Optional`, already typed, so no cast is needed. It is empty when the resource has no component. Use it, for example, to set a new value from your code. `getComponents()` returns all components in a map keyed by resource id.

`refresh(resource)` replaces the component of a resource with a new one from the callback. `refreshAll()` does this for all resources. The state of the old components is lost.

Refresh when resource data that the callback reads to build the component has changed. To change only its value, `getComponent` is enough.

A component can also show data of the entries of its resource. These are resource entries, which [Scheduler resource entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-entries) explains.

To keep it current, update it in the listeners that apply the user's changes to entries, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) explains. `addEntryDroppedListener` also receives the scheduler event, so `applyChangesOnEntry()` moves the entry to the resource it was dropped on, as [Dropping an entry onto another resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-entries#dropping-an-entry-onto-another-resource) explains.

The following column shows which entry of the resource the user moved last:

```java
ComponentResourceColumn<Span> lastChange = new ComponentResourceColumn<>("last-change", "Last change",
        resource -> new Span());
calendar.options().setResourceColumns(List.of(new ResourceColumn("title", "Name"), lastChange));

calendar.addEntryDroppedListener(event -> {
    ResourceEntry entry = (ResourceEntry) event.applyChangesOnEntry();
    for (Resource resource : entry.getResourcesOrEmpty()) {
        lastChange.getComponent(resource).ifPresent(span -> span.setText(entry.getTitle() + " moved"));
    }
});
```

Update the components the same way in a resize listener (`addEntryResizedListener`), with a text such as "resized".

### Grouping by a column

A column can group the resources by its values. It then shows each value once, in one cell that spans all resources with that value.

To group by a column, mark it with `withGroup(true)`:

```java
calendar.options().setResourceColumns(List.of(
        new ResourceColumn("department", "Department").withGroup(true),
        new ResourceColumn("title", "Name")));
```

A [group field](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources#grouping-and-ordering-resources) (`options().setResourceGroupField(…)`) shows a header row above each group instead. When both are set, the grouped column wins and the group field is ignored.

### Indenting child resources

With [hierarchical resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources#hierarchical-resources), the columns decide where the children are indented. They are indented in the first column that is not grouped, the Name column in the sample above. This column also shows the button to expand and collapse them.

## Many resources

A timeline with very many resources can get slow, because the browser renders every row. With `options().setVirtualization(true)`, the timeline renders only the visible rows and the others as the user scrolls to them.

Another way to shorten a long list is to show only the resources that have entries. To do so, set `options().setFilterResourcesWithEntries(true)`. A resource then appears once its entries are loaded.
