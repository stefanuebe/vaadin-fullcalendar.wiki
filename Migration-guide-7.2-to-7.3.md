> This page was written with the help of AI. If you find an error or something that does not add up, please [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new).

This guide covers upgrading from 7.2 to 7.3. The [release notes of 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) describe every change in detail.

The sections from Platform to [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#scheduler) cover what to check when you upgrade. The last section, [Replacing deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api), shows how to replace the deprecated API, which you can do later.

## Platform

7.3 wraps the FullCalendar library 6.1.21, up from 6.1.20 in 7.2. The FullCalendar Scheduler library stays on 6.1.9.

The add-on is now built and tested against Vaadin 25.3.0, up from Vaadin 25.0.0 in 7.2. Update your application to Vaadin 25.3. Java 21 and Jackson 3 stay the same.

## Compiling against 7.3

Your code compiles against 7.3 unchanged, with one exception. The renamed option constants are no longer enum constants of their own, but aliases of the new names. So a `switch` that uses an old name as a `case` label no longer compiles. Use the new name there:

```java
switch (option) {
    case DAY_MAX_ENTRIES -> …   // was MAX_ENTRIES_PER_DAY
}
```

A jar compiled against 7.2, for example a library of your own, has to be compiled again if it calls `ResourceEntry.setResourceEditable`. The method takes a `Boolean` instead of a `boolean` now, so the compiled call fails at runtime. In your source code, a call such as `setResourceEditable(true)` stays as it is.

## Old option names in `name()` and `valueOf`

Besides the `switch` case above, the renamed option constants matter for code that works with option names as strings, for example names saved in a configuration file. This applies to `Option` and `SchedulerOption` alike.

`valueOf` does not know the old names and throws an `IllegalArgumentException` for them. Replace the old names in the saved data:

```properties
# was: calendar.option=MAX_ENTRIES_PER_DAY
calendar.option=DAY_MAX_ENTRIES
```

`name()` returns the new name even for an old constant: `Option.MAX_ENTRIES_PER_DAY.name()` returns `"DAY_MAX_ENTRIES"`. So data that your code saves after the upgrade holds the new names. A comparison such as `option.name().equals("MAX_ENTRIES_PER_DAY")` still compiles, but it no longer matches. Compare with the new name, or with the constant itself.

The table under [Replacing deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) lists the old and the new names.

## Entries

### Editable flags

`isStartEditable()` and `isDurationEditable()` now return the value set on the entry. When no value is set, they return `isEditable()`. Before, both returned `true` whenever the entry was editable.

Check code that reads these methods for entries on which `setStartEditable(false)` or `setDurationEditable(false)` was called. For such entries, the methods now return `false`. This matches how the calendar in the browser already treated them.

### Custom properties in `Entry.toJson()`

`Entry.toJson()` puts the custom properties at `extendedProps.customProperties`, not at a top-level `customProperties` key. The browser receives the same data, so `event.getCustomProperty('x')` works as before.

Only code that reads `toJson()` itself, for example in its own `executeJs` call, has to look in the new place:

```java
JsonNode customProperties = entry.toJson().path("extendedProps").path("customProperties");
```

### Custom properties on the client

`getCustomProperty` on the client now returns a stored `0`, `false` or `""` as it is. Before, it returned the default value for them. Now it returns the default value only when the key is absent.

If your JavaScript relied on the old behavior, use `||`:

```javascript
// was: event.getCustomProperty('label', 'none')
const label = event.getCustomProperty('label') || 'none';
```

## Entry providers

`InMemoryEntryProvider.updateEntries` now refreshes the client. Before, it did nothing, so code had to call `refreshAll()` or `refreshItem(…)` afterwards.

You can remove that call.

## Time zone option

A time zone set as a zone id, such as `setOption(Option.TIMEZONE, "Europe/Berlin")`, now makes `getTimezone()` return the zone. Before, it threw a `ClassCastException`. Your code needs no change for this.

A string that names no zone, such as `"local"`, still reaches the client. But `getTimezone()` and the server-side date conversions that need the zone then throw an `IllegalStateException` instead of a `ClassCastException`. Code that catches the exception has to catch the new type:

```java
try {
    ZoneId zone = calendar.getTimezone().getZoneId();
} catch (IllegalStateException e) {   // was ClassCastException
    …
}
```

## Remote entry sources

These changes apply to the remote entry sources and to the deprecated `ClientSideEventSource` types alike.

### Callbacks that now run

The `withFailure` and `withAllow` callbacks of a source did not take effect before. Check what they do, because they run now:

- The `withFailure` callback runs when the source fails to load, before the server receives the failure event.
- The `withAllow` callback decides where an entry of the source may be dropped. Before, entries of the source could be dropped anywhere.

### Entry ids in drop and resize events

In a drop or resize event, `getEntry().getId()` of an entry from a remote entry source now returns the id the entry has in its source, for example the `id` of the entry in a JSON feed. Before, it returned a newly generated id, which matched nothing in the source. You can now use this id to find the entry's record in the source.

## Scheduler

### Moving entries between resources

`ResourceEntry` now sends `resourceEditable` to the client only when it is set. An entry that does not set it follows `SchedulerOption.ENTRY_RESOURCE_EDITABLE` (named `ENTRY_RESOURCES_EDITABLE` before 7.3), which defaults to `Option.EDITABLE`.

Calendars that keep the defaults behave as before. Calendars that set `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCE_EDITABLE` to `false` no longer let entries move to another resource in resource views. Before, every entry could be dragged to another resource there.

In that case, call `setResourceEditable(true)` on the entries that should still move between resources:

```java
entry.setResourceEditable(true);
```

### Drop listeners

On a `FullCalendarScheduler`, a listener added with `addEntryDroppedListener` now receives an `EntryDroppedSchedulerEvent`. That class extends `EntryDroppedEvent`, so the listener keeps working.

When listeners are added with both `addEntryDroppedListener` and `addEntryDroppedSchedulerListener`, a drop now creates one event object for all of them. The entry is reverted only when no listener applied the changes.

Before, each kind of listener received its own event object. So a listener that did not apply the changes could revert a drop that a listener of the other kind had applied. Your listeners need no change.

## Replacing deprecated API

7.3 deprecates API that has a replacement, and API that has no effect. The deprecated API behaves as before and is removed in a future major version. You can replace it step by step. The [release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) introduce the new API.

`FullCalendarBuilder` and its methods were deprecated before 7.3, as were `setHeaderToolbar` and `setFooterToolbar`. The Javadoc of each names its replacement.

| Deprecated API | Replacement |
|---|---|
| `Entry.setCustomProperty`, `getCustomProperty`, `removeCustomProperty`, `setCustomProperties`, `getCustomProperties`, `getCustomPropertiesOrEmpty`, `getOrCreateCustomProperties` | `Entry.setExtendedProp`, `getExtendedProp`, `removeExtendedProp`, `hasExtendedProp`, `setExtendedProps`, `getExtendedProps` |
| `Entry.getDescription`, `setDescription`, `Entry.EntryCustomProperties` | `getExtendedProp("description")`, `setExtendedProp("description", …)` |
| `Resource.addExtendedProps`, `removeExtendedProps(key)`, `removeExtendedProps(key, value)` | `Resource.setExtendedProp`, `removeExtendedProp`, `setExtendedProps`, `hasExtendedProp` |
| `FullCalendarBuilder.withAutoBrowserTimezone()`, `withAutoBrowserLocale()` (deprecated since 7.2) | `calendar.withAutoBrowserTimezone()`, `calendar.withAutoUiLocale()` on a calendar constructed directly |
| `ClientSideEventSource`, `JsonFeedEventSource`, `GoogleCalendarEventSource`, `ICalendarEventSource` | `RemoteEntrySource`, `JsonFeedEntrySource`, `GoogleCalendarEntrySource`, `ICalendarEntrySource` |
| `addClientSideEventSource`, `removeClientSideEventSource`, `setClientSideEventSources`, `getClientSideEventSources`, `getClientSideEventSourceById`, `refetchClientSideEventSource` | `addRemoteEntrySource`, `removeRemoteEntrySource`, `setRemoteEntrySources`, `getRemoteEntrySources`, `getRemoteEntrySourceById`, `refetchRemoteEntrySource` |
| `EventSourceFailureEvent`, `ExternalEntryEvent`, `ExternalEntryDroppedEvent`, `ExternalEntryResizedEvent`, `addEventSourceFailureListener`, `addExternalEntryDroppedListener`, `addExternalEntryResizedListener` | `RemoteEntrySourceFailureEvent`, `RemoteEntryEvent`, `RemoteEntryDroppedEvent`, `RemoteEntryResizedEvent`, `addRemoteEntrySourceFailureListener`, `addRemoteEntryDroppedListener`, `addRemoteEntryResizedListener` |
| `Header`, `Footer`, `AbstractHeaderFooter`, `HeaderFooterPart`, `HeaderFooterItem`, `HeaderFooterPartPosition`, `ToolbarConverter`, `setHeaderToolbar`, `setFooterToolbar` | `setOption(Option.HEADER_TOOLBAR, …)` and `setOption(Option.FOOTER_TOOLBAR, …)` with a `Map` and the constants of `NativeToolbarParts` |
| `setValidRange`, `setValidRangeStart`, `setValidRangeEnd`, `clearValidRange` | `setOption(Option.VALID_RANGE, new DateRange(start, end))`, with `null` for an open bound |
| `Option.MAX_ENTRIES_PER_DAY`, `DAY_MAX_EVENT_ROWS`, `DISPLAY_EVENT_END`, `FORCE_EVENT_DURATION`, `PROGRESSIVE_EVENT_RENDERING` | `Option.DAY_MAX_ENTRIES`, `DAY_MAX_ENTRY_ROWS`, `DISPLAY_ENTRY_END`, `FORCE_ENTRY_DURATION`, `PROGRESSIVE_ENTRY_RENDERING` |
| `Option.EXTERNAL_EVENT_SOURCE_START_PARAM`, `EXTERNAL_EVENT_SOURCE_END_PARAM`, `EXTERNAL_EVENT_SOURCE_TIME_ZONE_PARAM`, `EXTERNAL_EVENT_SOURCE_GOOGLE_CALENDAR_API_KEY`, `NATIVE_TOOLBAR_VIEW_HINT` | `Option.ENTRY_SOURCE_START_PARAM`, `ENTRY_SOURCE_END_PARAM`, `ENTRY_SOURCE_TIME_ZONE_PARAM`, `ENTRY_SOURCE_GOOGLE_CALENDAR_API_KEY`, `VIEW_HINT` |
| `SchedulerOption.ENTRY_RESOURCES_EDITABLE` | `SchedulerOption.ENTRY_RESOURCE_EDITABLE` |
| `Scheduler.setGroupEntriesBy`, `GroupEntriesBy`, `SchedulerOption.GROUP_BY_RESOURCE`, `GROUP_BY_DATE_AND_RESOURCE` | none, see [Scheduler grouping](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#scheduler-grouping) |
| six-argument `Delta` constructor, `Delta.builder().years(…)`, `months(…)` | `Delta.builder()` without years and months, see [Years and months of a `Delta`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#years-and-months-of-a-delta) |

### Custom properties to extended props

Custom properties and extended props keep separate keys, so JavaScript that reads a custom property does not find an extended prop. Move the value in the Java code and in the JavaScript at the same time:

```java
// was: entry.setCustomProperty("department", "Engineering");
entry.setExtendedProp("department", "Engineering");

calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        // was: "info => info.el.title = info.event.getCustomProperty('department')"
        "info => info.el.title = info.event.extendedProps.department"));
```

On the server, `getCustomProperty("department")` becomes `getExtendedProp("department")`.

A custom property sends an object such as a POJO as its `toString()`. An extended prop serializes it with Jackson, so your JavaScript receives a JSON object instead of a string. If the JavaScript expects the string, set `value.toString()` as the extended prop.

While an entry still has custom properties, they are stored as the extended prop `customProperties`. `setExtendedProps(map)` replaces them, and so does an extended prop set under the key `customProperties`.

A description set with `setDescription` stays a custom property, so `getExtendedProp("description")` does not find it. Set it as the extended prop `description` instead and read it on the client as `event.extendedProps.description`:

```java
// was: entry.setDescription("Weekly sync");
entry.setExtendedProp("description", "Weekly sync");
```

### Extended props of resources

Replace `addExtendedProps(key, value)` with `setExtendedProp(key, value)`. Replace `removeExtendedProps(key)` with `removeExtendedProp(key)`. For `removeExtendedProps(key, value)`, compare the value yourself:

```java
if (Objects.equals(resource.getExtendedProps().get("room"), "B 1.04")) {
    resource.removeExtendedProp("room");
}
```

As on entries, `setExtendedProp` sends an object as JSON instead of its `toString()`.

### Client-side event sources to remote entry sources

Each client-side event source class has a remote entry source class with the same settings. Replace the class, the calendar method and the listener method:

```java
// was: calendar.addClientSideEventSource(new JsonFeedEventSource("/api/entries").withEditable(true));
calendar.addRemoteEntrySource(new JsonFeedEntrySource("/api/entries").withEditable(true));

// was: calendar.addExternalEntryDroppedListener(event -> …);
calendar.addRemoteEntryDroppedListener(event -> …);
```

The new event classes have the same methods as the old ones, such as `getEntry()` and `getSourceId()`. The options for the request parameters of a source start with `ENTRY_SOURCE_` now, for example `Option.ENTRY_SOURCE_START_PARAM`.

You can move one source at a time, because sources of the old and the new types work side by side. Both are kept in the same list. The old and the new listener methods receive the events of all sources. `getClientSideEventSources()` returns only the sources of the old types, while `getRemoteEntrySources()` returns all of them.

### Header and footer to the toolbar option

Replace a `Header` or `Footer` object with a `Map` from each position to its items. `NativeToolbarParts` has constants for the positions and the built-in items:

```java
// was:
// Header header = new Header();
// header.getStart().addItem(HeaderFooterItem.BUTTON_PREVIOUS);
// header.getStart().addItem(HeaderFooterItem.BUTTON_NEXT);
// header.getCenter().addItem(HeaderFooterItem.TITLE);
// calendar.setOption(Option.HEADER_TOOLBAR, header);
calendar.setOption(Option.HEADER_TOOLBAR, Map.of(
        NativeToolbarParts.START, NativeToolbarParts.PREV + "," + NativeToolbarParts.NEXT,
        NativeToolbarParts.CENTER, NativeToolbarParts.TITLE));
```

The same applies to `setHeaderToolbar` and `setFooterToolbar`. A footer uses `Option.FOOTER_TOOLBAR`.

### Valid range

Replace the valid range methods with `Option.VALID_RANGE` and a `DateRange`:

```java
// was: calendar.setValidRange(LocalDate.of(2025, 3, 1), null);
calendar.setOption(Option.VALID_RANGE, new DateRange(LocalDate.of(2025, 3, 1), null));
```

`setValidRangeStart(start)` becomes `new DateRange(start, null)`, and `setValidRangeEnd(end)` becomes `new DateRange(null, end)`. Instead of `clearValidRange()`, set the option to `null`. `getOption` then returns an empty `Optional`, as after `clearValidRange()`.

### Builder methods for time zone and locale

Construct the calendar directly and call `withAutoBrowserTimezone()` and `withAutoUiLocale()` on it:

```java
// was: FullCalendar calendar = FullCalendarBuilder.create().withAutoBrowserTimezone().withAutoBrowserLocale().build();
FullCalendar calendar = new FullCalendar()
        .withAutoBrowserTimezone()
        .withAutoUiLocale();
```

The builder set the locale once, when it built the calendar. `withAutoUiLocale()` also follows later changes of the UI locale.

### Renamed option constants

Replace each old option name with the new name from the table. Both set the same option, so replacing the name changes no behavior:

```java
// was: calendar.setOption(Option.MAX_ENTRIES_PER_DAY, 3);
calendar.setOption(Option.DAY_MAX_ENTRIES, 3);
```

A `switch` needs the new name right away, as described under [Compiling against 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#compiling-against-73). How `name()` and `valueOf` treat the old names is described under [Old option names in `name()` and `valueOf`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#old-option-names-in-name-and-valueof).

### Scheduler grouping

`Scheduler.setGroupEntriesBy` and its enum `GroupEntriesBy` have no effect. The same goes for `SchedulerOption.GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE`. Remove them from your code.

To show the dates above the resources in a vertical resource view, use `SchedulerOption.DATES_ABOVE_RESOURCES`:

```java
calendar.setOption(SchedulerOption.DATES_ABOVE_RESOURCES, true);
```

### Years and months of a `Delta`

Build a `Delta` without years and months. To shift a date by years or months, use `java.time`:

```java
// was: Delta delta = Delta.builder().months(1).days(2).build();
Delta delta = Delta.builder().days(2).build();
LocalDate shifted = delta.applyOn(date).plusMonths(1);
```

A `Period` works as well, for example `date.plus(Period.ofMonths(1))`.
