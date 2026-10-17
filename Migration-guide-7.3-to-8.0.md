> This page was written with the help of AI. If you find an error or something that does not add up, please [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new).

This guide covers the upgrade from 7.3 to 8.0. Please check the [release notes of 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0) for a general overview of changes and new features. Where this guide says "the previous version", it means 7.3, the version that step 0 brings you to.

8.0 wraps the FullCalendar library 7.1, up from the library 6.1. Vaadin 25.3 and Java 21 stay the same as in 7.3.

## Upgrade steps

0. **Upgrade to 7.3 first and replace the deprecated API.** 8.0 removes most of the API that the previous version deprecated. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) covers the upgrade to 7.3 and shows how to replace what 7.3 deprecates. The Javadoc of each deprecated class, method or constant names its replacement. Compiling against 7.3 with `-Xlint:deprecation` lists every use.
1. **Raise the add-on dependency to 8.0 and change the imports** of `Option` and `SchedulerOption`. See [Option enums are top-level types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-enums-are-top-level-types). If your own frontend code imports FullCalendar packages, see [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#platform-and-client-packages).
2. **Fix the remaining compile errors.** With the new library, 8.0 also removes or changes API that the previous version did not deprecate. These sections name what replaces the removed API:
   - [FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#fullcalendar)
   - [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-constants)
   - [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entries), including the `Duration` parameter of `setRecurringDuration`
   - [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-theme-variants)
   - [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler)

   If step 0 left some API that 7.3 deprecated, such as the scheduler grouping (`Scheduler.setGroupEntriesBy`) or the years and months of a `Delta`, the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) names the replacements.
3. **Check what compiles but behaves differently.**
   - All calendars:
     - [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-values-sent-to-the-client)
     - [Time serialization](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-serialization)
     - [Options set to null](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#options-set-to-null)
     - [More link click event](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#more-link-click-event)
     - [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-zone-option)
     - `getOption(Option.TIMEZONE)` after `setTimezone(Timezone.UTC)`, see [Deprecated setters and getters that duplicate an option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#deprecated-setters-and-getters-that-duplicate-an-option)
     - [Default locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#default-locale)
     - the Note column of [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-renames), which also applies to the deprecated aliases
     - option names that you write as a string, see [Options set with a string key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#options-set-with-a-string-key)
     - [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string)
     - [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks)
     - the JavaScript that reads [custom properties](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#custom-properties-become-extended-props)
     - [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-recurrence)
     - CSS that reads [the colors of an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors)
     - [Theming and CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#theming-and-css), including the renamed `--vaadin-fc-*` variables
     - [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#platform-and-client-packages), for `updateSize()` and a browser message about `ResizeObserver`
   - Scheduler only:
     - the [license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-and-license)
     - [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#printing)
     - code that writes into [the extended props of a resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#extended-props-of-resources)
     - class name callbacks of [resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-columns)
     - the [resource group hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-group-hooks)
4. **Replace the deprecated API**, now or later. It compiles in 8.0 and will be removed in a future major version. Some of it needs a change now. Step 3 links each case. Examples:
   - the GPL license key
   - class name values that are arrays, or callbacks that return an array
   - callbacks of the resource group hooks
   - aliases of split render hooks, such as `Option.DAY_CELL_CLASS_NAMES`, which cover fewer parts of the view

   The deprecation notes in the Javadoc name the replacements, and so do these sections:
   - [FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#fullcalendar), for:
     - the typed setters and getters that duplicate an option
     - the `setOption` overloads with a separate server-side value
     - `JsonPropertyConverter`
   - [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-renames) and [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options), for the renamed option constants
   - [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors) and [Resource entry colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-entry-colors), for the text color methods
   - [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#resource-columns), for the resource area column classes and methods
   - [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-and-license), for `Scheduler.GPL_V3_LICENSE_KEY`
   - the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api), for the API that 7.3 deprecated and 8.0 keeps: the toolbar model, such as `Header` and `Footer`, the valid range methods, such as `setValidRange`, and the option constants that 7.3 renamed, such as `Option.MAX_ENTRIES_PER_DAY`

## FullCalendar

This section covers the removed and the deprecated API of the `FullCalendar` class, and the packages of the library that your own frontend code may import.

### Removed FullCalendarBuilder

`FullCalendarBuilder` and its `ExtensionNotFoundException` are removed. Construct `FullCalendar` or `FullCalendarScheduler` directly, and call the replacement on the new instance:

```java
// was:
// FullCalendarScheduler scheduler = (FullCalendarScheduler) FullCalendarBuilder.create()
//         .withScheduler(licenseKey)
//         .withEntryLimit(5)
//         .withLocale(Locale.GERMAN)
//         .build();
FullCalendarScheduler scheduler = new FullCalendarScheduler();
scheduler.setOption(SchedulerOption.LICENSE_KEY, licenseKey);
scheduler.setOption(Option.DAY_MAX_ENTRIES, 5);
scheduler.setOption(Option.LOCALE, Locale.GERMAN);
```

| Builder call | Replacement |
|---|---|
| `FullCalendarBuilder.create().build()` | `new FullCalendar()` |
| `.withScheduler().build()` | `new FullCalendarScheduler()` |
| `.withScheduler(key).build()` | `new FullCalendarScheduler()`, then `setOption(SchedulerOption.LICENSE_KEY, key)` |
| `.withInitialOptions(obj).build()` | `new FullCalendar(obj)` or `new FullCalendarScheduler(obj)` |
| `.withEntryLimit(n)` | `setOption(Option.DAY_MAX_ENTRIES, n)` |
| `.withEntryProvider(p)` | `setEntryProvider(p)` |
| `.withInitialEntries(entries)` | `getEntryProvider().asInMemory().addEntries(entries)`, as long as the default in-memory entry provider is in place |
| `.withInitialView(view)` | `setOption(Option.INITIAL_VIEW, view.getClientSideValue())` |
| `.withLocale(l)` | `setOption(Option.LOCALE, l)` |
| `.withTimezone(t)` | `setOption(Option.TIMEZONE, t)` |
| `.withBusinessHours(h)` | `setOption(Option.BUSINESS_HOURS, h)` |
| `.withDirection(d)` | `setOption(Option.DIRECTION, d.getClientSideValue())` |
| `.withEntryContent(js)` | `setOption(Option.ENTRY_CONTENT, JsCallback.of(js))` |
| `.withAutoBrowserTimezone()` | `withAutoBrowserTimezone()` |
| `.withAutoBrowserLocale()` | `withAutoUiLocale()`. The calendar then uses the locale of the UI as `Option.LOCALE`, from attach on, and follows `UI.setLocale` |
| `.withCustomCalendarViews(views)` | `setCustomCalendarViews(views)` |
| `.withCustomType(Cls.class).build()` | `new Cls()` |

### Removed setters and getters

The typed setters and getters are replaced by the option API. A callback that the previous version took as a `String` is now a `JsCallback` that you pass to the matching option.

```java
// was: calendar.setLocale(Locale.GERMAN);
calendar.setOption(Option.LOCALE, Locale.GERMAN);

// was: calendar.setEntryClassNamesCallback("function(arg) { return ['urgent']; }");
calendar.setOption(Option.ENTRY_CLASS, JsCallback.of("function(arg) { return 'urgent'; }"));
```

| Removed | Replacement |
|---|---|
| `FullCalendar(int entryLimit)` | `new FullCalendar()`, then `setOption(Option.DAY_MAX_ENTRIES, …)` |
| `setLocale(Locale)`, `getLocale()` | `setOption(Option.LOCALE, …)`, `getOption(Option.LOCALE)` |
| `setFirstDay(DayOfWeek)` | `setOption(Option.FIRST_DAY, …)` |
| `setHeight(int)`, `setHeightByParent()`, `setHeightAuto()` | `setHeight(px, Unit.PIXELS)`, `setHeight("100%")`, `setHeight("auto")` |
| `setTimeslotsSelectable(boolean)` | `setOption(Option.SELECTABLE, …)` |
| `setWeekNumbersVisible(boolean)` | `setOption(Option.WEEK_NUMBERS, …)` |
| `setWeekNumbersWithinDays(boolean)` | none, because the library no longer supports it. Remove the call |
| `setWeekNumberCalculation(WeekNumberCalculation)` | `setOption(Option.WEEK_NUMBER_CALCULATION, …)` |
| `setNowIndicatorShown(boolean)` | `setOption(Option.NOW_INDICATOR, …)` |
| `setNumberClickable(boolean)` | `setOption(Option.NAV_LINKS, …)`. The day and week numbers become navigation links, and `addDayNumberClickedListener` and `addWeekNumberClickedListener` fire only while `Option.NAV_LINKS` is `true` |
| `setBusinessHours(BusinessHours...)`, `removeBusinessHours()` | `setOption(Option.BUSINESS_HOURS, …)` with a `BusinessHours`, a `BusinessHours[]` or a `boolean`. Pass `null` to remove them |
| `setEntryConstraint(BusinessHours)` | `setOption(Option.ENTRY_CONSTRAINT, …)` |
| `setSnapDuration(String)` | `setOption(Option.SNAP_DURATION, …)` with a `String` or a `Duration` |
| `setSlotMinTime(LocalTime)`, `setSlotMaxTime(LocalTime)` | `setOption(Option.SLOT_MIN_TIME, …)`, `setOption(Option.SLOT_MAX_TIME, …)` with a `LocalTime`, a `Duration` or a duration string |
| `setFixedWeekCount(boolean)`, `getFixedWeekCount()` | `setOption(Option.FIXED_WEEK_COUNT, …)`, `getOption(Option.FIXED_WEEK_COUNT)` |
| `setEditable(boolean)`, `getEditable()` | `setOption(Option.EDITABLE, …)`, `getOption(Option.EDITABLE)` |
| `setEntryStartEditable(boolean)`, `getEntryStartEditable()` | `setOption(Option.ENTRY_START_EDITABLE, …)`, `getOption(Option.ENTRY_START_EDITABLE)` |
| `setEntryDurationEditable(boolean)`, `getEntryDurationEditable()` | `setOption(Option.ENTRY_DURATION_EDITABLE, …)`, `getOption(Option.ENTRY_DURATION_EDITABLE)` |
| `setEntryResizableFromStart(boolean)`, `getEntryResizableFromStart()` | `setOption(Option.ENTRY_RESIZABLE_FROM_START, …)`, `getOption(Option.ENTRY_RESIZABLE_FROM_START)` |
| `setWeekends(boolean)`, `getWeekends()` | `setOption(Option.WEEKENDS, …)`, `getOption(Option.WEEKENDS)` |
| `setColumnHeader(boolean)`, `getColumnHeader()`, `Option.COLUMN_HEADER` | `setOption(Option.DAY_HEADERS, …)`, `getOption(Option.DAY_HEADERS)` |
| `setHeaderToolbar(Header)`, `setFooterToolbar(Footer)` | `setOption(Option.HEADER_TOOLBAR, …)`, `setOption(Option.FOOTER_TOOLBAR, …)` with a `Map`. See [Header and footer to the toolbar option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#header-and-footer-to-the-toolbar-option) |
| `setDragScrollActive(boolean)` | `setOption(Option.DRAG_SCROLL, …)` |
| `setEntryDisplay(DisplayMode)` | `setOption(Option.ENTRY_DISPLAY, …)` |
| `setEntryClassNamesCallback(String)` | `setOption(Option.ENTRY_CLASS, …)` with `JsCallback.of(…)`, returning a class name string |
| `setEntryContentCallback(String)` | `setOption(Option.ENTRY_CONTENT, …)` with `JsCallback.of(…)` |
| `setEntryDidMountCallback(String)` | `setOption(Option.ENTRY_DID_MOUNT, …)` with `JsCallback.of(…)`. Listeners from `addEntryNativeEventListener` are still merged into it |
| `setEntryWillUnmountCallback(String)` | `setOption(Option.ENTRY_WILL_UNMOUNT, …)` with `JsCallback.of(…)` |

`getOption` returns an `Optional`, which is empty while the option is not set. The removed getters returned a fixed default instead. `getOptionOrDefault` with that default returns what the getter returned:

```java
// was: boolean weekends = calendar.getWeekends();
boolean weekends = calendar.getOptionOrDefault(Option.WEEKENDS, true);
```

The removed getters returned these defaults:

- `true`:
  - `getFixedWeekCount`
  - `getEntryStartEditable`
  - `getEntryDurationEditable`
  - `getWeekends`
  - `getColumnHeader`
- `false`:
  - `getEditable`
  - `getEntryResizableFromStart`

### Removed client-side event sources

7.3 renamed the client-side event sources to remote entry sources, together with their methods and event classes, and 8.0 removes the old names. If you still use them, replace them. Examples are `ClientSideEventSource`, `addClientSideEventSource` and `ExternalEntryDroppedEvent`. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#client-side-event-sources-to-remote-entry-sources) has the table of the old and the new names.

### Deprecated setters and getters that duplicate an option

These setters and getters are deprecated, because the option API is the one way to configure a calendar. You can replace the calls one at a time, because the deprecated setters set the same option.

| Deprecated | Replacement |
|---|---|
| `setTimezone(Timezone)` | `setOption(Option.TIMEZONE, …)` with a `Timezone` or a zone id such as `"Europe/Berlin"` |
| `getTimezone()` | `getOptionOrDefault(Option.TIMEZONE, Timezone.UTC)` |
| `setMaxEntriesPerDay(int)` | `setOption(Option.DAY_MAX_ENTRIES, …)` with the number |
| `setMaxEntriesPerDayFitToCell()` | `setOption(Option.DAY_MAX_ENTRIES, true)` |
| `setMaxEntriesPerDayUnlimited()` | `setOption(Option.DAY_MAX_ENTRIES, false)` |
| `setMoreLinkClickAction(MoreLinkClickAction)` | `setOption(Option.MORE_LINK_CLICK, …)` with the `MoreLinkClickAction` |

```java
// was: calendar.setTimezone(new Timezone(ZoneId.of("Europe/Berlin")));
calendar.setOption(Option.TIMEZONE, "Europe/Berlin");

// was: calendar.setMoreLinkClickAction(FullCalendar.MoreLinkClickAction.DAY);
calendar.setOption(Option.MORE_LINK_CLICK, FullCalendar.MoreLinkClickAction.DAY);
```

If you call `setTimezone(Timezone.UTC)` on a calendar without a time zone, `getOption(Option.TIMEZONE)` now returns UTC. The previous version left the option empty, because such a calendar already uses UTC. If your code checks for an empty option, check for UTC as well.

### Deprecated options with a separate server-side value

The `setOption` overloads that take a separate value for the server side are deprecated:

- `FullCalendar.setOption(String, Object, Object, JsonItemPropertyConverter...)`
- `FullCalendar.setOption(Option, Object, Object)`
- `FullCalendarScheduler.setOption(SchedulerOption, Object, Object)`

They stored two values per option that nothing kept in sync. If you call one of them, pass the typed value instead. The converter of the option creates the client-side value from it, and `getOption` returns the typed value:

```java
// was: calendar.setOption(Option.LOCALE, locale.toLanguageTag().toLowerCase(), locale);
calendar.setOption(Option.LOCALE, locale);
```

If you called the `String` overload with a separate server-side value, call `setOption(String, Object, JsonItemPropertyConverter...)` instead and pass a converter that creates the client-side value.

### Deprecated JsonPropertyConverter

`JsonPropertyConverter` is deprecated, because no method of the add-on accepts it. Use `JsonItemPropertyConverter`, which `setOption` takes.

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

### Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums in `org.vaadin.stefan.fullcalendar`. They are no longer nested in `FullCalendar` and `FullCalendarScheduler`. Change the imports, static imports included:

```java
import org.vaadin.stefan.fullcalendar.Option;          // was: org.vaadin.stefan.fullcalendar.FullCalendar.Option
import org.vaadin.stefan.fullcalendar.SchedulerOption; // was: org.vaadin.stefan.fullcalendar.FullCalendarScheduler.SchedulerOption
```

Qualified uses change the same way. `FullCalendar.Option.LOCALE` becomes `Option.LOCALE`, and `FullCalendarScheduler.SchedulerOption.LICENSE_KEY` becomes `SchedulerOption.LICENSE_KEY`.

### Option values sent to the client

Object values are now converted with Jackson for some options. This includes values inside a collection or Map. Strings, numbers, booleans, `ClientSideValue`, `JsCallback` and options that the add-on converts itself, such as `Option.LOCALE` or `Option.SCROLL_TIME`, are not affected.

The previous version used Jackson only for a value set with `setOption` on an attached calendar, and only until the calendar was detached and attached again. In all other cases it sent the `toString()` text of the object.

With this version, these objects will now arrive in a different form:

- An object or record becomes a JSON object.
- A `Locale` in an option other than `Option.LOCALE` uses a hyphen (`"de-DE"`, was `"de_DE"`).
- An object without getters arrives as an empty JSON object `{}`, even if it has a `toString()`.

This affects you only if both are true:

- You set the value in one of these ways:
  - while the calendar is not attached, also after a detach, or in the initial options
  - on an attached calendar that is detached and attached again later
  - as a view-specific option, with `setViewSpecificOption` or `setViewSpecificOptions`
- The value is one of these:
  - an object of your own
  - a `Locale` in an option other than `Option.LOCALE`, and your own JavaScript reads it

Otherwise the value arrives as before, and your code needs no change.

If the object should arrive as text, pass the `String` instead, or let the class implement `ClientSideValue` and return the value from `getClientSideValue()`:

```java
// RoomLabel has a toString() but no getters. Set before attach, the previous version sent its text, and 8.0 sends {}
// was: calendar.setOption("myOption", new RoomLabel("Room 4"));
calendar.setOption("myOption", new RoomLabel("Room 4").toString());
```

### Time serialization

A `LocalTime` or `LocalDateTime` now always arrives without seconds when the seconds are zero, for example `"10:00"`. The previous version sent the seconds (`"10:00:00"`) for an option set on an attached calendar.

If you set such an option on an attached calendar and your own JavaScript reads the value as text and expects the seconds, pass the `String` you need:

```java
// was: calendar.setOption("myStartTime", LocalTime.of(10, 0));
calendar.setOption("myStartTime", "10:00:00");
```

### Options set to null

`setOption(option, null)` now removes the option. The library then uses its own default again, the same as after `removeOption(option)`. Only options that the add-on sets itself, such as `Option.LOCALE`, get the add-on's default instead.

The previous version removed the option only on a calendar that was not attached. On an attached calendar it passed `null` on to the library as the value of the option. The library could treat that `null` differently from an option that is not set.

This affects you only if you set an option to `null` on an attached calendar and relied on the library reading that `null`. 8.0 can no longer pass `null` to the library, so set a value that has the effect you relied on.

If you did not rely on it, your code needs no change, because both lines below remove the option:

```java
calendar.setOption(Option.SLOT_MIN_TIME, null);
calendar.removeOption(Option.SLOT_MIN_TIME);
```

See [Removing options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removing-options) in the release notes.

### More link click event

`MoreLinkClickedEvent` now also fires when `Option.MORE_LINK_CLICK` is a `JsCallback`. If you set such a callback and also added a `MoreLinkClickedEvent` listener, the listener now runs too. Make sure it does not repeat what your callback does.

`Option.MORE_LINK_CLICK` also takes effect now when you set it before the calendar is attached. The previous version replaced such a value with its own handler. If you set it before attach, check that its value does what you want.

### Time zone option

If you call `setOption(Option.TIMEZONE, …)` with a string that is neither a Java time zone id nor `"local"`, `setOption` now throws an `IllegalArgumentException`. The previous version passed the string on to the client. Set a zone id such as `"Europe/Berlin"` instead.

### Default locale

`new FullCalendar()` and `new FullCalendarScheduler()` now set `CalendarLocale.getDefaultLocale()` as `Option.LOCALE`. In the previous version, they set no locale, so the calendar showed English, the default of the library.

The default locale is the locale of the Java VM if the calendar supports it, for example `de_AT` or `pt_BR`. If the calendar supports only the language of that locale, it is that language, for example `fr` for `fr_FR`. Otherwise it is English. `CalendarLocale.setDefault` replaces it.

If you use one of these constructors and set no locale, the language or date format of the calendar changes, unless the default locale is plain English. To keep English, set the locale:

```java
FullCalendar calendar = new FullCalendar();
calendar.setOption(Option.LOCALE, Locale.ENGLISH); // the previous version showed English without this line
```

To keep English for all calendars, call `CalendarLocale.setDefault(CalendarLocale.ENGLISH)` once at startup instead.

In the previous version, the calendar already used the default locale if you created it in one of these ways:

- with initial options that contain no locale, `new FullCalendar(ObjectNode)` or `new FullCalendarScheduler(ObjectNode)`
- with the removed `entryLimit` constructor

That default now falls back to the language of the Java VM locale, so on a Java VM with `fr_FR`, `es_ES` or `it_IT` the calendar shows French, Spanish or Italian instead of English.

To keep English, set the locale, in the initial options or with `setOption(Option.LOCALE, …)`, or call `CalendarLocale.setDefault(CalendarLocale.ENGLISH)`.

If you set a locale yourself, with `setOption(Option.LOCALE, …)`, `withAutoUiLocale()` or in the initial options, your code needs no change.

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

If you used `setBorderColor` with a color different from the background color, style the border with CSS. Add a class name to the entry and set the border color in your CSS. `fc-event` is one of the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names):

```java
entry.addClassNames("important");
```

```css
.fc-event.important {
    border-left: 4px solid #a00;
}
```

### Entry recurrence

An entry repeats either through the built-in recurrence or through an `RRule`. If you set both kinds on one entry, the later call now removes the other kind, so set only one:

- `setRRule` with a rule removes the built-in recurrence.
- Each setter of the built-in recurrence, called with a value, removes the `RRule`, including its excluded dates and rules.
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
| `EntryDataEvent.createCopyBasedOnChanges()` | `getChangesAsEntry()` |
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

### Entry provider hooks

`InMemoryEntryProvider.onEntryUpdate` is `protected` now, like `onEntryAdd` and `onEntryRemove`, because it is a hook for subclasses. A subclass that overrides it as `public` needs no change. If you call it from outside the provider, call `updateEntries` instead, which refreshes the entries on the client and then calls the hook. `updateEntries` only handles entries that are in the provider and already on the client:

```java
// was: provider.onEntryUpdate(entry);
provider.updateEntries(List.of(entry));
```

### Custom properties become extended props

7.3 deprecated the custom property API, and 8.0 removes it. The removal includes `Entry.getDescription()`, `setDescription(String)` and `Entry.EntryCustomProperties` with its `DESCRIPTION` key. Replace the custom property calls with extended props, as described in the 7.3 guide under [Custom properties to extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-to-extended-props).

**Change the Java calls and the JavaScript that reads the values together.** A custom property and an extended prop are stored apart, so JavaScript that reads a custom property does not find an extended prop. Search your Java code for `CustomProperty` and `EntryCustomProperties`, and your JavaScript callbacks for `getCustomProperty`.

The add-on no longer adds `getCustomProperty` to the entry objects of the library. A JavaScript callback reads an extended prop as `info.event.extendedProps.<key>`. This works in every entry render hook and plugin, including the hooks that the library 7.1 split. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#split-render-hooks).

```java
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        // was: "info => info.el.title = info.event.getCustomProperty('department', '')"
        "info => info.el.title = info.event.extendedProps.department ?? ''"));
```

| Removed JavaScript | Replacement |
|---|---|
| `info.event.getCustomProperty(key, defaultValue)` | `info.event.extendedProps[key] ?? defaultValue` |
| `FullCalendar.getCustomProperty(event, key, defaultValue)` | `event.extendedProps[key] ?? defaultValue` |
| `FullCalendar.setCustomProperty(event, key, value)` | `event.setExtendedProp(key, value)` of the library. It stores the value as an extended prop of its own, not under `customProperties`, and renders the entry again |

## Theming and CSS

The library 7.1 renders different HTML and class names and ships its styling as themes. If your application styles the calendar, check this section.

If your CSS targets `fc-*` class names, check your selectors against [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names). The add-on adds the class names listed there to the elements the library renders, the popover and the dragged entry included. CSS that targets these classes keeps working.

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
- the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names)

```css
/* was: vaadin-full-calendar[theme~="vaadin"] { … } */
vaadin-full-calendar { … }
```

### Theme variables

If your CSS sets the variables of the library 6.1, such as `--fc-border-color` or `--fc-event-bg-color`, it has no effect anymore. The themes of the library 7.1 use their own variables. Restyle the FullCalendar Vaadin theme with its `--vaadin-fc-*` variables. See [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#theme-variables).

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
| `--vaadin-fc-neutral-color` | `--vaadin-fc-non-business-color` for non-business hours. The other neutral backgrounds, such as the list view's day headers, have no variable of their own. Set `--fc-classic-muted` on `.fc-vaadin` for them, in CSS that is not in a cascade layer. Setting it also changes the background of selected dot entries, the focus color in day rows and the pressed color of list view entries. To keep these colors as they are, set `--vaadin-fc-focus-color` and `--vaadin-fc-active-color` as well |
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

If you set `--vaadin-fc-highlight-color-800` for background entries, check their look. The previous version showed this color at 30% opacity. The theme shows `--vaadin-fc-background-entry-color` at 15%. To keep 30%, set classic's opacity variable on `.fc-vaadin`, in CSS that is not in a cascade layer:

```css
/* was: html { --vaadin-fc-highlight-color-800: #2e7d32; } */
html {
    --vaadin-fc-background-entry-color: #2e7d32;
}

.fc-vaadin {
    --fc-classic-background-event-opacity: 30%;
}
```

A variable set on a class of one calendar does not reach the "+n more" popover or a dragged entry, because they are rendered outside the calendar element. Set a variable on `html` if the popover and dragged entries need it too.

## Scheduler

### Scheduler and license

The library 7.1 replaced the GPLv3 with the AGPLv3 for open-source projects. It treats the GPL key as invalid and shows its license warning. If the frontend and backend of your project are open source under the AGPLv3, use `Scheduler.AGPL_V3_LICENSE_KEY`:

```java
// was: Scheduler.GPL_V3_LICENSE_KEY
calendar.setOption(SchedulerOption.LICENSE_KEY, Scheduler.AGPL_V3_LICENSE_KEY);
```

`Scheduler.GPL_V3_LICENSE_KEY` stays as a deprecated constant, so code that uses it compiles. The library rejects the key, though.

If your project used the GPL key and cannot move to the AGPLv3, pick another key from [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license), such as a commercial key. If you use a commercial key, check whether it is valid for the library 7.1. See [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated).

### Printing

A printed scheduler now uses the printer-friendly rendering of the library instead of the screen layout. If you print the scheduler, check your printouts. `SchedulerOption.ENTRY_PRINT_LAYOUT` and `SchedulerOption.PRINT_MAX_ROWS` adjust them:

```java
calendar.setOption(SchedulerOption.ENTRY_PRINT_LAYOUT, EntryPrintLayout.STACK);
calendar.setOption(SchedulerOption.PRINT_MAX_ROWS, 200);
```

See [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#printing) in the release notes.

### Removed scheduler methods

The API below is removed, from the `Scheduler` interface and from `FullCalendarScheduler` alike. If your code calls it, use the replacement:

```java
// was: calendar.setResourceAreaWidth("20%");
calendar.setOption(SchedulerOption.RESOURCE_COLUMNS_WIDTH, "20%");
```

| Removed | Replacement |
|---|---|
| `FullCalendarScheduler(int entryLimit)` | `new FullCalendarScheduler()`, then `setOption(Option.DAY_MAX_ENTRIES, …)` |
| `setSchedulerLicenseKey(String)` | `setOption(SchedulerOption.LICENSE_KEY, …)` |
| `setResourceAreaHeaderContent(String)` | `setOption(SchedulerOption.RESOURCE_COLUMN_HEADER_CONTENT, …)` |
| `setResourceAreaWidth(String)` | `setOption(SchedulerOption.RESOURCE_COLUMNS_WIDTH, …)` |
| `setSlotMinWidth(String)` | `setOption(SchedulerOption.SLOT_MIN_WIDTH, …)` |
| `setResourcesInitiallyExpanded(boolean)` | `setOption(SchedulerOption.RESOURCES_INITIALLY_EXPANDED, …)` |
| `setFilterResourcesWithEvents(boolean)` | `setOption(SchedulerOption.FILTER_RESOURCES_WITH_ENTRIES, …)` |
| `setResourceOrder(String)` | `setOption(SchedulerOption.RESOURCE_ORDER, …)` |
| `setEntryResourceEditable(boolean)` | `setOption(SchedulerOption.ENTRY_RESOURCE_EDITABLE, …)` |
| `setResourceLabelClassNamesCallback(String)`, `setResourceLabelContentCallback(String)`, `setResourceLabelDidMountCallback(String)`, `setResourceLablelWillUnmountCallback(String)` | `setOption(SchedulerOption.RESOURCE_CELL_CLASS, …)` and the other `RESOURCE_CELL_*` hooks, each with `JsCallback.of(…)`. [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options) says which hook replaces it in which view |
| `setResourceLaneClassNamesCallback(String)`, `setResourceLaneContentCallback(String)`, `setResourceLaneDidMountCallback(String)`, `setResourceLaneWillUnmountCallback(String)` | `setOption(SchedulerOption.RESOURCE_LANE_CLASS, …)` and the other `RESOURCE_LANE_*` hooks, each with `JsCallback.of(…)`. [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-options) lists the top and bottom content hooks |
| `Resource.getEvents()` | `getEntries()` |
| `ResourceEntry.assignResource(Resource)`, `assignResources(Resource...)` | `addResources(Resource...)` |
| `ResourceEntry.unassignAllResources()` | `removeAllResources()` |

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

If your callback reads the group value, use `info.fieldValue`:

```java
calendar.setOption(SchedulerOption.RESOURCE_GROUP_HEADER_CONTENT, JsCallback.of(
        // was: "info => 'Floor ' + info.groupValue"
        "info => 'Floor ' + info.fieldValue"));
```

### Resource columns

The column classes and methods below are deprecated and compile. Replacing them is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)):

| Deprecated | Replacement |
|---|---|
| `ResourceAreaColumn` | `ResourceColumn` |
| `ComponentResourceAreaColumn<T>` | `ComponentResourceColumn<T>` |
| `Scheduler.setResourceAreaColumns(…)` | `setResourceColumns(…)` |
| `withHeaderClassNames(…)`, `withCellClassNames(…)`, `getHeaderClassNames()`, `getCellClassNames()` | `withHeaderClass(…)`, `withCellClass(…)`, `getHeaderClass()`, `getCellClass()`, each with a class name string or a `JsCallback` that returns one |

The deprecated class name methods take a `JsCallback` as before, but the callback has to return a string now, as in [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#class-name-options-take-a-string). If your callback returns an array, change it to return a string. This change is needed even if you keep the deprecated methods.

`ComponentResourceAreaColumn` is no longer a `ResourceAreaColumn`. Both column kinds share the base `AbstractResourceColumn` now, and a component column is not a `ResourceColumn`. If you store a component column in a `ResourceAreaColumn` variable, or columns of both kinds in one list, change the type to `AbstractResourceColumn<?>`. The example also replaces the deprecated class, which is optional:

```java
// was: ResourceAreaColumn column = new ComponentResourceAreaColumn<>(…);
AbstractResourceColumn<?> column = new ComponentResourceColumn<>(…);
```

`ResourceColumn` and `ComponentResourceColumn` take the width as a number of pixels or as a `WidthValue`, not as a string. If you replace a deprecated column class and set its width, pass the number or the percentage. The deprecated classes still take a string with a whole number of pixels or a percentage, such as `"200px"` or `"20%"`. Any other string leaves the width unset.

```java
// was: new ResourceAreaColumn("title", "Name").withWidth("200px")
new ResourceColumn("title", "Name").withWidth(200)

// was: new ResourceAreaColumn("dept", "Dept").withWidth("20%")
new ResourceColumn("dept", "Dept").withWidth(WidthValue.ofPercent(20))
```

The getters of the columns return the value types the options use. `getWidth()` returns a `WidthValue` instead of a string, `getHeaderContent()` and `getCellContent()` return a `ContentValue`, and `getHeaderClassNames()` and `getCellClassNames()` return a `ClassNameValue` instead of an `Object`. If you read these getters into variables of the old types, change the types.

```java
// was: String width = column.getWidth();
WidthValue width = column.getWidth();
```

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
