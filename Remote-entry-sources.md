A remote entry source loads entries in the browser, straight from a URL, without going through the server. Use one for entries that already come from another service, such as a REST API, a Google Calendar or an iCalendar feed. The entries of remote entry sources appear in the calendar beside the entries of your [entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers), but they are not in it, and the server has no `Entry` objects for them.

This page explains how to:

- add a source
- set the options of a source
- refresh and remove sources
- react when a source fails or the user drags or resizes one of its entries

> **Note:** The FullCalendar library calls entries "events" and remote entry sources "event sources". Its documentation, linked on this page, uses these terms.

## Adding a JSON feed

A `JsonFeedEntrySource` loads entries from a URL that returns a JSON array of entries. `addRemoteEntrySource` adds the source to the calendar:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events"));
```

`withId` gives a source of any kind an id. Without one, the source gets a random id. Set an id when you want to refresh or remove the source later, or to recognize it in the failure, drop and resize events.

The browser requests the URL whenever the calendar needs entries for a new date range. It adds the range as the query parameters `start` and `end`, and the time zone of the calendar as `timeZone` unless the calendar uses the local time zone of the browser. So the URL must be reachable from the browser. On another domain, the server behind the URL must allow the request with CORS headers.

The response must list the entries in the format of the library, which [Event parsing](https://fullcalendar.io/docs/event-parsing) describes. [JSON feed](https://fullcalendar.io/docs/events-json-feed) describes the request in detail. For an existing API with other parameter names, `withStartParam(…)`, `withEndParam(…)` and `withTimeZoneParam(…)` rename them, and `withMethod(…)` sets the HTTP method.

`withExtraParams` adds parameters of your own to each request:

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withExtraParams(Map.of("department", "engineering")));
```

## Adding a Google Calendar

A `GoogleCalendarEntrySource` loads the entries of a public Google Calendar. It needs a Google Calendar API key. The calendar can set one key for all its Google Calendar sources (`options().setGoogleCalendarApiKey(…)`):

```java
calendar.options().setGoogleCalendarApiKey("YOUR_API_KEY");

calendar.addRemoteEntrySource(new GoogleCalendarEntrySource("en.german#holiday@group.v.calendar.google.com")
        .withId("holidays"));
```

`withApiKey(…)` sets a key for a single source instead. Private calendars do not work, because they need a login with OAuth. [Google Calendar](https://fullcalendar.io/docs/google-calendar) describes how to get a key.

## Adding an iCalendar feed

An `ICalendarEntrySource` loads entries from an iCalendar (`.ics`) URL:

```java
calendar.addRemoteEntrySource(new ICalendarEntrySource("https://example.com/calendar.ics")
        .withId("team-calendar"));
```

As for a JSON feed, the URL must be reachable from the browser.

## Options of a source

Every source has options that apply to all its entries, such as the color (`withColor`), CSS classes (`withClassNames`) or the display mode (`withDisplay`):

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/closed-days")
        .withId("closed-days")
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

To load a source again outside a change of date range, for example after the data behind it has changed, pass its id to `refetchRemoteEntrySource(id)`.

`refetchEvents()` loads all entries again, those of all remote entry sources and those of the entry provider.

`removeRemoteEntrySource(id)` removes a source. `addRemoteEntrySource` also returns a `Registration`, whose `remove()` removes the source. `setRemoteEntrySources(…)` replaces all sources of the calendar.

## When a source fails to load

When a source cannot be loaded, the calendar fires a `RemoteEntrySourceFailureEvent`. `getSourceId()` returns the id of the source, `getMessage()` the error message:

```java
calendar.addRemoteEntrySourceFailureListener(event ->
        Notification.show("Could not load " + event.getSourceId() + ": " + event.getMessage()));
```

To react in the browser as well, set a callback with `withFailure(…)` on the source. The `RemoteEntrySourceFailureEvent` fires either way.

## Dragging and resizing entries of a source

Whether the user may drag and resize the entries of a source follows the setting of the calendar for all entries (`options().setEditable(…)`). A source can override it:

- `withEditable(…)` sets both.
- `withStartEditable(…)` sets only dragging.
- `withDurationEditable(…)` sets only resizing.

```java
calendar.addRemoteEntrySource(new JsonFeedEntrySource("https://example.com/api/events")
        .withId("company-events")
        .withEditable(true));
```

When the user drags an entry of a source, the calendar fires a `RemoteEntryDroppedEvent`. When the user resizes one, it fires a `RemoteEntryResizedEvent`. It fires them instead of the `EntryDroppedEvent` and `EntryResizedEvent` that [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) describes for the entries of your entry provider. The calendar does not save the change. It shows the entry with its new times until the source is loaded again. Save the change in the system the source comes from:

```java
calendar.addRemoteEntryDroppedListener(event -> {
    Entry moved = event.getEntry();
    // ... update the record with the id moved.getId() in the source
});
```

- `getEntry()` returns a temporary entry with the id from the source and the new times. Do not add it to your entry provider.
- `getSourceId()` returns the id of the source, and `getDelta()` how far the entry moved, or for a resize how far its end moved.
- `RemoteEntryDroppedEvent.getOldStart()` and `getOldEnd()` return the times before the drag. `RemoteEntryResizedEvent.getOldEnd()` returns the end before the resize.
- These events have no `applyChangesOnEntry()`.

A resize listener is added the same way with `addRemoteEntryResizedListener`.
