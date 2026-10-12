This guide covers upgrading from 7.2 to 7.3. The [release notes of 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) describe every change in detail.

## Platform

7.3 wraps the FullCalendar library 6.1.21, up from 6.1.20 in 7.2. The FullCalendar Scheduler library stays on 6.1.9.

7.3 is built and tested against Vaadin 25.3.0, while 7.2 was built against Vaadin 25.0.0. Update your application to Vaadin 25.3 as well. Java 21 and Jackson 3 stay the same.

## Compiling against 7.3

Your code compiles against 7.3 unchanged, with one exception. The renamed option constants are no longer enum constants of their own, but aliases of the new names. So a `switch` that uses an old name as a `case` label no longer compiles. Use the new name there:

```java
switch (option) {
    case DAY_MAX_ENTRIES -> …   // was MAX_ENTRIES_PER_DAY
}
```

A jar compiled against 7.2, for example a library of your own, has to be compiled again if it calls `ResourceEntry.setResourceEditable`. The method takes a `Boolean` instead of a `boolean` now, so the compiled call fails at runtime. In your source code, a call such as `setResourceEditable(true)` stays as it is.

## Option constants

Besides the `switch` case above, the renamed option constants change two more things. This applies to `Option` and `SchedulerOption` alike.

`name()` now returns the new name, for example `"DAY_MAX_ENTRIES"` for `Option.MAX_ENTRIES_PER_DAY`. Before, it returned the old name. Code that compares `name()` with an old name has to use the new one.

`Option.valueOf` does not know the old names and throws an `IllegalArgumentException` for them. If your code saves option names, for example in a configuration file, and reads them back with `valueOf`, replace the old names in the saved data:

```properties
# was: calendar.option=MAX_ENTRIES_PER_DAY
calendar.option=DAY_MAX_ENTRIES
```

The table in the [release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#the-80-api-on-7x) lists the old and the new names.

## Entries

### Editable flags

`isStartEditable()` and `isDurationEditable()` now return the value set with `setStartEditable` or `setDurationEditable`. Before, both returned `true` whenever the entry was editable.

Check code that reads these methods on entries with `setStartEditable(false)` or `setDurationEditable(false)`. They now return `false` for such entries. This matches how the calendar in the browser already treated them.

### Custom properties in `Entry.toJson()`

`Entry.toJson()` puts the custom properties at `extendedProps.customProperties`, not at a top-level `customProperties` key. The browser receives the same data, so `event.getCustomProperty('x')` works as before.

Only code that reads `toJson()` itself, for example in its own `executeJs` call, has to look in the new place:

```java
JsonNode customProperties = entry.toJson().path("extendedProps").path("customProperties");
```

### Custom properties on the client

`getCustomProperty` on the client now returns a stored `0`, `false` or `""` as it is. Before, it returned the default value for them. It returns the default only when the key is absent.

If your JavaScript relied on the old behavior, use `||`:

```javascript
// was: event.getCustomProperty('label', 'none')
const label = event.getCustomProperty('label') || 'none';
```

## Entry providers

`InMemoryEntryProvider.updateEntries` now refreshes the client. Before, it did nothing, so code had to call `refreshAll()` or `refreshItem(…)` afterwards. You can remove that call.

## Time zone option

A time zone set as a zone id, such as `setOption(Option.TIMEZONE, "Europe/Berlin")`, now makes `getTimezone()` return the zone. Before, it threw a `ClassCastException`.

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

In a drop or resize event, an entry of a remote entry source now has the id it has in its source. Before, it had a generated id. Code that looked up the entry by the generated id has to use the id from the source.

## Scheduler

### Moving entries between resources

`ResourceEntry` now sends `resourceEditable` to the client only when it is set. An entry that does not set it follows `SchedulerOption.ENTRY_RESOURCE_EDITABLE` (named `ENTRY_RESOURCES_EDITABLE` before 7.3), which defaults to `Option.EDITABLE`.

Calendars that keep the defaults behave as before. Calendars that set `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCE_EDITABLE` to `false` no longer let entries move to another resource in resource views. Before, every entry could be dragged to another resource there.

Call `setResourceEditable(true)` on the entries that should still move between resources:

```java
entry.setResourceEditable(true);
```

### Drop listeners

On a `FullCalendarScheduler`, a listener added with `addEntryDroppedListener` now receives an `EntryDroppedSchedulerEvent`. That class extends `EntryDroppedEvent`, so the listener keeps working.

When listeners are added with both `addEntryDroppedListener` and `addEntryDroppedSchedulerListener`, a drop now creates one event object for all of them. The entry is reverted only when no listener applied the changes.

Before, each kind of listener received its own event object. So a listener that did not apply the changes could revert a drop that a listener of the other kind had applied.

## Optional move to the 8.0 API

7.3 has the parts of the 8.0 API that work with the FullCalendar library 6.1, and deprecates the 7.x API they replace. Moving to them on 7.x means fewer changes at once when you upgrade to 8.0. The deprecated API keeps working throughout 7.x.

The [release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#the-80-api-on-7x) list each replaced API with its replacement and what to know when switching.

The release notes also list the [deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#deprecated-api) that 8.0 removes without a counterpart. One example is the scheduler grouping with `Scheduler.setGroupEntriesBy`. It already does nothing on 7.x, so you can remove it.
