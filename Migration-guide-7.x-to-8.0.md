This guide covers the upgrade from 7.x to 8.0. The [release notes of 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0) describe every change in detail.

8.0 wraps the FullCalendar library 7.1, up from the library 6.1 in 7.x. Vaadin 25.3 and Java 21 stay the same as in 7.3, so the upgrade touches the add-on and your use of it, not your platform.

The 7.x line stays available and keeps receiving fixes. Upgrade when the FullCalendar library 7.1 or the FullCalendar themes are worth the migration to you.

## Upgrade steps

1. **Upgrade to 7.3 first and replace the deprecated API.** 8.0 removes most of the API that 7.x deprecated. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) covers the upgrade to 7.3 and shows how to replace what 7.3 deprecates. The Javadoc of each deprecated class, method or constant names its replacement. Compiling against 7.3 with `-Xlint:deprecation` lists every use.
2. **Raise the add-on dependency to 8.0 and change the imports** of `Option` and `SchedulerOption`. See [Option enums are top-level types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-enums-are-top-level-types). If your own frontend code imports FullCalendar packages, see [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#platform-and-client-packages).
3. **Fix the remaining compile errors.** 8.0 also removes or changes API that 7.x did not deprecate, because the library changed. These sections name what replaces the removed API:
   - [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-constants)
   - [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entries)
   - [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-theme-variants)
   - [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler)
   - [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-api), for API that 7.x deprecated, in case step 1 left some of it
4. **Check what compiles but behaves differently.**
   - All calendars:
     - [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-values-sent-to-the-client)
     - [Options set to null](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#options-set-to-null)
     - [Time zone and more link options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#time-zone-and-more-link-options)
     - [Callbacks are passed to FullCalendar unwrapped](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#callbacks-are-passed-to-fullcalendar-unwrapped)
     - [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#class-name-options-take-a-string)
     - [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#split-render-hooks)
     - the JavaScript that reads [custom properties](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#custom-properties-become-extended-props)
     - [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-recurrence)
     - [Theming and CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#theming-and-css), including the removed `--vaadin-fc-*` variables
     - [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#platform-and-client-packages), for `updateSize()` and a browser message about `ResizeObserver`
   - Scheduler only:
     - the [license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-and-license)
     - [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#printing)
     - code that writes into [the extended props of a resource](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#extended-props-of-resources)
     - the [group header hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-options)

   The [release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#fixes-for-options) also list the fixes of 8.0, for example for options set while the calendar is detached. Check them if your application relied on the former behavior.
5. **Replace the API that 8.0 deprecates**, now or later. It keeps working in 8.0. See [Deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#deprecated-api).

## Option API

### Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums in `org.vaadin.stefan.fullcalendar`. They are no longer nested in `FullCalendar` and `FullCalendarScheduler`. Change the imports, static imports included:

```java
import org.vaadin.stefan.fullcalendar.Option;          // was: org.vaadin.stefan.fullcalendar.FullCalendar.Option
import org.vaadin.stefan.fullcalendar.SchedulerOption; // was: org.vaadin.stefan.fullcalendar.FullCalendarScheduler.SchedulerOption
```

Qualified uses change the same way. `FullCalendar.Option.LOCALE` becomes `Option.LOCALE`, and `FullCalendarScheduler.SchedulerOption.LICENSE_KEY` becomes `SchedulerOption.LICENSE_KEY`.

### Option values sent to the client

The add-on converts an option value to JSON the same way in every case: set before or after the calendar is attached, restored on a re-attach, or set for a single view. A value without its own converter is serialized with Jackson.

7.x sent the `toString()` text of the value in all cases except a value set on an attached calendar. Options with a converter, such as `Option.LOCALE` or `Option.SCROLL_TIME`, are not affected. For the others 8.0 sends the value differently:

- An object or record becomes a JSON object.
- A `LocalTime` or `LocalDateTime` without a converter of its own keeps its seconds (`"10:00:00"`, was `"10:00"`).
- A `Locale` without a converter of its own uses a hyphen (`"de-DE"`, was `"de_DE"`).
- An object that only relied on its `toString()` and has no getters arrives as an empty JSON object `{}`.

Check the options you set with your own objects. Pass the `String` instead, or let the class implement `ClientSideValue` and return the value from `getClientSideValue()`:

```java
// RoomLabel has a toString() but no getters, so 8.0 would send {}
// was: calendar.setOption("myOption", new RoomLabel("Room 4"));
calendar.setOption("myOption", new RoomLabel("Room 4").toString());
```

A JavaScript callback that parsed a time value such as `"10:00"` now gets `"10:00:00"`. If the callback needs the short form, pass it as a `String`:

```java
// was: calendar.setOption("myStartTime", LocalTime.of(10, 0));
calendar.setOption("myStartTime", "10:00");
```

A `JsCallback` inside a `Map` or `Collection` option value, such as the `click` callback of a custom button, now reaches the client as a callback. Unless the calendar was attached, 7.x sent its text instead.

Every constructor of `FullCalendar` and `FullCalendarScheduler` now sets `CalendarLocale.getDefaultLocale()` as `Option.LOCALE` when no locale is given, so `getOption(Option.LOCALE)` is never empty. In 7.x the constructor without arguments left the option empty.

### Options set to null

`setOption(option, null)` now removes the option, also on an attached calendar. The library then uses its own default again, as after `removeOption(option)`. Options that the add-on sets itself, such as `Option.LOCALE`, get the value of the add-on again. 7.x passed `null` on to the library as the value of the option, which the library may read differently than an option that is not set.

Check the places where you set an option to `null`. Both lines below remove the option:

```java
calendar.setOption(Option.SLOT_MIN_TIME, null);
calendar.removeOption(Option.SLOT_MIN_TIME);
```

See [Removing options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removing-options) in the release notes.

### Time zone and more link options

`Option.TIMEZONE` takes a `Timezone` or a Java time zone id such as `"Europe/Berlin"`. It stores a zone id as `Timezone`, so `getOption(Option.TIMEZONE)` returns a `Timezone` either way.

`"local"` and any other string that is not a Java time zone id throw an `IllegalArgumentException`, because the server needs the real zone to compute entry offsets. 7.x passed such a string on to the client. To follow the time zone of the browser, use `withAutoBrowserTimezone()`:

```java
// was: calendar.setOption(Option.TIMEZONE, "local");
calendar.withAutoBrowserTimezone();
```

`MoreLinkClickedEvent` now also fires when `Option.MORE_LINK_CLICK` is a `JsCallback`. If you set such a callback and also added a `MoreLinkClickedEvent` listener, the listener now runs too. Make sure it does not repeat what your callback does.

A value of `Option.MORE_LINK_CLICK` set before the calendar is attached now takes effect. In 7.x the add-on's own handler replaced it.

### Callbacks are passed to FullCalendar unwrapped

7.x wrapped some callbacks to add `getCustomProperty` to the entry objects of the library. The wrapper called them with `this` set to the calendar object of the library. These were the callbacks of these options:

- `Option.ENTRY_CLASS_NAMES`, `ENTRY_CONTENT`, `ENTRY_DID_MOUNT` and `ENTRY_WILL_UNMOUNT`
- `Option.ENTRY_OVERLAP`, `ENTRY_ALLOW` and `SELECT_OVERLAP`

8.0 passes your callbacks to the library as they are. A callback that used `this` for the calendar has to be changed. A render hook reaches the calendar through `info.view.calendar`:

```java
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        // was: "function(info) { this.unselect(); }"
        "function(info) { info.view.calendar.unselect(); }"));
```

`ENTRY_OVERLAP`, `ENTRY_ALLOW` and `SELECT_OVERLAP` get no view object from the library, so their arguments give no access to the calendar.

## Option constants

### Option renames

The constants of `Option` and `SchedulerOption` follow the option names of the library 7.1. Where the library only renamed an option, the 8.0 constant has the new name. The old constant stays as a deprecated alias for the same option, so your code compiles after the import change of step 2. Replacing the alias is optional for now ([step 5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#upgrade-steps)). The aliases will be removed in a future major version.

```java
// was: calendar.setOption(Option.SLOT_LABEL_FORMAT, "HH:mm");
calendar.setOption(Option.SLOT_HEADER_FORMAT, "HH:mm");
```

The aliases of the class name options, such as `Option.ENTRY_CLASS_NAMES`, compile as well, but their value has to be a string now. See [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#class-name-options-take-a-string).

| 7.x constant | 8.0 constant | Note |
|---|---|---|
| `Option.DAY_CELL_CLASS_NAMES` | `Option.DAY_CELL_CLASS` | Takes a class name string. Applies to day grid cells, the all-day section of time grid views and the popover body. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#split-render-hooks) |
| `Option.DAY_CELL_CONTENT` | `Option.DAY_CELL_TOP_CONTENT` | Applies to day grid cells only. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#split-render-hooks) |
| `Option.DAY_HEADER_CLASS_NAMES` | `Option.DAY_HEADER_CLASS` | Takes a class name string. Also applies to the popover header, but not to the list view. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#split-render-hooks) |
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

The renamed constants of `SchedulerOption` are listed under [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-options). The constants that 7.3 renamed, such as `Option.MAX_ENTRIES_PER_DAY`, are in the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#renamed-option-constants).

Where the library split an option, the old constant is removed or covers fewer parts of the view. Where the library removed an option without a successor, the constant is gone. The sections below name what to use instead.

### Class name options take a string

The library 7.1 renamed every `*ClassNames` option to `*Class`. These options take a single string of space-separated class names, or a callback that returns one. The library ignores an array and logs a warning in the browser console. So a callback that returned `['a', 'b']` in 7.x has to return `'a b'`:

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

| 7.x constants | Part of the view | 8.0 constants |
|---|---|---|
| `Option.NOW_INDICATOR_CLASS_NAMES`, `NOW_INDICATOR_CONTENT`, `NOW_INDICATOR_DID_MOUNT`, `NOW_INDICATOR_WILL_UNMOUNT` | arrow in the time axis (in 7.x, `info.isAxis` was `true` there) | `Option.NOW_INDICATOR_HEADER_CLASS` and the other `NOW_INDICATOR_HEADER_*` hooks |
| | line across the day | `Option.NOW_INDICATOR_LINE_CLASS` and the other `NOW_INDICATOR_LINE_*` hooks |
| `Option.WEEK_NUMBER_CLASS_NAMES`, `WEEK_NUMBER_CONTENT`, `WEEK_NUMBER_DID_MOUNT`, `WEEK_NUMBER_WILL_UNMOUNT` | day grid views | `Option.INLINE_WEEK_NUMBER_CLASS` and the other `INLINE_WEEK_NUMBER_*` hooks |
| | time grid views | `Option.WEEK_NUMBER_HEADER_CLASS` and the other `WEEK_NUMBER_HEADER_*` hooks |
| `Option.ALL_DAY_CLASS_NAMES`, `ALL_DAY_CONTENT`, `ALL_DAY_DID_MOUNT`, `ALL_DAY_WILL_UNMOUNT` | all-day header of time grid views | `Option.ALL_DAY_HEADER_CLASS` and the other `ALL_DAY_HEADER_*` hooks |
| | "all-day" text of an entry in the list view | the entry render hooks, such as `ENTRY_CONTENT` |

The day cell and day header hooks stay, but cover fewer parts of the view. `DAY_CELL_CLASS_NAMES`, `DAY_CELL_CONTENT` and `DAY_HEADER_CLASS_NAMES` are renamed as listed under [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames). The others, such as `DAY_CELL_DID_MOUNT` and `DAY_HEADER_CONTENT`, keep their names. Add the hooks of the part they no longer cover:

| 7.x constants | No longer covers | Add |
|---|---|---|
| `Option.DAY_CELL_CLASS_NAMES`, `DAY_CELL_CONTENT`, `DAY_CELL_DID_MOUNT`, `DAY_CELL_WILL_UNMOUNT` | day columns of time grid views | `Option.DAY_LANE_CLASS`, `DAY_LANE_DID_MOUNT` and `DAY_LANE_WILL_UNMOUNT`. There is no content hook |
| `Option.DAY_HEADER_CLASS_NAMES`, `DAY_HEADER_CONTENT`, `DAY_HEADER_DID_MOUNT`, `DAY_HEADER_WILL_UNMOUNT` | day headings of the list view | `Option.LIST_DAY_HEADER_CLASS` and the other `LIST_DAY_HEADER_*` hooks. `LIST_DAY_HEADER_CONTENT` is called once per text of the heading, with `info.level` 0 for the `LIST_DAY_FORMAT` text and 1 for the `LIST_DAY_ALT_FORMAT` text |

```java
// 7.x set the class on every day cell
// was: calendar.setOption(Option.DAY_CELL_CLASS_NAMES, "my-day");
calendar.setOption(Option.DAY_CELL_CLASS, "my-day");
calendar.setOption(Option.DAY_LANE_CLASS, "my-day"); // the day columns of time grid views
```

The entry render hooks, such as `ENTRY_CLASS` and `ENTRY_CONTENT`, no longer apply to background entries. Background entries have hooks of their own, such as `Option.BACKGROUND_ENTRY_CLASS`:

```java
// 7.x also set the class on background entries
// was: calendar.setOption(Option.ENTRY_CLASS_NAMES, "holiday");
calendar.setOption(Option.BACKGROUND_ENTRY_CLASS, "holiday");
```

### Removed options

These options have no direct successor in the library 7.1, so their constants are removed:

| 7.x constant | What to do |
|---|---|
| `Option.ENTRY_BACKGROUND_COLOR`, `Option.ENTRY_BORDER_COLOR` | Use `Option.ENTRY_COLOR`, because the library 7.1 has one entry color. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors) |
| `Option.NATIVE_TOOLBAR_BUTTON_HINTS` | Use `Option.TODAY_HINT`, `Option.PREV_HINT` and `Option.NEXT_HINT`, one string each. View buttons keep using `Option.VIEW_HINT`. The library 7.1 sets the hint as `aria-label`, not as `title` |
| `Option.NATIVE_TOOLBAR_BUTTON_TEXT` | Use `Option.BUTTONS`, with one map per button: `setOption(Option.BUTTONS, Map.of("today", Map.of("text", "Heute")))`. The locale provides the default texts |
| `Option.NATIVE_TOOLBAR_DEFAULT_RANGE_SEPARATOR`, `Option.NATIVE_TOOLBAR_TITLE_RANGE_SEPARATOR` | Remove. The `Intl` API of the browser formats date ranges now |
| `Option.FIXED_MIRROR_PARENT` | Remove. The dragged entry is always attached to `<body>` |
| `Option.SLOT_LANE_CONTENT` | Remove. Slot lanes have no content hook anymore |
| `Option.TIME_HINT`, `Option.ENTRY_HINT` | Remove. The list view no longer renders the table headers that these options labeled |
| `Option.CONTENT_SECURITY_POLICY`, `Option.DRAG_SCROLL_ELS` | Remove. The library 7.1 does not read these options |

## Entries

### Custom properties become extended props

7.3 deprecated the custom property API, and 8.0 removes it. The removal includes `Entry.getDescription()` and `setDescription(String)`. Replace the custom property calls with extended props, as described in the 7.3 guide under [Custom properties to extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-to-extended-props).

**Change the Java calls and the JavaScript that reads the values together.** A custom property and an extended prop are stored apart, so JavaScript that reads a custom property does not find an extended prop. Search your Java code for `CustomProperty` and your JavaScript callbacks for `getCustomProperty`.

The add-on no longer adds `getCustomProperty` to the entry objects of the library. A JavaScript callback reads an extended prop as `info.event.extendedProps.<key>`. This works in every entry render hook and plugin, including the hooks that the library 7.1 split. See [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#split-render-hooks).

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

### Entry and entry source colors

The library 7.1 has one entry color and a contrast color for the text on it. The separate background and border colors are removed.

The text color methods are deprecated aliases of the contrast color methods, so replacing them is optional ([step 5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#upgrade-steps)).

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

The library sets both colors on the element of each entry, as the CSS variables `--fc-event-color` and `--fc-event-contrast-color`. The styles of the FullCalendar theme in use read them, so where the color shows depends on the theme. Your own styles can read them as well. See [Custom themes](https://fullcalendar.io/docs/custom-themes#event-colors) in the docs of the library.

If your design used a border color different from the background color, style the border with CSS. Add a class name to the entry and read the variable in your CSS:

```java
entry.addClassNames("important");
```

```css
.fc-event.important {
    border-left: 4px solid var(--fc-event-color);
}
```

The class `fc-event` marks foreground entries, and background entries carry `fc-bg-event`. The add-on adds both class names to the elements the library renders. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

`Entry.getClassNames()` and the other class name methods stay as they are. The add-on sends the class names to the client as the single string the library 7.1 expects.

### Entry recurrence

An entry repeats either through the built-in recurrence or through an `RRule`. The built-in recurrence consists of the days of the week, the recurring start and end date, and the recurring start and end time. The built-in recurrence and an `RRule` must not be combined, and 8.0 enforces it:

- `setRRule` with a rule removes the built-in recurrence.
- Each setter of the built-in recurrence, called with a value, removes the `RRule`, including its excluded dates and rules.
- Setting `null` leaves the other kind of recurrence as it is.
- The recurring duration applies to both and is kept.

```java
entry.setRRule(rule);
entry.setRecurringDaysOfWeek(DayOfWeek.MONDAY); // removes the RRule set before
```

The methods that combined the recurring date and time into a `LocalDateTime` are removed, because the date and the time apply independently. "Every day in March, each from 9:00 to 10:00" is a start date (1 March), an end date (1 April, because the end date is exclusive), a start time and an end time. It is not two points in time.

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

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`, and `getRecurringDuration` returns one. A string such as `"48:00:00"` becomes `Duration.ofHours(48)`. The ISO 8601 strings that the 7.x Javadoc also suggested, such as `"P3D"`, never worked, because the library does not parse them:

```java
// was: entry.setRecurringDuration("P3D");
entry.setRecurringDuration(Duration.ofDays(3));
```

The add-on sends the duration in hours, minutes and seconds, for example `"72:00:00"`. The library adds it in wall-clock time, so an occurrence ends at the same wall-clock time across a daylight saving change.

### Removed entry and event methods

These methods were deprecated before 7.3, and 8.0 removes them:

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

### Entry provider hooks

`InMemoryEntryProvider.onEntryUpdate` is `protected` now, like `onEntryAdd` and `onEntryRemove`, because it is a hook for subclasses. A subclass that overrides it as `public` needs no change. Code that called it from outside the provider calls `updateEntries` instead, which refreshes the entries on the client and then calls the hook. `updateEntries` only handles entries that are in the provider and already on the client:

```java
// was: provider.onEntryUpdate(entry);
provider.updateEntries(List.of(entry));
```

## Theming and CSS

The library 7.1 renders no semantic `fc-*` class names and ships its styling as themes. If your application styles the calendar, this is the largest change in 8.0.

- **FullCalendar themes:** choose a theme per calendar with `setTheme(String)`. `FullCalendarTheme` holds the names of the FullCalendar themes, for example `calendar.setTheme(FullCalendarTheme.CLASSIC)`. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes).
- **FullCalendar Vaadin theme:** the default theme takes its look from the Vaadin application theme (Lumo or Aura). It follows the light or dark color scheme of the application, and `Option.COLOR_SCHEME` overrides the color scheme per calendar.
- **Stable class names:** the add-on adds a documented set of the former class names to the elements the library renders, the popover and the dragged entry included. CSS that targets these classes keeps working. The list is on [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).
- **Palettes:** the FullCalendar themes other than the FullCalendar Vaadin theme bring a default palette, loaded inside the CSS cascade layer `fc-palette`. Your own palette or CSS variable overrides outside a cascade layer take precedence over it without any extra specificity. A palette applies to the whole page, not to a single calendar. See [Colors and palettes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#colors-and-palettes).

CSS that targets any other `fc-*` class, or that depends on the former DOM structure (`td`, `.fc-daygrid-day-frame`, `> a`), has to move to the stable class names or to the [class name options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#class-name-options-take-a-string):

```java
// was: CSS on .fc-daygrid-day-frame
calendar.setOption(Option.DAY_CELL_CLASS, "my-day");
```

### Removed theme variants

`HasTheme` and `FullCalendarVariant` are removed, because FullCalendar themes replace theme variants. `FullCalendar` no longer has the theme variant methods or the `HasTheme` methods. The table names their replacements.

| 7.x | 8.0 |
|---|---|
| `addThemeVariants(FullCalendarVariant.VAADIN)` | nothing, because the FullCalendar Vaadin theme is the default |
| `removeThemeVariants(FullCalendarVariant.VAADIN)` | `setTheme(FullCalendarTheme.CLASSIC)`, the classic theme of the library, or any other FullCalendar theme |
| `hasThemeVariant(FullCalendarVariant.VAADIN)` | `FullCalendarTheme.VAADIN.equals(getTheme())` |
| `addThemeName("my-look")` and CSS on `[theme~="my-look"]` | `addClassName("my-look")` and CSS on `.my-look` |

The calendar element has no `theme` attribute anymore. Rewrite selectors such as `vaadin-full-calendar[theme~="vaadin"]` to one of these:

- the element name `vaadin-full-calendar`
- a class you add with `addClassName`
- the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names)

CSS that restyled the Vaadin theme variant of 7.x through the CSS variables of the library 6.1, such as `--fc-border-color` or `--fc-event-bg-color`, has no effect anymore. The themes of the library 7.1 use their own variables. The `--vaadin-fc-*` variables of the Vaadin theme variant are removed as well.

Restyle the FullCalendar Vaadin theme with the `--fc-classic-*` variables on `.fc-vaadin`. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#fullcalendar-vaadin-theme).

```css
/* was: .vaadin-full-calendar.fc[theme~="vaadin"] { --fc-event-bg-color: #2e7d32; } */
.fc-vaadin {
    --fc-classic-event: #2e7d32;
}
```

## Scheduler

### Scheduler and license

The scheduler add-on wraps the FullCalendar Scheduler library 7.1 and is released as 8.0, together with the core add-on.

The library 7.1 replaced the GPLv3 with the AGPLv3 for open-source projects. It treats the GPL key as invalid and shows its license warning. If the frontend and backend of your project are open source under the AGPLv3, use `Scheduler.AGPL_V3_LICENSE_KEY`:

```java
// was: Scheduler.GPL_V3_LICENSE_KEY
calendar.setOption(SchedulerOption.LICENSE_KEY, Scheduler.AGPL_V3_LICENSE_KEY);
```

`Scheduler.GPL_V3_LICENSE_KEY` stays as a deprecated constant, so code that uses it compiles. The library rejects the key, though.

`DEVELOPER_LICENSE_KEY` and `NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` hold the Creative Commons non-commercial key, which the library 7.1 still accepts.

A commercial key works only if its free upgrade period covers the release of the library 7.1. Otherwise the library shows its warning for an outdated license. See [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated) and [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license).

### Printing

A printed scheduler now uses the printer-friendly rendering of the library instead of the screen layout. Check your printouts. `SchedulerOption.ENTRY_PRINT_LAYOUT` and `SchedulerOption.PRINT_MAX_ROWS` adjust them. See [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#printing) in the release notes.

### Removed scheduler methods

The API below is removed. The setters are removed from the `Scheduler` interface and from `FullCalendarScheduler` alike.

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
| `setResourceLabelClassNamesCallback(String)`, `setResourceLabelContentCallback(String)`, `setResourceLabelDidMountCallback(String)`, `setResourceLablelWillUnmountCallback(String)` | `setOption(SchedulerOption.RESOURCE_CELL_CLASS, …)` and the other `RESOURCE_CELL_*` hooks, each with `JsCallback.of(…)`. [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-options) says which hook replaces it in which view |
| `setResourceLaneClassNamesCallback(String)`, `setResourceLaneContentCallback(String)`, `setResourceLaneDidMountCallback(String)`, `setResourceLaneWillUnmountCallback(String)` | `setOption(SchedulerOption.RESOURCE_LANE_CLASS, …)` and the other `RESOURCE_LANE_*` hooks, each with `JsCallback.of(…)`. [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-options) lists the top and bottom content hooks |
| `Resource.getEvents()` | `getEntries()` |
| `ResourceEntry.assignResource(Resource)`, `assignResources(Resource...)` | `addResources(Resource...)` |
| `ResourceEntry.unassignAllResources()` | `removeAllResources()` |

### Extended props of resources

`Resource.getExtendedProps()` returns a read-only map now, as `Entry.getExtendedProps()` already did in 7.3. Code that writes into the map throws an `UnsupportedOperationException`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, which send the change to the client at once:

```java
// was: resource.getExtendedProps().put("room", "B 1.04");
resource.setExtendedProp("room", "B 1.04");
```

### Scheduler listener types

`addTimeslotClickedListener` and `addTimeslotsSelectedListener` take a `ComponentEventListener<TimeslotClickedEvent>` and a `ComponentEventListener<TimeslotsSelectedEvent>`. In 7.x they took a `ComponentEventListener<? extends TimeslotClickedEvent>` and a `ComponentEventListener<? extends TimeslotsSelectedEvent>`.

Lambdas and method references compile as before. A listener variable typed for `TimeslotClickedSchedulerEvent` or `TimeslotsSelectedSchedulerEvent` no longer compiles there. Register it with `addTimeslotClickedSchedulerListener` or `addTimeslotsSelectedSchedulerListener`:

```java
ComponentEventListener<TimeslotClickedSchedulerEvent> listener = event -> …;
// was: calendar.addTimeslotClickedListener(listener);
calendar.addTimeslotClickedSchedulerListener(listener);
```

### Scheduler options

The constants of `SchedulerOption` follow the option names of the library 7.1. A renamed constant keeps its old name as a deprecated alias that sends the same option. Replacing these aliases is optional ([step 5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#upgrade-steps)):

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

The group header hooks take effect in 8.0. 7.x sent them under keys such as `resourceGroupClassNames`, which the library does not read. A callback that you set for a group header in 7.x runs for the first time in 8.0, so check what it does.

In these callbacks the group value is `info.fieldValue`:

```java
calendar.setOption(SchedulerOption.RESOURCE_GROUP_HEADER_CONTENT, JsCallback.of(
        // was: "info => 'Floor ' + info.groupValue"
        "info => 'Floor ' + info.fieldValue"));
```

The library 7.1 split some hooks by the part of the view they render. These constants are removed:

| Removed | Replacement |
|---|---|
| `SchedulerOption.RESOURCE_LABEL_CLASS_NAMES`, `RESOURCE_LABEL_CONTENT`, `RESOURCE_LABEL_DID_MOUNT`, `RESOURCE_LABEL_WILL_UNMOUNT` in timeline views | `SchedulerOption.RESOURCE_CELL_CLASS` and the other `RESOURCE_CELL_*` hooks for the cells of the resource columns. Check `info.field === 'title'` to address only the title cell. The hooks run for group cells too, where `info.resource` is absent |
| `SchedulerOption.RESOURCE_LABEL_CLASS_NAMES`, `RESOURCE_LABEL_CONTENT`, `RESOURCE_LABEL_DID_MOUNT`, `RESOURCE_LABEL_WILL_UNMOUNT` in resource time grid and resource day grid views | `SchedulerOption.RESOURCE_DAY_HEADER_CLASS` and the other `RESOURCE_DAY_HEADER_*` hooks for the resource name headers |
| `SchedulerOption.RESOURCE_LANE_CONTENT` | `SchedulerOption.RESOURCE_LANE_TOP_CONTENT` and `RESOURCE_LANE_BOTTOM_CONTENT` |

Every `*_CLASS` hook takes a class name string or a callback that returns one, as described under [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#class-name-options-take-a-string).

### Resource columns

The column classes and methods below are deprecated and keep working. Replacing them is optional ([step 5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#upgrade-steps)):

| Deprecated | Replacement |
|---|---|
| `ResourceAreaColumn` | `ResourceColumn` |
| `ComponentResourceAreaColumn<T>` | `ComponentResourceColumn<T>` |
| `Scheduler.setResourceAreaColumns(…)` | `setResourceColumns(…)` |
| `withHeaderClassNames(…)`, `withCellClassNames(…)`, `getHeaderClassNames()`, `getCellClassNames()` | `withHeaderClass(…)`, `withCellClass(…)`, `getHeaderClass()`, `getCellClass()`, each with a class name string or a `JsCallback` that returns one |

The deprecated column classes extend the new ones, and their fluent methods return their own type.

`setOption(SchedulerOption.RESOURCE_COLUMNS, …)` with a `List<ResourceColumn>` is forwarded to `setResourceColumns`, so component columns work as they do with `setResourceColumns`. Any other value, such as a Jackson `ArrayNode`, is sent as it is.

`ComponentResourceAreaColumn` is no longer a `ResourceAreaColumn`, because both extend `ResourceColumn` now. Code that stores a component column in a `ResourceAreaColumn` variable has to use `ResourceColumn`. The example also replaces the deprecated class, which is optional:

```java
// was: ResourceAreaColumn column = new ComponentResourceAreaColumn<>(…);
ResourceColumn column = new ComponentResourceColumn<>(…);
```

### Resource entry colors

The library 7.1 has one entry color and a contrast color. Set the entry color of a resource with `Resource.setColor(…)` or the constructor. Where the color shows depends on the theme. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors).

The background and border color methods are removed. Replacing the deprecated text color methods is optional ([step 5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#upgrade-steps)).

```java
// was: resource.setEntryBackgroundColor("#3788d8");
resource.setColor("#3788d8");
```

| Removed or deprecated | Replacement |
|---|---|
| `Resource.setEntryBackgroundColor(…)`, `getEntryBackgroundColor()` (removed) | `setColor(…)`, `getColor()` |
| `Resource.setEntryBorderColor(…)`, `getEntryBorderColor()` (removed) | `setColor(…)`, or CSS through `setEntryClassNames(…)` |
| `Resource.setEntryTextColor(…)`, `getEntryTextColor()` (deprecated) | `setEntryContrastColor(…)`, `getEntryContrastColor()` |

`setEntryClassNames(Set<String>)` stays. The add-on sends the class names as one space-separated string.

## Platform and client packages

The core and the standard plugins of the library 7.1 ship as one package, `fullcalendar`, which is split into subpaths. The scheduler of the library ships as one package, `fullcalendar-scheduler`. The add-on declares these packages itself, so an application that only uses the Java API of the add-on needs no change.

If your own frontend code imports packages of the library, for example in custom views or plugins, replace `@fullcalendar/core` with `fullcalendar` and the view plugins with subpaths such as `fullcalendar/daygrid`. The rrule, google-calendar and icalendar plugins stay separate `@fullcalendar/*` packages. See the [upgrade guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-js).

```js
// was: import dayGridPlugin from '@fullcalendar/daygrid';
import dayGridPlugin from 'fullcalendar/daygrid';
```

Remove imports of `@fullcalendar/moment-timezone`, because the library 7.1 resolves time zones itself. Replace the formatting plugins:

| 7.x package | 8.0 package |
|---|---|
| `@fullcalendar/moment` | `@fullcalendar/format-moment` |
| `@fullcalendar/luxon3` | `@fullcalendar/format-luxon3` |

The older luxon plugins have no successor. The add-on no longer declares the moment packages, so add the packages your frontend code imports to your own dependencies.

The client element's `updateSize()` is removed, because the library 7.1 resizes itself. If you call it through JavaScript, remove the call:

```java
// was: calendar.getElement().callJsFunction("updateSize");
// nothing to call, because the library resizes itself
```

7.x suppressed the browser message `ResizeObserver loop completed with undelivered notifications` on the whole page, and 8.0 no longer does. The library 7.1 can trigger the message with its own size observers when the layout around the calendar changes. The message is harmless. If your error tracking reports it, filter it there.

## Removed API

8.0 removes the API that 7.x deprecated, with a few exceptions listed under [Deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#deprecated-api). If you did step 1 of the [upgrade steps](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#upgrade-steps) on 7.3, your code no longer uses it. This section covers code that still uses removed API.

- The API that 7.3 deprecated is described in the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api). It includes:
  - the custom properties, see also [Custom properties become extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#custom-properties-become-extended-props)
  - the client-side event sources, such as `ClientSideEventSource`
  - the scheduler grouping, such as `Scheduler.setGroupEntriesBy` and `SchedulerOption.GROUP_BY_RESOURCE`
  - the years and months of a `Delta`, such as `Delta.builder().years(…)`
- The other removed API is listed below.
- Removed API of a single area is described with its area, for example under [Removed entry and event methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-entry-and-event-methods) or [Removed scheduler methods](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-scheduler-methods).

### FullCalendarBuilder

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

### FullCalendar setters and getters

The typed setters and getters are replaced by the option API. A callback that 7.x took as a `String` is now a `JsCallback` that you pass to the matching option.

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

### Client-side event sources

7.3 renamed the client-side event sources to remote entry sources, together with their methods and event classes, and 8.0 removes the old names. Examples are `ClientSideEventSource`, `addClientSideEventSource` and `ExternalEntryDroppedEvent`. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#client-side-event-sources-to-remote-entry-sources) has the table of the old and the new names.

## Deprecated API

This section lists the API that 8.0 deprecates, and the 7.3 deprecations that 8.0 keeps. The API keeps working in 8.0 and will be removed in a future major version. The deprecation notes in the Javadoc name the replacement as well.

Some deprecations of 8.0 are described with their area:

- the option constants that 8.0 renamed, under [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames) and [Scheduler options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-options)
- the text color methods, under [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors) and [Resource entry colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#resource-entry-colors)
- the resource area column classes and methods, such as `ResourceAreaColumn`, under [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#resource-columns)
- `Scheduler.GPL_V3_LICENSE_KEY`, under [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-and-license)

Some API that 7.3 deprecated stays in 8.0, still deprecated. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) shows how to replace it:

- the toolbar model, such as `Header`, `Footer` and `ToolbarConverter`
- the valid range methods, such as `setValidRange` and `clearValidRange`
- the option constants that 7.3 renamed, such as `Option.MAX_ENTRIES_PER_DAY` and `SchedulerOption.ENTRY_RESOURCES_EDITABLE`

### Typed setters and getters that duplicate an option

These setters and getters are deprecated, because the option API is the one way to configure a calendar. The deprecated setters set the option, so `getOption` returns the value whether you call the setter or `setOption`.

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

`getOption(Option.TIMEZONE)` is empty while the option is not set. `getTimezone()` returns UTC in that case.

The deprecated `setTimezone` now always sets the option, also for the zone already in effect. So `setTimezone(Timezone.UTC)` makes `getOption(Option.TIMEZONE)` return UTC. In 7.x it set nothing when the zone was already in effect, which included UTC while no time zone was set.

### Options with a separate server-side value

The `setOption` overloads that take a separate value for the server side are deprecated:

- `FullCalendar.setOption(String, Object, Object, JsonItemPropertyConverter...)`
- `FullCalendar.setOption(Option, Object, Object)`
- `FullCalendarScheduler.setOption(SchedulerOption, Object, Object)`

They stored two values per option that nothing kept in sync. Pass the typed value instead. The converter of the option creates the client-side value from it, and `getOption` returns the typed value:

```java
// was: calendar.setOption(Option.LOCALE, locale.toLanguageTag().toLowerCase(), locale);
calendar.setOption(Option.LOCALE, locale);
```

For an option without a constant, `setOption(String, Object, JsonItemPropertyConverter...)` takes your own converter.

### JsonPropertyConverter

`JsonPropertyConverter` is deprecated, because no method of the add-on accepts it. Use `JsonItemPropertyConverter`, which `setOption` takes.
