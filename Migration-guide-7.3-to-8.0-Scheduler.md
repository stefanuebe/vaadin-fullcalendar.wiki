This page is part of the [Migration guide 7.3 to 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0), which lists the upgrade steps. Where this page says "the previous version", it means 7.3.

## Scheduler

This section covers what changes for the scheduler and its resources. If you don't use the scheduler, your code needs no change for it.

### Scheduler license key

For open-source projects, the library 7.1 uses the AGPLv3 instead of the GPLv3. It does not accept the GPL key and shows its license warning. If the frontend and backend of your project are open source under the AGPLv3, use `Scheduler.AGPL_V3_LICENSE_KEY`:

```java
// was: calendar.setSchedulerLicenseKey(Scheduler.GPL_V3_LICENSE_KEY);
calendar.options().setSchedulerLicenseKey(Scheduler.AGPL_V3_LICENSE_KEY);
```

If your project used the GPL key and does not meet the terms of the AGPLv3, use the key of the license that applies to it. See [license keys](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-basics#license-keys). If you use a commercial key, check whether it is valid for the library 7.1. See [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated).

`Scheduler.GPL_V3_LICENSE_KEY` stays as a deprecated constant, so code that uses it compiles. The library still shows its license warning with it.

### Printing

A printed scheduler now uses the printer-friendly rendering of the library instead of the screen layout. If you print the scheduler, check your printouts. The options `entryPrintLayout` and `printMaxRows` adjust them:

```java
calendar.options().setEntryPrintLayout(EntryPrintLayout.STACK);
calendar.options().setPrintMaxRows(200);
```

See [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-basics#printing) on the Scheduler page. If you don't print the scheduler, your code needs no change for this.

### Removed scheduler methods

The table lists the methods removed from the scheduler classes and from `Resource`. For a removed calendar method, use the setter of the options object. Some setters take a different type from the removed method:

```java
// was: calendar.setResourceAreaWidth("20%");
calendar.options().setResourceColumnsWidth(WidthValue.ofPercent(20));

// was: calendar.setResourceOrder("title,id");
calendar.options().setResourceOrder("title", "id");
```

In `setResourceOrder`, a `-` before a name still sorts it descending. A comma-separated string such as `"title,id"` still compiles, but throws an `IllegalArgumentException` at runtime. Split it into one argument per name.

| Removed | Replacement |
|---|---|
| `FullCalendarScheduler(int entryLimit)` | `new FullCalendarScheduler()`, then `options().setDayMaxEntries(…)`. For a negative number, which meant no limit, leave the option unset |
| `setSchedulerLicenseKey(String)` | `options().setSchedulerLicenseKey(…)` |
| `setResourceAreaHeaderContent(String)` | `options().setResourceColumnHeaderContent(…)`. A `String` is plain text. For HTML, pass `ContentValue.ofHtml(…)` |
| `setResourceAreaWidth(String)` | `options().setResourceColumnsWidth(…)` with pixels or a `WidthValue` |
| `setSlotMinWidth(String)` | `options().setSlotMinWidth(…)` with pixels |
| `setResourcesInitiallyExpanded(boolean)` | `options().setResourcesInitiallyExpanded(…)` |
| `setFilterResourcesWithEvents(boolean)` | `options().setFilterResourcesWithEntries(…)` |
| `setResourceOrder(String)` | `options().setResourceOrder(…)` with one property name per argument |
| `setEntryResourceEditable(boolean)` | `options().setEntryResourceEditable(…)` |
| `setResourceAreaColumns(…)` | `options().setResourceColumns(List.of(…))`. See [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-columns) |
| `setGroupEntriesBy(GroupEntriesBy)`, `GroupEntriesBy` | none, remove the call. It had no effect. If you meant it to show the dates above the resources, `options().setDatesAboveResources(true)` |
| `setResourceLabelClassNamesCallback(String)` and the other resource label methods | see [Resource label callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-label-callbacks) |
| `setResourceLaneClassNamesCallback(String)` | `options().setResourceLaneClass(JsCallback.of(…))`, returning a class name string. A `String` is read as a class name. If you pass the old JavaScript string as a `String`, it compiles but does not run |
| `setResourceLaneContentCallback(String)` | `options().setResourceLaneTopContent(JsCallback.of(…))` or `setResourceLaneBottomContent(JsCallback.of(…))`. A `String` is shown as plain text. If you pass the old JavaScript string as a `String`, it compiles but does not run |
| `setResourceLaneDidMountCallback(String)`, `setResourceLaneWillUnmountCallback(String)` | `options().setResourceLaneDidMount(JsCallback.of(…))`, `options().setResourceLaneWillUnmount(JsCallback.of(…))` |
| `Resource.addExtendedProps(key, value)` | `setExtendedProp(key, value)` |
| `Resource.removeExtendedProps(key)` | `removeExtendedProp(key)` |
| `Resource.removeExtendedProps(key, value)` | compare the value in `getExtendedProps()`, then `removeExtendedProp(key)` |
| `Resource.getEvents()` | `getEntries()` |
| `ResourceEntry.assignResource(Resource)`, `assignResources(Resource...)` | `addResources(Resource...)` |
| `ResourceEntry.unassignAllResources()` | `removeAllResources()` |
| `EntryDroppedSchedulerEvent.updateResourcesFromEventResourceDelta(entry, json)` | `applyChangesOnEntry()` of the event, or `getOldResource()` and `getNewResource()` |

The previous version also declared the option setters, such as `setSchedulerLicenseKey`, and `getOption` on the interface `Scheduler`. This version removes them from the interface, and the interface has no `options()`. If your code calls them on a variable of type `Scheduler`, use a variable of type `FullCalendarScheduler` or cast it:

```java
// was: scheduler.setSchedulerLicenseKey(Scheduler.AGPL_V3_LICENSE_KEY);
((FullCalendarScheduler) scheduler).options().setSchedulerLicenseKey(Scheduler.AGPL_V3_LICENSE_KEY);
```

### Resource label callbacks

The library 7.1 replaces the resource label hooks of the previous version with one set of hooks per kind of view. Timeline views use the resource cell hooks. The resource day and time grid views use the resource day header hooks. If your calendar uses both kinds of view, set both replacements.

| Removed | Timeline views | Resource day and time grid views |
|---|---|---|
| `setResourceLabelClassNamesCallback(String)`, `SchedulerOption.RESOURCE_LABEL_CLASS_NAMES` | `options().setResourceCellClass(JsCallback.of(…))` | `options().setResourceDayHeaderClass(JsCallback.of(…))` |
| `setResourceLabelContentCallback(String)`, `SchedulerOption.RESOURCE_LABEL_CONTENT` | `options().setResourceCellContent(JsCallback.of(…))` | `options().setResourceDayHeaderContent(JsCallback.of(…))` |
| `setResourceLabelDidMountCallback(String)`, `SchedulerOption.RESOURCE_LABEL_DID_MOUNT` | `options().setResourceCellDidMount(JsCallback.of(…))` | `options().setResourceDayHeaderDidMount(JsCallback.of(…))` |
| `setResourceLablelWillUnmountCallback(String)` (spelled so), `SchedulerOption.RESOURCE_LABEL_WILL_UNMOUNT` | `options().setResourceCellWillUnmount(JsCallback.of(…))` | `options().setResourceDayHeaderWillUnmount(JsCallback.of(…))` |

Pass the callback as `JsCallback.of(…)`. The class and content setters also take a `String`, which they read as a class name or as plain text. If you pass the old JavaScript string as a `String`, it compiles but does not run.

In timeline views, the resource cell callbacks run for every column and for group rows, not only for the title. Check `info.field === 'title'` to handle only the title cell. In a group row, `info.resource` is absent:

```java
// was: calendar.setResourceLabelClassNamesCallback("info => info.resource.extendedProps.vip ? ['vip'] : []");
calendar.options().setResourceCellClass(JsCallback.of(
        "info => info.field === 'title' && info.resource?.extendedProps.vip ? 'vip' : ''"));
```

### Scheduler options

The previous version set the scheduler options with `setOption(SchedulerOption.…, value)` and read them with `getOption(SchedulerOption.…)`. Like the constants of `Option`, the constants of `SchedulerOption` are replaced by the setters and getters of `options()`. See [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-constants).

Most setters carry the name of the constant, such as `setResourceGroupField` for `SchedulerOption.RESOURCE_GROUP_FIELD`. The setters follow the option names of the library 7.1, so some of them have a different name:

```java
// was: calendar.setOption(SchedulerOption.RESOURCE_AREA_HEADER_CONTENT, "Rooms");
calendar.options().setResourceColumnHeaderContent("Rooms");
```

| Previous constant | Setter |
|---|---|
| `SchedulerOption.ENTRY_RESOURCES_EDITABLE` | `setEntryResourceEditable` |
| `SchedulerOption.LICENSE_KEY` | `setSchedulerLicenseKey` |
| `SchedulerOption.RESOURCE_AREA_COLUMNS` | `setResourceColumns`. See [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-columns) |
| `SchedulerOption.RESOURCE_AREA_WIDTH` | `setResourceColumnsWidth` |
| `SchedulerOption.RESOURCE_AREA_HEADER_CONTENT` | `setResourceColumnHeaderContent` |
| `SchedulerOption.RESOURCE_AREA_HEADER_CLASS_NAMES` | `setResourceColumnHeaderClass` |
| `SchedulerOption.RESOURCE_AREA_HEADER_DID_MOUNT`, `RESOURCE_AREA_HEADER_WILL_UNMOUNT` | `setResourceColumnHeaderDidMount`, `setResourceColumnHeaderWillUnmount` |
| `SchedulerOption.RESOURCE_ORDER` | `setResourceOrder`, one property name per argument. See [Removed scheduler methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#removed-scheduler-methods) |
| `SchedulerOption.RESOURCE_LANE_CLASS_NAMES` | `setResourceLaneClass` |
| `SchedulerOption.RESOURCE_LANE_CONTENT` | `setResourceLaneTopContent` or `setResourceLaneBottomContent` |
| `SchedulerOption.RESOURCE_GROUP_LANE_CLASS_NAMES` | `setResourceGroupLaneClass` |
| `SchedulerOption.RESOURCE_GROUP_CLASS_NAMES`, `RESOURCE_GROUP_CONTENT`, `RESOURCE_GROUP_DID_MOUNT`, `RESOURCE_GROUP_WILL_UNMOUNT` | `setResourceGroupHeaderClass` and the other `setResourceGroupHeader*` setters. See [Resource group hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-group-hooks) |
| `SchedulerOption.RESOURCE_LABEL_CLASS_NAMES`, `RESOURCE_LABEL_CONTENT`, `RESOURCE_LABEL_DID_MOUNT`, `RESOURCE_LABEL_WILL_UNMOUNT` | see [Resource label callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-label-callbacks) |
| `SchedulerOption.GROUP_BY_RESOURCE`, `GROUP_BY_DATE_AND_RESOURCE` | none, remove them. They had no effect |

Some setters also take a different type, such as `setResourceColumnsWidth`. See [Removed scheduler methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#removed-scheduler-methods).

The class name setters, such as `setResourceLaneClass`, take a class name string or a callback that returns one. See [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#class-name-options-take-a-string).

### Resource group hooks

The previous version sent the resource group hooks under keys such as `resourceGroupClassNames`, which the library does not read, so these hooks never ran. This version sets them with `options().setResourceGroupHeaderClass(…)` and the other `setResourceGroupHeader*` setters. If you set one of them, its callback runs now, so check what it does.

If your callback reads the group value, use `info.fieldValue`. This also applies to the resource group lane hooks, such as `setResourceGroupLaneContent`. They already ran in the previous version, where a callback read `info.groupValue`:

```java
// was: calendar.setOption(SchedulerOption.RESOURCE_GROUP_LANE_CONTENT, JsCallback.of("info => 'Floor ' + info.groupValue"));
calendar.options().setResourceGroupLaneContent(JsCallback.of("info => 'Floor ' + info.fieldValue"));
```

### Resource columns

`ResourceAreaColumn` and `ComponentResourceAreaColumn` are removed. Use `ResourceColumn` and `ComponentResourceColumn` from the package `org.vaadin.stefan.fullcalendar.option`, and set them with `options().setResourceColumns(…)`, which takes a list:

```java
// was: scheduler.setResourceAreaColumns(
//         new ResourceAreaColumn("title", "Name").withWidth("200px"),
//         new ComponentResourceAreaColumn<>("action", "Action", resource -> new Button("Edit")));
scheduler.options().setResourceColumns(List.of(
        new ResourceColumn("title", "Name").withWidth(200),
        new ComponentResourceColumn<>("action", "Action", resource -> new Button("Edit"))));
```

In the previous version, `ComponentResourceAreaColumn` extended `ResourceAreaColumn`. `ComponentResourceColumn` does not extend `ResourceColumn`. Both now share the base class `AbstractResourceColumn`. If you stored a component column in a variable of type `ResourceAreaColumn`, or columns of both kinds in one list, use `AbstractResourceColumn<?>`:

```java
// was: ResourceAreaColumn column = new ComponentResourceAreaColumn<>(…);
AbstractResourceColumn<?> column = new ComponentResourceColumn<>(…);
```

The column methods changed as follows:

| Previous version | This version |
|---|---|
| `withWidth(String)`, such as `"200px"` or `"20%"` | `withWidth(int)` with pixels, or `withWidth(WidthValue)`, such as `WidthValue.ofPercent(20)` |
| `withHeaderClassNames(…)`, `withCellClassNames(…)` | `withHeaderClass(…)`, `withCellClass(…)`, with a class name string or a `JsCallback` that returns one. See [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#class-name-options-take-a-string) |
| `withCellContent`, `withCellDidMount` and `withCellWillUnmount` on a component column, which threw an `UnsupportedOperationException` | not available on `ComponentResourceColumn`. Remove the call |
| `getWidth()` returned a `String` | returns a `WidthValue` |
| `getHeaderContent()`, `getCellContent()` returned an `Object` | return a `ContentValue`. `getCellContent()` is only on `ResourceColumn` |
| `getHeaderClassNames()`, `getCellClassNames()` returned an `Object` | `getHeaderClass()`, `getCellClass()` return a `ClassNameValue` |

### Resources from JSON

`ResourceEntry.updateFromJson(ObjectNode)` no longer changes the resources of the entry. A drop reports the old and the new resource, and `EntryDroppedSchedulerEvent.applyChangesOnEntry()` applies the change. If your code passes JSON with `resourceIds` to `updateFromJson`, set the resources with `addResources` and `removeResources` instead.

### Extended props of resources

`Resource.getExtendedProps()` returns a read-only `Map` now instead of a `HashMap`, as `Entry.getExtendedProps()` already did in the previous version. Code that writes into the map throws an `UnsupportedOperationException`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, which send the change to the client at once:

```java
// was: resource.getExtendedProps().put("room", "B 1.04");
resource.setExtendedProp("room", "B 1.04");
```

### Scheduler listener types

`addTimeslotClickedListener` and `addTimeslotsSelectedListener` no longer accept a listener typed for a subclass of `TimeslotClickedEvent` or `TimeslotsSelectedEvent`. Lambdas without parameter types and method references compile as before. A lambda that declares `TimeslotClickedSchedulerEvent` or `TimeslotsSelectedSchedulerEvent` as its parameter type, or a listener variable typed for one of them, no longer compiles with these methods. Register it with `addTimeslotClickedSchedulerListener` or `addTimeslotsSelectedSchedulerListener`:

```java
ComponentEventListener<TimeslotClickedSchedulerEvent> listener = event -> …;
// was: calendar.addTimeslotClickedListener(listener);
calendar.addTimeslotClickedSchedulerListener(listener);
```

### Resource entry colors

The library 7.1 has one entry color and a contrast color, so the background and border color methods of `Resource` are removed. If you set the background or border color of a resource's entries, use `Resource.setColor(…)` or the constructor. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors).

```java
// was: resource.setEntryBackgroundColor("#3788d8");
resource.setColor("#3788d8");
```

Replacing the deprecated text color methods is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)).

| Removed or deprecated | Replacement |
|---|---|
| `Resource.setEntryBackgroundColor(…)`, `getEntryBackgroundColor()` (removed) | `setColor(…)`, `getColor()` |
| `Resource.setEntryBorderColor(…)`, `getEntryBorderColor()` (removed) | `setColor(…)`, or CSS through `setEntryClassNames(…)` |
| `Resource.setEntryTextColor(…)`, `getEntryTextColor()` (deprecated) | `setEntryContrastColor(…)`, `getEntryContrastColor()` |
