The calendar shows its entries in a time zone, and its texts and date formats in a locale. This page explains how to set both, which times your server code works with, and how to follow the time zone of the user's browser or the locale of the UI.

## Time zone

The time zone decides at which time of day the calendar shows an entry. Entries store their start and end in UTC, and the calendar converts them to its time zone when it shows them.

By default, the FullCalendar library shows times in the time zone of the browser. The add-on uses UTC instead, so a new calendar shows entries in UTC.

To show the entries in another zone, set it with `options().setTimeZone(…)`:

```java
Entry entry = new Entry();
entry.setTitle("Meeting");
entry.setStart(LocalDateTime.of(2025, 1, 15, 8, 0)); // UTC
entry.setEnd(LocalDateTime.of(2025, 1, 15, 9, 0));
calendar.getEntryProvider().asInMemory().setItems(entry);

calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));
```

The calendar shows the entry from 9:00 to 10:00, because Berlin is one hour ahead of UTC in January.

### Times on the server

The time zone changes only what the calendar shows. On the server, entries keep their times in UTC.

A form that edits an entry should show the times in the zone the user sees in the calendar. A Vaadin `DateTimePicker` shows its value without converting it, so convert the UTC times to the time zone of the calendar first. The `…WithOffset` methods of an entry do this:

```java
Timezone timezone = calendar.options().getTimeZone();

DateTimePicker startField = new DateTimePicker("Start");
startField.setValue(entry.getStartWithOffset(timezone)); // 2025-01-15 09:00 in Berlin

// ... the user changes the start to 11:00

entry.setStartWithOffset(startField.getValue(), timezone); // stored as 10:00 UTC
calendar.getEntryProvider().refreshItem(entry);
```

An entry has further methods for its times:

- `getEndWithOffset` and `setEndWithOffset` do the same for the end.
- `getStartWithTimezone` and `getEndWithTimezone` return a `ZonedDateTime` in the given zone, for code that needs the zone along with the time.
- `setStart` and `setEnd` also take an `Instant`. `setStartWithTimezone` and `setEndWithTimezone` take a `ZonedDateTime`. The entry converts each to UTC.

For other conversions, `Timezone` has methods of its own. Its Javadoc describes them.

Listeners get their times in UTC too, for example for a click on a time slot. The events of time slot clicks and selections have `…WithOffset` getters for the times in the zone of the calendar.

### Following the browser's time zone

To show the entries in the time zone of the user's browser, set the time zone to `Timezone.LOCAL` with `options().setTimeZone(…)`. With another zone, the calendar no longer follows the browser.

Each time the calendar is attached, the browser reports its zone. From then on, with `Timezone.LOCAL` set, `options().getTimeZone()` returns that zone, and the form sample above converts the times with it.

Before the first report, for example in the constructor of a view or in an attach listener, no zone is known yet. `options().getTimeZone()` then returns `Timezone.LOCAL`, which the `…WithOffset` methods treat as UTC. Read the times for a form once the browser has reported its zone.

The calendar fires a `BrowserTimezoneObtainedEvent` each time the browser reports its zone, regardless of the calendar's own time zone. Use it when you want to handle the time zone configuration of the calendar on your own or display the time zone info somewhere else:

```java
calendar.addBrowserTimezoneObtainedListener(event ->
        zoneLabel.setText(event.getTimezone().getZoneId().getId()));
```

## Locale

The locale sets the language of the texts, the date formats, the first day of the week, how weeks are numbered and the text direction of the calendar. With an Arabic or Hebrew locale, for example, the calendar lays out its elements from right to left.

By default, the FullCalendar library uses English. The add-on uses the default locale of the server JVM instead.

To use another locale, pass a `Locale` to `options().setLocale(…)`, for example `Locale.GERMANY`.

The constants of `CalendarLocale` name the locales the library supports. `CalendarLocale.getAvailableLocales()` returns them as `Locale` objects.

A locale the library does not support falls back to its language, for example `de-LU` to `de`. If the library does not support the language either, the calendar uses English.

### Following the UI locale

By default, the locale of the calendar does not follow the Vaadin locale of the UI. `calendar.options().getLocale()` and the component locale `calendar.getLocale()` can differ.

To let the calendar follow the UI locale, set its locale in a view that implements `LocaleChangeObserver`. Vaadin calls `localeChange` when the view is attached and each time the locale of the UI changes:

```java
@Route("calendar")
public class CalendarView extends VerticalLayout implements LocaleChangeObserver {

    private final FullCalendar calendar = new FullCalendar();

    public CalendarView() {
        add(calendar);
    }

    @Override
    public void localeChange(LocaleChangeEvent event) {
        calendar.options().setLocale(event.getLocale());
    }
}
```

### Default locale for all calendars

All calendars can share a default locale that replaces the one taken from the server JVM.

Set it with `CalendarLocale.setDefault(…)`, which takes a constant of `CalendarLocale`, for example `CalendarLocale.GERMAN`. It applies to calendars created afterwards in the whole application, so set it at startup, for example in the `main` method.

### Custom locale

A custom locale brings its own texts and settings. It is useful for a language the library does not support, such as Low German.

`LocaleValue.ofCustom(…)` takes a locale and a map of the library's locale options, such as `todayText`:

```java
calendar.options().setLocale(LocaleValue.ofCustom(Locale.of("nds"), Map.of(
        "todayText", "Hüüt",
        "allDayText", "De ganze Dag")));
```

The [library documentation](https://fullcalendar.io/docs/locale) lists the options.

Options not set in the map, such as `noEventsText` or the first day of the week, take their English values, even when the library supports the language of the locale.

### Customizing locale-related options

The first day of the week, the week numbering and the text direction come from the locale. Each of them can also be set on its own:

- The first day of the week and the week numbering, with the options in [First day of the week](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#first-day-of-the-week) and [Week numbers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#week-numbers).
- The text direction, with `options().setDirection(Direction.RTL)` or `Direction.LTR`.
