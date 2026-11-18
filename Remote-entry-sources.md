A remote entry source loads entries in the browser, straight from a URL, without going through the server. Use one for entries that already come from another service, such as a REST API, a Google Calendar or an iCalendar feed. The entries of remote entry sources appear in the calendar beside the entries of your [entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers), but they are not in it, and the server has no `Entry` objects for them.

The add-on supports Google Calendar and iCalendar itself, so you need no extra dependency.

This page explains how to:

- add a source
- set the options of a source
- refresh and remove sources
- react when a source fails or the user drags or resizes one of its entries

> **Note:** The FullCalendar library calls remote entry sources "event sources". Its documentation, linked on this page, uses this term.

## Adding a JSON feed

A `JsonFeedEntrySource` loads entries from a URL that returns a JSON array of entries. `addRemoteEntrySource` adds the source to the calendar:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events"));
```

The browser requests the URL itself whenever the calendar needs entries for a new date range, so the URL must be reachable from the browser. On another domain, the server behind the URL must allow the request with CORS headers.

The browser adds the range as the query parameters `start` and `end`, and the time zone of the calendar as `timeZone` unless the calendar uses the local time zone of the browser.

The response must list the entries in the format of the library, which [Event parsing](https://fullcalendar.io/docs/event-parsing) describes. [JSON feed](https://fullcalendar.io/docs/events-json-feed) describes the request in detail.

For an existing API with other parameter names, `withStartParam(…)`, `withEndParam(…)` and `withTimeZoneParam(…)` rename them. `withMethod(…)` sets the HTTP method.

`withExtraParams` adds parameters of your own to each request:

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

As for a JSON feed, the URL must be reachable from the browser.

## Options of a source

Every source has options that apply to all its entries, such as the color (`withColor`), CSS classes (`withClassNames`) or the display mode (`withDisplay`):

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/closed-days")
        .withColor("#888")
        .withDisplay("background"));
```

Here the entries of the source show as background highlights, like [background entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries).

A source also takes JavaScript callbacks. `withEventDataTransform` changes each entry before the calendar shows it, here by putting a prefix before the title:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withEventDataTransform(JsCallback.of("""
            function(eventData) {
                eventData.title = '[EXT] ' + eventData.title;
                return eventData;
            }""")));
```

[Callbacks and render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) explains how callbacks work. The Javadoc of `RemoteEntrySource` and its subclasses lists all options.

## Refreshing and removing sources

To refresh or remove a source, or to tell which source a failure or drag event comes from, you need its id. Every kind of source has `withId` to set it. Without one, the source gets a random id.

The calendar loads a source again when the shown dates reach beyond the entries it already has. To load it at another time, for example after the data behind it has changed, pass its id to `refetchRemoteEntrySource(id)`.

`refetchEvents()` loads all entries again, those of all remote entry sources and those of the entry provider.

`removeRemoteEntrySource(id)` removes a source. `addRemoteEntrySource` also returns a `Registration`, whose `remove()` removes the source. `setRemoteEntrySources(…)` replaces all sources of the calendar.

## When a source fails to load

When a source cannot be loaded, the calendar fires a `RemoteEntrySourceFailureEvent`:

```java
calendar.addRemoteEntrySourceFailureListener(event ->
        Notification.show("Could not load " + event.getSourceId() + ": " + event.getMessage()));
```

`getSourceId()` tells which source failed, and `getMessage()` gives the error message.

To react in the browser as well, set a callback with `withFailure(…)` on the source. The `RemoteEntrySourceFailureEvent` fires either way.

## Dragging and resizing entries of a source

Whether the user may drag and resize the entries of a source follows the setting of the calendar for all entries (`options().setEditable(…)`). A source can override it:

- `withEditable(…)` allows or blocks dragging and resizing.
- `withStartEditable(…)` sets only dragging.
- `withDurationEditable(…)` sets only resizing.

When the user drags or resizes an entry of a source, the calendar fires a `RemoteEntryDroppedEvent` or a `RemoteEntryResizedEvent`. Save the change in the system the source comes from:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withEditable(true)); // the user can drag and resize its entries

calendar.addRemoteEntryDroppedListener(event -> {
    Entry moved = event.getEntry();
    companyEventService.move(moved.getId(), moved.getStart(), moved.getEnd());
});
```

A resize listener is added the same way with `addRemoteEntryResizedListener`.

These events take the place of the `EntryDroppedEvent` and `EntryResizedEvent` that [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) describes for the entries of your entry provider. The calendar does not save the change, and these events have no `applyChangesOnEntry()`. The calendar shows the entry with its new times until the source is loaded again. Then it shows what the source returns.

- `getEntry()` gives the new times as an `Entry`, with the id the entry has in the data of the source. The entry is temporary, so do not add it to your entry provider.
- `getSourceId()` returns the id of the source, and `getDelta()` how far the entry moved, or for a resize how far its end moved.
- `RemoteEntryDroppedEvent.getOldStart()` and `getOldEnd()` return the times before the drag. `RemoteEntryResizedEvent.getOldEnd()` returns the end before the resize.
