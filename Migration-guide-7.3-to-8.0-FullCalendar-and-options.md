This page is part of the [Migration guide 7.3 to 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0), which lists the upgrade steps. Where this page says "the previous version", it means 7.3.

## FullCalendar

This section covers the `FullCalendar` class itself: its removed and deprecated API, its locale, the packages of the library and how the calendar handles its size. What changed about the options of the calendar follows under [Option API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-api) and [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-constants).

### Removed FullCalendarBuilder

`FullCalendarBuilder` and its `ExtensionNotFoundException` are removed. Construct `FullCalendar` or `FullCalendarScheduler` directly, and set the options on the new instance:

```java
// was:
// FullCalendarScheduler scheduler = (FullCalendarScheduler) FullCalendarBuilder.create()
//         .withScheduler(licenseKey)
//         .withEntryLimit(5)
//         .withLocale(Locale.GERMAN)
//         .build();
FullCalendarScheduler scheduler = new FullCalendarScheduler();
scheduler.options().setSchedulerLicenseKey(licenseKey);
scheduler.options().setDayMaxEntries(5);
scheduler.options().setLocale(Locale.GERMAN);
```

| Builder call | Replacement |
|---|---|
| `FullCalendarBuilder.create().build()` | `new FullCalendar()` |
| `.withScheduler().build()` | `new FullCalendarScheduler()` |
| `.withScheduler(key).build()` | `new FullCalendarScheduler()`, then `options().setSchedulerLicenseKey(key)` |
| `.withInitialOptions(obj).build()` | `new FullCalendar(obj)` or `new FullCalendarScheduler(obj)`, see [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#initial-options) |
| `.withEntryLimit(n)` | `options().setDayMaxEntries(n)`. For a value of 0 or less, which meant no limit, leave the call out |
| `.withEntryProvider(p)` | `setEntryProvider(p)` |
| `.withInitialEntries(entries)` | `getEntryProvider().asInMemory().setItems(entries)`, as long as the default in-memory entry provider is in place. See [In-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#in-memory-entry-provider) |
| `.withInitialView(view)` | `options().setInitialView(view)` |
| `.withLocale(l)` | `options().setLocale(l)` |
| `.withTimezone(t)` | `options().setTimeZone(t)` |
| `.withBusinessHours(h)` | `options().setBusinessHours(h)` |
| `.withDirection(d)` | `options().setDirection(d)` |
| `.withEntryContent(js)` | `options().setEntryContent(JsCallback.of(js))`. `setEntryContent(String)` takes plain text, not JavaScript |
| `.withAutoBrowserTimezone()` | `options().setTimeZone(Timezone.LOCAL)`. Until the browser reports its zone, the server converts entry times with UTC. See [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale) |
| `.withAutoBrowserLocale()` | `options().setLocale(UI.getCurrent().getLocale())`, which sets the UI locale once, as the builder did. To follow later changes of the UI locale, see [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale) |
| `.withCustomCalendarViews(views)` | `setCustomCalendarViews(views)` |
| `.withCustomType(Cls.class).build()` | `new Cls()` |

### Removed setters and getters

The setters and getters that the calendar had for options are removed. Most were deprecated in the previous version and have a replacement on `options()`.

For example:

```java
// was: calendar.setTimezone(new Timezone(ZoneId.of("Europe/Berlin")));
calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));

// was: calendar.setEntryClassNamesCallback("function(arg) { return ['urgent']; }");
calendar.options().setEntryClass(JsCallback.of("function(arg) { return 'urgent'; }"));

// was: calendar.setSlotMinTime(LocalTime.of(8, 0));
calendar.options().setSlotMinTime(Duration.ofHours(8));
```

A callback that the previous version took as a `String` is now a `JsCallback`.

| Removed | Replacement |
|---|---|
| `FullCalendar(int entryLimit)` | `new FullCalendar()`, then `options().setDayMaxEntries(n)`. For a negative `n`, which meant no limit, leave the option unset |
| `setLocale(Locale)` | `options().setLocale(…)` |
| `getLocale()` | `options().getLocale()`, which returns a `LocaleValue`. See [Calendar locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#calendar-locale) |
| `setTimezone(Timezone)`, `getTimezone()` | `options().setTimeZone(…)`, `options().getTimeZone()` |
| `setFirstDay(DayOfWeek)` | `options().setFirstDay(…)` |
| `setHeight(int)`, `setHeightByParent()`, `setHeightAuto()` | `setHeight(px, Unit.PIXELS)`, `setHeight("100%")`, `setHeight("auto")` |
| `setTimeslotsSelectable(boolean)` | `options().setSelectable(…)` |
| `setWeekNumbersVisible(boolean)` | `options().setWeekNumbers(…)` |
| `setWeekNumbersWithinDays(boolean)` | none, because the library no longer supports it. Remove the call |
| `setWeekNumberCalculation(WeekNumberCalculation)` | `options().setWeekNumberCalculation(…)`. `WeekNumberCalculation.ISO8601` is removed, use `ISO`, which sends the same value |
| `setNowIndicatorShown(boolean)` | `options().setNowIndicator(…)` |
| `setNumberClickable(boolean)` | `options().setNavLinks(…)`. The day and week numbers become navigation links, and `addDayNumberClickedListener` and `addWeekNumberClickedListener` fire only while `navLinks` is `true` |
| `setBusinessHours(BusinessHours...)`, `removeBusinessHours()` | `options().setBusinessHours(…)`. Pass `(BusinessHoursValue) null` to remove them |
| `setEntryConstraint(BusinessHours)` | `options().setEntryConstraint(…)` |
| `setSnapDuration(String)` | `options().setSnapDuration(…)` with a `String` or a `Duration` |
| `setSlotMinTime(LocalTime)`, `setSlotMaxTime(LocalTime)` | `options().setSlotMinTime(…)`, `options().setSlotMaxTime(…)` with a `Duration` or a duration string, such as `Duration.ofHours(8)` for 08:00 |
| `setMaxEntriesPerDay(int)` | `options().setDayMaxEntries(…)` |
| `setMaxEntriesPerDayFitToCell()` | `options().setDayMaxEntries(EntryLimitValue.CELL_HEIGHT)` |
| `setMaxEntriesPerDayUnlimited()` | `options().setDayMaxEntries(EntryLimitValue.NONE)` |
| `setMoreLinkClickAction(MoreLinkClickAction)` | `options().setMoreLinkClick(…)` with a `MoreLinkClickValue.Action`, which has the same constants as the removed `FullCalendar.MoreLinkClickAction` |
| `setValidRange(start, end)`, `setValidRangeStart(start)`, `setValidRangeEnd(end)`, `clearValidRange()` | `options().setValidRange(new DateRange(start, end))`, `options().setValidRange(DateRange.withOpenEnd(start))`, `options().setValidRange(DateRange.withOpenStart(end))`, `options().setValidRange(null)` |
| `setFixedWeekCount(boolean)`, `getFixedWeekCount()` | `options().setFixedWeekCount(…)`, `options().getFixedWeekCount()` |
| `setEditable(boolean)`, `getEditable()` | `options().setEditable(…)`, `options().getEditable()` |
| `setEntryStartEditable(boolean)`, `getEntryStartEditable()` | `options().setEntryStartEditable(…)`, `options().getEntryStartEditable()` |
| `setEntryDurationEditable(boolean)`, `getEntryDurationEditable()` | `options().setEntryDurationEditable(…)`, `options().getEntryDurationEditable()` |
| `setEntryResizableFromStart(boolean)`, `getEntryResizableFromStart()` | `options().setEntryResizableFromStart(…)`, `options().getEntryResizableFromStart()` |
| `setWeekends(boolean)`, `getWeekends()` | `options().setWeekends(…)`, `options().getWeekends()` |
| `setColumnHeader(boolean)`, `getColumnHeader()` | `options().setDayHeaders(…)`, `options().getDayHeaders()` |
| `setHeaderToolbar(Header)`, `setFooterToolbar(Footer)` | `options().setHeaderToolbar(…)`, `options().setFooterToolbar(…)` with a `ToolbarValue`, see [Toolbar model](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#toolbar-model) |
| `setDragScrollActive(boolean)` | `options().setDragScroll(…)` |
| `setEntryDisplay(DisplayMode)` | `options().setEntryDisplay(…)` |
| `setEntryClassNamesCallback(String)` | `options().setEntryClass(JsCallback.of(…))`, returning a class name string. `setEntryClass(String)` takes class names, not JavaScript |
| `setEntryContentCallback(String)` | `options().setEntryContent(JsCallback.of(…))`. `setEntryContent(String)` takes plain text, not JavaScript |
| `setEntryDidMountCallback(String)` | `options().setEntryDidMount(JsCallback.of(…))`. Listeners from `addEntryNativeEventListener` are still merged into it |
| `setEntryWillUnmountCallback(String)` | `options().setEntryWillUnmount(JsCallback.of(…))` |

### Toolbar model

The toolbar classes of the previous version in the package `org.vaadin.stefan.fullcalendar.model`, such as `Header`, `Footer`, `HeaderFooterPart` and `HeaderFooterItem`, are deprecated and still compile, but no setter takes them anymore. Build a `ToolbarValue` instead:

```java
// was: calendar.setHeaderToolbar(new Header(…));
calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd("prev,next today", "title", ""));
```

The start, center and end parts of a `Header` or `Footer` become the three arguments of `ToolbarValue.ofStartEnd`. Each part is a string of button names of the library. Each `HeaderFooterItem` becomes its library name, such as `"prev"` for `BUTTON_PREVIOUS` and `"prevYear"` for `BUTTON_PREVIOUS_YEAR`. Join the items of one part with a comma, as the previous version did.

If you passed other values to `setOption(Option.HEADER_TOOLBAR, …)` or `setOption(Option.FOOTER_TOOLBAR, …)`, replace them like this:

| Value passed to `setOption` | `ToolbarValue` |
|---|---|
| a `Map` with the keys `left`, `center` and `right` | `ToolbarValue.ofLeftRight(left, center, right)` |
| a `Map` with the keys `start`, `center` and `end` | `ToolbarValue.ofStartEnd(start, center, end)` |
| `false` | `ToolbarValue.NONE` |

```java
// was: calendar.setOption(Option.HEADER_TOOLBAR, Map.of("left", "prev,next", "center", "title", "right", "today"));
calendar.options().setHeaderToolbar(ToolbarValue.ofLeftRight("prev,next", "title", "today"));
```

### Calendar locale

The calendar no longer overrides Vaadin's `Component.getLocale()`, so it does not conflict with Vaadin's locale management. It provides its locale through `options().getLocale()` instead.

For existing calls of `getLocale()`, this means:

- Outside a subclass of `FullCalendar`, `calendar.getLocale()` no longer compiles, because Vaadin's `getLocale()` is `protected`.
- In a subclass, `getLocale()` still compiles, but returns the locale of the UI. Replace such calls with `options().getLocale()`.

To get a `Locale` as before:

```java
// was: Locale locale = calendar.getLocale();
Locale locale = switch (calendar.options().getLocale()) {
    case LocaleValue.Code code -> code.locale();
    case LocaleValue.Custom custom -> custom.locale();
};
```

`options().getLocale()` returns a `LocaleValue`. It is either a locale of the library, `LocaleValue.Code`, or a custom locale, `LocaleValue.Custom`. Both have `locale()`.

### Client packages

If your application only uses the Java API of the add-on, your package dependencies need no change. The add-on declares the packages of the library that it needs itself.

If your own frontend code imports packages of the library, for example in custom views or plugins, change the import paths. The core and the standard plugins of the library 7.1 ship as one package, `fullcalendar`, with a subpath for each plugin. Imports from `@fullcalendar/core` move to `fullcalendar`. The plugins of the scheduler ship in the same way as `fullcalendar-scheduler`. The rrule, google-calendar and icalendar plugins stay separate `@fullcalendar/*` packages.

```js
// was: import dayGridPlugin from '@fullcalendar/daygrid';
import dayGridPlugin from 'fullcalendar/daygrid';

// was: import resourceTimelinePlugin from '@fullcalendar/resource-timeline';
import resourceTimelinePlugin from 'fullcalendar-scheduler/resource-timeline';
```

The *Vanilla JS* section of the [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js) lists the paths of the other plugins.

Some packages of the library are gone or renamed. If your frontend code imports `@fullcalendar/moment-timezone`, remove the import. The library 7.1 resolves time zones itself.

If your frontend code imports a formatting plugin, replace it with the package that now handles its format strings:

| Previous package | Replacement |
|---|---|
| `@fullcalendar/moment` | `@fullcalendar/format-moment` |
| `@fullcalendar/luxon3` | `@fullcalendar/format-luxon3` |

If you import `@fullcalendar/luxon` or `@fullcalendar/luxon2`, there is no successor. Move to Luxon 3 and `@fullcalendar/format-luxon3`.

The previous version declared these packages for you, and this version no longer does:

- `moment`
- `moment-timezone`
- `@fullcalendar/moment`
- `@fullcalendar/moment-timezone`

Add every package that your frontend code imports, such as `@fullcalendar/format-moment`, to your own dependencies, for example with `@NpmPackage`.

### Client size handling

The library 7.1 resizes the calendar itself. The client element's `updateSize()` is therefore removed. If you call it, for example with `calendar.getElement().callJsFunction("updateSize")`, remove the call.

If your error tracking reports the browser message `ResizeObserver loop completed with undelivered notifications`, filter it there. The message is harmless. The library 7.1 can trigger it with its own size observers when the layout around the calendar changes. The previous version suppressed the message on the whole page, and this version no longer does.

## Option API

This section covers what replaces the option methods of the calendar, how the getters of the options object differ from the removed ones, and which options reach the client differently. It also covers single options that changed, such as the time zone, the locale and business hours, and the option types that moved to another package.

### Removed option methods

The `Option` enum and every method built on it are removed. The options object of `calendar.options()` replaces them. It has a typed setter and getter for each option the add-on knows, see [Options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#options) in the release notes.

```java
// was: calendar.setOption(Option.FIRST_DAY, DayOfWeek.MONDAY);
calendar.options().setFirstDay(DayOfWeek.MONDAY);

// was: calendar.setViewSpecificOption(CalendarViewImpl.DAY_GRID_MONTH, Option.MAX_ENTRIES_PER_DAY, 4);
calendar.options().view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntries(4);

// was: calendar.setOption("myPluginOption", true);
calendar.options().setRawOption("myPluginOption", true);
```

| Removed | Replacement |
|---|---|
| `setOption(Option, …)` | the setter of the option, such as `options().setFirstDay(…)` |
| `getOption(Option)`, `getOption(Option, false)` | the getter of the option, such as `options().getFirstDay()`. It returns the value in the type of the getter, such as a `CalendarDuration` for `getSlotMinTime()`. Where the previous version returned an empty `Optional`, it returns `null`, see [Getters return null](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#getters-return-null) |
| `getOption(Option, true)` | no counterpart. It returned the value the client got, and no typed getter returns that value. Read the getter of the option, or `getRawOption` for a raw option |
| `setOption(SchedulerOption, …)`, `getOption(SchedulerOption, …)` | like the `Option` rows, see [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-options) |
| `setOption(String, …)` | `options().setRawOption(String, …)`, see [Raw options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#raw-options) |
| `getOption(String)`, `getOption(String, boolean)` | `options().getRawOption(String)` |
| `setViewSpecificOption(…)`, `setViewSpecificOptions(…)` | `options().view(view)` with the setter of the option, or `setRawOption` for an option without a setter, see [View-specific options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#view-specific-options) |
| the overloads with a separate server-side value, such as `setOption(Option, Object, Object)` | the setter of the option, with the typed value. For a string key, use `setRawOption` with the client value and keep the server-side value in your own code |
| the overloads with a `JsonItemPropertyConverter` | `setRawOption` with the JSON of the converter, see [Raw options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#raw-options) |

A typed setter takes fewer forms of a value than `setOption` did. If you passed one of these values, pass the typed value instead:

| Value passed to `setOption` | Typed value |
|---|---|
| `Option.LOCALE` with a language code, such as `"de"` | a `Locale`, such as `Locale.GERMAN`, or a `LocaleValue` |
| `Option.TIMEZONE` with a zone id or `"local"` | a `Timezone`, such as `new Timezone(ZoneId.of(…))` or `Timezone.LOCAL`. See [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#time-zone-option) |
| `Option.DIRECTION` with `"ltr"` or `"rtl"` | `Direction.LTR` or `Direction.RTL` |
| `Option.FIRST_DAY` with a number, 0 for Sunday | a `DayOfWeek`, such as `DayOfWeek.SUNDAY` |
| `Option.HIDDEN_DAYS` with an array of numbers, a `DayOfWeek[]` or a collection of `DayOfWeek` | a `Set<DayOfWeek>`, such as `EnumSet.of(…)` |
| an option of duration type, such as `Option.SLOT_MIN_TIME`, `Option.SCROLL_TIME` or `Option.SNAP_DURATION`, with a `LocalTime` | a `Duration` or a duration string, such as `Duration.ofHours(8)` for 08:00 |
| `Option.CONTENT_HEIGHT` with `"auto"` | `HeightValue.AUTO`. The `String` setter throws an `IllegalArgumentException` for `"auto"` |
| `Option.ENTRY_ORDER` with a comma-separated string, such as `"start,-duration"` | one argument per property, such as `setEntryOrder("start", "-duration")`. A comma throws an `IllegalArgumentException` |
| `Option.ENTRY_DISPLAY` with a string, such as `"background"` | a `DisplayMode`, such as `DisplayMode.BACKGROUND` |
| `Option.WEEK_NUMBER_CALCULATION` with `"ISO"` or `"local"` | `WeekNumberCalculation.ISO` or `WeekNumberCalculation.LOCAL` |
| `Option.VALID_RANGE` with a `Map` | a `DateRange` |
| `Option.BUSINESS_HOURS` with `true` | `BusinessHoursValue.DEFAULT` |
| `Option.ENTRY_CONSTRAINT` or `Option.SELECT_CONSTRAINT` with `"businessHours"` | `ConstraintValue.BUSINESS_HOURS`. The `String` setter compiles with `"businessHours"`, but throws an `IllegalArgumentException` |

```java
// was: calendar.setOption(Option.BUSINESS_HOURS, true);
calendar.options().setBusinessHours(BusinessHoursValue.DEFAULT);

// was: calendar.setOption(Option.ENTRY_CONSTRAINT, "businessHours");
calendar.options().setEntryConstraint(ConstraintValue.BUSINESS_HOURS);
```

If the setter of an option takes no form of your value, such as a format string of a formatting plugin, set the option with `setRawOption` and its library name. The library name is the name of the setter without `set`, with `event` in place of `entry`, such as `eventClass` for `setEntryClass`:

```java
// was: calendar.setOption(Option.DAY_HEADER_FORMAT, "ddd D/M");
calendar.options().setRawOption("dayHeaderFormat", "ddd D/M");
```

The [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-constants) section lists the constants whose setter has another name or that have no setter.

### Raw options

`setRawOption` and `getRawOption` replace `setOption` and `getOption` with a string key. They set and read an option by its name in the library.

If you passed a `JsonItemPropertyConverter`, convert the value yourself and pass the JSON:

```java
// was: calendar.setOption("myOption", value, converter);
calendar.options().setRawOption("myOption", converter.toClientModel(value, null));
```

If you set several converters, use the first one whose `supports(value)` returns true, as the previous version did.

`setRawOption` passes a `JsonNode` on unchanged. It converts any other value itself, which can give different JSON, see [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-values-sent-to-the-client).

`getRawOption` returns an `Optional<JsonNode>` with the JSON the client gets, not the Java value. Read the value from the JSON:

```java
// was: boolean on = calendar.<Boolean>getOption("myPluginOption").orElse(false);
boolean on = calendar.options().getRawOption("myPluginOption").map(JsonNode::asBoolean).orElse(false);
```

`getRawOption` finds only these options:

- options set with `setRawOption`
- options in the initial options, except `views` and `timeZone`, see [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#initial-options)

An option with a setter of its own, such as `locale`, comes back empty if you set it with that setter. Read such an option with its getter, and the time zone always with `options().getTimeZone()`.

### Option values sent to the client

`options().setRawOption(…)`, the replacement of `setOption(String, …)`, converts an object value with Jackson, also inside a collection or `Map`. These objects now arrive in a different form:

- An object or record becomes a JSON object.
- An object without getters arrives as an empty JSON object `{}`, even if it has a `toString()`.
- A `Locale` uses a hyphen (`"de-DE"`, was `"de_DE"`).
- A `java.util.Date` arrives as an ISO text, such as `"1970-01-01T00:00:00.000Z"`.
- A `ZonedDateTime` arrives without its zone id and with seconds, such as `"2026-01-02T10:00:00+01:00"`.

The previous version used Jackson only for a value set with `setOption` on an attached calendar, and only until the calendar was detached and attached again. In all other cases it sent the `toString()` text of the object. This affects you only if all of these are true:

- You now pass the value to `setRawOption`, as a replacement of `setOption(String, …)` or of a string key of `setViewSpecificOption` or `setViewSpecificOptions`.
- You set the value in the previous version in one of these ways:
  - while the calendar was not attached, or after it was detached and attached again
  - as a view-specific option, with `setViewSpecificOption` or `setViewSpecificOptions`
- The value is one of these:
  - an object of your own
  - a `Locale`, a `java.util.Date` or a `ZonedDateTime`, and your own JavaScript reads it

If this affects you and the value should arrive as text, pass the `String` instead, or let the class implement `ClientSideValue` and return the value from `getClientSideValue()`. For example, a `RoomLabel` that has a `toString()` but no getters now arrives as `{}`, so pass its text:

```java
// was: calendar.setOption("myOption", new RoomLabel("Room 4"));
calendar.options().setRawOption("myOption", new RoomLabel("Room 4").toString());
```

Otherwise the value arrives as before, and your code needs no change beyond the replacement in [Removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-option-methods). Strings, numbers, booleans, `ClientSideValue` and `JsCallback` are not affected. Values passed to the typed setters of the options object are not affected either.

### Time serialization

A `LocalTime` or `LocalDateTime` that you pass to `setRawOption` now always arrives without seconds when the seconds are zero, for example `"10:00"`. The previous version sent the seconds (`"10:00:00"`) for an option set on an attached calendar. Other date types are listed under [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-values-sent-to-the-client).

If you set such an option on an attached calendar in the previous version and your own JavaScript reads the value as text and expects the seconds, pass the `String` you need:

```java
// was: calendar.setOption("myStartTime", LocalTime.of(10, 0));
calendar.options().setRawOption("myStartTime", "10:00:00");
```

### View-specific options

`options().view(…)` replaces `setViewSpecificOption` and `setViewSpecificOptions`. Each map key of `setViewSpecificOptions` becomes one setter call or one `setRawOption` call on the view options.

`view(…)` takes a `CalendarView`, not a view name:

- For a built-in view, pass its `CalendarViewImpl` constant.
- For a custom view, pass your `CustomCalendarView`.
- For a view name, call `calendar.lookupViewName(name)`. It returns the view as an `Optional`, which is empty for a view the calendar does not know.

`setViewSpecificOption(String, …)` also accepted a view type, such as `"dayGrid"` or `"timeGrid"`. For a view type, `lookupViewName` is empty unless you registered it as a custom view, such as in the initial `views`. Set the option on each view of that type instead, such as `CalendarViewImpl.TIME_GRID_DAY` and `CalendarViewImpl.TIME_GRID_WEEK`. You can also pass your own implementation of `CalendarView` that returns the view type from `getClientSideValue()` and a name from `getName()`.

To remove an option for one view, pass `null` to its setter on `options().view(…)`. `clear()` on the view options removes all options of that view.

### Initial options

An option in the initial options of `new FullCalendar(ObjectNode)` or `new FullCalendarScheduler(ObjectNode)` is now handled like an option set with `setRawOption`. It wins over the setter of the options object for the same option, so the setter does not change what the client gets while the key is in the initial options. In the previous version, `setOption` on an attached calendar replaced an initial option.

This affects you if you change an option later that is also in your initial options. Change it with `setRawOption`, or remove the key from the initial options and use the setter:

```java
FullCalendar calendar = new FullCalendar(JsonNodeFactory.instance.objectNode().put("weekends", false));

// later, on the attached calendar
// was: calendar.setOption(Option.WEEKENDS, true);
calendar.options().setRawOption("weekends", true);
```

If you don't change an option later that is also in your initial options, your code needs no change for this.

The getters of the options object do not see an option from the initial options. They keep their own value, so `options().getWeekends()` returns `null` in the sample above, and `options().getLocale()` returns the default locale as a `LocaleValue` even if the initial options contain a locale. Read such an option with `getRawOption`:

```java
Optional<JsonNode> weekends = calendar.options().getRawOption("weekends");
```

Unlike other initial options, a `timeZone` sets the time zone of the options object, so `options().setTimeZone(…)` changes it later, see [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#time-zone-option).

The entries of `views` also differ. They register custom views and do not become raw options. Change their options with `options().view(…)`, whose values win over the initial `views` entry.

### Dropped defaults

The previous version set some options to its own values, which differ from the defaults of the library. This version no longer sets them, so the defaults of the library apply. If your calendar relied on one of these values, set it yourself:

```java
calendar.options().setEditable(true);
calendar.options().setWeekNumbers(true);
calendar.options().setTableHeaderSticky(AutoBoolean.TRUE);
```

| Option | Previous value | 8.0 |
|---|---|---|
| `editable` | `true` | not set. Entries cannot be dragged or resized, unless an entry allows it |
| `weekNumbers` | `true` | not set. No week numbers are shown |
| `tableHeaderSticky` | `true` | not set. The header sticks only while the calendar height is automatic |
| `footerScrollbarSticky` | `true` | not set. The scrollbar sticks only while the calendar height is automatic. Setting `AutoBoolean.TRUE` does not change that |

The previous version also called `setMaxEntriesPerDayUnlimited()` in the constructor. This version sets no `dayMaxEntries`, and the library's default is also "no limit". The time zone stays `UTC`, the header toolbar stays hidden, and the calendar still takes the full height of its parent. Your code needs no change for these.

### Getters return null

The getters of the options object return `null` while their option is not set. The removed getters of the calendar returned a fixed default instead. Unboxing a `null` `Boolean` throws a `NullPointerException`. Compare with the value that differs from the default, so that `null` counts as the default:

```java
// was: boolean weekends = calendar.getWeekends();
boolean weekends = !Boolean.FALSE.equals(calendar.options().getWeekends());
```

The removed getters returned these defaults:

| Getter | Default |
|---|---|
| `getFixedWeekCount` | `true` |
| `getEntryStartEditable` | `true` |
| `getEntryDurationEditable` | `true` |
| `getWeekends` | `true` |
| `getColumnHeader` | `true` |
| `getEntryResizableFromStart` | `false` |

`getEditable` returned `true`, because the previous version set `editable` to `true` in the constructor. This version no longer does, see [Dropped defaults](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#dropped-defaults). The library's default is `false`, so compare with `true`:

```java
// was: boolean editable = calendar.getEditable();
boolean editable = Boolean.TRUE.equals(calendar.options().getEditable());
```

Some getters have a value from the start. `getLocale()` and `getTimeZone()` never return `null`. `getHeaderToolbar()` returns `ToolbarValue.NONE` until you change the header toolbar.

### Options set to null

Passing `null` to a setter of the options object or to `setRawOption` removes the option. The library then uses its own default again. Options that the add-on has its own callback for, such as `eventClick`, get the add-on's callback back instead, see [Callbacks for options the add-on handles](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#callbacks-for-options-the-add-on-handles).

```java
// was: calendar.setOption(Option.SLOT_MIN_TIME, null);
calendar.options().setSlotMinTime((Duration) null); // the cast picks one of the overloads
```

The previous version removed the option only on a calendar that was not attached. On an attached calendar, `setOption(option, null)` passed `null` on to the library as the value of the option. The library could treat that `null` differently from an option that is not set.

This version can no longer pass `null` to the library. If you set an option to `null` on an attached calendar and relied on the library reading that `null`, set a value that has the effect you relied on. Otherwise your code needs no change beyond the replacement in [Removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-option-methods).

The locale and the time zone cannot be removed. A null locale or time zone passed to `options().setLocale(…)` or `options().setTimeZone(…)` throws a `NullPointerException`. If you called `setOption(Option.LOCALE, null)` or `setOption(Option.TIMEZONE, null)`, set the value you want instead, for example the initial value:

```java
// was: calendar.setOption(Option.LOCALE, null);
calendar.options().setLocale(CalendarLocale.getDefaultLocale());

// was: calendar.setOption(Option.TIMEZONE, null);
calendar.options().setTimeZone(Timezone.UTC);
```

### Callbacks for options the add-on handles

The add-on has its own callback for some options of the library, such as `eventClick`, `dateClick` and `datesSet`. These callbacks send the server events, such as `EntryClickedEvent`. A callback of yours for such an option, set with `setRawOption` or in the initial options, now replaces the add-on's callback, also when you set it before the calendar is attached. The server then no longer gets the matching event.

In the previous version, the add-on replaced such a callback with its own when the calendar was attached. Only a callback set on an attached calendar replaced the add-on's.

If you set such a callback before attach or in the initial options and the server needs the event, remove the callback and handle the event with a listener on the server. For `navLinkDayClick`, `navLinkWeekClick` and `viewDidMount`, use their setters. They run your callback after the add-on's:

```java
// was: calendar.setOption("viewDidMount", JsCallback.of("function(info) { … }"));
calendar.options().setViewDidMount(JsCallback.of("function(info) { … }"));
```

The `moreLinkClick` option always keeps the add-on's callback, see [More link click event](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#more-link-click-event).

Otherwise your code needs no change.

### More link click event

`MoreLinkClickedEvent` now also fires when the `moreLinkClick` option is a callback, set with `options().setMoreLinkClick(JsCallback.of(…))` or as a raw option. If you set such a callback and also added a `MoreLinkClickedEvent` listener, the listener now runs too. Make sure it does not repeat what your callback does.

The `moreLinkClick` option also takes effect now when you set it before the calendar is attached. The previous version replaced such a value with its own callback. If you set it before attach, check that its value does what you want.

Otherwise your code needs no change.

### Time zone option

`options().setTimeZone(…)` takes a `Timezone`. If you passed a zone id as a string to `setOption(Option.TIMEZONE, …)`, create the `Timezone` from the zone id, or use `Timezone.LOCAL` in place of `"local"`:

```java
// was: calendar.setOption(Option.TIMEZONE, "Europe/Berlin");
calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));

// was: calendar.setOption(Option.TIMEZONE, "local");
calendar.options().setTimeZone(Timezone.LOCAL);
```

The time zone cannot be a raw option. `setRawOption("timeZone", …)` throws an `IllegalArgumentException`. Use `setTimeZone` instead.

If the initial options of `new FullCalendar(ObjectNode)` or `new FullCalendarScheduler(ObjectNode)` contain a `timeZone` that is neither a Java time zone id nor `"local"`, the constructor now throws an `IllegalArgumentException`. The previous version passed the string on to the client. Set a zone id such as `"Europe/Berlin"` in the initial options instead.

### Default locale

Calendars without a locale now show the default locale, `CalendarLocale.getDefaultLocale()`, instead of English, the default of the library. This affects calendars that you create in one of these ways:

- `new FullCalendar()`
- `new FullCalendarScheduler()`

Their language or date format may change, unless the default locale is `CalendarLocale.ENGLISH`.

The default locale is the locale of the Java VM if the calendar supports it, for example `de_AT` or `pt_BR`. If the calendar supports only the language of that locale, it falls back to that language, for example `fr` for `fr_FR`. Otherwise it is English. `CalendarLocale.setDefault` replaces it.

The `ObjectNode` constructors without a locale in the initial options and the removed `entryLimit` constructor already used the default locale. They change only through the fallback to the language. The previous version had no such fallback. On a Java VM with `fr_FR`, `es_ES` or `it_IT`, these calendars showed English. They now show French, Spanish or Italian.

To keep English, set the locale:

```java
FullCalendar calendar = new FullCalendar();
calendar.options().setLocale(Locale.ENGLISH); // the previous version showed English without this line
```

You can also keep English in other ways:

- Set the locale in the initial options. A locale there wins over `options().setLocale(…)`, see [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#initial-options).
- Call `CalendarLocale.setDefault(CalendarLocale.ENGLISH)` once at startup. It keeps English for all calendars.

If you set a locale yourself in the previous version in one of these ways, the locale needs no further change after you replace those calls:

- `setLocale(Locale)`, see [Removed setters and getters](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-setters-and-getters)
- `setOption(Option.LOCALE, …)`, see [Removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-option-methods)
- the builder's `withLocale(l)` or `withAutoBrowserLocale()`, see [Removed FullCalendarBuilder](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-fullcalendarbuilder)
- the initial options

### Business hours

`BusinessHours.getStart()` and `getEnd()` return an `ExtendedLocalTime` instead of a `LocalTime`. Unlike a `LocalTime`, it can hold 24:00 and later. The end of the day is `ExtendedLocalTime.of(24)`, where it was `LocalTime.MAX` before. An end may also run past midnight, such as `hours.end(26)` for 2:00 on the next day.

If your code reads the start or end of business hours, change it like this:

```java
// was: boolean endsAtMidnight = hours.getEnd().equals(LocalTime.MAX);
boolean endsAtMidnight = hours.getEnd().equals(ExtendedLocalTime.of(24));

// was: LocalTime start = hours.getStart();
LocalTime start = hours.getStart().toLocalTime();
```

The old comparison with `LocalTime.MAX` still compiles, but now returns `false` for 24:00. Search your code for `equals(LocalTime.MAX)`.

`toLocalTime()` throws for 24:00 and later, because `LocalTime` cannot hold these times. Check an end for 24:00 and later before you call `toLocalTime()` on it.

Code that only sets business hours needs no change. `end(LocalTime.MAX)` still means 24:00.

### Changed imports of option types

These types moved from the package `org.vaadin.stefan.fullcalendar` to `org.vaadin.stefan.fullcalendar.option`. Change their imports:

- `BusinessHours`
- `CalendarLocale`
- `Direction`
- `DisplayMode`
- `JsCallback`
- `Timezone`
- `WeekNumberCalculation`

If you also import `com.vaadin.flow.component.*`, which has a `Direction` of its own, import `Direction` by its full name.

`RecurringTime` moved as well and is renamed, see [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-recurrence). The resource column classes are renamed, see [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-columns).

## Option constants

The setters of `options()` follow the option names of the library 7.1, so some of them have a different name.

This section lists the renamed setters, the split render hooks, the hooks of background entries and the removed options. It also covers option names written as strings, the class name options and the arguments of callbacks.

### Option renames

These constants map to a setter with a different name.

```java
// was: calendar.setOption(Option.SLOT_LABEL_INTERVAL, "01:00");
calendar.options().setSlotHeaderInterval("01:00");
```

| Previous constant | 8.0 setter | Note |
|---|---|---|
| `Option.COLUMN_HEADER` | `setDayHeaders` | |
| `Option.DAY_CELL_CLASS_NAMES` | `setDayCellClass` | See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#split-render-hooks) |
| `Option.DAY_CELL_CONTENT` | `setDayCellTopContent` | See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#split-render-hooks) |
| `Option.DAY_HEADER_CLASS_NAMES` | `setDayHeaderClass` | See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#split-render-hooks) |
| `Option.DAY_MAX_EVENT_ROWS` | `setDayMaxEntryRows` | Takes an `int` or an `EntryLimitValue`. `true` becomes `EntryLimitValue.CELL_HEIGHT`, `false` becomes `EntryLimitValue.NONE` |
| `Option.DAY_POPOVER_FORMAT` | `setPopoverFormat` | |
| `Option.DISPLAY_EVENT_END` | `setDisplayEntryEnd` | |
| `Option.ENTRY_CLASS_NAMES` | `setEntryClass` | |
| `Option.ENTRY_TEXT_COLOR` | `setEntryContrastColor` | |
| `Option.EXTERNAL_EVENT_SOURCE_END_PARAM` | `setEndParam` | |
| `Option.EXTERNAL_EVENT_SOURCE_GOOGLE_CALENDAR_API_KEY` | `setGoogleCalendarApiKey` | |
| `Option.EXTERNAL_EVENT_SOURCE_START_PARAM` | `setStartParam` | |
| `Option.EXTERNAL_EVENT_SOURCE_TIME_ZONE_PARAM` | `setTimeZoneParam` | |
| `Option.FORCE_EVENT_DURATION` | `setForceEntryDuration` | |
| `Option.HEIGHT` | `calendar.setHeight(…)` | A method of the calendar, not of `options()`. It takes a string with a unit, such as `"500px"` for the previous `500` |
| `Option.LIST_DAY_SIDE_FORMAT` | `setListDayAltFormat` | |
| `Option.MAX_ENTRIES_PER_DAY` | `setDayMaxEntries` | Takes an `int` or an `EntryLimitValue`. `true` becomes `EntryLimitValue.CELL_HEIGHT`, `false` becomes `EntryLimitValue.NONE` |
| `Option.MORE_LINK_CLASS_NAMES` | `setMoreLinkClass` | |
| `Option.MULTI_MONTH_MIN_WIDTH` | `setSingleMonthMinWidth` | The width now includes the padding of the month. Add the padding to your value |
| `Option.MULTI_MONTH_TITLE_FORMAT` | `setSingleMonthTitleFormat` | |
| `Option.NATIVE_TOOLBAR_VIEW_HINT` | `setViewHint` | |
| `Option.NO_ENTRIES_CLASS_NAMES` | `setNoEntriesClass` | |
| `Option.PROGRESSIVE_EVENT_RENDERING` | `setProgressiveEntryRendering` | |
| `Option.SLOT_LABEL_CLASS_NAMES` | `setSlotHeaderClass` | |
| `Option.SLOT_LABEL_CONTENT` | `setSlotHeaderContent` | |
| `Option.SLOT_LABEL_DID_MOUNT` | `setSlotHeaderDidMount` | |
| `Option.SLOT_LABEL_FORMAT` | `setSlotHeaderFormat` | |
| `Option.SLOT_LABEL_INTERVAL` | `setSlotHeaderInterval` | |
| `Option.SLOT_LABEL_WILL_UNMOUNT` | `setSlotHeaderWillUnmount` | |
| `Option.SLOT_LANE_CLASS_NAMES` | `setSlotLaneClass` | |
| `Option.STICKY_FOOTER_SCROLLBAR` | `setFooterScrollbarSticky` | Takes an `AutoBoolean`, such as `AutoBoolean.TRUE` |
| `Option.STICKY_HEADER_DATES` | `setTableHeaderSticky` | Takes an `AutoBoolean`, such as `AutoBoolean.TRUE` |
| `Option.TIMEZONE` | `setTimeZone` | Takes a `Timezone`, see [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#time-zone-option) |
| `Option.VIEW_CLASS_NAMES` | `setViewClass` | |
| `Option.WEEK_TEXT` | `setWeekTextShort` | |

The constants of options that the library 7.1 dropped are listed under [Removed options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-options). The renamed options of the Scheduler are listed under [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-options).

### Split render hooks

The library 7.1 split some render hooks by the part of the view they render. The now indicator, week number and all-day hooks have no setter under their old name. Use the setters for the part you styled:

```java
// was: calendar.setOption(Option.NOW_INDICATOR_CLASS_NAMES, "my-now");
calendar.options().setNowIndicatorLineClass("my-now");
```

| Previous constants | Part of the view | 8.0 setters |
|---|---|---|
| `Option.NOW_INDICATOR_CLASS_NAMES`, `Option.NOW_INDICATOR_CONTENT`, `Option.NOW_INDICATOR_DID_MOUNT`, `Option.NOW_INDICATOR_WILL_UNMOUNT` | arrow in the time axis (where `info.isAxis` was `true`) | `setNowIndicatorHeaderClass` and the other `setNowIndicatorHeader*` setters |
| the same constants | line across the day | `setNowIndicatorLineClass` and the other `setNowIndicatorLine*` setters |
| `Option.WEEK_NUMBER_CLASS_NAMES`, `Option.WEEK_NUMBER_CONTENT`, `Option.WEEK_NUMBER_DID_MOUNT`, `Option.WEEK_NUMBER_WILL_UNMOUNT` | day grid views | `setInlineWeekNumberClass` and the other `setInlineWeekNumber*` setters |
| the same constants | time grid views | `setWeekNumberHeaderClass` and the other `setWeekNumberHeader*` setters |
| `Option.ALL_DAY_CLASS_NAMES`, `Option.ALL_DAY_CONTENT`, `Option.ALL_DAY_DID_MOUNT`, `Option.ALL_DAY_WILL_UNMOUNT` | all-day header of time grid views | `setAllDayHeaderClass` and the other `setAllDayHeader*` setters |
| the same constants | "all-day" text of an entry in the list view | the entry render hooks, such as `setEntryContent` |

The day cell and day header hooks stay, but cover fewer parts of the view. If your hooks styled one of the parts they no longer cover, add the hooks of that part:

| Previous constants | No longer covers | Add |
|---|---|---|
| `Option.DAY_CELL_CLASS_NAMES`, `Option.DAY_CELL_CONTENT`, `Option.DAY_CELL_DID_MOUNT`, `Option.DAY_CELL_WILL_UNMOUNT` | day columns of time grid views | `setDayLaneClass`, `setDayLaneDidMount` and `setDayLaneWillUnmount`. There is no content hook |
| `Option.DAY_HEADER_CLASS_NAMES`, `Option.DAY_HEADER_CONTENT`, `Option.DAY_HEADER_DID_MOUNT`, `Option.DAY_HEADER_WILL_UNMOUNT` | day headings of the list view | `setListDayHeaderClass` and the other `setListDayHeader*` setters |

```java
// Option.DAY_CELL_CLASS_NAMES also covered the day columns of time grid views
// was: calendar.setOption(Option.DAY_CELL_CLASS_NAMES, "my-day");
calendar.options().setDayCellClass("my-day");
calendar.options().setDayLaneClass("my-day"); // the day columns of time grid views
```

The setters that replace `DAY_CELL_CLASS_NAMES`, `DAY_CELL_CONTENT` and `DAY_HEADER_CLASS_NAMES` are listed under [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-renames). The others carry the name of the constant, such as `setDayCellDidMount` and `setDayHeaderContent`.

A content hook set with `setListDayHeaderContent` runs once for each text of the heading. Check `info.level` to tell them apart.

### Hooks of background entries

The entry render hooks, such as `setEntryClass` and `setEntryContent`, no longer apply to background entries. Background entries have render hooks of their own, such as `setBackgroundEntryClass`.

If you styled background entries with the entry render hooks, use the hooks of background entries for them:

```java
// was: calendar.setOption(Option.ENTRY_CLASS_NAMES, "holiday");
calendar.options().setEntryClass("holiday"); // the other entries
calendar.options().setBackgroundEntryClass("holiday");
```

### Removed options

The library 7.1 dropped these options, so this version has no setter for them:

| Previous constant | What to do |
|---|---|
| `Option.ENTRY_BACKGROUND_COLOR`, `Option.ENTRY_BORDER_COLOR` | Use `options().setEntryColor(…)`. The library 7.1 has one entry color. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors) |
| `Option.NATIVE_TOOLBAR_BUTTON_HINTS` | Use the hint setters, such as `setTodayHint` and `setViewHint` |
| `Option.NATIVE_TOOLBAR_BUTTON_TEXT` | Use `setButtons` |
| `Option.NATIVE_TOOLBAR_DEFAULT_RANGE_SEPARATOR`, `Option.NATIVE_TOOLBAR_TITLE_RANGE_SEPARATOR` | Remove. The `Intl` API of the browser formats date ranges now |
| `Option.FIXED_MIRROR_PARENT` | Remove. The dragged entry is always attached to `<body>` |
| `Option.SLOT_LANE_CONTENT` | Remove. Slot lanes have no content hook anymore |
| `Option.TIME_HINT`, `Option.ENTRY_HINT` | Remove. The list view no longer renders the table headers that these options labeled |
| `Option.CONTENT_SECURITY_POLICY`, `Option.DRAG_SCROLL_ELS` | Remove. The library 7.1 does not read these options |

`setButtons` takes one map per button. The locale provides the default texts, so set only the texts you change:

```java
// was: calendar.setOption(Option.NATIVE_TOOLBAR_BUTTON_TEXT, Map.of("today", "Heute"));
calendar.options().setButtons(Map.of("today", Map.of("text", "Heute")));
```

The hint setters take a string or a `TextValue` each, and `setViewHint` covers the view buttons. For the hint of a single button, such as one view button or `prevYear`, set `hint` in its `setButtons` entry, for example `Map.of("dayGridMonth", Map.of("hint", "Month view"))`.

### Options set with a string key

The add-on does not translate an option name that you write as a string. The library 7.1 ignores an option with an old name and logs `FullCalendar: Unknown option` with the name in the browser console. After the upgrade, check the console for this message.

Check the places where you write option names yourself:

- `options().setRawOption(…)` and `options().view(…).setRawOption(…)`, which replace `setOption` and `setViewSpecificOption` with a string key
- the initial options of the `FullCalendar(ObjectNode)` or `FullCalendarScheduler(ObjectNode)` constructor
- the settings of a custom view

Write the library name of the option, as described under [Removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-option-methods). For example, `slotLabelInterval` is now `slotHeaderInterval`:

```java
// was: calendar.setOption("slotLabelInterval", "01:00");
calendar.options().setRawOption("slotHeaderInterval", "01:00");
```

These tables show what to rename or remove:

- [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-renames)
- [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#split-render-hooks)
- [Removed options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#removed-options)
- [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-options)

The [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js) lists the old and new library names.

### Class name options take a string

The library 7.1 renamed every `*ClassNames` option to `*Class`. These options take a single string of space-separated class names, or a callback that returns one. Their setters take a `String` or a `JsCallback`.

The library ignores an array and logs a warning in the browser console. So a callback that returned `['a', 'b']` in the previous version has to return `'a b'`:

```java
// was: calendar.setOption(Option.ENTRY_CLASS_NAMES, JsCallback.of("function(arg) { return ['urgent', 'large']; }"));
calendar.options().setEntryClass(JsCallback.of("function(arg) { return 'urgent large'; }"));

// a plain string needs no callback
calendar.options().setDayHeaderClass("my-header");
```

### Properties of callback arguments

A JavaScript callback gets an `info` object from the library. The library 7.1 renamed or removed some of its properties. For example, the object that `info.event.toPlainObject()` returns has one `color` in place of `backgroundColor` and `borderColor`.

If a `JsCallback` of yours reads such a property, check it against the [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js). Callbacks that do not read the `info` object need no change.
