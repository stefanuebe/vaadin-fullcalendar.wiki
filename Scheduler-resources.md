Resources represent anything an entry can be assigned to, such as rooms, people or machines.

This page explains how to add and remove resources, set how their entries look and behave, change resources after adding them, arrange them in a hierarchy, order them, show more columns beside their titles, group them, and keep a timeline with many resources fast. [Scheduler resource entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-entries) explains how to link entries with them.

## Adding resources

A resource has an id, a title and an optional color for its entries. It can carry more data as extended props, which ordering, columns and grouping can use.

To add resources, create them with `new Resource(id, title, color)` and pass them to `addResources`:

```java
Resource roomA = new Resource("room-a", "Room A", "#4caf50");
Resource roomB = new Resource("room-b", "Room B", null);

roomA.setExtendedProp("department", "Sales");

calendar.addResources(roomA, roomB);
```

`addResource` adds a single resource.

The id has to be unique in the calendar. A resource with an id that is already in the calendar is ignored. A resource without an id (`null` or `new Resource()`) gets a generated one.

By default, after adding, the calendar scrolls to the last added resource. To keep the scroll position, pass `false`, as in `addResource(resource, false)` or `addResources(false, roomA, roomB)`.

## Finding and removing resources

To remove a resource, look it up by its id and pass it to `removeResource`. `getResourceById` returns it as an `Optional`:

```java
calendar.getResourceById("room-b").ifPresent(calendar::removeResource);
```

`removeResources` removes several resources, and `removeAllResources` removes all of them. `getResources()` returns all resources of the calendar.

With an in-memory entry provider, removing a resource also unlinks its entries from it.

## Settings per resource

A resource can set how its entries look and behave, for example a color and a text color for all entries of a lab:

```java
Resource lab = new Resource("lab", "Lab", "#4caf50");
lab.setEntryContrastColor("#ffffff");
lab.setEntryOverlap(false); // entries in the lab cannot overlap other entries when dragged or resized

calendar.options().setEditable(true); // entries can be dragged and resized
calendar.addResource(lab);
```

| Setting | What it does |
|---|---|
| `setColor` | The color of the entries. |
| `setEntryContrastColor` | The color of text and other content drawn on the entry color. |
| `setEntryClassNames` | CSS class names added to the entries. |
| `setEntryOverlap` | Whether the entries may overlap other entries while the user drags or resizes them. |
| `setEntryConstraint` | Where the user may drop or resize the entries, for example `"businessHours"`. |
| `setEntryAllow` | A JavaScript function that decides whether a drop is allowed. |

An entry's own color wins over the color of its resource, and the color of the resource wins over the color the calendar sets for all entries.

### Business hours of a resource

A resource can also have its own [business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#business-hours). They replace the business hours of the calendar in the row or column of this resource.

They can only be passed to the constructor, as the last argument after the color and the child resources:

```java
Resource roomC = new Resource("room-c", "Room C", null, null, // no color, no children
        BusinessHours.businessWeek().start(8).end(12));
```

## Changing a resource

Most properties of a resource can change after the resource is added to the calendar. The id and the business hours cannot.

Changes to the title, the color and the extended props show right away. Changes to the other settings in the table, such as the entry class names, take effect after a call to `updateResource`:

```java
roomA.setTitle("Room A (large)"); // shows right away

roomA.setEntryClassNames(Set.of("large-room"));
calendar.updateResource(roomA);
```

## Hierarchical resources

A resource can have child resources, for example the rooms of a building. In a resource timeline, the user can expand and collapse a parent to show or hide its children.

To build a hierarchy, add the children to the parent with `addChildren(…)` or `addChild(…)`, or pass them to the constructor `new Resource(id, title, color, children)`. Adding the parent to the calendar adds its children with it:

```java
Resource building = new Resource("building-1", "Building 1", null);
building.addChildren(
        new Resource("room-101", "Room 101", null),
        new Resource("room-102", "Room 102", null));

calendar.addResource(building); // adds the children too
```

When you add a child to a parent that is already in the calendar, add the child to the calendar too. To remove such a child, remove it from the calendar and from the parent:

```java
Resource room = new Resource("room-103", "Room 103", null);
building.addChild(room);
calendar.addResource(room);

calendar.removeResource(room);
building.removeChild(room);
```

Removing a parent from the calendar also removes its children.

`getResources()` includes the children. `getTopLevelResources()` returns only the resources without a parent, and `getParent()` returns the parent of a resource.

The children are expanded when the view loads. To start with them collapsed, set `options().setResourcesInitiallyExpanded(false)`.

## Ordering resources

The order decides in which row or column each resource appears. By default, the calendar orders the resources by id, then by title.

To order them by other properties, pass the property names to `options().setResourceOrder(…)`. A name can also be an extended prop. For example, `setResourceOrder("department", "title")` orders by the extended prop `department`, then by title.

A minus sign before a name, as in `"-title"`, sorts that property in descending order.

## Resource columns

In a resource timeline, the resource area shows one column with the resource titles by default. Resource columns show more, such as a role, a department or a Vaadin component in each row.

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

Each column needs its own property, and `setResourceColumns` throws an exception when two columns share one.

### Cell content

By default, a cell shows the value of its property as text. To show something else, pass a fixed text or a JavaScript callback to `withCellContent`. A callback can, for example, show a styled status:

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
ComponentResourceColumn<DatePicker> deadlineColumn = new ComponentResourceColumn<>("deadline-picker", "Deadline",
        resource -> {
            DatePicker picker = new DatePicker((LocalDate) resource.getExtendedProps().get("deadline"));
            picker.addValueChangeListener(event -> {
                // ... save the new deadline of the resource
            });
            return picker;
        });

calendar.options().setResourceColumns(List.of(
        new ResourceColumn("title", "Name"),
        deadlineColumn.withWidth(160)));
```

The first argument is a key that identifies the column. It is not a resource property, and the column shows no value of its own, only the component. The key must differ from the keys and properties of the other columns.

The column creates a component for each resource in the calendar and for each resource added later, and removes it when the resource is removed.

A component column can be set on one calendar at a time. It cannot group resources, because each component belongs to one resource. `setResourceColumns(...)` throws an `IllegalArgumentException` for a component column marked with `withGroup(true)`.

### Updating components

To change a component after the column has created it, for example to set a new value from your code, get it with `getComponent(resource)`. It returns the component as a typed `Optional`, so no cast is needed:

```java
deadlineColumn.getComponent(roomA).ifPresent(picker -> picker.setValue(LocalDate.now().plusDays(7)));
```

The `Optional` is empty when the resource has no component. `getComponents()` returns all components in a map keyed by resource id.

When resource data that the callback reads has changed, `refresh(resource)` replaces the component of the resource with a new one from the callback, and `refreshAll()` does this for all resources. The state of the old components is lost.

### Showing entry data in a component

A component can also show data of the entries of its resource. To keep it current, update it in the listeners that apply the user's changes to entries ([Dragging entries between resources on Scheduler event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-event-listeners#dragging-entries-between-resources) explains what a drop changes). The following column shows which entry of the resource the user moved last:

```java
ComponentResourceColumn<Span> lastChangeColumn = new ComponentResourceColumn<>("last-change", "Last change",
        resource -> new Span());
calendar.options().setResourceColumns(List.of(new ResourceColumn("title", "Name"), lastChangeColumn));
calendar.options().setEditable(true); // entries can be dragged and resized

calendar.addEntryDroppedListener(event -> {
    ResourceEntry entry = (ResourceEntry) event.applyChangesOnEntry();
    for (Resource resource : entry.getResourcesOrEmpty()) {
        lastChangeColumn.getComponent(resource).ifPresent(span -> span.setText(entry.getTitle() + " moved"));
    }
});
```

Update the components the same way in a resize listener (`addEntryResizedListener`).

## Grouping resources

In a resource timeline, resources that share a value, such as a department, can be grouped. The timeline then shows the resources of each group together, under a header row, which makes a long list easier to read. The value comes either from an extended prop, called the group field, or from a resource column.

### Grouping by a field

Store the value as an extended prop of each resource and name the prop with `options().setResourceGroupField(…)`. The timeline then shows a header row above each group:

```java
Resource anna = new Resource("anna", "Anna", null);
anna.setExtendedProp("department", "Sales");
Resource ben = new Resource("ben", "Ben", null);
ben.setExtendedProp("department", "Support");
calendar.addResources(anna, ben);

calendar.options().setResourceGroupField("department");
```

### Grouping by a column

A resource column can group the resources by its values. It then shows each value once, in one cell that spans all resources with that value. To group by a column, mark it with `withGroup(true)`:

```java
calendar.options().setResourceColumns(List.of(
        new ResourceColumn("department", "Department").withGroup(true),
        new ResourceColumn("title", "Name")));
```

When a group field and a grouped column are both set, the grouped column wins and the group field is ignored.

With hierarchical resources, the children are indented in the first column that is not grouped. This column also shows the button to expand and collapse them.

## Long resource lists

A timeline with many resources can get slow, because the browser renders every row. With `options().setVirtualization(true)`, the timeline renders only the visible rows, and the others when the user scrolls to them.

To shorten the list itself, show only the resources that have entries in the shown interval with `options().setFilterResourcesWithEntries(true)`. A resource then appears once its entries are loaded.
