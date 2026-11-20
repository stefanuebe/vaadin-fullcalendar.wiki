A remote entry source loads entries in the browser, straight from a URL, without going through the server. Use one for entries that already come from another service, such as a REST API, a Google Calendar or an iCalendar feed.

The entries of remote entry sources appear in the calendar beside the entries of your [entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers), but they are not in it, and the server has no `Entry` objects for them.

The add-on supports Google Calendar and iCalendar itself, so you need no extra dependency.

This page explains how to:

- add a source
- set the options of a source
- refresh and remove sources
- react when a source fails
- react when the user clicks, hovers over, drags or resizes an entry of a source

> **Note:** The FullCalendar library calls remote entry sources "event sources". Its documentation, linked on this page, uses this term.

## Adding a JSON feed

A `JsonFeedEntrySource` loads entries from a URL that returns a JSON array of entries. `addRemoteEntrySource` adds the source to the calendar:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events"));
```

The browser requests the URL itself whenever the calendar needs entries for a new date range, so the URL must be reachable from the browser. When the URL is on another domain than the application, its server must allow the request with CORS headers.

The browser adds the range as the query parameters `start` and `end`, and the time zone of the calendar as `timeZone` unless the calendar uses the local time zone of the browser. [JSON feed](https://fullcalendar.io/docs/events-json-feed) describes the request in detail.

The response must list the entries in the format of the library, which [Event parsing](https://fullcalendar.io/docs/event-parsing) describes.

For an existing API with other parameter names, `withStartParam(…)`, `withEndParam(…)` and `withTimeZoneParam(…)` rename these parameters.

`withMethod(…)` sets the HTTP method, such as POST for an API that expects it.

`withExtraParams(…)` adds parameters of your own to each request:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withExtraParams(Map.of("department", "engineering")));
```

## Adding a Google Calendar

A `GoogleCalendarEntrySource` loads the entries of a public Google Calendar. It needs a Google Calendar API key. A key set on the calendar (`options().setGoogleCalendarApiKey(…)`) applies to every Google Calendar source without a key of its own:

```java
calendar.options().setGoogleCalendarApiKey("YOUR_API_KEY");

calendar.addRemoteEntrySource(new GoogleCalendarEntrySource("en.german#holiday@group.v.calendar.google.com"));
```

`withApiKey(…)` sets a key for a single source instead. [Google Calendar](https://fullcalendar.io/docs/google-calendar) describes how to get a key.

Private calendars do not work, because they need a login with OAuth.

## Adding an iCalendar feed

An `ICalendarEntrySource` loads entries from an iCalendar (`.ics`) URL:

```java
calendar.addRemoteEntrySource(new ICalendarEntrySource("https://example.com/calendar.ics"));
```

As for a JSON feed, the URL must be reachable from the browser, and a server on another domain must allow the request with CORS headers.

## Options of a source

Every source has options that apply to all its entries. The Javadoc of `RemoteEntrySource` and its subclasses lists them all.

### Appearance

The color (`withColor(…)`), CSS classes (`withClassNames(…)`) and the display mode (`withDisplay(…)`) set how the entries of a source look:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/closed-days")
        .withColor("#888")
        .withDisplay("background"));
```

Here the entries of the source show as background highlights, like [background entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries).

### Changing entries before they are shown

`withEventDataTransform(…)` takes a JavaScript callback that changes each entry of a source before the calendar shows it. Use it when the data of a source needs small changes for the calendar, such as a prefix or a renamed field. Here it puts a prefix before the title:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withEventDataTransform(JsCallback.of("""
            function(eventData) {
                eventData.title = '[EXT] ' + eventData.title;
                return eventData;
            }""")));
```

[JavaScript callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#javascript-callbacks) explains how callbacks work.

## Refreshing and removing sources

Each source has an id. You need it to:

- refresh a single source
- remove a source without its `Registration`
- tell which source a failure or an event of an entry comes from

Every kind of source has `withId(…)` to set the id. Without `withId(…)`, the source gets a random id.

### Refreshing a source

When the data behind a source changes, the calendar keeps showing the entries it has already loaded. `refreshRemoteEntrySource(id)` loads the source again:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/holidays")
        .withId("holidays"));

// later, after the holidays have changed
calendar.refreshRemoteEntrySource("holidays");
```

`refreshAllEntries()` loads all entries again, those of all remote entry sources and those of the entry provider. Use it when more than one source has changed. When only one source has changed, `refreshRemoteEntrySource(id)` leaves the others alone.

### Removing a source

`addRemoteEntrySource` returns a `Registration`. Its `remove()` removes the source:

```java
Registration holidays = calendar.addRemoteEntrySource(
        new JsonFeedEntrySource("https://example.com/api/holidays"));

// later, for example when the user hides the holidays
holidays.remove();
```

`removeRemoteEntrySource(id)` removes a source by its id. Use it where the code that removes the source does not have the `Registration`.

`setRemoteEntrySources(…)` replaces all sources of the calendar in one call, for example when the user switches to another set of feeds.

## When a source fails to load

When a source cannot be loaded, the calendar fires a `RemoteEntrySourceFailureEvent`:

```java
calendar.addRemoteEntrySourceFailureListener(event ->
        Notification.show("Could not load " + event.getSourceId() + ": " + event.getMessage()));
```

`getSourceId()` tells which source failed, and `getMessage()` gives the error message.

To react in the browser as well, set a callback with `withFailure(…)` on the source. The `RemoteEntrySourceFailureEvent` fires either way.

## Events of the entries of a source

The server does not know the entries of a source, so their events have types of their own. A click on an entry of a source fires a `RemoteEntryClickedEvent` instead of the `EntryClickedEvent`:

```java
calendar.addRemoteEntryClickedListener(event -> {
    String id = event.getEntry().getId(); // the id the entry has in the data of the source
    // ... show the record with this id from the system the source comes from
});
```

On every event of an entry of a source, `getEntry()` returns an `Entry` with the id, the start, the end and whether the entry is all-day. Without an end in the data of the source, the end is one hour after the start, or one day for an all-day entry. `getSourceId()` returns the id of the source.

The entry of `getEntry()` is temporary. Do not add it to your entry provider.

The following entry events each have a counterpart for the entries of a source. The listener method of a counterpart is named after the event, for example `addRemoteEntryMouseEnterListener`:

| Entries of the entry provider | Entries of a source |
|---|---|
| `EntryClickedEvent` | `RemoteEntryClickedEvent` |
| `EntryMouseEnterEvent`, `EntryMouseLeaveEvent` | `RemoteEntryMouseEnterEvent`, `RemoteEntryMouseLeaveEvent` |
| `EntryDragStartEvent`, `EntryDragStopEvent` | `RemoteEntryDragStartEvent`, `RemoteEntryDragStopEvent` |
| `EntryResizeStartEvent`, `EntryResizeStopEvent` | `RemoteEntryResizeStartEvent`, `RemoteEntryResizeStopEvent` |
| `EntryDroppedEvent`, `EntryResizedEvent` | `RemoteEntryDroppedEvent`, `RemoteEntryResizedEvent`, see the next section |
| `EntryLeaveEvent` | `RemoteEntryLeaveEvent` |

## Dragging and resizing entries of a source

The calendar does not save changes to the entries of a source. When the user drags an entry of a source to another timeslot, the calendar fires a `RemoteEntryDroppedEvent`. Save the change in the system the source comes from:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withEditable(true)); // the user can drag and resize its entries

calendar.addRemoteEntryDroppedListener(event -> {
    Entry moved = event.getEntry();
    companyEventService.move(moved.getId(), moved.getStart(), moved.getEnd());
});
```

When the user resizes an entry of a source, the calendar fires a `RemoteEntryResizedEvent`:

```java
calendar.addRemoteEntryResizedListener(event -> {
    Entry resized = event.getEntry();
    companyEventService.changeEnd(resized.getId(), resized.getEnd());
});
```

Whether the user may drag and resize the entries of a source follows the setting of the calendar for all entries (`options().setEditable(…)`). A source can override it:

- `withEditable(…)` allows or blocks dragging and resizing.
- `withStartEditable(…)` allows or blocks only dragging.
- `withDurationEditable(…)` allows or blocks only resizing.

Unlike the `EntryDroppedEvent` and `EntryResizedEvent` that [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) describes, these events have no `applyChangesOnEntry()`. Use these methods instead:

- `getEntry()` returns the entry with its new times.
- `getDelta()` returns how far the entry moved, or for a resize how far its end moved.
- `RemoteEntryDroppedEvent.getOldStart()` and `getOldEnd()` return the times before the drag. `RemoteEntryResizedEvent.getOldEnd()` returns the end before the resize.

The calendar shows the entry with its new times until the source is loaded again. Then it shows what the source returns.
