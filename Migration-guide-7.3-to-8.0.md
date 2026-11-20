This guide covers the upgrade from 7.3 to 8.0. Please check the [release notes of 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0) for a general overview of changes and new features. Where this guide says "the previous version", it means 7.3, the version that step 0 brings you to.

8.0 wraps the FullCalendar library 7.1, up from the library 6.1. Vaadin 25.3 and Java 21 stay the same as in 7.3.

## Upgrade steps

0. **Upgrade to 7.3 first and replace the deprecated API.** 8.0 removes most of the API that the previous version deprecated. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) covers the upgrade to 7.3 and shows how to replace what 7.3 deprecates. The Javadoc of each deprecated class, method or constant names its replacement. Compiling against 7.3 with `-Xlint:deprecation` lists every use.
1. **Raise the add-on dependency to 8.0 and change the [imports of option types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#changed-imports-of-option-types).** If your own frontend code imports FullCalendar packages, see [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#platform-and-client-packages).
2. **Fix the remaining compile errors.** With the new library, 8.0 also removes or changes API that the previous version did not deprecate. Many replacements take a value type, which [Value type options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#value-type-options) explains. These sections name what replaces the removed API:
   - [FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#fullcalendar), including the [removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-option-methods), such as `setOption`, which `options()` replaces
   - [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-zone-option), for a time zone that you set as a string
   - [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-constants), for the field that replaces each constant of `Option` and `SchedulerOption`
   - [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entries), including the `Duration` parameter of `setRecurringDuration`, the return type of [`getConstraint()`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-constraints) and the [in-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#in-memory-entry-provider)
   - [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-theme-variants)
   - [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler)

   If step 0 left some API that 7.3 newly deprecated, the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) names the replacements or says to remove the call.
3. **Check what compiles but behaves differently.**
   - All calendars:
     - [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-values-sent-to-the-client)
     - [Time serialization](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-serialization)
     - [Options set to null](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#options-set-to-null)
     - [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#initial-options)
     - [Callbacks for options the add-on handles](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#callbacks-for-options-the-add-on-handles)
     - [More link click event](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#more-link-click-event)
     - [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-zone-option)
     - getters that returned a default and return `null` now, see [Removed setters and getters](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-setters-and-getters)
     - [Dropped defaults](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#dropped-defaults)
     - [Calendar locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#calendar-locale) in a subclass of `FullCalendar`
     - [Default locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#default-locale)
     - the Note column of [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-renames)
     - option names that you write as a string, see [Options set with a string key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#options-set-with-a-string-key)
     - [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string)
     - [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks)
     - the JavaScript that reads [custom properties](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#custom-properties-become-extended-props)
     - [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-recurrence)
     - [Display mode of entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#display-mode-of-entries)
     - an `EntryReceiveEvent` listener that reacts to [drops without entry data](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#drops-without-entry-data)
     - the [in-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#in-memory-entry-provider), for the collection it keeps, for duplicate ids and for `fetchById`, `refreshItem` or `getEntries` after a change
     - after replacing the offset and time zone methods of `Entry`, code that read or set the times of a new entry, see [Entries hold no calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entries-hold-no-calendar)
     - a custom entry provider whose `setCalendar` has no `@Override`, see [Entry providers hold no calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-providers-hold-no-calendar)
     - the end of [business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#recurring-times-and-business-hours)
     - CSS that reads [the colors of an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors)
     - [Theming and CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#theming-and-css), including the renamed `--vaadin-fc-*` variables
     - [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#platform-and-client-packages), for `updateSize()` and a browser message about `ResizeObserver`
   - Scheduler only:
     - the [license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-and-license)
     - [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#printing)
     - code that writes into [the extended props of a resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#extended-props-of-resources)
     - class name callbacks of [resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-columns)
     - the [resource group hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-group-hooks)
     - code that passes `resourceIds` to [`updateFromJson`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resources-from-json)
4. **Replace the deprecated API.** It compiles in 8.0 and will be removed in a future major version. Most of it can wait, but some needs a change now. Step 3 links each case, such as:
   - the GPL license key
   - class name values that are arrays, or callbacks that return an array
   - callbacks of the resource group hooks

   The deprecation notes in the Javadoc name the replacements, and so do these sections:
   - [Deprecated JsonPropertyConverter](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#deprecated-jsonpropertyconverter)
   - [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors) and [Resource entry colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-entry-colors), for the text color methods
   - [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-and-license), for `Scheduler.GPL_V3_LICENSE_KEY`
   - [Removed setters and getters](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-setters-and-getters), for the toolbar model, such as `Header` and `Footer`, which `ToolbarValue` replaces
   - [Entry events without a change](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-events-without-a-change), for `getChangesAsEntry()` on events such as `EntryClickedEvent`
   - [Entry constraints](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-constraints), for the old constraint setters

## FullCalendar

This section covers the removed and the deprecated API of the `FullCalendar` class, the defaults that 8.0 no longer sets, and the packages of the library that your own frontend code may import.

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
| `.withInitialOptions(obj).build()` | `new FullCalendar(obj)` or `new FullCalendarScheduler(obj)`, see [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#initial-options) |
| `.withEntryLimit(n)` | `options().setDayMaxEntries(n)` |
| `.withEntryProvider(p)` | `setEntryProvider(p)` |
| `.withInitialEntries(entries)` | `getEntryProvider().asInMemory().setItems(entries)`, as long as the default in-memory entry provider is in place. The entry provider keeps the given list, see [In-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#in-memory-entry-provider) |
| `.withInitialView(view)` | `options().setInitialView(view)` |
| `.withLocale(l)` | `options().setLocale(l)` |
| `.withTimezone(t)` | `options().setTimeZone(t)` |
| `.withBusinessHours(h)` | `options().setBusinessHours(h)` |
| `.withDirection(d)` | `options().setDirection(d)` |
| `.withEntryContent(js)` | `options().setEntryContent(JsCallback.of(js))`. `setEntryContent(String)` takes plain text, not JavaScript |
| `.withAutoBrowserTimezone()` | `options().setTimeZone(Timezone.LOCAL)`. See [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale) |
| `.withAutoBrowserLocale()` | `options().setLocale(UI.getCurrent().getLocale())`. To follow later changes of the UI locale, see [Time zone and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#time-zone-and-locale) |
| `.withCustomCalendarViews(views)` | `setCustomCalendarViews(views)` |
| `.withCustomType(Cls.class).build()` | `new Cls()` |

### Removed option methods

The `Option` enum and every method built on it are removed. The options object of `calendar.options()` replaces them. It has a typed field for each option the add-on knows, see [Options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#options) in the release notes.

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
| `setOption(Option, …)` | the setter of the field, such as `options().setFirstDay(…)` |
| `getOption(Option)`, `getOption(Option, false)` | the getter of the field, such as `options().getFirstDay()`. It returns the value or `null`, not an `Optional` |
| `getOption(Option, true)` | no counterpart, see below |
| `setOption(String, …)` | `options().setRawOption(String, …)` |
| `getOption(String)`, `getOption(String, boolean)` | `options().getRawOption(String)` |
| `setViewSpecificOption(…)`, `setViewSpecificOptions(…)` | `options().view(view)` with the setter of the field, or `setRawOption` for an option without a field |
| the overloads with a separate server-side value, such as `setOption(Option, Object, Object)` | the setter of the field, with the typed value |
| the overloads with a `JsonItemPropertyConverter` | convert the value yourself and pass the JSON, `setRawOption(key, converter.toClientModel(value, null))`, on `options()` or on `options().view(…)`. With several converters, use the one whose `supports(value)` returns true, as the previous version did. `setRawOption` passes a `JsonNode` on unchanged. Given a Java value, `setRawOption` converts it with Jackson, and the JSON can differ from what the converter built. `getRawOption` then returns that JSON, not the Java value |

- `getRawOption` returns an `Optional<JsonNode>` with the JSON the client gets, not the Java value. It only finds options set with `setRawOption` or in the initial options. An option with a field, such as `locale`, comes back empty, unless it was in the initial options, see [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#initial-options). Read such an option through the getter of its field. The time zone is the exception. `getRawOption("timeZone")` is always empty, so read it with `options().getTimeZone()`.
- `getOption(Option, true)` returned the value the client got. No method returns that value now. Read the getter of the field, or `getRawOption` for a raw option.
- Each map key of `setViewSpecificOptions` becomes one setter call or one `setRawOption` call.
- `view(…)` takes a `CalendarView`, not a view name. For a view name, pass the `CalendarViewImpl` constant of a built-in view or your `CustomCalendarView`. `calendar.lookupViewName(name)` returns the view as an `Optional`, which is empty for a view the calendar does not know.
- `lookupViewName` is also empty for a view type such as `"dayGrid"` or `"timeGrid"`, which `setViewSpecificOption(String, …)` accepted, unless your initial `views` contain it. Set the option on each view of that type instead, such as `CalendarViewImpl.TIME_GRID_DAY` and `CalendarViewImpl.TIME_GRID_WEEK`. You can also pass your own implementation of `CalendarView` whose `getClientSideValue()` returns the view type.

The [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-constants) section names the field of each former constant.

### Removed setters and getters

The typed setters and getters of the calendar are removed. Most of them were deprecated in the previous version, and most have a field on the options object. A callback that the previous version took as a `String` is now a `JsCallback`:

```java
// was: calendar.setTimezone(new Timezone(ZoneId.of("Europe/Berlin")));
calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));

// was: calendar.setEntryClassNamesCallback("function(arg) { return ['urgent']; }");
calendar.options().setEntryClass(JsCallback.of("function(arg) { return 'urgent'; }"));

// was: calendar.setSlotMinTime(LocalTime.of(8, 0));
calendar.options().setSlotMinTime(Duration.ofHours(8));
```

| Removed | Replacement |
|---|---|
| `FullCalendar(int entryLimit)` | `new FullCalendar()`, then `options().setDayMaxEntries(…)` |
| `setLocale(Locale)` | `options().setLocale(…)` |
| `getLocale()` | `options().getLocale()`, which returns a `LocaleValue`. See [Calendar locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#calendar-locale) |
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
| `setHeaderToolbar(Header)`, `setFooterToolbar(Footer)` | `options().setHeaderToolbar(…)`, `options().setFooterToolbar(…)` with a `ToolbarValue`, see the toolbar sample below |
| `setDragScrollActive(boolean)` | `options().setDragScroll(…)` |
| `setEntryDisplay(DisplayMode)` | `options().setEntryDisplay(…)` |
| `setEntryClassNamesCallback(String)` | `options().setEntryClass(JsCallback.of(…))`, returning a class name string. `setEntryClass(String)` takes class names, not JavaScript |
| `setEntryContentCallback(String)` | `options().setEntryContent(JsCallback.of(…))`. `setEntryContent(String)` takes plain text, not JavaScript |
| `setEntryDidMountCallback(String)` | `options().setEntryDidMount(JsCallback.of(…))`. Listeners from `addEntryNativeEventListener` are still merged into it |
| `setEntryWillUnmountCallback(String)` | `options().setEntryWillUnmount(JsCallback.of(…))` |

The toolbar model, such as `Header`, `Footer` and `HeaderFooterPart`, is deprecated and still compiles, but no setter takes it any more. Build a `ToolbarValue` instead:

```java
// was: calendar.setHeaderToolbar(new Header(…));
calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd("prev,next today", "title", ""));
```

The getters of the options object return `null` while their option is not set. The removed getters returned a fixed default instead. Unboxing a `null` `Boolean` throws a `NullPointerException`. Compare with the value that differs from the default, so that `null` counts as the default:

```java
// was: boolean weekends = calendar.getWeekends();
boolean weekends = !Boolean.FALSE.equals(calendar.options().getWeekends());
```

The removed getters returned these defaults:

- `true`:
  - `getFixedWeekCount`
  - `getEntryStartEditable`
  - `getEntryDurationEditable`
  - `getWeekends`
  - `getColumnHeader`
- `false`:
  - `getEntryResizableFromStart`

`getEditable` returned `true`, because the previous version set `editable` to `true` in the constructor. 8.0 no longer does, see [Dropped defaults](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#dropped-defaults). Since the library's default is `false`, compare with `true`:

```java
// was: boolean editable = calendar.getEditable();
boolean editable = Boolean.TRUE.equals(calendar.options().getEditable());
```

### Calendar locale

`calendar.getLocale()` no longer compiles outside a subclass of `FullCalendar`. The previous version overrode Vaadin's `Component.getLocale()` and returned the locale of the calendar. 8.0 no longer overrides it, and Vaadin's `Component.getLocale()` is `protected`. Read the locale of the calendar with `options().getLocale()`. It returns a `LocaleValue`, which is either a locale of the library (`LocaleValue.Code`) or a custom locale (`LocaleValue.Custom`). Both have `locale()`:

```java
// was: Locale locale = calendar.getLocale();
Locale locale = switch (calendar.options().getLocale()) {
    case LocaleValue.Code code -> code.locale();
    case LocaleValue.Custom custom -> custom.locale();
};
```

In a subclass of `FullCalendar`, `getLocale()` still compiles, but it returns the locale of the UI, not the locale of the calendar. Check such calls.

### Dropped defaults

The previous version set some options to its own values, which differ from the defaults of the library. 8.0 no longer sets them, so the defaults of the library apply. If your calendar relied on one of these values, set it yourself:

```java
calendar.options().setEditable(true);
calendar.options().setWeekNumbers(true);
calendar.options().setTableHeaderSticky(AutoBoolean.TRUE);
calendar.options().setFooterScrollbarSticky(AutoBoolean.TRUE);
```

| Option | Previous value | 8.0 |
|---|---|---|
| `editable` | `true` | not set. Entries cannot be dragged or resized, unless an entry allows it |
| `weekNumbers` | `true` | not set. No week numbers are shown |
| `tableHeaderSticky` | `true` | not set. The header sticks only while the calendar height is automatic |
| `footerScrollbarSticky` | `true` | not set. The scrollbar sticks only while the calendar height is automatic |

The previous version also called `setMaxEntriesPerDayUnlimited()` in the constructor. 8.0 sets no `dayMaxEntries`, and the library default is also "no limit", so nothing changes.

The time zone stays `UTC`, the header toolbar stays hidden, and the calendar still takes the full height of its parent. Your code needs no change for these.

### Changed imports of option types

These types moved from the package `org.vaadin.stefan.fullcalendar` to `org.vaadin.stefan.fullcalendar.option`. Change their imports:

- `BusinessHours`
- `CalendarLocale`
- `Direction`
- `DisplayMode`
- `JsCallback`
- `Timezone`
- `WeekNumberCalculation`

`RecurringTime` moved as well and is renamed, see [Recurring times and business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#recurring-times-and-business-hours). The resource column classes are renamed, see [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-columns).

### Deprecated JsonPropertyConverter

`JsonPropertyConverter` is deprecated, because no method of the add-on accepts it. If your code implements it, replace it with `JsonItemPropertyConverter`, which the `@JsonConverter` annotation of entry fields takes.

### Platform and client packages

If your application only uses the Java API of the add-on, its package dependencies need no change, because the add-on declares the packages of the library itself. Still check `updateSize()` and the `ResizeObserver` message below.

The core and the standard plugins of the library 7.1 ship as one package, `fullcalendar`, which is split into subpaths. The scheduler of the library ships as `fullcalendar-scheduler`.

If your own frontend code imports packages of the library, for example in custom views or plugins, replace `@fullcalendar/core` with `fullcalendar` and the view plugins with subpaths such as `fullcalendar/daygrid`. The rrule, google-calendar and icalendar plugins stay separate `@fullcalendar/*` packages. See the [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js).

```js
// was: import dayGridPlugin from '@fullcalendar/daygrid';
import dayGridPlugin from 'fullcalendar/daygrid';
```

If your frontend code imports `@fullcalendar/moment-timezone`, remove the import, because the library 7.1 resolves time zones itself. If it imports a formatting plugin, replace it:

| Previous package | 8.0 package |
|---|---|
| `@fullcalendar/moment` | `@fullcalendar/format-moment` |
| `@fullcalendar/luxon3` | `@fullcalendar/format-luxon3` |

If you import `@fullcalendar/luxon` or `@fullcalendar/luxon2`, there is no successor. Move to Luxon 3 and `@fullcalendar/format-luxon3`.

The previous version declared `moment`, `moment-timezone`, `@fullcalendar/moment` and `@fullcalendar/moment-timezone` for you, and 8.0 does not. Add the packages that your frontend code imports to your own dependencies.

The client element's `updateSize()` is removed, because the library 7.1 resizes itself. If you call it, for example with `calendar.getElement().callJsFunction("updateSize")`, remove the call.

If your error tracking reports the browser message `ResizeObserver loop completed with undelivered notifications`, filter it there. The message is harmless. The library 7.1 can trigger it with its own size observers when the layout around the calendar changes. The previous version suppressed the message on the whole page, and 8.0 no longer does.

## Option API

### Option values sent to the client

Object values that you pass to `options().setRawOption(…)`, the replacement of `setOption(String, …)`, are converted with Jackson. This includes values inside a collection or Map. Strings, numbers, booleans, `ClientSideValue` and `JsCallback` are not affected. The typed setters of the options object convert their values themselves.

The previous version used Jackson only for a value set with `setOption` on an attached calendar, and only until the calendar was detached and attached again. In all other cases it sent the `toString()` text of the object.

These objects now arrive in a different form:

- An object or record becomes a JSON object.
- A `Locale` uses a hyphen (`"de-DE"`, was `"de_DE"`).
- An object without getters arrives as an empty JSON object `{}`, even if it has a `toString()`.
- Date types change as well. A `java.util.Date` arrives as an ISO text such as `"1970-01-01T00:00:00.000Z"`, and a `ZonedDateTime` without its zone id, such as `"2026-01-02T10:00:00+01:00"`.

This affects you only if all of these are true:

- You now pass the value to `setRawOption`, as a replacement of `setOption(String, …)` or of a string key of `setViewSpecificOption` or `setViewSpecificOptions`.
- You set the value in the previous version in one of these ways:
  - while the calendar was not attached, also after a detach
  - on an attached calendar that was detached and attached again later
  - as a view-specific option, with `setViewSpecificOption` or `setViewSpecificOptions`
- The value is one of these:
  - an object of your own
  - a `Locale`, and your own JavaScript reads it

Otherwise the value arrives as before, and your code needs no change beyond the replacement in [Removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-option-methods).

If the object should arrive as text, pass the `String` instead, or let the class implement `ClientSideValue` and return the value from `getClientSideValue()`:

```java
// RoomLabel has a toString() but no getters. Set before attach, the previous version sent its text.
// 8.0 sends {}
// was: calendar.setOption("myOption", new RoomLabel("Room 4"));
calendar.options().setRawOption("myOption", new RoomLabel("Room 4").toString());
```

### Time serialization

A `LocalTime` or `LocalDateTime` that you pass to `setRawOption` now always arrives without seconds when the seconds are zero, for example `"10:00"`. The previous version sent the seconds (`"10:00:00"`) for an option set on an attached calendar. Other date types are listed under [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-values-sent-to-the-client).

If you set such an option on an attached calendar in the previous version and your own JavaScript reads the value as text and expects the seconds, pass the `String` you need:

```java
// was: calendar.setOption("myStartTime", LocalTime.of(10, 0));
calendar.options().setRawOption("myStartTime", "10:00:00");
```

### Options set to null

Passing `null` to a setter of the options object or to `setRawOption` removes the option, except the locale and the time zone, see below. The library then uses its own default again. Only options that the add-on has its own callback for, such as `eventClick`, get the add-on's callback back instead, see [Callbacks for options the add-on handles](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#callbacks-for-options-the-add-on-handles).

The previous version removed the option only on a calendar that was not attached. On an attached calendar, `setOption(option, null)` passed `null` on to the library as the value of the option. The library could treat that `null` differently from an option that is not set.

This affects you only if you set an option to `null` on an attached calendar and relied on the library reading that `null`. 8.0 can no longer pass `null` to the library, so set a value that has the effect you relied on.

If you did not rely on it, pass `null` to the setter of the field, or call `setRawOption(key, null)` for an option without a field. Both remove the option:

```java
// was: calendar.setOption(Option.SLOT_MIN_TIME, null);
calendar.options().setSlotMinTime((Duration) null); // the cast picks one of the overloads
```

The locale and the time zone cannot be removed. A null locale or time zone passed to `options().setLocale(…)` or `options().setTimeZone(…)` throws a `NullPointerException`. If you called `setOption(Option.LOCALE, null)` or `setOption(Option.TIMEZONE, null)`, set the value you want instead, for example the initial value:

```java
// was: calendar.setOption(Option.LOCALE, null);
calendar.options().setLocale(CalendarLocale.getDefaultLocale());

// was: calendar.setOption(Option.TIMEZONE, null);
calendar.options().setTimeZone(Timezone.UTC);
```

See [Removing an option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removing-an-option) in the release notes.

### Initial options

An option in the initial options of `new FullCalendar(ObjectNode)` or `new FullCalendarScheduler(ObjectNode)` is now handled like an option set with `setRawOption`. It wins over the field of the options object with the same name, so the setter of that field does not change what the client gets while the key is in the initial options. In the previous version, `setOption` on an attached calendar replaced an initial option.

This affects you if you change an option later that is also in your initial options. Change it with `setRawOption`, or remove the key from the initial options and use the setter of the field:

```java
FullCalendar calendar = new FullCalendar(JsonNodeFactory.instance.objectNode().put("weekends", false));

// later, on the attached calendar
// was: calendar.setOption(Option.WEEKENDS, true);
calendar.options().setRawOption("weekends", true);
```

The getters of the options object do not see an option from the initial options. The field keeps its own value, so `options().getWeekends()` returns `null` in the sample above, and `options().getLocale()` returns the default locale as a `LocaleValue` even if the initial options contain a locale. Read such an option with `getRawOption`:

```java
Optional<JsonNode> weekends = calendar.options().getRawOption("weekends");
```

The time zone and the views are the exceptions. A `timeZone` in the initial options sets the field, so `options().setTimeZone(…)` changes it later, see [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-zone-option). The entries of `views` register custom views and do not become raw options. Change their options with `options().view(…)`, whose values win over the initial `views` entry.

Otherwise your code needs no change.

### Callbacks for options the add-on handles

The add-on has its own callback for some options of the library, such as `eventClick`, `dateClick` and `datesSet`. These callbacks send the server events, such as `EntryClickedEvent`. A callback of yours for such an option, set with `setRawOption` or in the initial options, now replaces the add-on's callback, also when you set it before the calendar is attached. The server then no longer gets the matching event.

In the previous version, the add-on replaced such a callback with its own when the calendar was attached. Only a callback set on an attached calendar replaced the add-on's.

This affects you if you set such a callback before attach or in the initial options. Your callback now runs, and the server no longer gets the event. If the server needs the event, remove the callback and handle the event with a listener on the server. For `navLinkDayClick`, `navLinkWeekClick` and `viewDidMount`, use the setter of the field instead. It runs your callback after the add-on's:

```java
// was: calendar.setOption("viewDidMount", JsCallback.of("function(info) { … }"));
calendar.options().setViewDidMount(JsCallback.of("function(info) { … }"));
```

The `moreLinkClick` option always keeps the add-on's callback, see [More link click event](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#more-link-click-event).

Otherwise your code needs no change.

### More link click event

`MoreLinkClickedEvent` now also fires when the `moreLinkClick` option is a callback, set with `options().setMoreLinkClick(JsCallback.of(…))` or as a raw option. If you set such a callback and also added a `MoreLinkClickedEvent` listener, the listener now runs too. Make sure it does not repeat what your callback does.

The `moreLinkClick` option also takes effect now when you set it before the calendar is attached. The previous version replaced such a value with its own callback. If you set it before attach, check that its value does what you want.

### Time zone option

`options().setTimeZone(…)` takes a `Timezone`. If you passed a zone id as a string to `setOption(Option.TIMEZONE, …)`, create the `Timezone` from the zone id. `"local"` becomes `Timezone.LOCAL`:

```java
// was: calendar.setOption(Option.TIMEZONE, "Europe/Berlin");
calendar.options().setTimeZone(new Timezone(ZoneId.of("Europe/Berlin")));
```

The time zone cannot be a raw option. `setRawOption("timeZone", …)` throws an `IllegalArgumentException`. Use `setTimeZone` instead.

If the initial options of `new FullCalendar(ObjectNode)` or `new FullCalendarScheduler(ObjectNode)` contain a `timeZone` that is neither a Java time zone id nor `"local"`, the constructor now throws an `IllegalArgumentException`. The previous version passed the string on to the client. Set a zone id such as `"Europe/Berlin"` in the initial options instead.

### Default locale

`new FullCalendar()` and `new FullCalendarScheduler()` now set `CalendarLocale.getDefaultLocale()` as the `locale` option. In the previous version, they set no locale, so the calendar showed English, the default of the library.

The default locale is the locale of the Java VM if the calendar supports it, for example `de_AT` or `pt_BR`. If the calendar supports only the language of that locale, it is that language, for example `fr` for `fr_FR`. Otherwise it is English. `CalendarLocale.setDefault` replaces it.

If you use one of these constructors and set no locale, the language or date format of the calendar changes, unless the default locale is `CalendarLocale.ENGLISH`. To keep English, set the locale:

```java
FullCalendar calendar = new FullCalendar();
calendar.options().setLocale(Locale.ENGLISH); // the previous version showed English without this line
```

To keep English for all calendars, call `CalendarLocale.setDefault(CalendarLocale.ENGLISH)` once at startup instead.

In the previous version, the calendar already used the default locale if you created it in one of these ways:

- with initial options that contain no locale, `new FullCalendar(ObjectNode)` or `new FullCalendarScheduler(ObjectNode)`
- with the removed `entryLimit` constructor

That default now falls back to the language of the Java VM locale, so on a Java VM with `fr_FR`, `es_ES` or `it_IT` the calendar shows French, Spanish or Italian instead of English.

To keep English, set the locale with `options().setLocale(…)` or in the initial options. A locale in the initial options wins over `options().setLocale(…)`, see [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#initial-options).

If you set a locale yourself in the previous version, with `setOption(Option.LOCALE, …)`, the builder's `withAutoBrowserLocale()` or in the initial options, the locale needs no further change after you replace those calls, see [Removed option methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-option-methods) and [Removed FullCalendarBuilder](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-fullcalendarbuilder).

## Option constants

### Option renames

The constants of `Option` and `SchedulerOption` follow the option names of the library 7.1. Where the library only renamed an option, the 8.0 constant has the new name.

The old constant stays as a deprecated alias for the same option, so your code compiles after the import change of step 1. Replacing the alias is optional for now ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)). The aliases will be removed in a future major version.

```java
// was: calendar.setOption(Option.SLOT_LABEL_FORMAT, "HH:mm");
calendar.setOption(Option.SLOT_HEADER_FORMAT, "HH:mm");
```

The aliases of the class name options, such as `Option.ENTRY_CLASS_NAMES`, compile as well, but their value has to be a string now. See [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string).

| Previous constant | 8.0 constant | Note |
|---|---|---|
| `Option.DAY_CELL_CLASS_NAMES` | `Option.DAY_CELL_CLASS` | Takes a class name string. Applies to day grid cells, the all-day section of time grid views and the popover body. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks) |
| `Option.DAY_CELL_CONTENT` | `Option.DAY_CELL_TOP_CONTENT` | Applies to day grid cells only. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks) |
| `Option.DAY_HEADER_CLASS_NAMES` | `Option.DAY_HEADER_CLASS` | Takes a class name string. Also applies to the popover header, but not to the list view. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks) |
| `Option.DAY_POPOVER_FORMAT` | `Option.POPOVER_FORMAT` | |
| `Option.ENTRY_CLASS_NAMES` | `Option.ENTRY_CLASS` | Takes a class name string |
| `Option.ENTRY_TEXT_COLOR` | `Option.ENTRY_CONTRAST_COLOR` | |
| `Option.LIST_DAY_SIDE_FORMAT` | `Option.LIST_DAY_ALT_FORMAT` | |
| `Option.MORE_LINK_CLASS_NAMES` | `Option.MORE_LINK_CLASS` | Takes a class name string |
| `Option.MULTI_MONTH_MIN_WIDTH` | `Option.SINGLE_MONTH_MIN_WIDTH` | The width now includes the padding of the month |
| `Option.MULTI_MONTH_TITLE_FORMAT` | `Option.SINGLE_MONTH_TITLE_FORMAT` | |
| `Option.NO_ENTRIES_CLASS_NAMES` | `Option.NO_ENTRIES_CLASS` | Takes a class name string |
| `Option.SLOT_LABEL_CLASS_NAMES` | `Option.SLOT_HEADER_CLASS` | Takes a class name string |
| `Option.SLOT_LABEL_CONTENT` | `Option.SLOT_HEADER_CONTENT` | |
| `Option.SLOT_LABEL_DID_MOUNT` | `Option.SLOT_HEADER_DID_MOUNT` | |
| `Option.SLOT_LABEL_FORMAT` | `Option.SLOT_HEADER_FORMAT` | |
| `Option.SLOT_LABEL_INTERVAL` | `Option.SLOT_HEADER_INTERVAL` | |
| `Option.SLOT_LABEL_WILL_UNMOUNT` | `Option.SLOT_HEADER_WILL_UNMOUNT` | |
| `Option.SLOT_LANE_CLASS_NAMES` | `Option.SLOT_LANE_CLASS` | Takes a class name string |
| `Option.STICKY_FOOTER_SCROLLBAR` | `Option.FOOTER_SCROLLBAR_STICKY` | |
| `Option.STICKY_HEADER_DATES` | `Option.TABLE_HEADER_STICKY` | The day headings of the list view are always sticky now |
| `Option.VIEW_CLASS_NAMES` | `Option.VIEW_CLASS` | Takes a class name string |
| `Option.WEEK_TEXT` | `Option.WEEK_TEXT_SHORT` | |

The renamed constants of `SchedulerOption` are listed under [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options). `Option.COLUMN_HEADER`, which 7.3 deprecated, is removed. Use `Option.DAY_HEADERS`. The other constants that 7.3 renamed, such as `Option.MAX_ENTRIES_PER_DAY`, are in the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#renamed-option-constants).

### Options set with a string key

The deprecated aliases cover only code that uses a constant. The add-on does not translate an option name that you write as a string. The library 7.1 ignores an option with an old name and logs `FullCalendar: Unknown option` with the name in the browser console. After the upgrade, check the console for this message.

Check the places where you write option names yourself:

- `setOption` and `setViewSpecificOption` with a string key
- the map keys of `setViewSpecificOptions`
- the initial options of the `FullCalendar(ObjectNode)` or `FullCalendarScheduler(ObjectNode)` constructor
- the settings of a custom view

The tables under [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-renames), [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks), [Removed options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-options) and [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options) show what to rename or remove. They list the Java constants, not the option names that you write as a string. The library name of an `ENTRY_*` constant uses `event`, for example `eventClass` for `Option.ENTRY_CLASS`. The [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js) lists the old and new library names.

```java
// was: calendar.setOption("slotLabelFormat", "HH:mm");
calendar.setOption("slotHeaderFormat", "HH:mm");
```

The library also renamed some properties of the `info` object that callbacks receive. If a `JsCallback` of yours reads such a property, check it against the [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js).

### Class name options take a string

The library 7.1 renamed every `*ClassNames` option to `*Class`. These options take a single string of space-separated class names, or a callback that returns one. The library ignores an array and logs a warning in the browser console. So a callback that returned `['a', 'b']` in the previous version has to return `'a b'`:

```java
// was: calendar.setOption(Option.ENTRY_CLASS_NAMES, JsCallback.of("function(arg) { return ['urgent', 'large']; }"));
calendar.setOption(Option.ENTRY_CLASS, JsCallback.of("function(arg) { return 'urgent large'; }"));

// a plain string needs no callback
calendar.setOption(Option.DAY_HEADER_CLASS, "my-header");
```

### Split render hooks

The library 7.1 split some render hooks by the part of the view they render. The constants of the now indicator, week number and all-day hooks are removed. Use the constant for the part you styled:

```java
// was: calendar.setOption(Option.NOW_INDICATOR_CLASS_NAMES, "my-now");
calendar.setOption(Option.NOW_INDICATOR_LINE_CLASS, "my-now");
```

| Previous constants | Part of the view | 8.0 constants |
|---|---|---|
| `Option.NOW_INDICATOR_CLASS_NAMES`, `NOW_INDICATOR_CONTENT`, `NOW_INDICATOR_DID_MOUNT`, `NOW_INDICATOR_WILL_UNMOUNT` | arrow in the time axis (where `info.isAxis` was `true`) | `Option.NOW_INDICATOR_HEADER_CLASS` and the other `NOW_INDICATOR_HEADER_*` hooks |
| | line across the day | `Option.NOW_INDICATOR_LINE_CLASS` and the other `NOW_INDICATOR_LINE_*` hooks |
| `Option.WEEK_NUMBER_CLASS_NAMES`, `WEEK_NUMBER_CONTENT`, `WEEK_NUMBER_DID_MOUNT`, `WEEK_NUMBER_WILL_UNMOUNT` | day grid views | `Option.INLINE_WEEK_NUMBER_CLASS` and the other `INLINE_WEEK_NUMBER_*` hooks |
| | time grid views | `Option.WEEK_NUMBER_HEADER_CLASS` and the other `WEEK_NUMBER_HEADER_*` hooks |
| `Option.ALL_DAY_CLASS_NAMES`, `ALL_DAY_CONTENT`, `ALL_DAY_DID_MOUNT`, `ALL_DAY_WILL_UNMOUNT` | all-day header of time grid views | `Option.ALL_DAY_HEADER_CLASS` and the other `ALL_DAY_HEADER_*` hooks |
| | "all-day" text of an entry in the list view | the entry render hooks, such as `ENTRY_CONTENT` |

The day cell and day header hooks stay, but cover fewer parts of the view. `DAY_CELL_CLASS_NAMES`, `DAY_CELL_CONTENT` and `DAY_HEADER_CLASS_NAMES` are renamed as listed under [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-renames). The others, such as `DAY_CELL_DID_MOUNT` and `DAY_HEADER_CONTENT`, keep their names. If your hooks styled one of the parts they no longer cover, add the hooks of that part:

| Previous constants | No longer covers | Add |
|---|---|---|
| `Option.DAY_CELL_CLASS_NAMES`, `DAY_CELL_CONTENT`, `DAY_CELL_DID_MOUNT`, `DAY_CELL_WILL_UNMOUNT` | day columns of time grid views | `Option.DAY_LANE_CLASS`, `DAY_LANE_DID_MOUNT` and `DAY_LANE_WILL_UNMOUNT`. There is no content hook |
| `Option.DAY_HEADER_CLASS_NAMES`, `DAY_HEADER_CONTENT`, `DAY_HEADER_DID_MOUNT`, `DAY_HEADER_WILL_UNMOUNT` | day headings of the list view | `Option.LIST_DAY_HEADER_CLASS` and the other `LIST_DAY_HEADER_*` hooks. `LIST_DAY_HEADER_CONTENT` is called once per text of the heading, with `info.level` 0 for the `LIST_DAY_FORMAT` text and 1 for the `LIST_DAY_ALT_FORMAT` text |

```java
// Option.DAY_CELL_CLASS_NAMES also covered the day columns of time grid views
// was: calendar.setOption(Option.DAY_CELL_CLASS_NAMES, "my-day");
calendar.setOption(Option.DAY_CELL_CLASS, "my-day");
calendar.setOption(Option.DAY_LANE_CLASS, "my-day"); // the day columns of time grid views
```

If you styled background entries with the entry render hooks, such as `ENTRY_CLASS` and `ENTRY_CONTENT`, use the hooks of background entries instead, such as `Option.BACKGROUND_ENTRY_CLASS`. The entry render hooks no longer apply to background entries:

```java
// Option.ENTRY_CLASS_NAMES also covered background entries
// was: calendar.setOption(Option.ENTRY_CLASS_NAMES, "holiday");
calendar.setOption(Option.BACKGROUND_ENTRY_CLASS, "holiday");
```

### Removed options

These options have no direct successor in the library 7.1, so their constants are removed:

| Previous constant | What to do |
|---|---|
| `Option.ENTRY_BACKGROUND_COLOR`, `Option.ENTRY_BORDER_COLOR` | Use `Option.ENTRY_COLOR`, because the library 7.1 has one entry color. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors) |
| `Option.NATIVE_TOOLBAR_BUTTON_HINTS` | Use `Option.TODAY_HINT`, `Option.PREV_HINT` and `Option.NEXT_HINT`, one string each. View buttons keep using `Option.VIEW_HINT`. The library 7.1 sets the hint as `aria-label`, not as `title` |
| `Option.NATIVE_TOOLBAR_BUTTON_TEXT` | Use `Option.BUTTONS`, with one map per button: `setOption(Option.BUTTONS, Map.of("today", Map.of("text", "Heute")))`. The locale provides the default texts |
| `Option.NATIVE_TOOLBAR_DEFAULT_RANGE_SEPARATOR`, `Option.NATIVE_TOOLBAR_TITLE_RANGE_SEPARATOR` | Remove. The `Intl` API of the browser formats date ranges now |
| `Option.FIXED_MIRROR_PARENT` | Remove. The dragged entry is always attached to `<body>` |
| `Option.SLOT_LANE_CONTENT` | Remove. Slot lanes have no content hook anymore |
| `Option.TIME_HINT`, `Option.ENTRY_HINT` | Remove. The list view no longer renders the table headers that these options labeled |
| `Option.CONTENT_SECURITY_POLICY`, `Option.DRAG_SCROLL_ELS` | Remove. The library 7.1 does not read these options |

## Entries

### Entry and entry source colors

The library 7.1 has one entry color and a contrast color for the text on it. The separate background and border colors are removed.

The text color methods are deprecated aliases of the contrast color methods, so replacing them is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)).

```java
// was: entry.setBackgroundColor("#d33");
entry.setColor("#d33");
```

| Removed or deprecated | Replacement |
|---|---|
| `Entry.setBackgroundColor(String)`, `getBackgroundColor()`, `setBorderColor(String)`, `getBorderColor()` (removed) | `setColor(String)`, `getColor()` |
| `Entry.setTextColor(String)`, `getTextColor()` (deprecated) | `setContrastColor(String)`, `getContrastColor()` |
| `RemoteEntrySource.withBackgroundColor(String)`, `withBorderColor(String)` (removed) | `withColor(String)` |
| `RemoteEntrySource.withTextColor(String)` (deprecated) | `withContrastColor(String)` |

If your own CSS reads the colors of an entry, for example with `var(--fc-event-bg-color)`, read them from the CSS variables `--fc-event-color` and `--fc-event-contrast-color`, which the library sets on the element of each entry. For reading, they replace the variables of the library 6.1, `--fc-event-bg-color`, `--fc-event-border-color` and `--fc-event-text-color`. To set the colors with CSS, see [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#theme-variables).

Where the color shows depends on the FullCalendar theme in use. See [Custom themes](https://fullcalendar.io/docs/custom-themes#event-colors) in the docs of the library.

If you used `setBorderColor` with a color different from the background color, style the border with CSS. Add a class name to the entry and set the border color in your CSS. `fc-event` is one of the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes):

```java
entry.addClassNames("important");
```

```css
.fc-event.important {
    border-left: 4px solid #a00;
}
```

### Entry recurrence

An entry repeats either through the basic recurrence or through an `RRule`. The basic recurrence is the days of the week, the start and end date and the start and end time, set with the `setRecurring…` setters other than `setRecurringDuration`. If you set both kinds on one entry, the later call now removes the other kind, so set only one:

- `setRRule` with a rule removes the basic recurrence.
- Each setter of the basic recurrence, called with a value, removes the `RRule`, including its excluded dates and rules.
- The recurring duration applies to both and is kept.

```java
entry.setRRule(rule);
entry.setRecurringDaysOfWeek(DayOfWeek.MONDAY); // removes the RRule set before
```

The methods that combined the recurring date and time into a `LocalDateTime` are removed. See [Removed entry and event methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-entry-and-event-methods).

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`, and `getRecurringDuration` returns one. Replace the `String` with a `Duration`:

```java
// was: entry.setRecurringDuration("48:00:00");
entry.setRecurringDuration(Duration.ofHours(48));
```

### Removed entry and event methods

These methods were deprecated in the previous version or earlier, and 8.0 removes them:

| Removed | Replacement |
|---|---|
| `Entry.assignClassName(String)`, `assignClassNames(String...)` | `addClassNames(String...)` |
| `Entry.assignClassNames(Collection)` | `addClassNames(Collection)` |
| `Entry.unassignClassName(String)`, `unassignClassNames(String...)` | `removeClassNames(String...)` |
| `Entry.unassignClassNames(Collection)` | `removeClassNames(Collection)` |
| `Entry.unassignAllClassNames()` | `removeClassNames()` |
| `EntryDataEvent.createCopyBasedOnChanges()` | `getChangesAsEntry()`, or `getDetailsAsEntry()` on [events without a change](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-events-without-a-change) |
| `ViewRenderEvent.getName()` | `getViewName()` |

```java
// was: entry.assignClassNames("urgent");
entry.addClassNames("urgent");
```

8.0 also removes the methods that combined the recurring date and time into a `LocalDateTime`, because the date and the time apply independently. The previous version did not deprecate them. If you call one of them, set the date and the time separately:

```java
// was: entry.setRecurringStart(LocalDateTime.of(2025, 3, 1, 9, 0));
entry.setRecurringStartDate(LocalDate.of(2025, 3, 1));
entry.setRecurringStartTime(LocalTime.of(9, 0));
```

| Removed | Replacement |
|---|---|
| `Entry.setRecurringStart(LocalDateTime)` | `setRecurringStartDate(LocalDate)` and `setRecurringStartTime(LocalTime)` |
| `Entry.setRecurringEnd(LocalDateTime)` | `setRecurringEndDate(LocalDate)` and `setRecurringEndTime(LocalTime)` |
| `Entry.getRecurringStart()` | `getRecurringStartDate()` and `getRecurringStartTime()` |
| `Entry.getRecurringEnd()` | `getRecurringEndDate()` and `getRecurringEndTime()`. The removed method returned 23:59:59 when no end time was set |
| `Entry.clearRecurringStart()` | `setRecurringStartDate(null)` and `setRecurringStartTime((LocalTime) null)` |
| `Entry.clearRecurringEnd()` | `setRecurringEndDate(null)` and `setRecurringEndTime((LocalTime) null)` |

8.0 also removes `Entry.isKnownToTheClient()` and `setKnownToTheClient(boolean)` without a replacement. The previous version did not deprecate them. The calendar set this flag on every fetch, and the add-on no longer reads it. If you call one of them, remove the call.

### Entry constraints

The constraint of an entry and of a remote entry source takes a `ConstraintValue`, like the constraint of the calendar. `Entry.getConstraint()` returns a `ConstraintValue` instead of an `Object`, and `RemoteEntrySource.getConstraint()` one instead of a `String`. If your code reads the constraint, change the type you assign it to.

The old setters are deprecated, because `ConstraintValue` covers all their forms. A call of `withConstraint(null)` on a source now needs a cast, `withConstraint((ConstraintValue) null)`.

```java
// was: entry.setConstraint("businessHours");
entry.setConstraint(ConstraintValue.BUSINESS_HOURS);
```

| Deprecated | Replacement |
|---|---|
| `Entry.setConstraint(String)` with a group id | `setConstraint(ConstraintValue.ofGroupId(…))` |
| `Entry.setConstraint(String)` with `"businessHours"`, `setConstraintToBusinessHours()` | `setConstraint(ConstraintValue.BUSINESS_HOURS)` |
| `Entry.setConstraint(BusinessHours)` | `setConstraint(ConstraintValue.ofWindows(…))` |
| `RemoteEntrySource.withConstraint(String)` | `withConstraint(ConstraintValue.ofGroupId(…))` or `withConstraint(ConstraintValue.BUSINESS_HOURS)` |

### Entry events without a change

`applyChangesOnEntry()` is now only available on the events that carry a change. These are the subclasses of `EntryChangedEvent`, such as `EntryDroppedEvent`, `EntryResizedEvent` and `EntryDroppedSchedulerEvent`. The other entry events, such as `EntryClickedEvent` or the drag start and stop events, no longer offer it, because they carry no change. If you call it on one of them, remove the call. To read the values of such an event, use `getDetailsAsEntry()` as shown below.

On the events without a change, `getChangesAsEntry()` is deprecated. Use `getDetailsAsEntry()` instead. It returns the same as `getChangesAsEntry()`: a copy of the entry with the values the browser sent with the event, for example the start and end of a clicked occurrence:

```java
// was: Entry clicked = event.getChangesAsEntry();
Entry clicked = event.getDetailsAsEntry();
```

On `EntryDroppedEvent` and `EntryResizedEvent`, `getChangesAsEntry()` stays as it is.

If a subclass of `FullCalendar` passes an entry event that is not an `EntryChangedEvent` to the protected `addAutoRevertAwareListener`, that call no longer compiles. The method now accepts only subclasses of `EntryChangedEvent`. Register such a listener with `addListener` instead.

### Drops without entry data

A `Draggable` without entry data, that is without an `Entry` and without an entry data callback, no longer fires an `EntryReceiveEvent`. Its drop fires only the `DropEvent`. If you reacted to such drops in an `EntryReceiveEvent` listener, move that code to a `DropEvent` listener:

```java
// was: calendar.addEntryReceiveListener(event -> openDialog(event.getEntry().getStart()));
calendar.addDropListener(event -> openDialog(event.getDateTime()));
```

A `Draggable` with entry data fires both events as before.

### Entries hold no calendar

An entry no longer refers to its calendar. The methods that converted a time with the calendar's time zone now take the time zone as a parameter.

In the previous version, the methods without a time zone parameter used UTC until the entry belonged to a calendar. Code that called them on a new entry got UTC times. When it passes the time zone, the code gets the times in that zone. If your code corrected for the UTC times, remove the correction, or pass `Timezone.UTC` to keep them.

Pass the calendar's time zone, `calendar.options().getTimeZone()`:

```java
Timezone timezone = calendar.options().getTimeZone();

// was: entry.setStartWithOffset(value);
entry.setStartWithOffset(value, timezone);
```

| Removed | Replacement |
|---|---|
| `Entry.getStartWithOffset()`, `getEndWithOffset()` | `getStartWithOffset(timezone)`, `getEndWithOffset(timezone)` |
| `Entry.setStartWithOffset(LocalDateTime)`, `setEndWithOffset(LocalDateTime)` | `setStartWithOffset(value, timezone)`, `setEndWithOffset(value, timezone)` |
| `Entry.getStartWithTimezone()`, `getEndWithTimezone()` | `getStartWithTimezone(timezone)`, `getEndWithTimezone(timezone)` |
| `Entry.getStartTimezone()`, `getEndTimezone()` | `calendar.options().getTimeZone()` |
| `Entry.getCalendar()` | none. In an event listener, `event.getSource()` returns the calendar |
| `Entry.setCalendar(FullCalendar)` | none, remove the call |

### Display mode of entries

An entry without a display mode now follows the `entryDisplay` option of the calendar:

- `Entry.getDisplayMode()` returns `null` while no display mode is set. It returned `DisplayMode.AUTO` before.
- `setDisplayMode(null)` removes the display mode of the entry. It set `AUTO` before.
- An entry set to `AUTO` keeps `AUTO`, even if the calendar sets another `entryDisplay`.
- `DisplayMode.NONE` hides the entry now. Before, the entry stayed visible. A hidden entry is still sent to the browser with all its data, so do not use it to hide data from a user. If you set `NONE` and expect the entry to stay visible, remove the call.

If your code compares the display mode with `AUTO`, check for `null` as well:

```java
// was: if (entry.getDisplayMode() == DisplayMode.AUTO) { … }
if (entry.getDisplayMode() == null || entry.getDisplayMode() == DisplayMode.AUTO) { … }
```

### Recurring times and business hours

`RecurringTime` is renamed to `ExtendedLocalTime` and is in the package `org.vaadin.stefan.fullcalendar.option` now. Its methods stay the same. `Entry.getRecurringStartTime()` and `getRecurringEndTime()` return it, and the setters take it or a `LocalTime`. A `null` argument still needs a cast, such as `setRecurringStartTime((LocalTime) null)`.

`BusinessHours.getStart()` and `getEnd()` return an `ExtendedLocalTime` instead of a `LocalTime`. The end of the day is `ExtendedLocalTime.of(24)`, 24:00. It was `LocalTime.MAX` before. An end may also run past midnight, such as `hours.end(26)` for 2:00 on the next day. `end(LocalTime.MAX)` still means 24:00.

Code that reads the times changes like this:

```java
// was: boolean endsAtMidnight = hours.getEnd().equals(LocalTime.MAX);
boolean endsAtMidnight = hours.getEnd().equals(ExtendedLocalTime.of(24));

// was: LocalTime start = hours.getStart();
LocalTime start = hours.getStart().toLocalTime();
```

`toLocalTime()` throws for 24:00 and later, because `LocalTime` cannot hold these times.

### Years and months of a `Delta`

A `Delta` has no years and months anymore. 8.0 removes:

- the six-argument constructor. Use `new Delta(days, hours, minutes, seconds)` or `Delta.builder()` without years and months.
- `Delta.builder().years(…)` and `months(…)`. To shift a date by years or months, use `java.time`, see [Years and months of a `Delta`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#years-and-months-of-a-delta) in the 7.2 to 7.3 guide.
- `getYears()` and `getMonths()`. For the delta of a drop or resize, they always returned 0. Remove the calls.

### In-memory entry provider

`InMemoryEntryProvider` works like the `ListDataProvider` of Vaadin now. It holds the collection you pass to the constructor or to `setItems`, and `getItems()` returns that collection itself. Change the collection, then call `refreshAll()`:

```java
InMemoryEntryProvider<Entry> provider = calendar.getEntryProvider().asInMemory();

// was: provider.addEntry(entry);
provider.getItems().add(entry);
provider.refreshAll();
```

| Removed | Replacement |
|---|---|
| `addEntry(entry)`, `addEntries(…)` | `getItems().add(entry)`, `getItems().addAll(…)`, or `setItems(…)` for a whole set |
| `removeEntry(entry)`, `removeEntries(…)` | `getItems().remove(entry)`, `getItems().removeAll(…)` |
| `removeAllEntries()` | `getItems().clear()` |
| `updateEntries(entries)` | `refreshAll()`, or `refreshItem(entry)` for each entry |
| `getEntryById(id)` | `fetchById(id)` |
| `onEntryAdd`, `onEntryRemove`, `onEntryUpdate` | none. Run your code where you change the collection, or write a [custom entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#custom-entry-provider) |
| `EntryProvider.inMemoryFrom(Iterable)`, `InMemoryEntryProvider.from(Iterable)`, `new InMemoryEntryProvider(Iterable)` | the same with a `Collection` |

Some code compiles but behaves differently:

- `new InMemoryEntryProvider<>(collection)`, `InMemoryEntryProvider.from(collection)` and `EntryProvider.inMemoryFrom(collection)` keep the given collection. The previous version copied the entries, so later changes to your list did not reach the calendar. Now they do, after the next `refreshAll()`. If your code changes the list afterwards for other purposes, pass a copy, such as `new ArrayList<>(entries)`.
- The previous version ignored an entry whose id was already in the entry provider. Now two entries with the same id in the collection make the next fetch throw an `IllegalStateException`. If your code may add an entry whose id is already in the collection, check `getItems()` for that id first.
- Once the entry provider has looked up entries, for example when the calendar fetched them, `fetchById`, `refreshItem` and `getEntries` see added or removed entries only after `refreshAll()`. Before the first lookup, they see the collection directly. Call `refreshAll()` after each change to the collection.

### Entry providers hold no calendar

An entry provider no longer keeps the calendar it is set on, so one instance can serve several calendars. In the previous version, setting it on a second calendar threw an `UnsupportedOperationException` while another calendar used it.

`EntryProvider.setCalendar(FullCalendar)` and `AbstractEntryProvider.getCalendar()` are removed. This affects code that calls one of them and a custom entry provider that implements `setCalendar`. Code with `@Override` no longer compiles. Without `@Override`, it compiles, but the calendar no longer calls the method:

- Remove the call or the method.
- If your code needs the calendar, keep it yourself, for example in a field your entry provider gets through its constructor.

Other code needs no change. In the previous version, the calendar called `setCalendar` itself.

### Custom properties become extended props

7.3 deprecated the custom property API, and 8.0 removes it. The removal includes `Entry.getDescription()`, `setDescription(String)` and `Entry.EntryCustomProperties` with its `DESCRIPTION` key. Replace the custom property calls with extended props, as described in the 7.3 guide under [Custom properties to extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-to-extended-props).

**Change the Java calls and the JavaScript that reads the values together.** A custom property and an extended prop are stored apart, so JavaScript that reads a custom property does not find an extended prop. Search your Java code for `CustomProperty` and `EntryCustomProperties`, and your JavaScript callbacks for `getCustomProperty`.

The add-on no longer adds `getCustomProperty` to the entry objects of the library. A JavaScript callback reads an extended prop as `info.event.extendedProps.<key>`. This works in every entry render hook and plugin, including the hooks that the library 7.1 split. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks).

```java
calendar.options().setEntryDidMount(JsCallback.of(
        // was: "info => info.el.title = info.event.getCustomProperty('department', '')"
        "info => info.el.title = info.event.extendedProps.department ?? ''"));
```

| Removed JavaScript | Replacement |
|---|---|
| `info.event.getCustomProperty(key, defaultValue)` | `info.event.extendedProps[key] ?? defaultValue` |
| `FullCalendar.getCustomProperty(event, key, defaultValue)` | `event.extendedProps[key] ?? defaultValue` |
| `FullCalendar.setCustomProperty(event, key, value)` | `event.setExtendedProp(key, value)` of the library. It stores the value as an extended prop of its own, not under `customProperties`, and renders the entry again |

### Removed client-side event sources

7.3 renamed the client-side event sources to remote entry sources, together with their methods and event classes. 8.0 removes the old names. If you still use them, replace them. Examples are `ClientSideEventSource`, `addClientSideEventSource` and `ExternalEntryDroppedEvent`. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) has the table of the old and the new names.

### Renamed refresh methods

Two methods of the calendar now use the word *refresh*, like the methods of the entry providers. The old names are removed. Replace them:

| Removed | Replacement |
|---|---|
| `refetchEvents()` | `refreshAllEntries()` |
| `refetchRemoteEntrySource(String)` | `refreshRemoteEntrySource(String)` |

## Theming and CSS

The library 7.1 renders different HTML and class names and ships its styling as themes. If your application styles the calendar, check this section.

If your CSS targets `fc-*` class names, check your selectors against [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes). The add-on adds the class names listed there to the elements the library renders, the popover and the dragged entry included. CSS that targets these classes keeps working.

CSS that targets any other `fc-*` class, or that depends on the former DOM structure (`td`, `.fc-daygrid-day-frame`, `> a`), has to move to the stable class names or to the [class name options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string):

```java
calendar.setOption(Option.DAY_CELL_CLASS, "my-day");
```

```css
/* was: .fc-daygrid-day-frame { background: #eee; } */
.my-day {
    background: #eee;
}
```

### Removed theme variants

`FullCalendarVariant` is removed, and `FullCalendar` no longer implements `HasTheme`, because FullCalendar themes replace theme variants. `FullCalendar` no longer has the theme variant methods or the `HasTheme` methods. The table names their replacements.

| Previous version | 8.0 |
|---|---|
| `addThemeVariants(FullCalendarVariant.VAADIN)` | nothing, because the FullCalendar Vaadin theme is the default |
| `removeThemeVariants(FullCalendarVariant.VAADIN)` | `setTheme(FullCalendarTheme.CLASSIC)`, the classic theme of the library, or any other FullCalendar theme |
| `hasThemeVariant(FullCalendarVariant.VAADIN)` | `FullCalendarTheme.VAADIN.equals(getTheme())` |
| `addThemeName("my-look")` and CSS on `[theme~="my-look"]` | `addClassName("my-look")` and CSS on `.my-look` |

The calendar element has no `theme` attribute anymore. Rewrite selectors such as `vaadin-full-calendar[theme~="vaadin"]` to one of these:

- the element name `vaadin-full-calendar`
- a class you add with `addClassName`
- the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes)

```css
/* was: vaadin-full-calendar[theme~="vaadin"] { … } */
vaadin-full-calendar { … }
```

### Theme variables

If your CSS sets the variables of the library 6.1, such as `--fc-border-color` or `--fc-event-bg-color`, it has no effect anymore. The themes of the library 7.1 use their own variables. Restyle the FullCalendar Vaadin theme with its `--vaadin-fc-*` variables. See [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#theme-variables).

```css
/* was: .vaadin-full-calendar.fc[theme~="vaadin"] { --fc-event-bg-color: #2e7d32; } */
html {
    --vaadin-fc-entry-color: #2e7d32;
}
```

If your CSS sets a `--vaadin-fc-*` variable of the previous version, rename it as the table shows. The FullCalendar Vaadin theme names its variables by purpose. Three variables keep their name, and the theme does not read the names that changed. A variable without a successor has no effect anymore, so remove it.

| Previous version | 8.0 |
|---|---|
| `--vaadin-fc-bg-color` | `--vaadin-fc-bg-color` |
| `--vaadin-fc-highlight-color` | `--vaadin-fc-accent-color` |
| `--vaadin-fc-highlight-color-100` | `--vaadin-fc-today-color` for the today badge, `--vaadin-fc-hover-color` for the hover. The overlay on a selected entry has no successor, because the library 7.1 marks a selected entry with an outline and a selected dot entry with the muted tone |
| `--vaadin-fc-highlight-color-200` | `--vaadin-fc-selection-color` |
| `--vaadin-fc-highlight-color-500` | none, because the library 7.1 has no entry border color |
| `--vaadin-fc-highlight-color-800` | `--vaadin-fc-background-entry-color` |
| `--vaadin-fc-highlight-text-color` | `--vaadin-fc-today-text-color` |
| `--vaadin-fc-contrast-color` | none. The previous version used it only for the now indicator, so set `--vaadin-fc-now-indicator-color` instead |
| `--vaadin-fc-contrast-color-50` | none, because the previous version did not use it |
| `--vaadin-fc-contrast-color-100` | none, because the previous version did not use it |
| `--vaadin-fc-contrast-color-200` | none, because the previous version did not use it |
| `--vaadin-fc-contrast-color-500` | `--vaadin-fc-now-indicator-color` |
| `--vaadin-fc-contrast-color-800` | none, because the previous version did not use it |
| `--vaadin-fc-neutral-color` | `--vaadin-fc-non-business-color` for non-business hours. The other neutral backgrounds, such as the list view's day headers, have no variable of their own. Style them with your own CSS on their [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names), for example `.fc-vaadin .fc-list-day { background: … }`. Set `background`, not `background-color`, because the theme paints these backgrounds as an image |
| `--vaadin-fc-hover-color` | `--vaadin-fc-hover-color` |
| `--vaadin-fc-font-size-s` | `--vaadin-fc-font-size-s` |
| `--vaadin-fc-line-height-xs` | none, because the previous version did not use it |

```css
/* was: html { --vaadin-fc-highlight-color: #2e7d32; --vaadin-fc-highlight-color-200: #c8e6c9; } */
html {
    --vaadin-fc-accent-color: #2e7d32;
    --vaadin-fc-selection-color: #c8e6c9;
}
```

If you set `--vaadin-fc-highlight-color-800` for background entries, check their look. The previous version showed this color at 30% opacity. The theme shows `--vaadin-fc-background-entry-color` at 15%. To keep 30%, color the background entries with your own CSS:

```css
/* was: html { --vaadin-fc-highlight-color-800: #2e7d32; } */
html {
    --vaadin-fc-background-entry-color: #2e7d32;
}

.fc-vaadin .fc-bg-event {
    background-color: color-mix(in srgb, var(--fc-event-color) 30%, transparent);
}
```

A variable set on a class of one calendar does not reach the "+n more" popover or a dragged entry, because they are rendered outside the calendar element. Set a variable on `html` if the popover and dragged entries need it too.

## Scheduler

### Scheduler and license

The library 7.1 replaced the GPLv3 with the AGPLv3 for open-source projects. It treats the GPL key as invalid and shows its license warning. If the frontend and backend of your project are open source under the AGPLv3, use `Scheduler.AGPL_V3_LICENSE_KEY`:

```java
// was: Scheduler.GPL_V3_LICENSE_KEY
calendar.options().setSchedulerLicenseKey(Scheduler.AGPL_V3_LICENSE_KEY);
```

`Scheduler.GPL_V3_LICENSE_KEY` stays as a deprecated constant, so code that uses it compiles. The library rejects the key, though.

If your project used the GPL key and cannot move to the AGPLv3, pick another key from the [license keys](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-basics#license-keys), such as a commercial key. If you use a commercial key, check whether it is valid for the library 7.1. See [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated).

### Printing

A printed scheduler now uses the printer-friendly rendering of the library instead of the screen layout. If you print the scheduler, check your printouts. The options `entryPrintLayout` and `printMaxRows` adjust them:

```java
calendar.options().setEntryPrintLayout(EntryPrintLayout.STACK);
calendar.options().setPrintMaxRows(200);
```

See [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#printing) in the release notes.

### Removed scheduler methods

The methods below are removed from `Scheduler`, `FullCalendarScheduler`, `Resource`, `ResourceEntry` and `EntryDroppedSchedulerEvent`. For a removed calendar method, use the field of the options object. Some fields take a different type from the removed method:

```java
// was: calendar.setResourceAreaWidth("20%");
calendar.options().setResourceColumnsWidth(WidthValue.ofPercent(20));

// was: calendar.setResourceOrder("title,id");
calendar.options().setResourceOrder("title", "id");
```

| Removed | Replacement |
|---|---|
| `FullCalendarScheduler(int entryLimit)` | `new FullCalendarScheduler()`, then `options().setDayMaxEntries(…)` |
| `setSchedulerLicenseKey(String)` | `options().setSchedulerLicenseKey(…)` |
| `setResourceAreaHeaderContent(String)` | `options().setResourceColumnHeaderContent(…)`. A `String` is plain text. For HTML, pass `ContentValue.ofHtml(…)` |
| `setResourceAreaWidth(String)` | `options().setResourceColumnsWidth(…)` with a number of pixels or a `WidthValue`, such as `WidthValue.ofPercent(20)` for `"20%"` |
| `setSlotMinWidth(String)` | `options().setSlotMinWidth(…)` with a number of pixels |
| `setResourcesInitiallyExpanded(boolean)` | `options().setResourcesInitiallyExpanded(…)` |
| `setFilterResourcesWithEvents(boolean)` | `options().setFilterResourcesWithEntries(…)` |
| `setResourceOrder(String)` | `options().setResourceOrder(…)` with one property name per argument, such as `setResourceOrder("title", "id")` for `"title,id"`. A `-` before a name sorts it descending |
| `setEntryResourceEditable(boolean)` | `options().setEntryResourceEditable(…)` |
| `setResourceAreaColumns(…)` | `options().setResourceColumns(List.of(…))`. See [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-columns) |
| `setGroupEntriesBy(GroupEntriesBy)`, `GroupEntriesBy` | none, remove the call. It had no effect. To show the dates above the resources in a vertical resource view, use `options().setDatesAboveResources(true)` |
| `setResourceLabelClassNamesCallback(String)` | timeline views: `options().setResourceCellClass(…)`. Resource day and time grid views: `options().setResourceDayHeaderClass(…)` |
| `setResourceLabelContentCallback(String)` | timeline views: `options().setResourceCellContent(…)`. Resource day and time grid views: `options().setResourceDayHeaderContent(…)` |
| `setResourceLabelDidMountCallback(String)` | timeline views: `options().setResourceCellDidMount(…)`. Resource day and time grid views: `options().setResourceDayHeaderDidMount(…)` |
| `setResourceLablelWillUnmountCallback(String)` (spelled so in 7.3) | timeline views: `options().setResourceCellWillUnmount(…)`. Resource day and time grid views: `options().setResourceDayHeaderWillUnmount(…)` |
| `setResourceLaneClassNamesCallback(String)` | `options().setResourceLaneClass(JsCallback.of(…))`, returning a class name string |
| `setResourceLaneContentCallback(String)` | `options().setResourceLaneTopContent(…)` or `setResourceLaneBottomContent(…)` with `JsCallback.of(…)` |
| `setResourceLaneDidMountCallback(String)`, `setResourceLaneWillUnmountCallback(String)` | `options().setResourceLaneDidMount(JsCallback.of(…))`, `options().setResourceLaneWillUnmount(JsCallback.of(…))` |
| `Resource.addExtendedProps(key, value)` | `setExtendedProp(key, value)` |
| `Resource.removeExtendedProps(key)` | `removeExtendedProp(key)` |
| `Resource.removeExtendedProps(key, value)` | compare the value in `getExtendedProps()`, then `removeExtendedProp(key)` |
| `Resource.getEvents()` | `getEntries()` |
| `ResourceEntry.assignResource(Resource)`, `assignResources(Resource...)` | `addResources(Resource...)` |
| `ResourceEntry.unassignAllResources()` | `removeAllResources()` |
| `EntryDroppedSchedulerEvent.updateResourcesFromEventResourceDelta(entry, json)` | `applyChangesOnEntry()` of the event, or `getOldResource()` and `getNewResource()` |

Pass the callbacks of the removed resource label and lane methods as `JsCallback.of(…)`. The resource label methods applied to both kinds of view. If your calendar uses both kinds of view, set both replacements. In timeline views, the `setResourceCell…` callbacks run for every column and for group rows, not only for the title. Check `info.field === 'title'` to handle only the title cell. In a group row, `info.resource` is absent. [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options) shows an example.

The scheduler options are `null` while not set, like all options. See [Removed setters and getters](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-setters-and-getters).

### Resources from JSON

`ResourceEntry.updateFromJson(ObjectNode)` no longer changes the resources of the entry. A drop reports the old and the new resource, and `EntryDroppedSchedulerEvent.applyChangesOnEntry()` applies the change. If your code passes JSON with `resourceIds` to `updateFromJson`, set the resources with `addResources` and `removeResources` instead.

### Extended props of resources

`Resource.getExtendedProps()` returns a read-only `Map` now instead of a `HashMap`, as `Entry.getExtendedProps()` already did in 7.3. Code that writes into the map throws an `UnsupportedOperationException`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, which send the change to the client at once:

```java
// was: resource.getExtendedProps().put("room", "B 1.04");
resource.setExtendedProp("room", "B 1.04");
```

### Scheduler listener types

`addTimeslotClickedListener` and `addTimeslotsSelectedListener` no longer accept a listener typed for a subclass of `TimeslotClickedEvent` or `TimeslotsSelectedEvent`. Lambdas and method references compile as before. If you register a listener variable typed for `TimeslotClickedSchedulerEvent` or `TimeslotsSelectedSchedulerEvent`, it no longer compiles there. Register it with `addTimeslotClickedSchedulerListener` or `addTimeslotsSelectedSchedulerListener`:

```java
ComponentEventListener<TimeslotClickedSchedulerEvent> listener = event -> …;
// was: calendar.addTimeslotClickedListener(listener);
calendar.addTimeslotClickedSchedulerListener(listener);
```

### Scheduler options

The constants of `SchedulerOption` follow the option names of the library 7.1. If you use one of the renamed constants below, your code compiles, because the old name stays as a deprecated alias that sends the same option. Replacing these aliases is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)).

The aliases of the class name options, such as `SchedulerOption.RESOURCE_LANE_CLASS_NAMES`, compile as well, but their value has to be a string now. See [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string). The hooks behind `RESOURCE_GROUP_CLASS_NAMES`, `RESOURCE_GROUP_CONTENT`, `RESOURCE_GROUP_DID_MOUNT` and `RESOURCE_GROUP_WILL_UNMOUNT` did not run in the previous version and run now, see [Resource group hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-group-hooks).

The renamed constants:

| Deprecated | Replacement |
|---|---|
| `SchedulerOption.RESOURCE_AREA_COLUMNS` | `SchedulerOption.RESOURCE_COLUMNS` |
| `SchedulerOption.RESOURCE_AREA_WIDTH` | `SchedulerOption.RESOURCE_COLUMNS_WIDTH` |
| `SchedulerOption.RESOURCE_AREA_HEADER_CONTENT` | `SchedulerOption.RESOURCE_COLUMN_HEADER_CONTENT` |
| `SchedulerOption.RESOURCE_AREA_HEADER_CLASS_NAMES` | `SchedulerOption.RESOURCE_COLUMN_HEADER_CLASS` |
| `SchedulerOption.RESOURCE_AREA_HEADER_DID_MOUNT`, `RESOURCE_AREA_HEADER_WILL_UNMOUNT` | `SchedulerOption.RESOURCE_COLUMN_HEADER_DID_MOUNT`, `RESOURCE_COLUMN_HEADER_WILL_UNMOUNT` |
| `SchedulerOption.RESOURCE_LANE_CLASS_NAMES` | `SchedulerOption.RESOURCE_LANE_CLASS` |
| `SchedulerOption.RESOURCE_GROUP_LANE_CLASS_NAMES` | `SchedulerOption.RESOURCE_GROUP_LANE_CLASS` |
| `SchedulerOption.RESOURCE_GROUP_CLASS_NAMES`, `RESOURCE_GROUP_CONTENT`, `RESOURCE_GROUP_DID_MOUNT`, `RESOURCE_GROUP_WILL_UNMOUNT` | `SchedulerOption.RESOURCE_GROUP_HEADER_CLASS`, `RESOURCE_GROUP_HEADER_CONTENT`, `RESOURCE_GROUP_HEADER_DID_MOUNT`, `RESOURCE_GROUP_HEADER_WILL_UNMOUNT` |

The library 7.1 split some hooks by the part of the view they render. These constants are removed:

| Removed | Replacement |
|---|---|
| `SchedulerOption.RESOURCE_LABEL_CLASS_NAMES`, `RESOURCE_LABEL_CONTENT`, `RESOURCE_LABEL_DID_MOUNT`, `RESOURCE_LABEL_WILL_UNMOUNT` in timeline views | `SchedulerOption.RESOURCE_CELL_CLASS` and the other `RESOURCE_CELL_*` hooks for the cells of the resource columns. Check `info.field === 'title'` to address only the title cell. The hooks run for group cells too, where `info.resource` is absent |
| `SchedulerOption.RESOURCE_LABEL_CLASS_NAMES`, `RESOURCE_LABEL_CONTENT`, `RESOURCE_LABEL_DID_MOUNT`, `RESOURCE_LABEL_WILL_UNMOUNT` in resource time grid and resource day grid views | `SchedulerOption.RESOURCE_DAY_HEADER_CLASS` and the other `RESOURCE_DAY_HEADER_*` hooks for the resource name headers |
| `SchedulerOption.RESOURCE_LANE_CONTENT` | `SchedulerOption.RESOURCE_LANE_TOP_CONTENT` and `RESOURCE_LANE_BOTTOM_CONTENT` |

In a timeline view:

```java
// was: calendar.setOption(SchedulerOption.RESOURCE_LABEL_CLASS_NAMES, JsCallback.of(
//         "info => info.resource.extendedProps.vip ? ['vip'] : []"));
calendar.setOption(SchedulerOption.RESOURCE_CELL_CLASS, JsCallback.of(
        "info => info.field === 'title' && info.resource?.extendedProps.vip ? 'vip' : ''"));
```

### Resource group hooks

The previous version sent the resource group hooks under keys such as `resourceGroupClassNames`, which the library does not read, so these hooks never ran. If you set one of them, its callback runs now, so check what it does. 8.0 renames these hooks from `RESOURCE_GROUP_*` to `RESOURCE_GROUP_HEADER_*`, see [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options).

If your callback reads the group value, use `info.fieldValue`. This also applies to the callbacks of the resource group lane hooks, such as `SchedulerOption.RESOURCE_GROUP_LANE_CONTENT` (now `setResourceGroupLaneContent`). The lane hooks already ran in the previous version, where a callback read `info.groupValue`:

```java
calendar.options().setResourceGroupHeaderContent(JsCallback.of(
        // was: "info => 'Floor ' + info.groupValue"
        "info => 'Floor ' + info.fieldValue"));
```

### Resource columns

`ResourceAreaColumn` and `ComponentResourceAreaColumn` are removed. Use `ResourceColumn` and `ComponentResourceColumn` from the package `org.vaadin.stefan.fullcalendar.option`, and set them with `options().setResourceColumns(…)`, which takes a list:

```java
// was: scheduler.setResourceAreaColumns(
//         new ResourceAreaColumn("title", "Name").withWidth("200px"),
//         new ComponentResourceAreaColumn<>("action", "Action", resource -> new Button("Edit")));
scheduler.options().setResourceColumns(List.of(
        new ResourceColumn("title", "Name").withWidth(200),
        new ComponentResourceColumn<>("action", "Action", resource -> new Button("Edit"))));
```

`ComponentResourceColumn` does not extend `ResourceColumn`. In 7.3, `ComponentResourceAreaColumn` extended `ResourceAreaColumn`. Both now share the base class `AbstractResourceColumn`. If you stored a component column in a variable of type `ResourceAreaColumn`, or columns of both kinds in one list, use `AbstractResourceColumn<?>`:

```java
// was: ResourceAreaColumn column = new ComponentResourceAreaColumn<>(…);
AbstractResourceColumn<?> column = new ComponentResourceColumn<>(…);
```

The column methods changed as follows:

| Previous | 8.0 |
|---|---|
| `withWidth(String)`, such as `"200px"` or `"20%"` | `withWidth(int)` with pixels, or `withWidth(WidthValue)`, such as `WidthValue.ofPercent(20)` |
| `withHeaderClassNames(…)`, `withCellClassNames(…)` | `withHeaderClass(…)`, `withCellClass(…)`, with a class name string or a `JsCallback` that returns one, see [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string) |
| `withCellContent`, `withCellDidMount` and `withCellWillUnmount` on a component column, which threw an `UnsupportedOperationException` | not available on `ComponentResourceColumn`. Remove the call |
| `getWidth()` returned a `String` | returns a `WidthValue` |
| `getHeaderContent()`, `getCellContent()` returned an `Object` | return a `ContentValue`. `getCellContent()` is only on `ResourceColumn` |
| `getHeaderClassNames()`, `getCellClassNames()` returned an `Object` | `getHeaderClass()`, `getCellClass()` return a `ClassNameValue` |

### Resource entry colors

The library 7.1 has one entry color and a contrast color, so the background and border color methods of `Resource` are removed. If you set the background or border color of a resource's entries, use `Resource.setColor(…)` or the constructor. Where the color shows depends on the theme. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors).

Replacing the deprecated text color methods is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)).

```java
// was: resource.setEntryBackgroundColor("#3788d8");
resource.setColor("#3788d8");
```

| Removed or deprecated | Replacement |
|---|---|
| `Resource.setEntryBackgroundColor(…)`, `getEntryBackgroundColor()` (removed) | `setColor(…)`, `getColor()` |
| `Resource.setEntryBorderColor(…)`, `getEntryBorderColor()` (removed) | `setColor(…)`, or CSS through `setEntryClassNames(…)` |
| `Resource.setEntryTextColor(…)`, `getEntryTextColor()` (deprecated) | `setEntryContrastColor(…)`, `getEntryContrastColor()` |
