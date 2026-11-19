> This page was written with the help of AI. If you find an error or something that does not add up, please [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new).

This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

8.0 wraps the FullCalendar library 7.1 and brings these new features:

- an options object with a typed field for each option of the library, for the whole calendar and per view
- value types for options that take several forms, such as a number, a keyword or a JavaScript callback
- printer-friendly rendering and virtualization for the scheduler
- FullCalendar themes, with the FullCalendar Vaadin theme active by default
- custom buttons for the built-in toolbar

The options object replaces the `Option` and `SchedulerOption` enums, `setOption` and the typed setters on the calendar. This major version also changes API where the library changed, and removes most of the deprecated API. [Changes that need action](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#changes-that-need-action) and [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removed-api) describe these changes. This version also deprecates some API and fixes bugs around options, entry providers, recurring entries and the scheduler.

This page describes the changes from 7.3. Where it says "the previous version", it means 7.3. If you upgrade from 7.2 or earlier, we recommend reading the [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3), too. They also describe the fixes that 8.0 shares with 7.3. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) starts with the upgrade to 7.3 and lists every step.

The 7.x line stays available and keeps receiving fixes.

## FullCalendar library 7.1

The add-on wraps the [FullCalendar library 7.1](https://fullcalendar.io/blog/2026/10/new-look-new-major-release), version 7.1.5. For what changed in the library itself, see its [upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6).

Vaadin 25.3 and Java 21 stay the same as in 7.3.

The version numbers of the add-on and the library sometimes overlap. On this page, a version number on its own, such as 8.0 or 7.3, means the add-on. A version of the library always carries the word "library", for example "the FullCalendar library 7.1". The [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary) defines these and the other terms of this wiki.

## Options

The FullCalendar library has many options, such as the first day of the week, the business hours or the texts of a locale. In 8.0, `calendar.options()` returns an options object with a field for each of them. Each field has a typed setter and getter, so the compiler checks each value, and your IDE lists every option with its Javadoc:

```java
calendar.options().setFirstDay(DayOfWeek.MONDAY);
calendar.options().setEditable(true);
calendar.options().setSlotDuration(Duration.ofMinutes(15));
```

A field is named after the option in the FullCalendar library 7.1, with "entry" in place of "event". For example, the library option `dayMaxEvents` is the field `dayMaxEntries`. The Javadoc of each field says what the option does and what the library uses while it is not set, and links to the docs of the library. On a `FullCalendarScheduler`, `options()` also has the fields of the scheduler, such as `resourceColumnsWidth`.

Some options, such as `initialDate`, have no effect once the browser shows the calendar. The Javadoc of such a field says so.

8.0 removes `setOption`, `getOption`, the option enums and the typed setters of the calendar, such as `setTimezone`. Code that uses them moves to the options object. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) maps each former constant and method to its replacement. [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration) describes the options object in detail.

### Removing an option

Setting a field to `null` removes the option. The calendar then behaves as if the option had never been set:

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

### Options with several forms

Some options take values of different forms. For example, the library's `dayMaxEvents` takes a number, or `true` for "as many as fit into the cell", or `false` for "no limit". The field for such an option has a value type, here `EntryLimitValue`, with a constant or a factory for each form. Setters for the common forms take a plain Java value:

```java
calendar.options().setDayMaxEntries(3);                          // short setter for a number
calendar.options().setDayMaxEntries(EntryLimitValue.CELL_HEIGHT); // setter that takes the value type
calendar.options().setDayMaxEntries(EntryLimitValue.NONE);        // no limit
calendar.options().setContentHeight(HeightValue.AUTO);
```

Where the library also takes a JavaScript function, `JsCallback` is one of the forms:

```java
calendar.options().setWeekNumberCalculation(JsCallback.of("date => 1"));
```

Most value types that have a "none" form name it `NONE`, such as `ListTextValue.NONE`.

Apart from a few, such as `JsCallback`, `Timezone` and `BusinessHours`, the value types are new in 8.0. Some of them need a word of explanation:

- `CalendarDuration` for durations. It keeps weeks and months apart from days. Java stores `Period.ofWeeks(1)` as 7 days, while `CalendarDuration.ofWeeks(1)` stays one week.
- `TextValue` for texts and hints that the library also takes as a callback, such as `moreLinkText`. It takes plain text or a `JsCallback`, no HTML.
- `WidthValue` for `resourceColumnsWidth` of the scheduler, in pixels or as a percentage.
- `Order` for `entryOrder`. It combines property names and compare functions in one sort order.

The value types are in the package `org.vaadin.stefan.fullcalendar.option`. This includes the ones that existed before, so their imports change. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps).

### New forms of existing options

Some options take new forms or have new setters:

- Duration fields also have setters for `Duration`, `Period` and `String`. `CalendarDuration.ofTimeString("08:30")` reads the string format of the library and rejects a string the library would ignore.
- The content of a render hook takes HTML directly, with `ContentValue.ofHtml`, without a callback.
- `weekNumberCalculation` also takes a `JsCallback`.
- Constraints, which limit where an entry can be dragged or resized, can mix recurring time windows with fixed date or date-time spans (`ConstraintValue.Window.span`), and can be limited to resources (`ConstraintValue.ofResources`, `ofWindows(…).withResources(…)`).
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

`options().setTimeZone(Timezone.LOCAL)` makes the calendar show times in the browser's time zone. Once the browser reports its zone, the server uses it as well, for example for the start and end of an entry. This replaces `withAutoBrowserTimezone()` of `FullCalendarBuilder`. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-fullcalendarbuilder) shows how to replace the builder.

`CalendarLocale` lists every locale the library brings. Earlier versions left out some of them, such as Azerbaijani, Bengali and Welsh.

The builder's `withAutoBrowserLocale()` has no successor. To follow the locale of the UI, implement a `LocaleChangeObserver` in your view and set the locale there:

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

> **Why an options object instead of setters on the calendar?** The FullCalendar library has a large number of options, and they change from version to version. On the calendar class, they would bury the API of the component itself. The options object keeps them in one place, so a library update changes the options classes and leaves the calendar alone. `setRawOption` covers an option that has no field yet.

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

The former names are removed, and a component column is no longer a `ResourceColumn`. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-columns) shows what to change.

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

## Toolbar buttons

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

Most of these changes result from the options object or from changes in the library. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) shows what to do for each.

### Option API

Code that calls `setOption`, `getOption`, `setViewSpecificOption` or a typed setter of the calendar, such as `setTimezone`, moves to the fields of `options()`. See [Options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#options).

Some options changed with the library 7.1:

- Class name options such as `entryClass` take a string of space-separated class names instead of an array.
- The library split some render hooks into one hook per part of a view, for example the now indicator, the week numbers and the resource cells. The options object has one field for each of these hooks.
- Options that the library removed without a successor have no field.

`WeekNumberCalculation.ISO8601`, which sent the same value as `ISO`, is removed. Use `ISO`.

The value types, including `JsCallback`, `Timezone` and `BusinessHours`, which existed before, are in the package `org.vaadin.stefan.fullcalendar.option` now, so their imports change. See [Options with several forms](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#options-with-several-forms).

The options that the previous version set to its own values now follow the library. See [Dropped defaults](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#dropped-defaults).

### Locale

Every calendar now starts with `CalendarLocale.getDefaultLocale()` as its locale, so `options().getLocale()` is never empty. In the previous version, the no-arg constructors set no locale.

If the add-on has no calendar locale for the Java VM locale, such as `fr_FR`, the default locale now falls back to its language, `fr`. This also applies to calendars created with initial options. The new start locale and this fallback can both change the language that the calendar shows. See [Default locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#default-locale).

`calendar.getLocale()` no longer compiles outside a subclass, because the calendar no longer overrides the protected `Component.getLocale()` of Vaadin. Read the calendar locale with `options().getLocale()`, which returns a `LocaleValue`.

`withAutoBrowserLocale()` of the removed `FullCalendarBuilder` has no successor. See [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale).

### Extended props of resources

`Resource.getExtendedProps()` returns a read-only map. In the previous version, it returned a modifiable `HashMap`, but a change to it reached the client only with `Scheduler.updateResource`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, which send the change to the client immediately. See [Extended props of resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#extended-props-of-resources).

### Entry colors

The FullCalendar library 7.1 has a unified entry color (instead of background and border colors) and a contrast color for the text on it. So `setColor`, or `withColor` on an entry source, replaces the background and border color methods of entries, entry sources and resources, which are removed. On a resource these are `setEntryBackgroundColor` and `setEntryBorderColor`. The text color methods are deprecated in favor of the contrast color methods. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors).

### Entry recurrence

The basic recurrence of an entry is the days of the week, the start and end date and the start and end time, set with the `setRecurring…` setters other than `setRecurringDuration`. The basic recurrence and an `RRule` exclude each other now. Setting one removes the other. The recurring duration applies to both and stays when you switch.

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`. The Javadoc of earlier versions suggested ISO 8601 strings, but these had no effect.

The methods that combined the recurrence date and time into a `LocalDateTime`, such as `setRecurringStart` and `getRecurringEnd`, are removed.

See [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-recurrence).

### Display mode of entries

`DisplayMode.NONE` hides the entry now. In the previous version, the entry stayed visible. `Entry.getDisplayMode()` returns `null` while no display mode is set, instead of `DisplayMode.AUTO`. Check code that sets `NONE` or compares the display mode with `AUTO`. See [Display mode of entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#display-mode-of-entries).

### Entry events

`applyChangesOnEntry()` is now only available on the events that carry a change, such as `EntryDroppedEvent` and `EntryResizedEvent`. On the other entry events, such as `EntryClickedEvent`, `getChangesAsEntry()` is deprecated, because these events carry no change. The new `getDetailsAsEntry()` replaces it. It returns a copy of the entry with the values the browser sent with the event, for example the start and end of a clicked occurrence. See [Entry events without a change](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-events-without-a-change).

### Entries hold no calendar

An entry no longer refers to its calendar. The methods of `Entry` that convert a time with the calendar's time zone, such as `getStartWithOffset`, take the time zone as a parameter now, and `getCalendar()` is removed. In the previous version, the methods without a time zone used UTC until the entry belonged to a calendar, so code that called them on a new entry got UTC times. Pass the calendar's time zone, `calendar.options().getTimeZone()`. See [Entries hold no calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entries-hold-no-calendar).

One entry instance can now be shown by several calendars. In the previous version, a calendar threw an exception when it fetched an entry that another calendar still held.

### Business hours

`RecurringTime` is renamed to `ExtendedLocalTime`, which also changes the recurring times of an entry. `BusinessHours.getStart()` and `getEnd()` return an `ExtendedLocalTime` instead of a `LocalTime`. The end of the day is `ExtendedLocalTime.of(24)` now, not `LocalTime.MAX`. See [Recurring times and business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#recurring-times-and-business-hours).

### Theming and CSS

The library 7.1 renders different HTML and ships its styling as themes. A documented set of the former class names stays on the rendered elements, so CSS written against them keeps working. CSS that uses other class names has to move to the stable class names. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes).

`FullCalendarVariant` is removed, and `FullCalendar` no longer implements `HasTheme`, because FullCalendar themes replace theme variants. See [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-theme-variants).

The `--vaadin-fc-*` CSS variables are named by purpose now. Three keep their name, and the theme does not read the names that changed. For example, `--vaadin-fc-highlight-color` is now `--vaadin-fc-accent-color`. Some former variables have no successor, because the library 7.1 has no counterpart or the previous version did not use them for what their name says. The migration guide maps every former variable in [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#theme-variables).

### Entry providers

`InMemoryEntryProvider` works like the `ListDataProvider` of Vaadin now. It holds the collection you pass to the constructor or to `setItems`, and `getItems()` returns that collection itself. The previous version copied the entries you passed. The hooks for subclasses are removed, and so are its methods to add, remove and update entries and to look up an entry by id. To add or remove entries, change the collection and call `refreshAll()`. To look one up, use `fetchById`. See [In-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#in-memory-entry-provider).

Two entries with the same id now make the next fetch throw an exception. The previous version ignored the second entry.

One entry provider instance can serve several calendars now. The previous version threw an exception when it was set on a second calendar while another calendar used it. `EntryProvider.setCalendar(FullCalendar)` and `AbstractEntryProvider.getCalendar()` are removed. See [Entry providers hold no calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-providers-hold-no-calendar).

### Scheduler license key

The library 7.1 treats the GPL key of the scheduler as invalid, because the library replaced the GPL key with an AGPLv3 key. The add-on provides it as `Scheduler.AGPL_V3_LICENSE_KEY`. `Scheduler.GPL_V3_LICENSE_KEY` is deprecated. It compiles, but the library rejects the key. See [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-and-license).

### Scheduler API

The scheduler grouping API, such as `setGroupEntriesBy`, is removed. The previous version deprecated it. See [Removed scheduler methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-scheduler-methods).

The resource column classes and `setResourceAreaColumns` have new names, and a component column is no longer a `ResourceColumn`. See [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#resource-columns).

`FullCalendar.addTimeslotClickedListener` and `addTimeslotsSelectedListener` take a listener for exactly `TimeslotClickedEvent` or `TimeslotsSelectedEvent`. Earlier versions also accepted a listener for `TimeslotClickedSchedulerEvent` or `TimeslotsSelectedSchedulerEvent` on a plain `FullCalendar`, where the listener failed at runtime. See [Scheduler listener types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-listener-types).

`updateFromJson` no longer changes the resources of a `ResourceEntry`, and `EntryDroppedSchedulerEvent.updateResourcesFromEventResourceDelta` is removed. When a dragged entry is dropped onto another resource, `applyChangesOnEntry()` will move that entry and may also reassign it to that new resource (if the entry is allowed to be reassigned). See [Resources from JSON](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resources-from-json).

### Client API and packages

The library 7.1 ships as one npm package, `fullcalendar`, with subpaths such as `fullcalendar/daygrid`. The scheduler ships as `fullcalendar-scheduler`. The add-on declares these packages itself, so an application that only uses the Java API needs no change.

Frontend code of your own that imports `@fullcalendar/core` or the view plugins has to switch to the subpaths.

The client element's `updateSize()` is removed, because the library 7.1 resizes itself. See [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#platform-and-client-packages).

## Removed API

8.0 removes most of the API that the previous version deprecated. The sections above name what was removed in their area, such as the `Option` enums under [Options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#options) and `FullCalendarBuilder` under [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale). Among the other removed API are:

- the custom property API
- the former names of the remote entry source classes and events
- `refetchEvents()` and `refetchRemoteEntrySource(…)`, renamed without a deprecation to `refreshAllEntries()` and `refreshRemoteEntrySource(…)`
- the years and months of `Delta`, with their constructor, builder methods and getters
- the deprecated class name methods of `Entry`, such as `assignClassName`, and smaller deprecated methods

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps) names the replacement of each, in the section of its area.

## Deprecated API

`JsonPropertyConverter` is deprecated, because no method of the add-on accepts it. Use `JsonItemPropertyConverter` instead. Deprecated API compiles and will be removed in a future major version.

The other deprecations are described in their areas:

- the toolbar model under [Toolbar buttons](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#toolbar-buttons)
- the text color methods under [Entry colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#entry-colors)
- the GPL key under [Scheduler license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#scheduler-license-key)
- `getChangesAsEntry()` on events without a change under [Entry events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#entry-events)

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

## Fixes for the scheduler

The group header hooks of the scheduler take effect now. Earlier versions sent them under keys such as `resourceGroupClassNames`, which the library does not read.

An entry that may not change its resource (`ResourceEntry.setResourceEditable(false)`, or `options().setEntryResourceEditable(false)` for the calendar) keeps its resources when the user drops it over another resource. `getOldResource()` and `getNewResource()` of `EntryDroppedSchedulerEvent` are empty then, so `applyChangesOnEntry()` changes only start, end and all-day. Earlier versions moved such an entry to the other resource on the server when `applyChangesOnEntry()` was called.
