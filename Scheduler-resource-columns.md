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

Each column needs its own property. `setResourceColumns` throws an exception when two columns share a property.

The cells show the current values of the resources. When an extended prop of a resource changes, the cell of that property shows the new value right away, as [Changing a resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#changing-a-resource) explains.

### Cell content and render hooks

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

## Component columns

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

### Working with the components

`getComponent(resource)` returns the component of a resource as an `Optional`, already typed, so no cast is needed. It is empty when the resource has no component. Use it, for example, to set a new value from your code. `getComponents()` returns all components in a map keyed by resource id.

`refresh(resource)` replaces the component of a resource with a new one from the callback. `refreshAll()` does this for all resources. The state of the old components is lost. Refresh when resource data that the callback reads to build the component has changed. To change only its value, `getComponent` is enough.

A component can also show data of the entries of its resource. To keep it current, update it in the listeners that apply the user's changes to entries, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) explains. The following column shows which entry of the resource the user moved last:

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

## Grouping by a column

A column can group the resources by its values. It then shows each value once, in one cell that spans all resources with that value.

To group by a column, mark it with `withGroup(true)`:

```java
calendar.options().setResourceColumns(List.of(
        new ResourceColumn("department", "Department").withGroup(true),
        new ResourceColumn("title", "Name")));
```

[Grouping by a group field](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#grouping-and-ordering-resources) (`options().setResourceGroupField(…)`) shows a header row above each group instead. When both are set, the grouped column wins and the group field is ignored.

## Child resources

With [hierarchical resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#hierarchical-resources), the columns decide where the children are indented. They are indented in the first column that is not grouped, the name column in the grouping sample. This column also shows the button to expand and collapse them.
