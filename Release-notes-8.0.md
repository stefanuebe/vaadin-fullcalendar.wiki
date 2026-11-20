This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

8.0 wraps the FullCalendar library 7.1 and brings these new features:

- `FullCalendarOptions`, a type-safe way to configure the calendar with setters and getters for each option of the library, for the whole calendar and per view
- value types for options that take several forms, such as a number, a keyword or a JavaScript callback
- printer-friendly rendering and virtualization for the scheduler
- FullCalendar themes, with the FullCalendar Vaadin theme active by default
- custom buttons for the built-in toolbar

`FullCalendarOptions` replaces the `Option` and `SchedulerOption` enums, `setOption` and the typed setters on the calendar. This major version also changes API where the library changed, and removes most of the deprecated API. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) describes these changes, and [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removed-api) names the main removals. This version also deprecates some API and fixes bugs around options, entry providers, recurring entries, remote entry sources, drag and drop and the scheduler.

This page describes the changes from 7.3. Where it says "the previous version", it means 7.3. If you upgrade from 7.2 or earlier, we recommend reading the [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3), too. They also describe the fixes that 8.0 shares with 7.3. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) starts with the upgrade to 7.3 and lists every step.

The 7.x line stays available and keeps receiving fixes.

## 8.0.1

### `LocaleValue.locale()` ([#478](https://github.com/stefanuebe/vaadin-fullcalendar/issues/478))

`LocaleValue` has a new method, `locale()`. It returns the locale of both forms, a locale of the library and a custom locale. To get the locale of the calendar, call `calendar.options().getLocale().locale()`. A `switch` over the two forms is no longer needed. An existing `switch` keeps working, so your code needs no change.

### `EntryQuery.builder()` without `allDay` ([#484](https://github.com/stefanuebe/vaadin-fullcalendar/issues/484))

`EntryQuery.builder()` threw a `NullPointerException` when `allDay` was not set. It now uses `AllDay.BOTH`, as the constructors do. Your code needs no change.

### Javadoc of the options ([#476](https://github.com/stefanuebe/vaadin-fullcalendar/issues/476), [#480](https://github.com/stefanuebe/vaadin-fullcalendar/issues/480), [#481](https://github.com/stefanuebe/vaadin-fullcalendar/issues/481), [#483](https://github.com/stefanuebe/vaadin-fullcalendar/issues/483))

The Javadoc now says more clearly what the options do and which values they accept. Your code needs no change.

## FullCalendar library 7.1

The add-on wraps the [FullCalendar library 7.1](https://fullcalendar.io/blog/2026/10/new-look-new-major-release), version 7.1.5. For what changed in the library itself, see its [upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6).

Vaadin 25.3 and Java 21 stay the same as in 7.3.

The version numbers of the add-on and the library sometimes overlap. On this page, a version number on its own, such as 8.0 or 7.3, means the add-on. A version of the library always carries the word "library", for example "the FullCalendar library 7.1". The [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary) defines these and the other terms of this wiki.

## Options

The FullCalendar library has many options, such as the first day of the week, the business hours or the texts of a locale. In 8.0, `calendar.options()` returns the `FullCalendarOptions` of the calendar, with a field for each of them. Each field has a typed setter and getter, so the compiler checks each value, and your IDE lists every option with its Javadoc:

```java
FullCalendarOptions options = calendar.options();
options.setFirstDay(DayOfWeek.MONDAY);
options.setEditable(true);
options.setSlotDuration(Duration.ofMinutes(15));
```

A field is named after the option in the FullCalendar library 7.1, with "entry" in place of "event". For example, the library option `dayMaxEvents` is the field `dayMaxEntries`.

Some options, such as `initialDate`, have no effect once the calendar is attached. The Javadoc of such a field says so.

8.0 removes `setOption`, `getOption`, the option enums and the typed setters of the calendar, such as `setTimezone`. Code that uses them moves to `options()`. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) maps each former constant and method to its replacement. [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration) describes `FullCalendarOptions` in detail.

> **Why `FullCalendarOptions` instead of setters on the calendar?** The FullCalendar library has a large number of options, and they change from version to version. On the calendar class, they would bury the API of the component itself. `FullCalendarOptions` keeps them in one place, so a library update changes the options classes and leaves the calendar alone. `setRawOption` covers an option that has no field yet.

### Removing an option

Setting a field to `null` removes the option. The calendar then behaves as if the option had not been set and uses its default, if it has one:

```java
calendar.options().setWeekends(false);
calendar.options().setWeekends(null); // weekends are shown again
```

A getter returns `null` while its option is not set, and the library uses its own default. The locale and the time zone are always set, so their setters reject `null`.

### Options per view

`options().view(…)` replaces `setViewSpecificOption`. It sets options that apply to one view only. A value for the view wins over the value for the whole calendar while the view is shown:

```java
calendar.options().setDayMaxEntries(2);
calendar.options().view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntries(4);
```

`options().view(…).clear()` removes all values of a view.

### Raw options

`setRawOption` and `getRawOption` replace `setOption(String, …)` and `getOption(String)`. They set and read an option by its name in the library. Use them for an option that has no field, such as an option of a plugin of your own:

```java
calendar.options().setRawOption("myPluginOption", true);
```

Both also exist on `options().view(…)`, where `getRawOption` reads back the value set for that view.

We strongly recommend using raw options in rare cases only and to rely on the type-safe `FullCalendarOptions` instead.

### Value type options

Some options take values of different forms. For such an option, 8.0 has a value type: a class with a constant or a factory method for each form.

For example, the library's `dayMaxEvents` takes a number, `true` for "as many as fit into the cell", or `false` for "no limit". Its value type is `EntryLimitValue`. Setters for the common forms also take a plain Java value:

```java
calendar.options().setDayMaxEntries(3);                          // short setter for a number
calendar.options().setDayMaxEntries(EntryLimitValue.CELL_HEIGHT); // setter that takes the value type
calendar.options().setDayMaxEntries(EntryLimitValue.NONE);        // no limit
calendar.options().setContentHeight(HeightValue.AUTO);
```

Most value types that have a "none" form name it `NONE`, such as `ListTextValue.NONE`.

Some options also allow you to define [JavaScript callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#javascript-callbacks):

```java
calendar.options().setEntryOverlap(false); // a simple value
calendar.options().setEntryOverlap(JsCallback.of(
        "(stillEntry, movingEntry) => stillEntry.display === 'background'")); // or a callback
```

The value types and the other classes that options use are in the package `org.vaadin.stefan.fullcalendar.option`. This includes the classes that existed before, such as `JsCallback`, `Timezone` and `BusinessHours`, so their imports change. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps).

### New options and render hooks

The fields cover the options and render hooks that the FullCalendar library 7.1 documents. A render hook changes how a part of the calendar is rendered, such as an entry or a day cell. Among the options that are new to the add-on are:

- render hooks for more parts of the calendar, such as the day headings of the list view and the toolbar
- the texts and accessibility hints of a locale, such as `todayText` and `noEntriesText`
- appearance options, such as borders, `slotHeaderSticky` and `colorScheme`
- formats and the visible range, such as `titleFormat`, `dayCount` and `visibleRange`
- `initialDate`, the date the calendar shows first, as a date or a date-time
- custom toolbar elements (`toolbarElements`), a map from the element name to its content (`ContentValue`)

Each render hook is usually a set of options: one for class names, one for content, and callbacks for when the element is added to or removed from the page. This example marks today's cell with a class, set as a JavaScript callback (`JsCallback`):

```java
calendar.options().setDayCellClass(JsCallback.of("info => info.isToday ? 'my-today' : ''"));
```

### New forms of existing options

Some options take new forms or have new setters:

- Duration fields also have setters for `Duration`, `Period` and `String`. `CalendarDuration.ofTimeString("08:30")` reads the string format of the library and rejects a string the library would ignore.
- The content of a render hook takes HTML directly, with `ContentValue.ofHtml`, without a callback.
- `weekNumberCalculation` also takes a `JsCallback`.
- Constraints, which limit where an entry can be dragged or resized, can mix recurring time windows with fixed date or date-time spans (`ConstraintValue.Window.span`), and can be limited to resources (`ConstraintValue.ofResources`, `ofWindows(…).withResources(…)`).
- A single entry and a remote entry source take the same constraint values as the calendar, with `Entry.setConstraint(ConstraintValue)` and `RemoteEntrySource.withConstraint(ConstraintValue)`.
- Business hours can be limited to a date range, with `recurringStartDate` and `recurringEndDate`. This works for `businessHours` and for constraints.
- Custom locales take the texts of the library's locale object, with `LocaleValue.ofCustom`.

```java
calendar.options().setSlotDuration(CalendarDuration.ofMinutes(20));
calendar.options().setNoEntriesContent(ContentValue.ofHtml("<b>Nothing planned</b>"));
calendar.options().setEntryOrder(Order.descending("start"),
        JsCallback.of("(a, b) => a.title.localeCompare(b.title)"));
calendar.options().setBusinessHours(BusinessHours.businessWeek().start(9).end(17)
        .recurringStartDate(LocalDate.of(2026, 1, 1)));
```

> **Note:** HTML content is not escaped. Never pass unchecked user input to `ContentValue.ofHtml`.

### Time zone and locale

`options().setTimeZone(Timezone.LOCAL)` makes the calendar show times in the browser's time zone. Once the browser reports its zone, the server uses it as well, for example for the start and end of an entry. This replaces `withAutoBrowserTimezone()` of `FullCalendarBuilder`. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-fullcalendarbuilder) shows how to replace the builder.

`CalendarLocale` lists every locale the library brings. Earlier versions left out some of them, such as Azerbaijani, Bengali and Welsh.

The builder's `withAutoBrowserLocale()` set the locale of the UI once. `options().setLocale(UI.getCurrent().getLocale())` does the same. Nothing follows later changes of the UI locale on its own. To follow them, implement a `LocaleChangeObserver` in your view and set the locale there:

```java
@Override
public void localeChange(LocaleChangeEvent event) {
    calendar.options().setLocale(event.getLocale());
}
```

### Dropped defaults

The previous version set some options to its own values, which differed from the defaults of the library. 8.0 no longer sets them, so the library defaults apply. If your calendar relies on these values, restore them as the table shows:

| Option | Previous value | Now | Line that restores the previous value |
|---|---|---|---|
| `editable` | `true` | entries cannot be dragged or resized, unless an entry allows it | `options().setEditable(true);` |
| `weekNumbers` | `true` | no week numbers | `options().setWeekNumbers(true);` |
| `tableHeaderSticky` | `true` | the header sticks only when the calendar height is automatic | `options().setTableHeaderSticky(AutoBoolean.TRUE);` |
| `footerScrollbarSticky` | `true` | the scrollbar sticks only when the calendar height is automatic | `options().setFooterScrollbarSticky(AutoBoolean.TRUE);` |

The time zone stays `UTC`, the header toolbar stays hidden, and the calendar still takes the full height of its parent. Your code needs no change for these.

## Scheduler

### Printing

The scheduler supports the library's [built-in printing](https://fullcalendar.io/docs/print). It is active by default and can be customized with these options:

```java
scheduler.options().setEntryPrintLayout(EntryPrintLayout.STACK);
scheduler.options().setPrintMaxRows(200);
```

`entryPrintLayout` sets how time grid views lay out entries when printing. `printMaxRows` limits the rows of a printed timeline view.

### Virtualization

The option `virtualization` renders only the rows and columns that are visible in a timeline view with resources. This makes a calendar with many resources faster. It is off by default:

```java
scheduler.options().setVirtualization(true);
```

### Resource columns

`options().setResourceColumns(…)`, formerly `setResourceAreaColumns`, takes a list of `ResourceColumn` and `ComponentResourceColumn`, formerly `ResourceAreaColumn` and `ComponentResourceAreaColumn`. Both now share the base class `AbstractResourceColumn`. A column now has every setting of the library, including the new classes of its inner and resizer elements:

```java
scheduler.options().setResourceColumns(List.of(
        new ResourceColumn("title", "Name").withWidth(WidthValue.ofPercent(40)),
        new ComponentResourceColumn<>("action", "Action", resource -> new Button("Edit"))));
```

The former names are removed, and a component column is no longer a `ResourceColumn`. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-columns) shows what to change.

[Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler) describes the other features of the scheduler.

## Themes

Every calendar has a FullCalendar theme now. The FullCalendar Vaadin theme is active by default. It takes its look from Lumo or Aura and follows the light or dark color scheme of the application, so a calendar matches the other Vaadin components without any setup.

Instead of the FullCalendar Vaadin theme, you can also use one of the stock themes of the library, or your own. `setTheme` sets the theme of a calendar:

```java
calendar.setTheme(FullCalendarTheme.MONARCH);
```

You restyle the FullCalendar Vaadin theme with CSS variables named by purpose, such as the accent color, the entry color or the color of the today badge. They replace the `--vaadin-fc-*` variables of the previous version, and most of them have a new name. Set them on `html` for all calendars or on a class for one calendar:

```css
html {
    --vaadin-fc-accent-color: #2e7d32;
}

.team-calendar {
    --vaadin-fc-entry-color: #6a1b9a;
}
```

[Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#theme-variables) lists all variables with their defaults.

The [Themes and Styling](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling) page describes the themes, their palettes, the color scheme and custom themes.

## Toolbar

`setButtons` defines custom buttons for the built-in toolbar of the library and can change its standard buttons, such as `today`. A custom button shows up when its name is part of the toolbar. Its callbacks run in the browser.

The toolbar is set with `options().setHeaderToolbar(…)` and a `ToolbarValue`. The constants of `NativeToolbarParts` name its positions and built-in items.

```java
calendar.options().setButtons(Map.of("refresh", Map.<String, Object>of(
        "text", "Refresh",
        "click", JsCallback.of("() => console.log('refresh clicked')"))));
calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd(
        NativeToolbarParts.PREV + "," + NativeToolbarParts.NEXT + " refresh",
        NativeToolbarParts.TITLE,
        ""));
```

The toolbar model of the previous version, such as `Header` and `Footer`, is deprecated, because `ToolbarValue` covers every item the library allows in a toolbar.

`toolbarElements` adds content that is not a button, see [New options and render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#new-options-and-render-hooks). [Native toolbar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-toolbar) has more examples.

## Changes that need action

Some changes need action when you upgrade, mostly because of `FullCalendarOptions` and the changes in the library 7.1. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) lists them and shows what to do for each.

## Removed API

8.0 removes most of the API that the previous version deprecated. Some sections above name what was removed in their area, such as the `Option` enums under [Options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#options) and `FullCalendarBuilder` under [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale). Among the other removed API are:

- the custom property API
- the former names of the remote entry source classes and events
- `refetchEvents()` and `refetchRemoteEntrySource(…)`, renamed without a deprecation to `refreshAllEntries()` and `refreshRemoteEntrySource(…)`
- the years and months of `Delta`, with their constructor, builder methods and getters
- the deprecated class name methods of `Entry`, such as `assignClassName`, and smaller deprecated methods

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps) lists every removal and names its replacement.

## Deprecated API

`JsonPropertyConverter` is deprecated, because no method of the add-on accepts it. Use `JsonItemPropertyConverter` instead. Deprecated API compiles and will be removed in a future major version.

The other deprecations are described in these places:

- the toolbar model under [Toolbar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#toolbar)
- the text color methods under [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors) in the migration guide
- the GPL key under [Scheduler license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-license-key) in the migration guide
- the old constraint setters of `Entry` and `RemoteEntrySource` under [Entry constraints](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-constraints) in the migration guide
- `getChangesAsEntry()` on events without a change under [Entry events without a change](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-events-without-a-change) in the migration guide

## Fixes for options

An option that you set to the current default value of the library now keeps your value when the default changes later, for example after a locale change. Earlier versions dropped such a value on the client, so the calendar used the new default.

When a calendar was removed from the UI and attached again, earlier versions reloaded its entries once for every option set on the calendar. This no longer happens.

Options set or removed while the calendar was detached now apply when it is attached again. Earlier versions kept the value the calendar had before.

A `JsCallback` inside a `Map` or `Collection` option value now reaches the client as a callback. Earlier versions sent it as text or as a JSON object, so the callback never ran.

A negative duration, such as a negative `slotDuration`, is sent with one leading sign, and milliseconds are kept. Earlier versions sent a value like `"00:-30:00"`, which the library ignored without an error. They also dropped the milliseconds.

`MoreLinkClickedEvent` now also fires when `moreLinkClick` is a `JsCallback`. The option also takes effect when it is set before the calendar is attached. Earlier versions sent no event for a `JsCallback`, and the add-on's own handler replaced a value set before the calendar was attached.

## Fixes for entry providers

`InMemoryEntryProvider` returns a recurring entry for a range if its last occurrence lasts into that range. Earlier versions ignored the recurring duration, so an occurrence that lasted beyond the recurring end date was missing in a view that started after that date.

Setting another entry provider on a calendar that is already shown now refreshes the client. Earlier versions kept showing the entries of the previous entry provider until the client fetched again, for example after navigating. A `refreshAll()` call after `setEntryProvider(…)` is no longer needed, but it does no harm, because the two calls together lead to a single fetch.

## Fixes for recurring entries

Excluded dates (`RRule.excludeDates(…)`) now also remove the occurrences on those dates of a timed recurring entry. Earlier versions sent the excluded dates without a time, so they only removed occurrences of all-day entries.

An RRule without `dtstart(…)` takes the start of its entry as its own start. In a calendar with a named time zone other than UTC, the occurrences of a timed entry now begin at the time of day of the entry start in that time zone. Earlier versions shifted them by the offset of that time zone. If you shifted the entry start to make up for this, remove that shift. Otherwise your code needs no change. An RRule with `dtstart(…)` and an RRule from `RRule.ofRaw(…)` behave as before.

An RRule with a positional weekday, such as `byWeekday("2we")` for the second Wednesday of the month, now takes the start of its entry as well when it has no `dtstart(…)`. Earlier versions sent it without a start, and the calendar did not show its occurrences. Your code needs no change.

## Fixes for remote entry sources

Entries of a remote entry source now fire events of their own for a click, for the mouse entering or leaving them, for the start and stop of a drag or a resize, and for dragging them out of the calendar onto another one. Earlier versions threw an exception on the server in these cases, when a listener for the matching entry event, such as an `EntryClickedEvent` listener, was registered. The new events, such as `RemoteEntryClickedEvent` and `RemoteEntryMouseEnterEvent`, work like the `RemoteEntryDroppedEvent` of a drop. [Remote entry sources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Remote-entry-sources#events-of-the-entries-of-a-source) lists them. Your code needs no change.

## Fixes for drag and drop

The drop of a `Draggable` without entry data, that is without an `Entry` and without an entry data callback, fires only the `DropEvent`. Earlier versions also fired an `EntryReceiveEvent` with an entry that had no data but the time of the drop. If you reacted to such drops in an `EntryReceiveEvent` listener, move that code to a `DropEvent` listener, as the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#drops-without-entry-data) shows. If your listener skipped such entries, that check is no longer needed. Otherwise your code needs no change.

`getCreatedEntry()` of the `DropEvent` now carries the data of an entry data callback (`Draggable.withEventDataCallback(…)`). Earlier versions built it only from an `Entry`.

For a child of a container (`Draggable.withItemSelector(…)`), `getDraggable()` of the `DropEvent` and the `EntryReceiveEvent` now returns the `Draggable` of the container, and the created entry carries the entry data of the container, from its `Entry` or its callback. Earlier versions returned no `Draggable` for such a child. Your code needs no change.

The `DropEvent` has the new methods `getDateTime()` and `getDateTimeWithOffset()`, which return the time of the slot or day of the drop. For a drop without entry data on a time slot, and for an entry dragged in from another calendar, `getCreatedEntry()` now starts at the time of the slot. Earlier versions kept only the day, so that entry started at 00:00. Your code needs no change.

## Fixes for the scheduler

The group header hooks of the scheduler take effect now. Earlier versions sent them under keys such as `resourceGroupClassNames`, which the library does not read.

An entry that may not change its resource (`ResourceEntry.setResourceEditable(false)`, or `options().setEntryResourceEditable(false)` for the calendar) keeps its resources when the user drops it over another resource. `getOldResource()` and `getNewResource()` of `EntryDroppedSchedulerEvent` are empty then, so `applyChangesOnEntry()` changes only start, end and all-day. Earlier versions moved such an entry to the other resource on the server when `applyChangesOnEntry()` was called.

Removing a resource from the calendar now also removes its child resources from the entries of an in-memory entry provider. Earlier versions removed the children from the calendar but kept the entries linked to them.
