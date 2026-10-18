Most of the calendar is configured through options. An option is a named setting of the FullCalendar library, such as the first day of the week or the height of a time slot. This page shows how the option API works, with a few typical options as examples.

`options()` returns the options object of a calendar. It has a setter and a getter for each option of the library, the render hooks included. A render hook is an option that changes how a part of the calendar is rendered, such as `setDayCellClass`.

The Javadoc of each getter gives the meaning, the default and a link to the docs of the library, so this page does not list them.

The options object of `FullCalendarScheduler` also has the options of the scheduler extension.

## Setting an option

A setter sets an option. The add-on converts the value for the library:

```java
FullCalendar calendar = new FullCalendar();
FullCalendarOptions options = calendar.options();

options.setFirstDay(DayOfWeek.MONDAY);
options.setWeekNumbers(true);
options.setSlotDuration(Duration.ofMinutes(15));
```

The change reaches the browser with the next response.

The options object is live, not a copy. You can keep the reference and use it in a later request.

In a background thread, change the options inside `UI.access(…)`:

```java
ui.access(() -> options.setWeekends(false));
```

A getter returns the value that was set. While the option is not set, it returns `null`, and the library default applies:

```java
DayOfWeek firstDay = options.getFirstDay(); // MONDAY
Boolean weekends = options.getWeekends();   // null, the library shows the weekends
```

The add-on gives a few options its own initial value, so their getters do not return `null` on a new calendar:

- `getHeaderToolbar()` is `ToolbarValue.NONE`, so the header toolbar is hidden.
- `getTimeZone()` is `Timezone.LOCAL`. See [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone).
- `getLocale()` is `CalendarLocale.getDefaultLocale()`, which is derived from the default locale of the server.

## Options with several forms

Some options take values of different kinds. The overlap of entries, for example, is either allowed or forbidden, or a callback decides it per entry.

The setter of such an option takes a value type that covers all forms. For `setEntryOverlap`, it is `OverlapValue`, which `Overlap` and `JsCallback` implement. The getter returns the same type.

Most of these options also have a short setter per form, which takes the plain value. Both lines of each pair set the same value:

```java
options.setEntryOverlap(Overlap.FORBIDDEN);
options.setEntryOverlap(false);

options.setDayHeaderFormat(DateFormat.of(Map.of("weekday", "long")));
options.setDayHeaderFormat(Map.of("weekday", "long"));
```

Use the short setter when your application already holds the plain value, such as a `boolean` from a settings form. It wraps the value into the value type for you. Use the value type when the code should name the meaning: `Overlap.FORBIDDEN` says more than `false`.

The callback form takes a `JsCallback`. It holds a JavaScript function that runs in the browser:

```java
// an entry may only overlap background entries
options.setEntryOverlap(JsCallback.of(
        "function(stillEntry, movingEntry) { return stillEntry.display === 'background'; }"));
```

The Javadoc of the getter says which forms an option takes and what a callback gets.

## When a change takes effect

When the browser already shows the calendar, a change takes effect at once. These are the exceptions:

- `setNow` with a date has no effect. The library reads a date only when the browser creates the calendar, so set it before the calendar is shown.
- `setInitialDate` and `setInitialView` have no effect. Use `calendar.gotoDate(…)` and `calendar.changeView(…)` instead.
- The render hooks that run when an element is mounted, such as `setDayCellDidMount`, only apply to newly rendered elements, for example after navigating to another view or period.
- A few options take effect later, for example `setScrollTime` from the next change of the date range.

The Javadoc of the getter says when an option takes effect later.

## Removing an option

A setter with `null` removes the option. The library default applies again:

```java
options.setWeekends(false); // hides the weekends
options.setWeekends(null);  // shows them again
```

This also applies to an option with an initial value of the add-on. `null` brings back the library default, not the initial value of the add-on.

Where `null` fits more than one setter, the compiler reports an ambiguous call. Cast `null` to the value type:

```java
options.setDayHeaderFormat((DateFormatValue) null);
```

A setter that takes a primitive, such as `setEntryOverlap(boolean)`, cannot remove the option. Use the setter of the value type instead, here `options.setEntryOverlap(null)`.

`setTimeZone(null)` and `setLocale((Locale) null)` throw a `NullPointerException`. A calendar always has a time zone and a locale. To go back to the default time zone, set `Timezone.LOCAL`. To go back to the default locale, set `CalendarLocale.getDefaultLocale()`.

## View-specific options

`options().view(…)` returns the options of one view type. A value set there overrides the calendar-wide value while that view is shown. Other views are not affected:

```java
// at most 3 rows per day, the "+N more" link included, only in the month view
options.view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntryRows(3);

// the text of an empty list, only in the list week view
options.view(CalendarViewImpl.LIST_WEEK).setNoEntriesText("No entries this week");
```

Pass any `CalendarView`, such as a constant of `CalendarViewImpl` or a custom view. The view options are live like the options of the calendar.

The view options have only the options that can apply per view. `setFirstDay`, for example, exists only on the options of the calendar.

A getter of the view options returns only the value set for that view. It is `null` when only a calendar-wide value exists:

```java
options.setDayMaxEntryRows(5);
EntryLimitValue rows = options.view(CalendarViewImpl.DAY_GRID_WEEK).getDayMaxEntryRows(); // null, the view uses 5
```

`null` removes the value of the view, so the view falls back to the calendar-wide value. `clear()` removes all values of the view at once:

```java
options.view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntryRows(null);
options.view(CalendarViewImpl.LIST_WEEK).clear();
```

The view options of `FullCalendarScheduler` also have the options of the scheduler that can apply per view.

## Time zone

The time zone is the zone the calendar shows the entries in. Entries store their times as UTC, so the zone does not change them. The offset methods, such as `Entry.setStartWithOffset` and `getStartWithOffset`, convert with the zone.

The default is `Timezone.LOCAL`, the zone of the browser. The calendar follows the browser:

- When the browser reports its zone, the offset methods convert with that zone, and `getTimeZone()` returns it.
- Before the first report, the offset methods convert with UTC, and `getTimeZone()` returns `Timezone.LOCAL`.

Set another zone with `setTimeZone`. The calendar then shows the entries in that zone and no longer follows the browser:

```java
options.setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));
```

`setTimeZone(Timezone.LOCAL)` makes the calendar follow the browser again. If the browser has reported its zone already, that zone applies at once.

## Raw options

`setRawOption` sets an option by its name in the library, bypassing the types of the add-on. It is an expert feature for an option the add-on has no setter for, for example an option that only exists inside a custom view:

```java
options.setRawOption("myCustomViewOption", 3);
Optional<JsonNode> value = options.getRawOption("myCustomViewOption");
```

The add-on converts the value to JSON and passes it on as it is. A `JsCallback` becomes a JavaScript function. The add-on does not check the value, so make sure the library understands it.

A raw option wins over the value set with the setter of the same option. `null` removes the raw option, and the value of the setter applies again:

```java
options.setEntryOverlap(false);
options.setRawOption("eventOverlap", true); // the library gets true
options.setRawOption("eventOverlap", null); // the library gets false again
```

The name is the one in the library docs, so `eventOverlap` for `setEntryOverlap`.

The view options have `setRawOption` too. A raw option set there applies while that view is shown:

```java
options.view(myCustomView).setRawOption("myCustomViewOption", 5);
```

Do not use a raw option in these cases:

- For an option behind a listener of the add-on, such as `eventClick` behind `addEntryClickedListener`, a raw callback replaces the handler of the add-on. The server then no longer fires the matching event, here the `EntryClickedEvent`.
- The time zone cannot be a raw option, because the server converts the times of the entries with it. `setRawOption("timeZone", …)` throws an `IllegalArgumentException`. Use `setTimeZone`.
- A raw option `views` replaces the whole `views` object of the library. It also replaces all values set with `options().view(…)` and the custom views. Set the values of a view with `options().view(…)`, not with this raw option.

## Initial options

The constructor `FullCalendar(ObjectNode)` takes options as JSON, with the option names of the library as keys:

```java
import tools.jackson.databind.node.ObjectNode;
import org.vaadin.stefan.fullcalendar.JsonFactory;

// ...

ObjectNode initialOptions = JsonFactory.createObject();
initialOptions.put("weekNumbers", true);
initialOptions.put("navLinks", true);
initialOptions.put("selectable", true);

FullCalendar calendar = new FullCalendar(initialOptions);
```

These options are raw options. `getRawOption` returns them, but the getters of `options()` do not. Like any raw option, an initial option wins over the setter of the same option. Use `setRawOption` to replace or remove it:

```java
calendar.options().setRawOption("weekNumbers", null); // the setter applies again
```

`plugins` and `locales` are always set by the add-on. Values for them have no effect, so leave them out.

These keys do not become raw options:

- `views` registers its views as custom views.
- `timeZone` sets the time zone of the calendar, as `setTimeZone` does. `"local"` becomes `Timezone.LOCAL`.

## Calendar size

The calendar fills the height of its parent by default, as after `setHeightFull()`. `setHeight`, `setWidth`, `setSizeFull` and the other size methods of Vaadin work as on any other component.

The library can also size the calendar itself, with `setContentHeight` (the height of the view area) or `setAspectRatio` (the ratio of width to height). Both apply only while the calendar has no height, so remove it first. `setAspectRatio` also needs `setContentHeight` to be unset:

```java
calendar.setHeight(null);
options.setAspectRatio(1.5);
```

`setContentHeight(HeightValue.AUTO)` is the exception. It gives the view the natural height of its content, also while the calendar has a height.

A raw option `height` wins over `setHeight`. This also applies to a height in the initial options of the constructor. Remove the raw option, then size the calendar with `setHeight` again:

```java
options.setRawOption("height", null);
calendar.setHeightFull();
```

The [sizing docs of the library](https://fullcalendar.io/docs/sizing) describe how these options work together.

## Business hours

`setBusinessHours` marks the hours in which someone is available. The calendar shows the time outside of them grayed out. Without this option, nothing is grayed out.

```java
// Monday to Friday, 9:00 to 17:00
options.setBusinessHours(
        BusinessHours.businessWeek().start(LocalTime.of(9, 0)).end(LocalTime.of(17, 0)));
```

Several `BusinessHours` give different hours for different days:

```java
options.setBusinessHours(
        BusinessHours.businessWeek().start(9).end(17),
        BusinessHours.of(DayOfWeek.SATURDAY).start(10).end(14));
```

Some details of the values:

- `BusinessHours.allDays()` covers every day of the week.
- `start(9)` and `end(17)` take full hours, short for `LocalTime.of(9, 0)` and `LocalTime.of(17, 0)`.
- Without a start, the hours begin at 0:00. Without an end, they last until midnight.
- `BusinessHoursValue.DEFAULT` gives the hours of the library, Monday to Friday from 9:00 to 17:00. Set it with `options.setBusinessHours(BusinessHoursValue.DEFAULT)`.

## The "+N more" link

When a day has more entries than its limit allows, the calendar shows a "+N more" link instead of the rest. Without a limit, the calendar shows all entries and no link. `setDayMaxEntryRows` limits the rows of a day, the link included. `setDayMaxEntries` limits the number of entries:

```java
options.setDayMaxEntries(3);
```

By default, a click on the link opens a popover with the hidden entries. `setMoreLinkClick` sets another action:

```java
// go to the day view
options.setMoreLinkClick(MoreLinkClickValue.Action.DAY);
```

The other values:

- `MoreLinkClickValue.Action.WEEK` goes to the week view.
- A `CalendarView` goes to that view, for example `options.setMoreLinkClick(CalendarViewImpl.TIME_GRID_DAY)`.
- `MoreLinkClickValue.Action.NOTHING` opens no popover and keeps the view type. The library only moves the calendar to the date of the link. Handle the click with `addMoreLinkClickedListener`.

`addMoreLinkClickedListener` receives the click, whatever the value of the option is:

```java
calendar.addMoreLinkClickedListener(event -> {
    // for example, open your own dialog
});
```
