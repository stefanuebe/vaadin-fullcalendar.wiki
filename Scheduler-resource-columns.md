In a resource timeline, the resource area beside the time axis lists the resources. By default, it has one column with their titles. This page explains how to show more columns, such as a role or a department, how to show a Vaadin component in each row, how to group the resources by a column and where child resources are indented. [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler) explains resources and the resource timeline.

## Text columns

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

Each column needs its own property. Setting two columns with the same property throws an `IllegalArgumentException`.

The cells show the current values of the resources. When an extended prop of a resource changes, the cell of that property shows the new value right away, as [Changing a resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#changing-a-resource) explains.

### Cell content and render hooks

A cell shows the value of its property as text. `withCellContent` replaces it, with a fixed text or with a JavaScript callback that builds the content from the resource:

```java
new ResourceColumn("status", "Status")
        .withCellContent(JsCallback.of("""
            function(arg) {
                var status = arg.resource.extendedProps.status;
                return { html: '<span class="status-' + status + '">' + status + '</span>' };
            }"""));
```

Columns also have render hooks for the header and the cells, such as CSS classes and callbacks that run when a cell is added. The Javadoc of `ResourceColumn` and the library documentation of [resourceColumns](https://fullcalendar.io/docs/resourceColumns) describe them.

## Component columns

A `ComponentResourceColumn` shows a Vaadin component in each row, for example a `DatePicker` with a deadline of the resource. It works like the `ComponentColumn` of a Vaadin `Grid`. A callback gets the resource and creates its component. The column creates the component when the resource is added to the calendar, and removes it when the resource is removed.

```java
ComponentResourceColumn<DatePicker> deadline = new ComponentResourceColumn<>("deadline", "Deadline",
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

The first argument is a key that only identifies the column. It must be unique among the columns. The column shows no value of its own, only the component.

A component column can be used in one calendar only. Setting it as a column of a second calendar throws an `IllegalStateException`.

### Working with the components

`getComponent(resource)` returns the component of a resource, typed as the component class, for example to set a new value from your code. `getComponents()` returns all components in a map keyed by resource id.

A component can also show data of the entries of its resource. To keep it current, update it in the listeners that apply the user's changes to entries. The following column shows the start of the entry that was moved last:

```java
ComponentResourceColumn<DatePicker> lastMoved = new ComponentResourceColumn<>("last-moved", "Last moved",
        resource -> new DatePicker());
calendar.options().setResourceColumns(List.of(new ResourceColumn("title", "Name"), lastMoved));

calendar.addEntryDroppedListener(event -> {
    ResourceEntry entry = (ResourceEntry) event.applyChangesOnEntry();
    for (Resource resource : entry.getResourcesOrEmpty()) {
        lastMoved.getComponent(resource).ifPresent(picker -> picker.setValue(entry.getStart().toLocalDate()));
    }
});
```

Update the components the same way in a resize listener (`addEntryResizedListener`).

`refresh(resource)` replaces the component of a resource with a new one from the callback. `refreshAll()` does this for all resources. The state of the old components is lost. Refresh when resource data that the callback reads to build the component has changed. To change only the value, use `getComponent`.

## Grouping by a column

A grouped column groups the resources by its values. It shows each value once, in one cell that spans all resources with that value.

To group by a column, mark it with `withGroup(true)`:

```java
calendar.options().setResourceColumns(List.of(
        new ResourceColumn("department", "Department").withGroup(true),
        new ResourceColumn("title", "Name")));
```

[Grouping by a group field](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#grouping-and-ordering-resources) (`options().setResourceGroupField(…)`) shows a header row above each group instead. When both are set, the grouped column wins and the group field is ignored.

## Child resources

With [hierarchical resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#hierarchical-resources), the columns decide where the children are indented. They are indented in the first column that is not grouped. This column also shows the button to expand and collapse them. In the grouping sample, it is the name column.
