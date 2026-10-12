This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 7.3](https://vaadin.com/directory/component/full-calendar-flow).

7.3 brings the parts of the 8.0 API that work on 7.x, so you can move your code to them before you upgrade to 8.0. It deprecates API that 8.0 removes without a replacement, such as the scheduler grouping. It also fixes bugs around entries, entry providers, the time zone option, remote entry sources and resources.

7.3 is source-compatible with 7.2, with one exception. A `switch` that uses a renamed option constant as `case` label no longer compiles. Code compiled against an earlier 7.x has to be compiled again, because `setResourceEditable` changed its signature. Some fixes change behavior. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) lists what to check.

## Platform

- the FullCalendar library 6.1.21, while the FullCalendar Scheduler library stays on 6.1.9
- Vaadin 25.3.0
- Java 21
- Jackson 3

The add-on's frontend files moved from `META-INF/resources/frontend` to `META-INF/frontend`, because Vaadin 25.2 deprecates the old location for the frontend sources of an add-on ([#252](https://github.com/stefanuebe/vaadin-fullcalendar/issues/252)). The import paths stay the same.

## The 8.0 API on 7.x

These are the parts of the 8.0 API that work with the FullCalendar library 6.1 ([#295](https://github.com/stefanuebe/vaadin-fullcalendar/issues/295)).

The replaced 7.x API is deprecated and keeps working as before. `FullCalendarBuilder`, `setHeaderToolbar` and `setFooterToolbar` were deprecated before and now name their replacement in their Javadoc.

| Replaced 7.x API | Replacement |
|---|---|
| `Entry.setCustomProperty`, `getCustomProperty`, `removeCustomProperty`, `setCustomProperties`, `getCustomProperties`, `getCustomPropertiesOrEmpty`, `getOrCreateCustomProperties` | `Entry.setExtendedProp`, `getExtendedProp`, `removeExtendedProp`, `hasExtendedProp`, `setExtendedProps`, `getExtendedProps` |
| `Entry.getDescription`, `setDescription`, `Entry.EntryCustomProperties` | `getExtendedProp("description")`, `setExtendedProp("description", …)`. A description set with `setDescription` stays a custom property, so `getExtendedProp("description")` does not find it |
| `Resource.addExtendedProps`, `removeExtendedProps(key)`, `removeExtendedProps(key, value)` | `Resource.setExtendedProp`, `removeExtendedProp`, `setExtendedProps`, `hasExtendedProp` |
| `FullCalendarBuilder.withAutoBrowserTimezone()`, `withAutoBrowserLocale()` | `calendar.withAutoBrowserTimezone()`, `calendar.withAutoUiLocale()` on a calendar constructed directly. The other builder methods name their replacement in their Javadoc |
| `ClientSideEventSource`, `JsonFeedEventSource`, `GoogleCalendarEventSource`, `ICalendarEventSource` | `RemoteEntrySource`, `JsonFeedEntrySource`, `GoogleCalendarEntrySource`, `ICalendarEntrySource` |
| `addClientSideEventSource`, `removeClientSideEventSource`, `setClientSideEventSources`, `getClientSideEventSources`, `getClientSideEventSourceById`, `refetchClientSideEventSource` | `addRemoteEntrySource`, `removeRemoteEntrySource`, `setRemoteEntrySources`, `getRemoteEntrySources`, `getRemoteEntrySourceById`, `refetchRemoteEntrySource` |
| `EventSourceFailureEvent`, `ExternalEntryEvent`, `ExternalEntryDroppedEvent`, `ExternalEntryResizedEvent` and their listener methods | `RemoteEntrySourceFailureEvent`, `RemoteEntryEvent`, `RemoteEntryDroppedEvent`, `RemoteEntryResizedEvent`, `addRemoteEntrySourceFailureListener`, `addRemoteEntryDroppedListener`, `addRemoteEntryResizedListener` |
| `Header`, `Footer`, `AbstractHeaderFooter`, `HeaderFooterPart`, `HeaderFooterItem`, `HeaderFooterPartPosition`, `ToolbarConverter`, `setHeaderToolbar`, `setFooterToolbar` | `setOption(Option.HEADER_TOOLBAR, …)` and `setOption(Option.FOOTER_TOOLBAR, …)` with a `Map` from each position to its button string. `NativeToolbarParts` has constants for the positions and the built-in buttons |
| `setValidRange`, `setValidRangeStart`, `setValidRangeEnd`, `clearValidRange` | `setOption(Option.VALID_RANGE, new DateRange(start, end))`, with `null` for an open bound |
| `Option.MAX_ENTRIES_PER_DAY`, `DAY_MAX_EVENT_ROWS`, `DISPLAY_EVENT_END`, `FORCE_EVENT_DURATION`, `PROGRESSIVE_EVENT_RENDERING` | `Option.DAY_MAX_ENTRIES`, `DAY_MAX_ENTRY_ROWS`, `DISPLAY_ENTRY_END`, `FORCE_ENTRY_DURATION`, `PROGRESSIVE_ENTRY_RENDERING` |
| `Option.EXTERNAL_EVENT_SOURCE_START_PARAM`, `_END_PARAM`, `_TIME_ZONE_PARAM`, `_GOOGLE_CALENDAR_API_KEY`, `Option.NATIVE_TOOLBAR_VIEW_HINT` | `Option.ENTRY_SOURCE_START_PARAM`, `_END_PARAM`, `_TIME_ZONE_PARAM`, `_GOOGLE_CALENDAR_API_KEY`, `Option.VIEW_HINT` |
| `SchedulerOption.ENTRY_RESOURCES_EDITABLE` | `SchedulerOption.ENTRY_RESOURCE_EDITABLE` |

The old option names are no longer enum constants of their own, but aliases of the new ones. So a `switch` that uses an old name as `case` label no longer compiles. Use the new name there. `Option.valueOf` does not know the old names, and `name()` returns the new name.

`getOptionOrDefault` is new as well. It returns the value of an option, or the given default when the option is not set:

```java
Timezone timezone = calendar.getOptionOrDefault(Option.TIMEZONE, Timezone.UTC);
```

### Switching to the 8.0 API

- **Custom properties and extended props are separate.** `getExtendedProp("x")` does not find a value set with `setCustomProperty("x", …)`. On the client, an extended prop is read as `event.extendedProps.x`, a custom property as `event.getCustomProperty('x')`. Change the Java call and the JavaScript that reads the value together.
- **The custom properties are stored as an extended prop.** Their key is `customProperties`, so `getExtendedProps()` contains them under that key. `setExtendedProps(map)` replaces them, and an extended prop named `customProperties` overwrites them.
- **`Entry.toJson()` nests the custom properties.** They are at `extendedProps.customProperties` now, not at a top-level `customProperties` key. The browser sees the same data, so `event.getCustomProperty('x')` works as before. Only code that reads `toJson()` itself, for example in its own `executeJs` call, has to look in the new place.
- **Extended props send objects as JSON.** A value that is not a string, number, boolean, map, collection or array is serialized with Jackson. The deprecated custom property and `addExtendedProps` methods keep sending the value's `toString()`.
- **`Resource.getExtendedProps()` stays modifiable on 7.x.** In 8.0 it returns a read-only map. Change the extended props of a resource with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, so the change reaches the client and the code works in 8.0 as well.
- **`withAutoUiLocale()` follows the UI locale.** The builder set the UI locale once, when it built the calendar. `withAutoUiLocale()` sets it when the calendar is attached, and again whenever `UI.setLocale` changes it.
- **The renamed option constants are the same options.** `Option.MAX_ENTRIES_PER_DAY == Option.DAY_MAX_ENTRIES`, so switching to the new name changes nothing else.
- **Remote entry sources of the old and the new types work side by side.** Both are kept in the same list. The old and the new listener methods both receive the events of all sources. `getClientSideEventSources()` returns only the sources of the old types.

## Deprecated API

8.0 removes the following API. 7.3 deprecates it, so you can change your code on 7.x already ([#282](https://github.com/stefanuebe/vaadin-fullcalendar/issues/282)). The deprecated API that has a direct 8.0 replacement is in the table under [The 8.0 API on 7.x](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#the-80-api-on-7x).

### Scheduler grouping

`Scheduler.setGroupEntriesBy` and its enum `GroupEntriesBy` set options the FullCalendar library 6.1 does not support. The same goes for `SchedulerOption.GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE`. They already do nothing, so remove them from your code.

To show the dates above the resources in a vertical resource view, use `SchedulerOption.DATES_ABOVE_RESOURCES`.

### Years and months of a `Delta`

The deltas the FullCalendar library sends always have zero years and months. So the six-argument `Delta` constructor and the builder methods `years(…)` and `months(…)` are deprecated. A related fix is described under [Deltas across a month end](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#deltas-across-a-month-end).

Build a `Delta` with `Delta.builder()` and leave out `years(…)` and `months(…)`. This works the same way in 8.0. To shift a date by years or months, use `java.time`, for example `date.plusMonths(1)` or a `Period`.

## Entries

### Editable flags

`isStartEditable()` and `isDurationEditable()` now match the client ([#268](https://github.com/stefanuebe/vaadin-fullcalendar/issues/268)). An explicitly set `startEditable` or `durationEditable` wins over `editable`, which is how the client already treated them. Before, both returned `true` whenever the entry was editable.

### Recurring entries

A copy of an entry keeps its `RRule` ([#307](https://github.com/stefanuebe/vaadin-fullcalendar/issues/307)). Before, a copy made with `copy`, `copyAsType` or `copyFrom` lost the recurrence rule, including its excluded dates and rules. The same happened to the entry that `getChangesAsEntry()` of a drop or resize event returns.

The entry of a `DropEvent` or `EntryReceiveEvent` still has no `RRule`. To get it, take the `Draggable` from `getDraggable()` and read the `RRule` from the entry that its `getEntryData()` returns. Both methods return an `Optional`.

### All-day entries without end

An all-day entry without end gets the next calendar day as end, also on the day daylight saving time ends ([#274](https://github.com/stefanuebe/vaadin-fullcalendar/issues/274)). Before, the client added 24 hours to the start. On the 25-hour day at the end of daylight saving time, the result was still the same date, so the server received an end equal to the start.

### Deltas across a month end

`Delta.fromLocalDates` is correct across a month end ([#272](https://github.com/stefanuebe/vaadin-fullcalendar/issues/272)). Before, it subtracted each date field on its own, so from 31 January to 1 February 2025 it returned `months: 1, days: -30`. `applyOn(31 January)` turned that into 29 January. It now returns the span in days and time, with zero years and months.

### Custom properties

Two fixes for custom properties ([#278](https://github.com/stefanuebe/vaadin-fullcalendar/issues/278)):

- **Custom properties survive an external drop.** An entry created from a dropped `Draggable` lost the custom properties of the dragged entry data, so `EntryReceiveEvent.getEntry()` had none. The client now sends them under the key the server reads.
- **`getCustomProperty` on the client returns falsy values.** It returned the default value for a stored `0`, `false` or `""`. It now returns the default only when the key is absent.

## Entry providers

`InMemoryEntryProvider.updateEntries` refreshes the client ([#270](https://github.com/stefanuebe/vaadin-fullcalendar/issues/270)). Before, it did nothing.

`updateEntries` calls the hook `onEntryUpdate` after it has refreshed the client. Calling `onEntryUpdate` alone does not refresh the client.

## Time zone option

A time zone set as an id works with `getTimezone()` ([#271](https://github.com/stefanuebe/vaadin-fullcalendar/issues/271)). `setOption(Option.TIMEZONE, "Europe/Berlin")` now stores a `Timezone`. So `getTimezone()` and the entry offset helpers no longer throw a `ClassCastException`.

A string that names no zone, like `"local"`, still reaches the client. `getTimezone()` and the server-side date conversions that need the zone then throw an `IllegalStateException` with a message that tells you to set a zone id or a `Timezone`. Before, they threw a `ClassCastException`.

## Remote entry sources

The following fixes apply to the remote entry sources and to the deprecated `ClientSideEventSource` types. The fixes to events apply to the old and the new event classes.

- **Dropped and resized entries keep the id from the source** ([#284](https://github.com/stefanuebe/vaadin-fullcalendar/issues/284)). The entry of a `RemoteEntryDroppedEvent` or `RemoteEntryResizedEvent` had a generated id. The same was true for the deprecated `ExternalEntryDroppedEvent` and `ExternalEntryResizedEvent`. `getEntry().getId()` now returns the id the entry has in its source.
- **The `withFailure` callback runs** ([#275](https://github.com/stefanuebe/vaadin-fullcalendar/issues/275)). Before, the add-on replaced it with its own handler, which only informed the server. The callback now runs first, and then the server receives the failure event. The server-side event is `RemoteEntrySourceFailureEvent`, or the deprecated `EventSourceFailureEvent`.
- **The `withAllow` callback controls drops** ([#303](https://github.com/stefanuebe/vaadin-fullcalendar/issues/303)). Before, the add-on sent it under the name of the calendar-wide option `eventAllow`, which the FullCalendar library ignores on a source. So entries of the source could be dropped anywhere. The add-on now sends it as `allow`. Inside the callback, the dragged entry offers `getCustomProperty`, as in the calendar-wide `eventAllow`.

## Scheduler

### Extended props of a resource

A removed extended prop of a resource now reaches the client ([#279](https://github.com/stefanuebe/vaadin-fullcalendar/issues/279)). Before, the client kept the old value when you removed the prop with `Resource.removeExtendedProps` or from the map of `getExtendedProps()` and then called `Scheduler.updateResource`.

The FullCalendar library cannot delete an extended prop of a shown resource. So the key now stays on the client, with the value `undefined`.

### Moving entries between resources

`ResourceEntry` no longer overrides the calendar-wide editability in resource views ([#269](https://github.com/stefanuebe/vaadin-fullcalendar/issues/269)). Before, every `ResourceEntry` sent `resourceEditable: true`. In resource views, the FullCalendar library makes an entry draggable as soon as it may change its resource. So every entry there could be dragged, even with `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCE_EDITABLE` set to `false`.

The flag is now sent only when it is set. An entry that does not set it follows `ENTRY_RESOURCE_EDITABLE` (named `ENTRY_RESOURCES_EDITABLE` before 7.3), which defaults to `Option.EDITABLE` in the FullCalendar library. The add-on sets `Option.EDITABLE` to `true` by default, so calendars that keep the defaults behave as before.

Calendars that set `Option.EDITABLE` or `ENTRY_RESOURCE_EDITABLE` to `false` now keep their entries in place in resource views. Call `setResourceEditable(true)` on the entries that should still move between resources.

`setResourceEditable` now takes a `Boolean` instead of a `boolean`, so code compiled against an earlier 7.x has to be compiled again.

### Updating a resource

`Scheduler.updateResource` repaints the entries of the resource ([#276](https://github.com/stefanuebe/vaadin-fullcalendar/issues/276)). Before, changed entry settings of the resource, such as colors, class names, the constraint, the overlap rule and the allow callback, reached the client, but the entries already shown kept their old look and behavior. They now take the new values, and values removed on the server are removed from them.

### Resource title and color

A resource without a title no longer shows the title "null". A resource without a color no longer sends the color "null".

### Drop listeners

A drop on the scheduler now creates one event object for all drop listeners ([#306](https://github.com/stefanuebe/vaadin-fullcalendar/issues/306)). On a `FullCalendarScheduler`, a listener added with `addEntryDroppedListener` now receives an `EntryDroppedSchedulerEvent`. That class extends `EntryDroppedEvent`, so existing listeners keep working.

Before, when listeners were added with both `addEntryDroppedListener` and `addEntryDroppedSchedulerListener`, each kind received its own event object. The auto-revert decided per event object, so a listener that did not apply the changes could revert a drop that another listener had applied.

The auto-revert now decides once per drop, and the entry stays when any listener applied the changes.
