> This page was written with the help of AI. If you find an error or something that does not add up, please [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new).

This guide covers upgrading from 7.2 to 7.3. The [release notes of 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) describe the changes in detail.

Your code compiles against 7.3 unchanged, and jars compiled against 7.2 keep working. Some fixes change behavior, though.

The sections from Platform to [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#scheduler) cover what to check when you upgrade. The last section, [Replacing deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api), shows how to replace the deprecated API, which you can do later.

## Platform

7.3 wraps the FullCalendar library 6.1.21, up from 6.1.20 in 7.2. The FullCalendar Scheduler library stays on 6.1.9.

The add-on is now built and tested against Vaadin 25.3.0, up from Vaadin 25.0.0 in 7.2. Update your application to Vaadin 25.3. Java 21 and Jackson 3 stay the same.

## Entries

### Editable flags

`isStartEditable()` and `isDurationEditable()` now return the value set on the entry. When no value is set, they return `isEditable()`. Before, both returned `true` whenever the entry was editable.

Check code that reads these methods for entries on which `setStartEditable(false)` or `setDurationEditable(false)` was called. For such entries, the methods now return `false`. This matches how the calendar in the browser already treated them.

### Custom properties in `Entry.toJson()`

`Entry.toJson()` now puts the custom properties at `extendedProps.customProperties`, not at a top-level `customProperties` key. The browser receives the same data, so `event.getCustomProperty('x')` works as before.

Only code that reads `toJson()` itself, for example in its own `executeJs` call, has to look in the new place:

```java
// was: entry.toJson().path("customProperties")
JsonNode customProperties = entry.toJson().path("extendedProps").path("customProperties");
```

### Custom properties on the client

`getCustomProperty` on the client now returns a stored `0`, `false` or `""` as it is. Before, it returned the default value for them. Now it returns the default value only when the key is absent.

If your JavaScript relied on the old behavior, use `||`:

```javascript
// was: event.getCustomProperty('label', 'none')
const label = event.getCustomProperty('label') || 'none';
```

### The `entryDidMount` callback and drag previews

Besides the entry itself, the FullCalendar library calls the `Option.ENTRY_DID_MOUNT` callback for the drag preview, the copy of the entry that follows the mouse while the user drags. Before, your callback did not run for the drag preview when the automatic entry id was on, which is the default. It now runs, and the drag preview gets the listeners from `addEntryNativeEventListener` as well.

If your callback has side effects that must happen once per entry, such as counting entries or calling the server, skip the drag preview with `info.isMirror`:

```java
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of("""
        info => {
            if (info.isMirror) {
                return;   // new: skip the drag preview
            }
            window.countEntry(info.event.id);
        }"""));
```

A callback that only styles or labels the element needs no change.

## Drag and resize without a listener

When the user drops or resizes an entry and no listener applies the change, the calendar reverts it. This now also works when no listener for the gesture is registered. Before, the browser kept the change in that case, and the server did not learn of it. The revert checks each gesture on its own, so a calendar with only a drop listener now reverts every resize.

If your calendar lets the user drag or resize entries without a listener for that gesture, add one that applies the change. Calendars with a drop listener and a resize listener need no change.

```java
// was: no listener
calendar.addEntryDroppedListener(event -> event.applyChangesOnEntry());
calendar.addEntryResizedListener(event -> event.applyChangesOnEntry());
```

To let the browser keep the change instead, switch the automatic revert off with `calendar.setAutoRevertUnappliedEntryChanges(false)`. This also stops the revert for gestures whose listener does not apply the change.

## Entry providers

`InMemoryEntryProvider.updateEntries` now refreshes the client. Before, it did nothing, so code had to call `refreshAll()` or `refreshItem(…)` afterwards.

If you call `refreshAll()` or `refreshItem(…)` after `updateEntries`, you can remove that call. It does no harm if you keep it.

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

The `withFailure` and `withAllow` callbacks of a source did not take effect before. If you set them on a source, check what they do, because they run now. Sources without these callbacks need no change.

- The `withFailure` callback runs when the source fails to load, before the server receives the failure event.
- The `withAllow` callback decides where an entry of the source may be dropped. Before, entries of the source could be dropped anywhere.

### Entry ids in drop and resize events

In a drop or resize event, `getEntry().getId()` of an entry from a remote entry source now returns the id the entry has in its source, for example the `id` of the entry in a JSON feed. Before, it returned a newly generated id, which matched nothing in the source. If your code looked up entries by the generated id, use the id from the source instead. Other code needs no change.

## Scheduler

### Moving entries between resources

`ResourceEntry` now sends `resourceEditable` to the client only when it is set. An entry that does not set it follows `SchedulerOption.ENTRY_RESOURCES_EDITABLE`, which defaults to the value of `Option.EDITABLE`.

Calendars that keep the defaults behave as before. Calendars that set `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCES_EDITABLE` to `false` no longer let entries move to another resource in resource views. Before, every entry could be dragged to another resource there.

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

API that earlier versions deprecated is not listed here. The Javadoc of each names its replacement.

| Deprecated API | Replacement |
|---|---|
| `Entry.setCustomProperty`, `getCustomProperty`, `removeCustomProperty`, `setCustomProperties`, `getCustomProperties`, `getCustomPropertiesOrEmpty`, `getOrCreateCustomProperties`, `Entry.Fields.CUSTOM_PROPERTIES` | `Entry.setExtendedProp`, `getExtendedProp`, `removeExtendedProp`, `hasExtendedProp`, `setExtendedProps`, `getExtendedProps`, `Entry.Fields.EXTENDED_PROPS` |
| `Entry.getDescription`, `setDescription`, `Entry.EntryCustomProperties` | `getExtendedProp("description")`, `setExtendedProp("description", …)` |
| `Resource.addExtendedProps`, `removeExtendedProps(key)`, `removeExtendedProps(key, value)` | `Resource.setExtendedProp`, `removeExtendedProp`, `setExtendedProps`, `hasExtendedProp` |
| `ClientSideEventSource`, `JsonFeedEventSource`, `GoogleCalendarEventSource`, `ICalendarEventSource` | `RemoteEntrySource`, `JsonFeedEntrySource`, `GoogleCalendarEntrySource`, `ICalendarEntrySource` |
| `addClientSideEventSource`, `removeClientSideEventSource`, `setClientSideEventSources`, `getClientSideEventSources`, `getClientSideEventSourceById`, `refetchClientSideEventSource` | `addRemoteEntrySource`, `removeRemoteEntrySource`, `setRemoteEntrySources`, `getRemoteEntrySources`, `getRemoteEntrySourceById`, `refetchRemoteEntrySource` |
| `EventSourceFailureEvent`, `ExternalEntryEvent`, `ExternalEntryDroppedEvent`, `ExternalEntryResizedEvent`, `addEventSourceFailureListener`, `addExternalEntryDroppedListener`, `addExternalEntryResizedListener` | `RemoteEntrySourceFailureEvent`, `RemoteEntryEvent`, `RemoteEntryDroppedEvent`, `RemoteEntryResizedEvent`, `addRemoteEntrySourceFailureListener`, `addRemoteEntryDroppedListener`, `addRemoteEntryResizedListener` |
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

On the server, `getCustomProperty("department")` becomes `getExtendedProp("department")`. For `removeCustomProperty(key, value)`, compare the value yourself and call `removeExtendedProp(key)`, as shown for resources below.

A custom property sends an object such as a POJO as its `toString()`. An extended prop serializes it with Jackson, so your JavaScript receives a JSON object instead of a string. If the JavaScript expects the string, set `value.toString()` as the extended prop.

While an entry still has custom properties, they are stored as the extended prop `customProperties`. `setExtendedProps(map)` replaces them, and so does an extended prop set under the key `customProperties`.

`setDescription` stores the description as a custom property, so `getExtendedProp("description")` does not find it. Set it as the extended prop `description` instead and read it on the client as `event.extendedProps.description`:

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

The new event classes have the same methods as the old ones, such as `getEntry()` and `getSourceId()`.

You can move one source at a time, because sources of the old and the new types work side by side. The calendar keeps both kinds in one list of sources. The old and the new listener methods receive the events of all sources. `getClientSideEventSources()` returns only the sources of the old types, while `getRemoteEntrySources()` returns all of them.

### Scheduler grouping

`Scheduler.setGroupEntriesBy` and its enum `GroupEntriesBy` have no effect. The same goes for `SchedulerOption.GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE`. Remove them from your code.

To show the dates above the resources in a vertical resource view, use `SchedulerOption.DATES_ABOVE_RESOURCES`:

```java
// was: calendar.setOption(SchedulerOption.GROUP_BY_DATE_AND_RESOURCE, true);
calendar.setOption(SchedulerOption.DATES_ABOVE_RESOURCES, true);
```

### Years and months of a `Delta`

Build a `Delta` without years and months. To shift a date by years or months, use `java.time`:

```java
// was: Delta delta = Delta.builder().months(1).days(2).build();
Delta delta = Delta.builder().days(2).build();
LocalDate shifted = delta.applyOn(date.plusMonths(1));
```

A `Period` works as well, for example `date.plus(Period.ofMonths(1))`.
