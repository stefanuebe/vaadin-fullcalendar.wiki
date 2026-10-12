This guide covers upgrading from v7.2.x to v7.3.0.

## Platform

FullCalendar JS 6.1.21 (the scheduler stays on 6.1.9), Vaadin 25.3.0, Java 21, Jackson 3.

## Source and binary compatibility

### Source compatibility

7.3 is a minor release. Existing source compiles against 7.3 unchanged, except a `switch` that uses a renamed option constant as `case` label. The API that 7.3 deprecates keeps working throughout 7.x.

### Binary compatibility

`ResourceEntry.setResourceEditable(...)` takes a `Boolean` now. Its JVM descriptor changed from `(Z)V` to `(Ljava/lang/Boolean;)V` as part of the fix for [#269](https://github.com/stefanuebe/vaadin-fullcalendar/issues/269). Call sites that pass `true` or `false` still compile. An artifact compiled against 7.2 that calls this method needs a recompile.

## Entries

### Custom properties in `Entry.toJson()`

**`Entry.toJson()` nests the custom properties.** They are at `extendedProps.customProperties`, not at a top-level `customProperties` key. The browser sees the same data. Only code that reads `toJson()` itself, for example in its own `executeJs` call, has to look in the new place.

### Custom properties on the client

**`getCustomProperty` on the client returns falsy values.** It returns the default only when the key is absent, no longer for a stored `0`, `false` or `""`. Use `||` in your JavaScript if your code relied on the old behaviour.

## Time zone option

**A time zone that names no zone throws an `IllegalStateException`.** After `setOption(Option.TIMEZONE, "local")`, `getTimezone()` and the server-side date conversions that need the zone throw an `IllegalStateException` instead of a `ClassCastException`.

## Scheduler

### Moving entries between resources

**`ResourceEntry` follows the calendar-level editability in resource views.** Entries no longer send `resourceEditable: true` unless it is set. Calendars that turn off `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCE_EDITABLE` now keep their entries in place in resource views. Call `setResourceEditable(true)` on entries that should still move between resources. Calendars that keep the defaults behave as before.

## Optional move to the 8.0 API

7.3 has the parts of the 8.0 API that work with the used FullCalendar library version, and deprecates the 7.x API they replace. Moving to them on 7.x means fewer changes at once when you upgrade to 8.0. The [release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#the-80-api-on-7x) list each replaced API with its replacement and what to know when switching.
