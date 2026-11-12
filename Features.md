The add-on brings the [FullCalendar library](https://fullcalendar.io) to Vaadin Flow. You configure and fill the calendar in Java, and the add-on shows it in the browser.

[Getting Started](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Getting-Started) sets up a first calendar. [Documentation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Documentation) lists the topic pages with one line each.

## Configuration

The options of the library, such as the first day of the week or the business hours, are set with typed Java methods of `options()`:

```java
calendar.options().setFirstDay(DayOfWeek.MONDAY);
calendar.options().setBusinessHours(BusinessHours.businessWeek().start(9).end(17));
```

[Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration) explains how options work and shows the common ones.

## Views and navigation

The calendar shows its entries in views such as a month grid, a week with time slots, a list or several months. You switch views and move between intervals from your own Vaadin components:

```java
Button week = new Button("Week", e -> calendar.changeView(CalendarViewImpl.TIME_GRID_WEEK));
Button next = new Button("Next", e -> calendar.next());
```

[Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation) explains the views, the navigation and how to define your own views.

## Entries

An entry is a single item on the calendar, such as a meeting. The calendar gets its entries from an entry provider, which keeps them in memory or loads them from your backend. An entry provider for a backend can load only the entries of the shown period:

```java
calendar.setEntryProvider(EntryProvider.fromCallbacks(
        query -> backend.streamEntries(query.getStart(), query.getEnd()),
        entryId -> backend.getEntry(entryId).orElse(null)));
```

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) explains how to create and change entries and their properties. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) explains the kinds of entry providers.

## Event listeners

When the user clicks an entry or a day, selects a time span, or drags or resizes an entry, the calendar fires a Java event on the server:

```java
calendar.addEntryClickedListener(event -> Notification.show(event.getEntry().getTitle()));
```

[Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) lists the events and when they fire.

## Time zones and locale

The calendar shows its entries in a time zone, and its texts and date formats in a locale. Both can be set per calendar:

```java
calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));
calendar.options().setLocale(Locale.GERMANY);
```

The time zone can also follow the user's browser, and the locale can follow the locale of the UI. [Time zones and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale) explains both, and in which time zone your server code gets times.

## Recurrence

An entry can repeat in two ways: on certain days of the week, or by a recurrence rule of the iCalendar standard (RFC 5545):

```java
entry.setRRule(RRule.weekly().byWeekday(DayOfWeek.MONDAY));
```

[Recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Recurrence) explains both ways.

## Themes

By default, the calendar takes its look from your Vaadin application theme. A stock theme of the library or a theme of your own can be set per calendar:

```java
calendar.setTheme(FullCalendarTheme.MONARCH);
```

[Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes) explains the themes and their colors. [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names) lists the class names for your own CSS.

## Scheduler

The Scheduler extension shows entries per resource, such as a room, a person or a machine, for example in a timeline. A scheduler with one resource:

```java
FullCalendarScheduler calendar = new FullCalendarScheduler();
calendar.options().setSchedulerLicenseKey(Scheduler.DEVELOPER_LICENSE_KEY);
calendar.addResources(new Resource("room-a", "Room A", null));
```

[Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler) explains resources, resource views and entries on resources. Commercial use needs a license, which [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license) explains.

## Advanced

For needs that the typed options do not cover, the add-on offers more tools, for example JavaScript callbacks that change how parts of the calendar look:

```java
// adds the CSS class "urgent" to entries with the extended prop "urgent"
calendar.options().setEntryClass(JsCallback.of(
        "function(arg) { return arg.event.extendedProps.urgent ? 'urgent' : ''; }"));
```

[Advanced](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Advanced) lists the advanced topics, such as drag and drop from Vaadin components, remote entry sources and subclassing the calendar.

## Developer Tools

- **MCP Server**: discontinued — see [MCP-Server](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/MCP-Server) for why and what to use instead.
