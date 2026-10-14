> This page was written with the help of AI. If you find an error or something that does not add up, please [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new).

This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 7.3](https://vaadin.com/directory/component/full-calendar-flow).

7.3 brings these new features:

- integration of the library's [extended props](https://fullcalendar.io/docs/v6/event-object) feature for entries, and new methods for the extended props of resources
- `NativeToolbarParts` for the built-in toolbar
- `DateRange` for the valid range
- `withAutoBrowserTimezone()` and `withAutoUiLocale()` on the calendar
- `getOptionOrDefault`, which returns the value of an option or a default

Client-side event sources are renamed to remote entry sources, and several option constants get new names, most of them after the FullCalendar option they set. Only the names change. For the option constants, a few details differ, as described under [Renamed option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#renamed-option-constants).

The API that these features replace, the old names and API that has no effect are deprecated.

Bug fixes cover entries, entry providers, the time zone option, remote entry sources and the scheduler.

Code written for 7.2 compiles against 7.3, with one exception. A `switch` that uses a renamed option constant as a `case` label no longer compiles. Already compiled code has one exception as well. A jar compiled against a previous version that calls `ResourceEntry.setResourceEditable` has to be compiled again, because the method takes a `Boolean` now.

Some fixes change behavior. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) lists what to check.

## Platform

- the FullCalendar library 6.1.21, while the FullCalendar Scheduler library stays on 6.1.9
- Vaadin 25.3.0
- Java 21
- Jackson 3

The add-on's frontend files moved from `META-INF/resources/frontend` to `META-INF/frontend`, because Vaadin 25.2 deprecates the old location for the frontend sources of an add-on ([#252](https://github.com/stefanuebe/vaadin-fullcalendar/issues/252)). The import paths stay the same.

## Extended props of entries

An entry can carry extended props now ([#295](https://github.com/stefanuebe/vaadin-fullcalendar/issues/295)). Extended props are a built-in feature of the FullCalendar library, which the add-on supports directly instead of relying on the custom property workaround.

An extended prop is a value of your own under a key of your choice, such as a department or a booking number. FullCalendar does not use it itself. Your JavaScript callbacks read it as `event.extendedProps.<key>`:

```java
entry.setExtendedProp("department", "Engineering");

calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        "info => info.el.title = info.event.extendedProps.department"));
```

Strings, numbers, booleans, maps, collections, arrays and `JsonNode`s reach the client as the matching JSON values. Any other object is serialized with Jackson.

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

The custom properties are stored as the extended prop `customProperties`. So `getExtendedProps()` contains them under that key. `setExtendedProps(map)` replaces them, and so does an extended prop set under the key `customProperties`.

`setDescription` and `getDescription` are deprecated as well, in favor of the extended prop `description`.

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-to-extended-props) shows how to move from custom properties to extended props.

## Extended props of resources

A resource has extended props already. 7.3 adds methods to change them, named like the methods of an entry:

```java
resource.setExtendedProp("room", "B 1.04");
resource.removeExtendedProp("floor");
```

`hasExtendedProp` and `setExtendedProps` are new as well. When the resource has been added to a scheduler, each of these methods sends the change to the client immediately.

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

Entries of a remote entry source are read-only unless you call `withEditable(true)`. When the user then drops or resizes such an entry, the calendar fires a `RemoteEntryDroppedEvent` or `RemoteEntryResizedEvent`:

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

## Built-in toolbar

FullCalendar has a built-in toolbar above the calendar and one below it. By default, neither is shown. `Option.HEADER_TOOLBAR` and `Option.FOOTER_TOOLBAR` show them, with a `Map` from each position to its items.

7.3 adds the class `NativeToolbarParts` with constants for the positions and the built-in items. It deprecates the `Header` and `Footer` classes.

> **Note:** The add-on focuses on toolbars built from Vaadin components. A Java model of its own for the built-in toolbar would add more maintenance than benefit, so `Header` and `Footer` get no new features. They keep working.

The map can hold every item the FullCalendar library allows in a toolbar. `Header` and `Footer` know only six items. They cannot show a view button, and they cannot put a gap between items.

The map also keeps the API lean. It needs no model classes of its own, it uses the syntax of the FullCalendar documentation, and you set the toolbar like any other option. The price is that the compiler no longer checks the items. The constants of `NativeToolbarParts` cover the built-in ones.

This toolbar shows the navigation buttons, the title and two view buttons:

```java
calendar.setOption(Option.HEADER_TOOLBAR, Map.of(
        NativeToolbarParts.START, NativeToolbarParts.PREV + "," + NativeToolbarParts.NEXT + " " + NativeToolbarParts.TODAY,
        NativeToolbarParts.CENTER, NativeToolbarParts.TITLE,
        NativeToolbarParts.END, CalendarViewImpl.DAY_GRID_MONTH.getClientSideValue() + ","
                + CalendarViewImpl.TIME_GRID_WEEK.getClientSideValue()));
```

Items separated by a comma are shown as one group. Items separated by a space are shown with a gap between them. A view button is written as the name of the view, as `CalendarView.getClientSideValue()` returns it.

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#header-and-footer-to-the-toolbar-option) shows how to replace `Header` and `Footer`.

## Valid range

The valid range limits the dates the user can navigate to and where entries can go. 7.3 adds the record `DateRange` as the value of `Option.VALID_RANGE`, so the valid range is set like any other option:

```java
// nothing before March 2025
calendar.setOption(Option.VALID_RANGE, new DateRange(LocalDate.of(2025, 3, 1), null));
```

Either bound can be `null` for an open range. The end is exclusive, and the start must be before the end.

`setValidRange` and the other valid range methods are deprecated. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#valid-range) shows how to replace them.

## Browser time zone and UI locale

`withAutoBrowserTimezone()` and `withAutoUiLocale()` let a calendar follow the time zone of the browser and the locale of the UI. You call them on the calendar:

```java
FullCalendar calendar = new FullCalendar()
        .withAutoBrowserTimezone()
        .withAutoUiLocale();
```

The browser reports its time zone after the calendar is attached, and the calendar sets it as `Option.TIMEZONE`.

The UI locale is set as `Option.LOCALE` on attach and again whenever `UI.setLocale` changes it. Vaadin takes the first UI locale from the browser, unless the application sets one.

The two methods replace the builder methods `withAutoBrowserTimezone()` and `withAutoBrowserLocale()` of the deprecated `FullCalendarBuilder`. The builder set the locale once, when it built the calendar. `withAutoUiLocale()` also follows later changes of the UI locale.

## Option values with a default

`getOptionOrDefault` returns the value of an option, or the given default when the option is not set:

```java
Timezone timezone = calendar.getOptionOrDefault(Option.TIMEZONE, Timezone.UTC);
```

## Renamed option constants

Several option constants have new names. Most follow the FullCalendar option they set, with entry in place of event.

For example, `MAX_ENTRIES_PER_DAY` has been replaced with `DAY_MAX_ENTRIES`.

The constants for remote entry sources start with `ENTRY_SOURCE_` now. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) lists all renamed constants.

The old names keep working. They are aliases of the new ones, so both set the same option:

```java
calendar.setOption(Option.MAX_ENTRIES_PER_DAY, 3);   // old name
calendar.setOption(Option.DAY_MAX_ENTRIES, 3);       // new name, same option
```

A `switch`, `valueOf` and `name()` behave differently than before, because the old names are aliases and not constants of the enum. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#old-option-names-in-name-and-valueof) shows what to change.

## Deprecated API

7.3 deprecates API that is replaced by the aforementioned new features. That API keeps working until it is removed in a future major version. 7.3 also deprecates API that has no effect ([#282](https://github.com/stefanuebe/vaadin-fullcalendar/issues/282)). The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) lists each deprecated API with its replacement.

### Scheduler grouping

`Scheduler.setGroupEntriesBy` and its enum `GroupEntriesBy` set options the FullCalendar library 6.1 does not support. The same goes for `SchedulerOption.GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE`. So they have no effect, and 7.3 deprecates them. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#scheduler-grouping) shows what to use instead.

### Years and months of a `Delta`

The deltas the FullCalendar library sends always have zero years and months. So the six-argument `Delta` constructor and the builder methods `years(…)` and `months(…)` are deprecated. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#years-and-months-of-a-delta) shows what to use instead.

A related fix is described under [Deltas across a month end](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#deltas-across-a-month-end).

## Fixes for entries

### Editable flags

`isStartEditable()` and `isDurationEditable()` now match the client ([#268](https://github.com/stefanuebe/vaadin-fullcalendar/issues/268)). An explicitly set `startEditable` or `durationEditable` wins over `editable`, which is how the client already treated them. Before, both returned `true` whenever the entry was editable.

### Recurring entries

A copy of an entry keeps its `RRule` ([#307](https://github.com/stefanuebe/vaadin-fullcalendar/issues/307)). Before, a copy made with `copy`, `copyAsType` or `copyFrom` lost the recurrence rule, including its excluded dates and rules. The same happened to the entry that `getChangesAsEntry()` of a drop or resize event returns.

The entry of a `DropEvent` or `EntryReceiveEvent` still has no `RRule`. To get it, take the `Draggable` from `getDraggable()`. Its `getEntryData()` returns the entry the draggable was created with, including its `RRule`. Both methods return an `Optional`.

### All-day entries without end

An all-day entry without end gets the next calendar day as end, also on the day daylight saving time ends ([#274](https://github.com/stefanuebe/vaadin-fullcalendar/issues/274)). Before, the client added 24 hours to the start. On the 25-hour day at the end of daylight saving time, the result was still the same date, so the server received an end equal to the start.

### Deltas across a month end

`Delta.fromLocalDates` is correct across a month end ([#272](https://github.com/stefanuebe/vaadin-fullcalendar/issues/272)). Before, it subtracted each date field on its own, so from 31 January to 1 February 2025 it returned `months: 1, days: -30`. `applyOn(31 January)` turned that into 29 January. It now returns the span in days and time, with zero years and months.

### Custom properties

Two fixes for custom properties ([#278](https://github.com/stefanuebe/vaadin-fullcalendar/issues/278)):

- **Custom properties survive an external drop.** An entry created from a dropped `Draggable` lost the custom properties of the dragged entry data, so `EntryReceiveEvent.getEntry()` had none. The client now sends them under the key the server reads.
- **`getCustomProperty` on the client returns falsy values.** It returned the default value for a stored `0`, `false` or `""`. It now returns the default only when the key is absent.

## Fixes for entry providers

`InMemoryEntryProvider.updateEntries` refreshes the client ([#270](https://github.com/stefanuebe/vaadin-fullcalendar/issues/270)). Before, it did nothing.

`updateEntries` calls the hook `onEntryUpdate` after it has refreshed the client. Calling `onEntryUpdate` alone does not refresh the client.

## Fixes for the time zone option

A time zone set as an id works with `getTimezone()` ([#271](https://github.com/stefanuebe/vaadin-fullcalendar/issues/271)). `setOption(Option.TIMEZONE, "Europe/Berlin")` now stores a `Timezone`. So `getTimezone()` and the entry offset helpers no longer throw a `ClassCastException`.

A string that names no zone, like `"local"`, still reaches the client. `getTimezone()` and the server-side date conversions that need the zone then throw an `IllegalStateException` with a message that tells you to set a zone id or a `Timezone`. Before, they threw a `ClassCastException`.

## Fixes for remote entry sources

The following fixes apply to the remote entry sources and to the deprecated `ClientSideEventSource` types. A fix to a server-side event applies to the old and the new event class alike.

- **Dropped and resized entries keep the id from the source** ([#284](https://github.com/stefanuebe/vaadin-fullcalendar/issues/284)). The entry of a `RemoteEntryDroppedEvent` or `RemoteEntryResizedEvent` had a generated id. The same was true for the deprecated `ExternalEntryDroppedEvent` and `ExternalEntryResizedEvent`. `getEntry().getId()` now returns the id the entry has in its source.
- **The `withFailure` callback runs** ([#275](https://github.com/stefanuebe/vaadin-fullcalendar/issues/275)). Before, the add-on replaced it with its own handler, which only informed the server. The callback now runs first, and then the server receives the failure event. The server-side event is `RemoteEntrySourceFailureEvent`, or the deprecated `EventSourceFailureEvent`.
- **The `withAllow` callback controls drops** ([#303](https://github.com/stefanuebe/vaadin-fullcalendar/issues/303)). Before, the add-on sent it under the name of the calendar-wide option `eventAllow`, which the FullCalendar library ignores on a source. So entries of the source could be dropped anywhere. The add-on now sends it as `allow`. Inside the callback, the dragged entry offers `getCustomProperty`, as in the calendar-wide `eventAllow`.

## Fixes for the scheduler

### Removed extended props of a resource

A removed extended prop of a resource now reaches the client ([#279](https://github.com/stefanuebe/vaadin-fullcalendar/issues/279)). Before, the client kept the old value when you removed the prop with `Resource.removeExtendedProps` or from the map of `getExtendedProps()` and then called `Scheduler.updateResource`.

The FullCalendar library cannot delete an extended prop of a shown resource. So the key now stays on the client, with the value `undefined`.

### Moving entries between resources

`ResourceEntry` no longer overrides the calendar-wide editability in resource views ([#269](https://github.com/stefanuebe/vaadin-fullcalendar/issues/269)). Before, every `ResourceEntry` sent `resourceEditable: true`. In resource views, the FullCalendar library makes an entry draggable as soon as it may change its resource. So every entry there could be dragged, even with `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCE_EDITABLE` set to `false`.

The flag is now sent only when it is set. An entry that does not set it follows `ENTRY_RESOURCE_EDITABLE` (named `ENTRY_RESOURCES_EDITABLE` before 7.3), which defaults to `Option.EDITABLE` in the FullCalendar library. The add-on sets `Option.EDITABLE` to `true` by default, so calendars that keep the defaults behave as before.

Calendars that set `Option.EDITABLE` or `ENTRY_RESOURCE_EDITABLE` to `false` now keep their entries in place in resource views. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#moving-entries-between-resources) shows how to let single entries move.

`setResourceEditable` now takes a `Boolean` instead of a `boolean`. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#compiling-against-73) says which code has to be compiled again.

### Updating a resource

`Scheduler.updateResource` repaints the entries of the resource ([#276](https://github.com/stefanuebe/vaadin-fullcalendar/issues/276)). Before, changed entry settings of the resource, such as colors, class names, the constraint, the overlap rule and the allow callback, reached the client, but the entries already shown kept their old look and behavior. They now take the new values, and values removed on the server are removed from them.

### Resource title and color

A resource without a title no longer shows the title "null". A resource without a color no longer sends the color "null".

### Drop listeners

A drop on the scheduler now creates one event object for all drop listeners ([#306](https://github.com/stefanuebe/vaadin-fullcalendar/issues/306)). On a `FullCalendarScheduler`, a listener added with `addEntryDroppedListener` now receives an `EntryDroppedSchedulerEvent`. That class extends `EntryDroppedEvent`, so existing listeners keep working.

Before, when listeners were added with both `addEntryDroppedListener` and `addEntryDroppedSchedulerListener`, each kind received its own event object. The auto-revert decided per event object, so a listener that did not apply the changes could revert a drop that another listener had applied.

The auto-revert now decides once per drop, and the entry stays when any listener applied the changes.
