This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 7.3](https://vaadin.com/directory/component/full-calendar-flow).

7.3 integrates the library's [extended props](https://fullcalendar.io/docs/v6/event-object) feature for entries and adds methods for the extended props of resources. It also renames the client-side event sources to remote entry sources.

The API that extended props and the new names replace is deprecated, and so is API that has no effect ([#282](https://github.com/stefanuebe/vaadin-fullcalendar/issues/282)). Deprecated API keeps working until a future major version removes it. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) lists each deprecated API with its replacement.

Bug fixes cover entries, drag and resize, entry providers, the time zone option, remote entry sources and the scheduler.

Some fixes change behavior. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) lists what to check.

## 7.3.1

### Components in resource columns ([#490](https://github.com/stefanuebe/vaadin-fullcalendar/issues/490), [#491](https://github.com/stefanuebe/vaadin-fullcalendar/issues/491), [#492](https://github.com/stefanuebe/vaadin-fullcalendar/issues/492))

7.3.1 fixes how the components of a `ComponentResourceAreaColumn` show on the page and when `refresh(resource)` and `refreshAll()` take effect. `getComponents()` now returns a copy. Your code needs no change, unless it keeps that map to see later changes or marks a component column with `withGroup(true)`.

- **The components of a removed resource are removed from the page.** Before, they stayed on the page, and a resource added again with the same id showed the old component instead of its new one.
- **After `refresh(resource)`, `refreshAll()` or a new call of `setResourceAreaColumns(...)`, the cells show the new components.** Before, the cells stayed empty after `refresh(resource)` and `refreshAll()`, and kept showing the old components after a new call of `setResourceAreaColumns(...)`.
- **After the resource columns are set again in a different order, each component shows under its own column header.** Before, a component could show under the header of another component column.
- **`refresh(resource)` and `refreshAll()` take effect right away.** Before, they did their work only just before the response to the browser. A resource removed after `refresh(resource)` in the same request could then get a new component, and the `IllegalStateException` that `refresh(resource)` and `refreshAll()` throw when a callback returns null or an already attached component did not reach your code.
- **`getComponents()` returns a copy instead of a live view, because `refresh(resource)` now changes the components right away.** You can call `refresh(resource)` while you iterate over the map. If your code kept the map to see later changes, call `getComponents()` again instead.
- **A `ComponentResourceAreaColumn` marked with `withGroup(true)` is rejected.** `setResourceAreaColumns(...)` throws an `IllegalArgumentException`. Before, such a column caused a script error in the browser. Remove `withGroup(true)` from component columns.

### Options set while the calendar is detached ([#498](https://github.com/stefanuebe/vaadin-fullcalendar/issues/498))

- **An option set while the calendar is detached keeps its value when the calendar is attached again.** Before, if the option was also set while the calendar was attached, that older value came back on the attach.

Your code needs no change.

### Calendar after a page reload ([#499](https://github.com/stefanuebe/vaadin-fullcalendar/issues/499), [#503](https://github.com/stefanuebe/vaadin-fullcalendar/issues/503))

A calendar in a view with `@PreserveOnRefresh` now keeps its view, its date, the options set after the first attach, its remote entry sources and, for a scheduler, its resources after the browser page is reloaded. Your code needs no change.

- **The view, the date, the options and the entries of the remote entry sources are back.** Before, the calendar showed the initial view and the initial date again, options set after the first attach were lost, and the entries of its remote entry sources were missing.
- **A scheduler shows its resources.** Before, it showed no resources, so the components of a `ComponentResourceAreaColumn` did not show either.

## Platform

- the FullCalendar library 6.1.21, while the FullCalendar Scheduler library stays on 6.1.9
- Vaadin 25.3.0
- Java 21
- Jackson 3

Update your application to Vaadin 25.3, see the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#platform).

The add-on's frontend files moved from `META-INF/resources/frontend` to `META-INF/frontend`, because Vaadin 25.2 deprecates the old location for the frontend sources of an add-on ([#252](https://github.com/stefanuebe/vaadin-fullcalendar/issues/252)). The import paths stay the same, so your code needs no change.

## Extended props of entries

An entry can carry extended props now ([#295](https://github.com/stefanuebe/vaadin-fullcalendar/issues/295)). Extended props are a built-in feature of the FullCalendar library, which the add-on now supports directly.

An extended prop is a value of your own under a key of your choice, such as a department or a booking number. The FullCalendar library does not use it itself. Your JavaScript callbacks read it as `event.extendedProps.<key>`:

```java
entry.setExtendedProp("department", "Engineering");

calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        "info => info.el.title = info.event.extendedProps.department"));
```

Common Java values, such as strings, numbers and maps, reach the client as the matching JSON values. Any other object is serialized with Jackson.

These methods of `Entry` work with extended props:

- `setExtendedProp(key, value)` sets one extended prop, and `setExtendedProps(map)` replaces all of them.
- `getExtendedProp(key)` returns an extended prop. `getExtendedProp(key, defaultValue)` returns the default value when the key is not set.
- `hasExtendedProp(key)` returns whether the key is set, also when its value is `null`.
- `removeExtendedProp(key)` removes an extended prop.
- `getExtendedProps()` returns all extended props as a read-only map.

After you change the extended props of an entry that is already shown, call `refreshItem(entry)` on the entry provider.

### Extended props and custom properties

Extended props replace the custom properties of an entry, which are deprecated now. The deprecated methods keep working.

The two keep separate keys. `getExtendedProp("x")` does not find a value set with `setCustomProperty("x", …)`. On the client, you read a custom property as `event.getCustomProperty('x')` and an extended prop as `event.extendedProps.x`.

The custom properties are stored as the extended prop `customProperties`. So `getExtendedProps()` contains them under that key. `setExtendedProps(map)` replaces them, and so does an extended prop set under the key `customProperties`. Your own code that reads the output of `Entry.toJson()` finds them there, see the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-in-entrytojson).

`setDescription` and `getDescription` are deprecated as well, in favor of the extended prop `description`.

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-to-extended-props) shows how to move from custom properties to extended props.

## Extended props of resources

A resource has extended props already. 7.3 adds methods to change them, named like the methods of an entry:

```java
resource.setExtendedProp("room", "B 1.04");
resource.removeExtendedProp("floor");
```

`hasExtendedProp` and `setExtendedProps` are new as well. When the resource has been added to a scheduler, `setExtendedProp`, `removeExtendedProp` and `setExtendedProps` send the change to the client immediately.

Unlike `addExtendedProps`, the new methods send an object as JSON instead of its `toString()`.

`getExtendedProps()` of a resource returns a modifiable map. A change to that map reaches the client only with `Scheduler.updateResource`, so change the extended props with the methods above instead.

`addExtendedProps` and the two `removeExtendedProps` methods are deprecated.

## Remote entry sources

7.3 renames the client-side event sources to remote entry sources. The new names use the term entry, like the rest of the add-on, and "remote" makes clear that the entries come from outside the application. Only the names change. The new classes have the same methods and behavior as the old ones, which are deprecated now.

As before, a remote entry source loads entries in the browser, straight from a JSON feed, a Google calendar or an iCalendar feed. These entries do not go through the entry provider.

Each new class replaces an old one:

- `JsonFeedEntrySource`, formerly `JsonFeedEventSource`, loads entries from a URL that returns JSON.
- `GoogleCalendarEntrySource`, formerly `GoogleCalendarEventSource`, loads a public Google calendar.
- `ICalendarEntrySource`, formerly `ICalendarEventSource`, loads entries from an iCalendar feed.

All three extend `RemoteEntrySource`, formerly `ClientSideEventSource`. It holds the settings they share, such as the color, whether their entries are editable, and the callbacks. The calendar methods use the new name as well, for example `addRemoteEntrySource` and `refetchRemoteEntrySource`.

Whether the user may drag and resize the entries of a remote entry source follows the editable setting of the calendar, and `withEditable(…)` overrides it for a source. When the user drops or resizes such an entry, the calendar fires a `RemoteEntryDroppedEvent` or `RemoteEntryResizedEvent`:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("/api/entries")
        .withId("feed")
        .withEditable(true));

calendar.addRemoteEntryDroppedListener(event -> {
    String id = event.getEntry().getId();   // the id of the entry in its source
    // update the record with this id in the source
});
```

`event.getSourceId()` returns the id of the source the entry came from. The two events replace `ExternalEntryDroppedEvent` and `ExternalEntryResizedEvent`.

When a source fails to load, the calendar fires a `RemoteEntrySourceFailureEvent`, formerly `EventSourceFailureEvent`. You receive it with `addRemoteEntrySourceFailureListener`.

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#client-side-event-sources-to-remote-entry-sources) shows how to move from the client-side event sources to remote entry sources.

## Fixes for entries

### Editable flags

`isStartEditable()` and `isDurationEditable()` now match the client ([#268](https://github.com/stefanuebe/vaadin-fullcalendar/issues/268)). An explicitly set `startEditable` or `durationEditable` wins over `editable`. The client already treated them this way. Before, both methods returned `true` whenever the entry was editable. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#editable-flags) says which code to check.

### Recurring entries

A copy of an entry keeps its `RRule` ([#307](https://github.com/stefanuebe/vaadin-fullcalendar/issues/307)). Before, a copy made with `copy`, `copyAsType` or `copyFrom` lost the recurrence rule, including its excluded dates and rules. The same happened to the entry that `getChangesAsEntry()` of a drop or resize event returns.

The entry of a `DropEvent` or `EntryReceiveEvent` still has no `RRule`. To get it, take the `Draggable` from `getDraggable()`. Its `getEntryData()` returns the entry the draggable was created with, including its `RRule`. Both methods return an `Optional`.

An excluded rule with a positional weekday, such as "the last Friday of the month", no longer breaks the calendar ([#382](https://github.com/stefanuebe/vaadin-fullcalendar/issues/382)). Before, the add-on wrote such a rule as a string, which the rrule plugin of the FullCalendar library does not read for excluded rules. So the calendar showed no entries. Excluded rules are now sent in the form the plugin reads, and your code needs no change:

```java
entry.setRRule(RRule.weekly().byWeekday(DayOfWeek.FRIDAY)
        .excludeRules(RRule.monthly().byWeekday("-1fr")));   // every Friday except the last one of the month
```

### All-day entries without end

An all-day entry without end gets the next calendar day as end, also on the day daylight saving time ends ([#274](https://github.com/stefanuebe/vaadin-fullcalendar/issues/274)). Before, the client added 24 hours to the start. On the 25-hour day at the end of daylight saving time, the result was still the same date, so the server received an end equal to the start.

### Deltas across a month end

`Delta.fromLocalDates` is correct across a month end ([#272](https://github.com/stefanuebe/vaadin-fullcalendar/issues/272)). Before, it subtracted each date field on its own, so from 31 January to 1 February 2025 it returned `months: 1, days: -30`. `applyOn(31 January)` turned that into 29 January. It now returns the span in days and time, with zero years and months.

The deltas the FullCalendar library sends always have zero years and months as well. So the six-argument `Delta` constructor and the builder methods `years(…)` and `months(…)` are deprecated. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#years-and-months-of-a-delta) shows what to use instead.

### Custom properties

Two fixes for custom properties ([#278](https://github.com/stefanuebe/vaadin-fullcalendar/issues/278)):

- **Custom properties survive an external drop.** An entry created from a dropped `Draggable` lost the custom properties of the dragged entry data, so `EntryReceiveEvent.getEntry()` had none. The client now sends them under the key the server reads.
- **`getCustomProperty` on the client returns falsy values.** It returned the default value for a stored `0`, `false` or `""`. It now returns the default only when the key is absent. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-on-the-client) shows how to keep the old result.

### The `entryDidMount` callback

The add-on merges the automatic entry id and the native entry listeners from `addEntryNativeEventListener` into the `Option.ENTRY_DID_MOUNT` callback. This merge now works for any function form. Before, it inserted code between the first and the last brace of the function:

- An arrow function with a block body, such as `info => { … }`, threw an error.
- An arrow function with an expression body, such as `info => info.el.title = 'x'`, lost the entry id and the native listeners.
- A brace in the parameters, such as `({el}) => { … }`, broke the merged function.

Besides the entry itself, the FullCalendar library calls the callback for the drag preview, the copy of the entry that follows the mouse. Before, your callback did not run for the drag preview when the automatic entry id was on, which is the default. It now runs, and the drag preview gets the native listeners as well. The drag preview still gets no entry id.

`info.isMirror` is `true` for a drag preview. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#the-entrydidmount-callback-and-drag-previews) says when to check it.

## Fixes for drag and resize

When the user drops or resizes an entry and no listener applies the change, the calendar reverts it. This now also works when no listener for the gesture is registered ([#440](https://github.com/stefanuebe/vaadin-fullcalendar/issues/440)). Before, the browser kept the change in that case, and the server did not learn of it. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#drag-and-resize-without-a-listener) says what to do if your calendar relied on this.

## Fixes for entry providers

`InMemoryEntryProvider.updateEntries` refreshes the client ([#270](https://github.com/stefanuebe/vaadin-fullcalendar/issues/270)). Before, it did nothing.

`updateEntries` calls the hook `onEntryUpdate` after it has refreshed the client. Calling `onEntryUpdate` alone does not refresh the client.

## Fixes for the time zone option

A time zone set as a zone id works with `getTimezone()` ([#271](https://github.com/stefanuebe/vaadin-fullcalendar/issues/271)). `setOption(Option.TIMEZONE, "Europe/Berlin")` now stores a `Timezone`. So `getTimezone()` and the entry offset helpers no longer throw a `ClassCastException`.

A string that names no zone, like `"local"`, still reaches the client. `getTimezone()` and the server-side date conversions that need the zone then throw an `IllegalStateException` with a message that tells you to set a zone id or a `Timezone`. Before, they threw a `ClassCastException`. Code that catches the exception has to catch the new type, see the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#time-zone-option).

## Fixes for remote entry sources

The following fixes apply to the remote entry sources and to the deprecated `ClientSideEventSource` types. A fix to a server-side event applies to the old and the new event class alike.

- **Dropped and resized entries keep the id from the source** ([#284](https://github.com/stefanuebe/vaadin-fullcalendar/issues/284)). The entry of a `RemoteEntryDroppedEvent` or `RemoteEntryResizedEvent` had a generated id. `getEntry().getId()` now returns the id the entry has in its source.
- **The `withFailure` callback runs** ([#275](https://github.com/stefanuebe/vaadin-fullcalendar/issues/275)). Before, the add-on replaced it with its own handler, which only informed the server. The callback now runs first, and then the server receives the failure event. The server-side event is `RemoteEntrySourceFailureEvent`.
- **The `withAllow` callback controls drops** ([#303](https://github.com/stefanuebe/vaadin-fullcalendar/issues/303)). Before, the add-on sent it under the name of the calendar-wide option `eventAllow`, which the FullCalendar library ignores on a source. So entries of the source could be dropped anywhere. The add-on now sends it as `allow`. Inside the callback, the dragged entry offers `getCustomProperty`, as in the calendar-wide `eventAllow`.

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#remote-entry-sources) says what to check for these fixes.

## Deprecated scheduler grouping

`Scheduler.setGroupEntriesBy` and its enum `GroupEntriesBy` set options the FullCalendar library 6.1 does not support. The same goes for `SchedulerOption.GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE`. So they have no effect, and 7.3 deprecates them. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#scheduler-grouping) shows what to use instead.

## Fixes for the scheduler

### Removed extended props of a resource

A removed extended prop of a resource now reaches the client ([#279](https://github.com/stefanuebe/vaadin-fullcalendar/issues/279)). Before, the client kept the old value when you removed the prop with `Resource.removeExtendedProps` or from the map of `getExtendedProps()` and then called `Scheduler.updateResource`.

The FullCalendar library cannot delete an extended prop of a shown resource. So the key now stays on the client, with the value `undefined`.

### Moving entries between resources

`ResourceEntry` no longer overrides the calendar-wide editability in resource views ([#269](https://github.com/stefanuebe/vaadin-fullcalendar/issues/269)). Before, every `ResourceEntry` sent `resourceEditable: true`. In resource views, the FullCalendar library makes an entry draggable as soon as it may change its resource. So every entry there could be dragged to another resource, even with `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCES_EDITABLE` set to `false`.

The flag is now sent only when it is set. An entry that does not set it follows `SchedulerOption.ENTRY_RESOURCES_EDITABLE`, which defaults to the value of `Option.EDITABLE` in the FullCalendar library. The add-on sets `Option.EDITABLE` to `true` by default, so calendars that keep the defaults behave as before.

Calendars that set `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCES_EDITABLE` to `false` no longer let entries move to another resource in resource views. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#moving-entries-between-resources) shows how to let single entries move.

A new overload `setResourceEditable(Boolean)` takes `null` to remove the flag, so the entry follows `SchedulerOption.ENTRY_RESOURCES_EDITABLE` again. `setResourceEditable(boolean)` stays as it was.

### Updating a resource

`Scheduler.updateResource` repaints the entries of the resource ([#276](https://github.com/stefanuebe/vaadin-fullcalendar/issues/276)). Before, changed entry settings of the resource, such as colors, class names, the constraint, the overlap rule and the allow callback, reached the client, but the entries already shown kept their old look and behavior. They now take the new values, and values removed on the server are removed from them.

### Resource title and color

A resource without a title no longer shows the title "null". A resource without a color no longer sends the color "null".

### Drop listeners

A drop on the scheduler now creates one event object for all drop listeners ([#306](https://github.com/stefanuebe/vaadin-fullcalendar/issues/306)). On a `FullCalendarScheduler`, a listener added with `addEntryDroppedListener` now receives an `EntryDroppedSchedulerEvent`. That class extends `EntryDroppedEvent`, so existing listeners keep working.

Before, when listeners were added with both `addEntryDroppedListener` and `addEntryDroppedSchedulerListener`, each kind received its own event object. The automatic revert (`setAutoRevertUnappliedEntryChanges`) decided per event object, so a listener that did not apply the changes could revert a drop that another listener had applied.

The auto-revert now decides once per drop, and the entry stays when any listener applied the changes.
