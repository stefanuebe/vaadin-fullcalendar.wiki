The calendar shows its entries in a time zone, and its texts and date formats in a locale. This page explains how to set both, which times your server code works with, and how to follow the time zone of the user's browser or the locale of the UI.

## Time zone

The time zone decides at which time of day the calendar shows an entry. Entries store their start and end in UTC, and the calendar converts them to its time zone when it shows them. A new calendar shows entries in UTC.

To show the entries in another zone, set it with `options().setTimeZone(…)`:

```java
Entry entry = new Entry("Meeting");
entry.setStart(LocalDateTime.of(2025, 1, 15, 8, 0)); // UTC
entry.setEnd(LocalDateTime.of(2025, 1, 15, 9, 0));
calendar.getEntryProvider().asInMemory().setItems(entry);

calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));
```

The calendar shows the entry from 9:00 to 10:00, the time in Berlin in January.

### Times on the server

The time zone changes only what the calendar shows. On the server, the start and end of an entry stay in UTC, and so do the times that listeners get, for example for a click on a time slot.

A form that edits an entry should show the times in the zone the user sees in the calendar. A Vaadin `DateTimePicker` shows its value without converting it, so convert the UTC times to the time zone of the calendar. The `…WithOffset` methods of an entry do this:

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
- `getStartWithTimezone` and `getEndWithTimezone` return a `ZonedDateTime` in the given zone.
- `setStart` and `setEnd` also take an `Instant`. `setStartWithTimezone` and `setEndWithTimezone` take a `ZonedDateTime`. The entry converts each to UTC.

`Timezone` has further methods to convert times with the offset of its zone. Their Javadoc describes them.

### Following the browser's time zone

To show the entries in the time zone of the user's browser, set `options().setTimeZone(Timezone.LOCAL)`.

- Each time the calendar is attached, the browser reports its zone. From then on, `options().getTimeZone()` returns that zone.
- Before the first report, for example in the constructor of a view, no zone is known yet. `options().getTimeZone()` then returns `Timezone.LOCAL`, and the `…WithOffset` methods use UTC.

Setting another zone stops following the browser.

[Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#browser-time-zone) explains how to react when the browser reports its zone.

## Locale

The locale sets the language of the texts and the date formats of the calendar. The first day of the week, the week numbers and the text direction follow it too. Arabic and Hebrew, for example, are written right to left, and the calendar then lays out its elements from right to left.

A new calendar uses the default locale of the server JVM. To use another locale, set it with `options().setLocale(…)`, for example `Locale.GERMANY`.

A locale the library does not support falls back to the language of the locale, then to English. `CalendarLocale` lists the locales of the library.

The first day of the week and the week numbers can also be set on their own. [First day of the week](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#first-day-of-the-week) and [Week numbers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#week-numbers) explain how.

To set the text direction independently of the locale, use `options().setDirection(Direction.RTL)` or `Direction.LTR`.

### Following the UI locale

The locale of the calendar does not follow the Vaadin locale of the UI. `calendar.options().getLocale()` and the component locale `calendar.getLocale()` can differ.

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

All calendars can share a default locale that replaces the one taken from the server JVM. Set it with `CalendarLocale.setDefault(…)`, for example `CalendarLocale.GERMAN`. It applies to calendars created afterwards in the whole application, so set it at startup, for example in the `main` method.

### Custom locale

A custom locale brings its own texts, first day of the week and week numbering. It is useful for a language the library does not support, such as Low German.

`LocaleValue.ofCustom(…)` takes a locale and a map of the library's locale options, such as `todayText`:

```java
calendar.options().setLocale(LocaleValue.ofCustom(Locale.of("nds"), Map.of(
        "todayText", "Hüüt",
        "allDayText", "De ganze Dag")));
```

The [library documentation](https://fullcalendar.io/docs/locale) lists the options.

Texts not set in the map are shown in English. The library does not merge a custom locale with its own locale for the same language.
