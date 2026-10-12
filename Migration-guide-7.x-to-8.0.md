This guide covers upgrading from any 7.x release to 8.0.

8.0 wraps FullCalendar JS 7.1. Vaadin 25.x and Java 21 stay the same as in 7.x, so the upgrade touches the addon only, not your platform.

The 7.x line stays available and keeps receiving fixes. Upgrade when the new FullCalendar version or the new themes are worth the migration to you.

## Upgrade steps

1. **Upgrade to 7.3 first and remove every use of deprecated API.** 8.0 removes all of it, and the deprecation notes in 7.x name the replacement. Compiling against 7.3 with deprecation warnings enabled gives you the complete list. 7.3 already has the following parts of the 8.0 API. Code you move to them on 7.3 compiles unchanged on 8.0, apart from the imports of step 2. The [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) describe them.
   - the extended props of `Entry` and `Resource`
   - `withAutoBrowserTimezone()` and `withAutoUiLocale()` instead of `FullCalendarBuilder`
   - `getOptionOrDefault`
   - the remote entry sources and their event classes
   - the toolbar as a `Map` with `NativeToolbarParts`
   - `DateRange` for `Option.VALID_RANGE`
   - the renamed option constants that keep their option key, such as `Option.DAY_MAX_ENTRIES`. 8.0 keeps the old names as deprecated aliases. See step 5.
2. **Raise the addon dependency to 8.0 and fix the imports** of `Option` and `SchedulerOption`. See [Option enums are top-level types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-enums-are-top-level-types). If your own frontend code imports FullCalendar packages, see [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#platform-and-client-packages).
3. **Fix the remaining compile errors** with the tables in [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames), [Remote entry sources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#remote-entry-sources), [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-api) and [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-theme-variants).
4. **Check what compiles but behaves differently.**
   - All calendars: [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-values-sent-to-the-client), [Time zone and more link options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#time-zone-and-more-link-options), the JavaScript that reads [custom properties](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#custom-properties-become-extended-props), [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-recurrence), [Callbacks are passed to FullCalendar unwrapped](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#callbacks-are-passed-to-fullcalendar-unwrapped) and [Theming and CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#theming-and-css)
   - Scheduler only: [Dragging between resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#dragging-between-resources), the [license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-and-license) and [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#printing)

   Also read the [behavior changes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0) in the release notes. They list further changes that need no code change but may affect your application, for example `setOption(option, null)` and re-attaching a calendar.
5. **Optionally replace the API that 8.0 deprecates**. See [Deprecated API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#deprecated-api). It keeps working in 8.0. Deprecated aliases in the tables above, such as renamed option constants, fall under this step as well.

## Option API

### Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums in `org.vaadin.stefan.fullcalendar`. They are no longer nested in `FullCalendar` and `FullCalendarScheduler`. Change the imports, static imports included:

```java
// 7.x
import org.vaadin.stefan.fullcalendar.FullCalendar.Option;
import org.vaadin.stefan.fullcalendar.FullCalendarScheduler.SchedulerOption;

// 8.0
import org.vaadin.stefan.fullcalendar.Option;
import org.vaadin.stefan.fullcalendar.SchedulerOption;
```

Qualified uses change the same way: `FullCalendar.Option.LOCALE` becomes `Option.LOCALE`, `FullCalendarScheduler.SchedulerOption.LICENSE_KEY` becomes `SchedulerOption.LICENSE_KEY`.

### Option values sent to the client

Option values are converted to JSON the same way before attach, after attach, on re-attach and in view-specific options. A value without its own converter is serialized with Jackson, as the attached path already did. Options with a converter, such as `Option.LOCALE` or `Option.SCROLL_TIME`, are not affected.

Earlier versions sent the `toString()` text of a value set before attach, restored on re-attach or set per view. 8.0 sends these values differently.

- An object or record becomes a JSON object.
- A raw `LocalTime` or `LocalDateTime` keeps its seconds (`"10:00:00"`).
- A raw `Locale` uses a hyphen (`"de-DE"`).
- An object that only relied on its `toString()` and has no getters arrives as an empty JSON object `{}`.

Check the options you set with your own objects. A JavaScript callback that parsed a time value such as `"10:00"` now gets `"10:00:00"`. Pass the `String` instead, or let the class implement `ClientSideValue`:

```java
// 7.x, RoomLabel has a toString() but no getters. 8.0 sends {}
calendar.setOption("myOption", new RoomLabel("Room 4"));

// 8.0
calendar.setOption("myOption", new RoomLabel("Room 4").toString());
```

A `JsCallback` nested in a `Map` or `Collection` option value, such as a button's `click` in `Option.BUTTONS`, is sent as a callback now. Earlier versions sent it as text.

### Time zone and more link options

`MoreLinkClickedEvent` now also fires when `Option.MORE_LINK_CLICK` is a `JsCallback`. A value of the option set before the calendar is attached takes effect as well.

If you set `Option.MORE_LINK_CLICK` to a `JsCallback` and also added a `MoreLinkClickedEvent` listener, the listener now fires too. Make sure it does not repeat what your callback does.

`Option.TIMEZONE` takes a `Timezone` or a zone id such as `"Europe/Berlin"`. It stores a zone id as `Timezone`, so `getOption(Option.TIMEZONE)` returns a `Timezone` either way. The id `"local"` is rejected with an `IllegalArgumentException`, because the server needs the real zone to compute entry offsets.

### Callbacks are passed to FullCalendar unwrapped

To inject `getCustomProperty`, 7.x wrapped the entry render hooks, `ENTRY_OVERLAP`, `ENTRY_ALLOW` and `SELECT_OVERLAP` and called some of them with `this` set to the FullCalendar calendar object. 8.0 passes your callbacks to FullCalendar unwrapped. A render hook that reached the calendar through `this` can use `info.view.calendar` instead. `ENTRY_OVERLAP`, `ENTRY_ALLOW` and `SELECT_OVERLAP` get no view object.

## Option constants

### Option renames

Option constants follow the FullCalendar 7 option names. Where FullCalendar renamed an option one to one, the 8.0 constant carries the new name and the old constant remains as a deprecated alias for the same option, so your code still compiles once the imports are changed. Where FullCalendar split an option or removed it without a successor, the constant is gone and the sections below name what to use instead.

The same applies to constants the addon had named differently from FullCalendar. They now carry the FullCalendar name.

| 7.x constant | 8.0 constant | Note |
|---|---|---|
| `Option.MAX_ENTRIES_PER_DAY` | `Option.DAY_MAX_ENTRIES` | |
| `Option.DAY_MAX_EVENT_ROWS` | `Option.DAY_MAX_ENTRY_ROWS` | |
| `Option.DISPLAY_EVENT_END` | `Option.DISPLAY_ENTRY_END` | |
| `Option.FORCE_EVENT_DURATION` | `Option.FORCE_ENTRY_DURATION` | |
| `Option.PROGRESSIVE_EVENT_RENDERING` | `Option.PROGRESSIVE_ENTRY_RENDERING` | |
| `Option.EXTERNAL_EVENT_SOURCE_START_PARAM` | `Option.ENTRY_SOURCE_START_PARAM` | |
| `Option.EXTERNAL_EVENT_SOURCE_END_PARAM` | `Option.ENTRY_SOURCE_END_PARAM` | |
| `Option.EXTERNAL_EVENT_SOURCE_TIME_ZONE_PARAM` | `Option.ENTRY_SOURCE_TIME_ZONE_PARAM` | |
| `Option.EXTERNAL_EVENT_SOURCE_GOOGLE_CALENDAR_API_KEY` | `Option.ENTRY_SOURCE_GOOGLE_CALENDAR_API_KEY` | |
| `Option.NATIVE_TOOLBAR_VIEW_HINT` | `Option.VIEW_HINT` | |
| `SchedulerOption.ENTRY_RESOURCES_EDITABLE` | `SchedulerOption.ENTRY_RESOURCE_EDITABLE` | |
| `Option.ENTRY_TEXT_COLOR` | `Option.ENTRY_CONTRAST_COLOR` | |
| `Option.LIST_DAY_SIDE_FORMAT` | `Option.LIST_DAY_ALT_FORMAT` | |
| `Option.MULTI_MONTH_MIN_WIDTH` | `Option.SINGLE_MONTH_MIN_WIDTH` | The width now includes the month's padding |
| `Option.MULTI_MONTH_TITLE_FORMAT` | `Option.SINGLE_MONTH_TITLE_FORMAT` | |
| `Option.SLOT_LABEL_FORMAT` | `Option.SLOT_HEADER_FORMAT` | |
| `Option.SLOT_LABEL_INTERVAL` | `Option.SLOT_HEADER_INTERVAL` | |
| `Option.STICKY_FOOTER_SCROLLBAR` | `Option.FOOTER_SCROLLBAR_STICKY` | |
| `Option.STICKY_HEADER_DATES` | `Option.TABLE_HEADER_STICKY` | List view day headings are always sticky now |
| `Option.WEEK_TEXT` | `Option.WEEK_TEXT_SHORT` | |
| `Option.DAY_POPOVER_FORMAT` | `Option.POPOVER_FORMAT` | |
| `Option.ENTRY_CLASS_NAMES` | `Option.ENTRY_CLASS` | Class name string. See below |
| `Option.DAY_CELL_CLASS_NAMES` | `Option.DAY_CELL_CLASS` | Day grid cells and the popover body only. Time grid day columns use `Option.DAY_LANE_CLASS`. See below |
| `Option.DAY_CELL_CONTENT` | `Option.DAY_CELL_TOP_CONTENT` | Day grid cells only. See below |
| `Option.DAY_HEADER_CLASS_NAMES` | `Option.DAY_HEADER_CLASS` | Also applies to the popover header |
| `Option.SLOT_LABEL_CLASS_NAMES` | `Option.SLOT_HEADER_CLASS` | |
| `Option.SLOT_LABEL_CONTENT` | `Option.SLOT_HEADER_CONTENT` | |
| `Option.SLOT_LABEL_DID_MOUNT` | `Option.SLOT_HEADER_DID_MOUNT` | |
| `Option.SLOT_LABEL_WILL_UNMOUNT` | `Option.SLOT_HEADER_WILL_UNMOUNT` | |
| `Option.SLOT_LANE_CLASS_NAMES` | `Option.SLOT_LANE_CLASS` | |
| `Option.VIEW_CLASS_NAMES` | `Option.VIEW_CLASS` | |
| `Option.MORE_LINK_CLASS_NAMES` | `Option.MORE_LINK_CLASS` | |
| `Option.NO_ENTRIES_CLASS_NAMES` | `Option.NO_ENTRIES_CLASS` | |

### Class name options take a string

FullCalendar 7 renamed every `*ClassNames` option to `*Class` and accepts a single string of space-separated class names, or a callback returning one. It drops an array with a console warning, so a callback that returned `['a', 'b']` in 7.x has to return `'a b'`:

```java
// 7.x
calendar.setOption(Option.ENTRY_CLASS_NAMES, JsCallback.of("function(arg) { return ['urgent', 'large']; }"));

// 8.0
calendar.setOption(Option.ENTRY_CLASS, JsCallback.of("function(arg) { return 'urgent large'; }"));
calendar.setOption(Option.DAY_HEADER_CLASS, "my-header"); // a plain string needs no callback
```

The entry hooks (`ENTRY_CLASS`, `ENTRY_CONTENT`, `ENTRY_DID_MOUNT`, `ENTRY_WILL_UNMOUNT`) no longer apply to background entries.

### Split render hooks

FullCalendar 7 split some render hooks by the part of the view they render. The 7.x constants are removed, because each of them now stands for more than one setting. Use the constant for the part you styled:

| 7.x constants | 8.0 constants |
|---|---|
| `Option.NOW_INDICATOR_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` | `Option.NOW_INDICATOR_HEADER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` for the arrow in the time axis (7.x: `info.isAxis` true), `Option.NOW_INDICATOR_LINE_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` for the line across the day |
| `Option.WEEK_NUMBER_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` | `Option.INLINE_WEEK_NUMBER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` in day grid views, `Option.WEEK_NUMBER_HEADER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` in time grid views |
| `Option.ALL_DAY_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` | `Option.ALL_DAY_HEADER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` for the all-day header in time grid views. In list view, the "all-day" text of an entry is part of the entry hooks (`ENTRY_CONTENT` and the others) |
| `Option.DAY_CELL_CLASS_NAMES`, `DAY_CELL_DID_MOUNT`, `DAY_CELL_WILL_UNMOUNT` in time grid views | `Option.DAY_LANE_CLASS`, `DAY_LANE_DID_MOUNT`, `DAY_LANE_WILL_UNMOUNT`. The time grid day column has no content hook anymore |
| `Option.DAY_HEADER_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` in list view | `Option.LIST_DAY_HEADER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT`. `LIST_DAY_HEADER_CONTENT` is called once per text of the heading, with `info.level` 0 for the `LIST_DAY_FORMAT` text and 1 for the `LIST_DAY_ALT_FORMAT` text |
| `Option.NATIVE_TOOLBAR_BUTTON_HINTS` | `Option.TODAY_HINT`, `Option.PREV_HINT`, `Option.NEXT_HINT`, one string each. View buttons keep using `Option.VIEW_HINT`. FullCalendar 7 sets the hint as `aria-label`, not as `title` |

### Removed options

These options have no successor in FullCalendar 7. The constants are removed:

| 7.x constant | What to do |
|---|---|
| `Option.ENTRY_BACKGROUND_COLOR`, `Option.ENTRY_BORDER_COLOR` | Use `Option.ENTRY_COLOR`. FullCalendar 7 has one entry color. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors) |
| `Option.NATIVE_TOOLBAR_BUTTON_TEXT` | Use `Option.BUTTONS`, one map per button: `setOption(Option.BUTTONS, Map.of("today", Map.of("text", "Heute")))`. The locale provides the default texts |
| `Option.NATIVE_TOOLBAR_DEFAULT_RANGE_SEPARATOR`, `Option.NATIVE_TOOLBAR_TITLE_RANGE_SEPARATOR` | Remove. The browser's `Intl` API formats date ranges now |
| `Option.FIXED_MIRROR_PARENT` | Remove. The dragged entry is always attached to `<body>` |
| `Option.SLOT_LANE_CONTENT` | Remove. Slot lanes have no content hook anymore |
| `Option.TIME_HINT`, `Option.ENTRY_HINT` | Remove. The list view no longer renders the table headers these labelled |
| `Option.CONTENT_SECURITY_POLICY`, `Option.DRAG_SCROLL_ELS` | Remove. FullCalendar 7 does not read these options |

`Option.INITIAL_DATE` is new and takes a `LocalDate`. Use it instead of the `"initialDate"` string key:

```java
// 7.x
calendar.setOption("initialDate", LocalDate.of(2025, 3, 1).toString());

// 8.0
calendar.setOption(Option.INITIAL_DATE, LocalDate.of(2025, 3, 1));
```

## Entries

### Custom properties become extended props

**Change the Java calls and the JavaScript that reads the values together.** On 7.x the two APIs are separate. `getExtendedProp` does not find a value set with `setCustomProperty`, and the client reads a custom property with `getCustomProperty`. Search your Java code for `CustomProperty` and your JavaScript callbacks for `getCustomProperty`.

Custom properties are now sent to the client as FullCalendar's own `extendedProps`. A JavaScript callback reads them as `info.event.extendedProps.<key>`, in every entry render hook and plugin, including the split class hooks of FullCalendar 7. The addon no longer injects `getCustomProperty` into FullCalendar's event objects.

The server API is named after `extendedProps` as well. The `*CustomProperty*` methods are removed. 7.3 already has the extended prop methods and deprecates the custom property methods. The description getter and setter go too, because the description was not a FullCalendar property but a custom property under a fixed key. New is `hasExtendedProp(String)` on `Entry` and `Resource`, which tells a key set to `null` apart from an absent key.

As with custom properties in 7.x, a changed extended prop of an entry that is already shown reaches the client after `getEntryProvider().refreshItem(entry)`.

| Removed | Replacement |
|---|---|
| `Entry.setCustomProperty(String, Object)` | `setExtendedProp(String, Object)` |
| `Entry.getCustomProperty(String)` | `getExtendedProp(String)`, which returns `Object`, or `getExtendedProp(String, T defaultValue)` for a typed value. The default is returned only when the key is not set. A key set to `null` returns `null` |
| `Entry.removeCustomProperty(String)` | `removeExtendedProp(String)` |
| `Entry.removeCustomProperty(String, Object)` | none. Check the value with `getExtendedProp`, then call `removeExtendedProp` |
| `Entry.setCustomProperties(Map)` | `setExtendedProps(Map)`, which copies the map. `null` clears the extended props |
| `Entry.getCustomProperties()`, `getCustomPropertiesOrEmpty()`, `getOrCreateCustomProperties()` | `getExtendedProps()`, which never returns `null` and is read-only. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps` |
| `Entry.getDescription()`, `setDescription(String)` | none. The description was a plain custom property under the key `"description"`. Use `getExtendedProp("description", null)` and `setExtendedProp("description", value)` |
| `Entry.EntryCustomProperties` with its `DESCRIPTION` key | none. Use the key `"description"` directly |
| `Resource.addExtendedProps(String, Object)` | `setExtendedProp(String, Object)` |
| `Resource.removeExtendedProps(String)` | `removeExtendedProp(String)` |
| `Resource.removeExtendedProps(String, Object)` | none. See `Entry.removeCustomProperty(String, Object)` |
| `Resource.getExtendedProps()`, returning a modifiable `HashMap` | `getExtendedProps()`, returning a read-only `Map`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or the new `setExtendedProps(Map)` |
| JS: `info.event.getCustomProperty(key, defaultValue)` | `info.event.extendedProps.key ?? defaultValue`. Before 7.3 the helper also returned the default for `0`, `false` and `""`. Use `\|\|` if your code relied on that |
| JS: `FullCalendar.getCustomProperty(event, key, defaultValue)` | `event.extendedProps[key]` |
| JS: `FullCalendar.setCustomProperty(event, key, value)` | FullCalendar's `event.setExtendedProp(key, value)`, which also re-renders the entry |

```java
// 7.x
entry.setCustomProperty("department", "Engineering");
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        "info => info.el.title = info.event.getCustomProperty('department', '')"));

// 8.0
entry.setExtendedProp("department", "Engineering");
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
        "info => info.el.title = info.event.extendedProps.department ?? ''"));
```

A value that is not a string, number, boolean, map, collection, array or `JsonNode` is now serialized with Jackson. 7.x sent its `toString()`, so a POJO arrived as `"User@1a2b"`. Entries the client sends back (`EntryReceiveEvent`, `DropEvent`) carry the values as parsed from JSON, so an object arrives as a `Map`.

### Entry and entry source colors

FullCalendar 7 knows one entry color and a contrast color for the text on it. The separate background, border and text colors are gone:

| 7.x | 8.0 |
|---|---|
| `Entry.setBackgroundColor(String)`, `setBorderColor(String)` and their getters | `setColor(String)` |
| `Entry.setTextColor(String)`, `getTextColor()` | `setContrastColor(String)`, `getContrastColor()`. The old methods remain as deprecated aliases |
| `ClientSideEventSource.withBackgroundColor(String)`, `withBorderColor(String)` | `RemoteEntrySource.withColor(String)` |
| `ClientSideEventSource.withTextColor(String)` | `RemoteEntrySource.withContrastColor(String)`. `withTextColor` remains as a deprecated alias |

FullCalendar sets both colors on each entry's element as the CSS variables `--fc-event-color` and `--fc-event-contrast-color`. The theme's styles read them, so where the color shows depends on the theme. Your own styles can read them as well. If your design used a border color different from the background color, style it with CSS through a class name (`Entry.addClassNames(…)`):

```css
.fc-event.important {
    border-left: 4px solid var(--fc-event-color);
}
```

The class `fc-event` marks foreground entries. Background entries carry `fc-bg-event`. See [Custom themes: event colors](https://fullcalendar.io/docs/custom-themes#event-colors) in the FullCalendar docs.

`Entry.getClassNames()` and the other class name methods stay as they are. The addon sends the class names to the client as the single string FullCalendar 7 expects.

### Entry recurrence

An entry repeats either through the built-in recurrence (days of week, recurring start and end date, recurring start and end time) or through an `RRule`. The two must not be combined, and 8.0 enforces it. `setRRule` with a non-null rule removes the built-in recurrence. Each built-in recurrence setter called with a non-null value removes the `RRule`, including its excluded dates and rules. Setting `null` removes nothing on the other side. The recurring duration applies to both and is kept.

The methods that combined the recurrence date and time into a `LocalDateTime` are removed, because the date and the time apply independently. "Every day in March, each 9:00 to 10:00" is a start date (1 March), an end date (1 April, because the end date is exclusive), a start time and an end time, not two points in time.

| Removed | Replacement |
|---|---|
| `Entry.setRecurringStart(LocalDateTime)` | `setRecurringStartDate(LocalDate)` and `setRecurringStartTime(LocalTime)` |
| `Entry.setRecurringEnd(LocalDateTime)` | `setRecurringEndDate(LocalDate)` and `setRecurringEndTime(LocalTime)` |
| `Entry.getRecurringStart()` | `getRecurringStartDate()` and `getRecurringStartTime()` |
| `Entry.getRecurringEnd()` | `getRecurringEndDate()` and `getRecurringEndTime()`. The removed method returned 23:59:59 when no end time was set |
| `Entry.clearRecurringStart()` | `setRecurringStartDate(null)` and `setRecurringStartTime((LocalTime) null)` |
| `Entry.clearRecurringEnd()` | `setRecurringEndDate(null)` and `setRecurringEndTime((LocalTime) null)` |

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`, and `getRecurringDuration` returns one. The ISO 8601 strings that the 7.x Javadoc suggested, such as `"P3D"`, never worked. FullCalendar does not parse them and silently uses the default duration instead.

```java
// 7.x
entry.setRecurringDuration("P3D"); // ignored by FullCalendar

// 8.0
entry.setRecurringDuration(Duration.ofDays(3));
```

The duration is sent in hours, minutes and seconds, for example `"72:00:00"`. FullCalendar adds it in wall-clock time, so an occurrence ends at the same wall-clock time across a daylight saving change.

### Entries and event classes

| Removed | Replacement |
|---|---|
| `Entry.assignClassName(String)`, `assignClassNames(String...)` | `addClassNames(String...)` |
| `Entry.assignClassNames(Collection)` | `addClassNames(Collection)` |
| `Entry.unassignClassName(String)`, `unassignClassNames(String...)` | `removeClassNames(String...)` |
| `Entry.unassignClassNames(Collection)` | `removeClassNames(Collection)` |
| `Entry.unassignAllClassNames()` | `removeClassNames()` |
| `EntryDataEvent.createCopyBasedOnChanges()` | `getChangesAsEntry()` |
| `ViewRenderEvent.getName()` | `getViewName()` |
| `Delta.getYears()`, `Delta.getMonths()` | none, because in practice FullCalendar never reports a year or month delta. Use `getDays()` |

`Delta` has no years and months parts anymore, because in practice FullCalendar reports the date part of a drop or resize delta in days. The constructor takes `(days, hours, minutes, seconds)` instead of `(years, months, days, hours, minutes, seconds)`, and the builder has no `years(…)` and `months(…)`. Code that built a delta with years or months converts that span to days itself. `Delta.fromLocalDates` returns the span in days as well, which also fixes a wrong delta across a month end. Up to 7.2, from 31 January to 1 February 2025 it returned `months: 1, days: -30`, which `applyOn(31 January)` turned into 29 January.

`InMemoryEntryProvider.onEntryUpdate` is `protected` now, like `onEntryAdd` and `onEntryRemove`. A subclass that overrides it declares it `protected` or `public`. Code that called it from outside the provider calls `updateEntries` instead, which refreshes the entries on the client and then calls the hook.

## Theming and CSS

FullCalendar 7 renders no semantic `fc-*` class names and ships its styling as themes. This is the largest change in 8.0 if your application styles the calendar.

- **FullCalendar themes:** choose a theme per calendar with `setTheme(String)`. `FullCalendarTheme` holds the names of the themes the addon ships: `VAADIN` (the default), `CLASSIC`, `MONARCH`, `BREEZY`, `FORMA` and `PULSE`, for example `calendar.setTheme(FullCalendarTheme.CLASSIC)`.
- **FullCalendar Vaadin theme:** the default theme takes its look from the Vaadin application theme (Lumo or Aura) and follows the application's light or dark color scheme. `Option.COLOR_SCHEME` overrides the color scheme per calendar.
- **Stable class names:** the addon adds a documented set of the former v6 class names to the elements FullCalendar renders, the popover and the dragged entry included. CSS that targets these classes keeps working. CSS that targets any other `fc-*` class, or that depends on the v6 DOM structure (`td`, `.fc-daygrid-day-frame`, `> a`), has to move to these classes or to FullCalendar's class name options. The list is on [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).
- **Palettes:** each stock theme brings its default palette, loaded inside the CSS cascade layer `fc-palette`. Your own palette or CSS variable overrides take precedence over it without any extra specificity. Palettes act page-wide. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#colors-and-palettes).

### Removed theme variants

`HasTheme` and `FullCalendarVariant` are removed, because FullCalendar themes replace theme variants. `FullCalendar` no longer has `addThemeVariants`, `removeThemeVariants`, `hasThemeVariant` or the `HasTheme` methods (`addThemeName`, `setThemeName`, `getThemeNames`, …).

| 7.x | 8.0 |
|---|---|
| `addThemeVariants(FullCalendarVariant.VAADIN)` | nothing. The FullCalendar Vaadin theme is the default |
| `removeThemeVariants(FullCalendarVariant.VAADIN)` | `setTheme(FullCalendarTheme.CLASSIC)` for the FullCalendar look, or another theme |
| `hasThemeVariant(FullCalendarVariant.VAADIN)` | `FullCalendarTheme.VAADIN.equals(getTheme())` |
| `addThemeName("my-look")` and CSS on `[theme~="my-look"]` | `addClassName("my-look")` and CSS on `.my-look` |

The calendar element has no `theme` attribute anymore. Rewrite selectors like `vaadin-full-calendar[theme~="vaadin"]` to class names: `vaadin-full-calendar` (the element), a class you add with `addClassName`, or the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

CSS that restyled the 7.x Vaadin variant through FullCalendar 6 variables (`--fc-border-color`, `--fc-event-bg-color`, …) has no effect anymore, because FullCalendar 7 themes use their own variables. The `--vaadin-fc-*` variables of the 7.x Vaadin variant are removed as well.

Restyle the FullCalendar Vaadin theme with the `--fc-classic-*` variables on `.fc-vaadin`, for example `.fc-vaadin { --fc-classic-event: #2e7d32; }`. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#fullcalendar-vaadin-theme).

## Scheduler

### Scheduler and license

The scheduler moves to FullCalendar Scheduler 7.1 together with the core addon, so both are released as 8.0.

FullCalendar 7 replaced the GPLv3 license with the AGPLv3 for open-source projects, so it treats the GPL key as invalid and shows its license warning. Use `Scheduler.AGPL_V3_LICENSE_KEY` if your project's frontend and backend are open source under the AGPLv3. `GPL_V3_LICENSE_KEY` is deprecated.

`DEVELOPER_LICENSE_KEY` and `NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` hold the Creative Commons non-commercial key, which FullCalendar 7 still accepts. A commercial key works only if its free upgrade period covers the FullCalendar 7 release. Otherwise FullCalendar shows the outdated license warning. See [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated) and [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license).

### Printing

`FullCalendarScheduler` loads FullCalendar's `adaptive` premium plugin now. Printing a scheduler uses FullCalendar's printer-friendly rendering instead of the screen layout. Check your printouts. `SchedulerOption.ENTRY_PRINT_LAYOUT` and `SchedulerOption.PRINT_MAX_ROWS` adjust it.

### Scheduler API

The setters are removed from the `Scheduler` interface and from `FullCalendarScheduler` alike.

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
| `setEntryResourceEditable(boolean)` | `setOption(SchedulerOption.ENTRY_RESOURCE_EDITABLE, …)`, which controls whether entries can be dragged between resources. Without a value it follows `Option.EDITABLE` |
| `setResourceLabelClassNamesCallback(String)`, `setResourceLabelContentCallback(String)`, `setResourceLabelDidMountCallback(String)`, `setResourceLablelWillUnmountCallback(String)` | `setOption(SchedulerOption.RESOURCE_CELL_CLASS, …)`, `RESOURCE_CELL_CONTENT`, `RESOURCE_CELL_DID_MOUNT`, `RESOURCE_CELL_WILL_UNMOUNT`, each with `JsCallback.of(…)`. In resource time grid and day grid views the resource name headers use `RESOURCE_DAY_HEADER_*`. See below |
| `setResourceLaneClassNamesCallback(String)`, `setResourceLaneContentCallback(String)`, `setResourceLaneDidMountCallback(String)`, `setResourceLaneWillUnmountCallback(String)` | `setOption(SchedulerOption.RESOURCE_LANE_CLASS, …)`, `RESOURCE_LANE_TOP_CONTENT` and `RESOURCE_LANE_BOTTOM_CONTENT` (the former `RESOURCE_LANE_CONTENT` is split), `RESOURCE_LANE_DID_MOUNT`, `RESOURCE_LANE_WILL_UNMOUNT`, each with `JsCallback.of(…)` |
| `Resource.getEvents()` | `getEntries()` |
| `ResourceEntry.assignResource(Resource)`, `assignResources(Resource...)` | `addResources(Resource...)` |
| `ResourceEntry.unassignAllResources()` | `removeAllResources()` |

### Dragging between resources

In resource views, a calendar with `Option.EDITABLE` or `SchedulerOption.ENTRY_RESOURCE_EDITABLE` set to `false` now keeps its entries in place. Up to 7.2 every `ResourceEntry` sent `resourceEditable: true`. FullCalendar makes an entry draggable as soon as it may change its resource, so every entry in a resource view could be dragged.

A `ResourceEntry` now sends the flag only when it is set. Without it the entry follows `ENTRY_RESOURCE_EDITABLE`, which FullCalendar inherits from `Option.EDITABLE`. The addon sets `Option.EDITABLE` to `true` by default, so calendars that keep the defaults behave as before.

Set the flag on entries that should still move between resources:

```java
calendar.setOption(Option.EDITABLE, false);
entry.setResourceEditable(true); // this entry can still be dragged to another resource
```

`setResourceEditable` takes a `Boolean` now, so code compiled against 7.2 or older needs a recompile.

### Scheduler listener types

A listener added with `addEntryDroppedSchedulerListener` keeps working. `addEntryDroppedListener` now delivers the same event type on the scheduler.

`EntryDroppedSchedulerEvent` extends `EntryDroppedEvent` now and is still an `EntryTimeChangedEvent`. On the scheduler, `addEntryDroppedListener` registers the listener for `EntryDroppedSchedulerEvent`, so the listener receives the scheduler event and can cast to it.

`addTimeslotClickedListener` and `addTimeslotsSelectedListener` take `ComponentEventListener<TimeslotClickedEvent>` and `ComponentEventListener<TimeslotsSelectedEvent>` instead of `ComponentEventListener<? extends …>`. Lambdas and method references compile as before. A listener variable typed for `TimeslotClickedSchedulerEvent` or `TimeslotsSelectedSchedulerEvent` no longer compiles there. Register it with `addTimeslotClickedSchedulerListener` or `addTimeslotsSelectedSchedulerListener`.

### Scheduler options

The `SchedulerOption` constants follow the FullCalendar 7 option names. A renamed constant keeps its old name as a deprecated alias that sends the same option key. It will be removed in a later major version. Replacing the aliases in the first table is optional (step 5). The constants in the second table are removed.

| Deprecated | Replacement |
|---|---|
| `RESOURCE_AREA_COLUMNS` | `RESOURCE_COLUMNS` |
| `RESOURCE_AREA_WIDTH` | `RESOURCE_COLUMNS_WIDTH` |
| `RESOURCE_AREA_HEADER_CONTENT` | `RESOURCE_COLUMN_HEADER_CONTENT` |
| `RESOURCE_AREA_HEADER_CLASS_NAMES` | `RESOURCE_COLUMN_HEADER_CLASS` |
| `RESOURCE_AREA_HEADER_DID_MOUNT`, `_WILL_UNMOUNT` | `RESOURCE_COLUMN_HEADER_DID_MOUNT`, `_WILL_UNMOUNT` |
| `RESOURCE_LANE_CLASS_NAMES` | `RESOURCE_LANE_CLASS` |
| `RESOURCE_GROUP_LANE_CLASS_NAMES` | `RESOURCE_GROUP_LANE_CLASS` |
| `RESOURCE_GROUP_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` | `RESOURCE_GROUP_HEADER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` |

The group header hooks need a closer look. The old constants sent the key `resourceGroupClassNames`, which FullCalendar does not read, so they never had an effect. The new constants send `resourceGroupHeader*`. In the callbacks the group value is `info.fieldValue` (formerly `groupValue`).

FullCalendar 7 split some hooks by view part. These constants are removed:

| Removed | Replacement |
|---|---|
| `RESOURCE_LABEL_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` | `RESOURCE_CELL_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` for the cells of the resource columns in timeline views. Check `info.field === 'title'` to address only the title cell. The hooks fire for group cells too, where `info.resource` is absent |
| `RESOURCE_LABEL_CLASS_NAMES`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` | `RESOURCE_DAY_HEADER_CLASS`, `_CONTENT`, `_DID_MOUNT`, `_WILL_UNMOUNT` for the resource name headers in resource time grid and resource day grid views |
| `RESOURCE_LANE_CONTENT` | `RESOURCE_LANE_TOP_CONTENT` and `RESOURCE_LANE_BOTTOM_CONTENT`. `RESOURCE_LANE_TOP_CLASS` and `RESOURCE_LANE_BOTTOM_CLASS` are new |
| `GROUP_BY_RESOURCE`, `GROUP_BY_DATE_AND_RESOURCE` | None. They are FullCalendar 3 options and had no effect since FullCalendar 4 |
| `Scheduler.setGroupEntriesBy(GroupEntriesBy)`, `GroupEntriesBy` | `SchedulerOption.DATES_ABOVE_RESOURCES`. `true` replaces `DATE_RESOURCE`, `false` (the default) replaces `RESOURCE_DATE`. `NONE` has no equivalent. `setGroupEntriesBy` never switched the view. Resources show as columns in a vertical resource view, for example `SchedulerView.RESOURCE_TIME_GRID_DAY` |

Every `*_CLASS` hook takes a class name string or a callback returning one. FullCalendar 7 drops arrays.

`setOption(SchedulerOption.RESOURCE_COLUMNS, List<ResourceColumn>)` is forwarded to `setResourceColumns`, so component columns get bound. Raw JSON is sent as it is.

### Resource columns

The column classes and methods below are deprecated and keep working. Replacing them is optional (step 5).

| Deprecated | Replacement |
|---|---|
| `ResourceAreaColumn` | `ResourceColumn` |
| `ComponentResourceAreaColumn<T>` | `ComponentResourceColumn<T>` |
| `Scheduler.setResourceAreaColumns(...)` | `setResourceColumns(...)` |
| `withHeaderClassNames(...)`, `withCellClassNames(...)`, `getHeaderClassNames()`, `getCellClassNames()` | `withHeaderClass(...)`, `withCellClass(...)`, `getHeaderClass()`, `getCellClass()`, each with a class name string or a `JsCallback` returning one |

The deprecated column classes extend the new ones, and their fluent methods return their own type. `ComponentResourceAreaColumn` is not a `ResourceAreaColumn` anymore, because both extend `ResourceColumn`. Code that stores a component column in a `ResourceAreaColumn` variable has to use `ResourceColumn`.

### Resource entry colors

FullCalendar 7 has one entry color (`eventColor`) and a contrast color. Set the entry color with `Resource.setColor(...)` or the constructor. Where the color shows depends on the theme. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors).

| Removed or deprecated | Replacement |
|---|---|
| `Resource.setEntryBackgroundColor(...)`, `getEntryBackgroundColor()` (removed) | `setColor(...)` |
| `Resource.setEntryBorderColor(...)`, `getEntryBorderColor()` (removed) | `setColor(...)`, or CSS through `setEntryClassNames(...)` |
| `Resource.setEntryTextColor(...)`, `getEntryTextColor()` (deprecated) | `setEntryContrastColor(...)`, `getEntryContrastColor()` |

`setEntryClassNames(Set<String>)` stays. The addon sends it as one space-separated `eventClass` string.

## Platform and client packages

FullCalendar 7 ships as one `fullcalendar` package with subpaths instead of one package per plugin, and the scheduler as one `fullcalendar-scheduler` package. The addon declares these packages itself, so an application that uses the addon's Java API needs no change.

You need to act if your application imports FullCalendar packages in its own frontend code (custom views, own plugins). Replace the `@fullcalendar/*` v6 imports with the v7 subpaths. See the [FullCalendar v7 upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6). The moment, moment-timezone and luxon plugins no longer exist in FullCalendar 7.

The client element's `updateSize()` is removed, because FullCalendar 7 resizes itself. If you call it through JavaScript, remove the call:

```java
// 7.x, remove in 8.0
calendar.getElement().callJsFunction("updateSize");
```

7.x suppressed the browser message `ResizeObserver loop completed with undelivered notifications` on the whole page. 8.0 no longer does. FullCalendar 7 can trigger the message with its own size observers when the layout around the calendar changes. It is harmless. If your error tracking reports it, filter it there.

## Removed API

All members that were deprecated in 7.x are removed in 8.0, as is `FullCalendarBuilder` with its `ExtensionNotFoundException`.

The typed setters and getters give way to the option API. A callback that 7.x took as a `String` is now a `JsCallback` passed to the matching option:

```java
// 7.x
calendar.setLocale(Locale.GERMAN);
calendar.setEntryClassNamesCallback("function(arg) { return ['urgent']; }");

// 8.0
calendar.setOption(Option.LOCALE, Locale.GERMAN);
calendar.setOption(Option.ENTRY_CLASS, JsCallback.of("function(arg) { return 'urgent'; }"));
```

### FullCalendarBuilder

Construct `FullCalendar` or `FullCalendarScheduler` directly and call the replacement on the new instance:

```java
// 7.x
FullCalendarScheduler scheduler = (FullCalendarScheduler) FullCalendarBuilder.create()
    .withScheduler(licenseKey)
    .withEntryLimit(5)
    .withLocale(Locale.GERMAN)
    .build();

// 8.0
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
| `.withInitialEntries(entries)` | `calendar.getEntryProvider().asInMemory().addEntries(entries)`, as long as the default in-memory entry provider is in place |
| `.withInitialView(view)` | `setOption(Option.INITIAL_VIEW, view.getClientSideValue())` |
| `.withLocale(l)` | `setOption(Option.LOCALE, l)` |
| `.withTimezone(t)` | `setOption(Option.TIMEZONE, t)` |
| `.withBusinessHours(h)` | `setOption(Option.BUSINESS_HOURS, h)` |
| `.withDirection(d)` | `setOption(Option.DIRECTION, d.getClientSideValue())` |
| `.withEntryContent(js)` | `setOption(Option.ENTRY_CONTENT, JsCallback.of(js))` |
| `.withAutoBrowserTimezone()` | `calendar.withAutoBrowserTimezone()` |
| `.withAutoBrowserLocale()` | `calendar.withAutoUiLocale()`. It sets the UI locale on attach and follows `UI.setLocale` |
| `.withCustomCalendarViews(views)` | `setCustomCalendarViews(views)` |
| `.withCustomType(Cls.class).build()` | `new Cls()` |

### FullCalendar

| Removed | Replacement |
|---|---|
| `FullCalendar(int entryLimit)` | `new FullCalendar()`, then `setOption(Option.DAY_MAX_ENTRIES, …)` |
| `setLocale(Locale)`, `getLocale()` | `setOption(Option.LOCALE, …)`, `getOption(Option.LOCALE)`. Every constructor of `FullCalendar` and `FullCalendarScheduler` sets `CalendarLocale.getDefaultLocale()` when no locale is given, so `getOption(Option.LOCALE)` is never empty |
| `setFirstDay(DayOfWeek)` | `setOption(Option.FIRST_DAY, …)` |
| `setHeight(int)`, `setHeightByParent()`, `setHeightAuto()` | `setHeight(px, Unit.PIXELS)`, `setHeight("100%")`, `setHeight("auto")` |
| `setTimeslotsSelectable(boolean)` | `setOption(Option.SELECTABLE, …)` |
| `setWeekNumbersVisible(boolean)` | `setOption(Option.WEEK_NUMBERS, …)` |
| `setWeekNumbersWithinDays(boolean)` | none, because FullCalendar no longer supports it. Remove the call |
| `setWeekNumberCalculation(WeekNumberCalculation)` | `setOption(Option.WEEK_NUMBER_CALCULATION, …)` |
| `setNowIndicatorShown(boolean)` | `setOption(Option.NOW_INDICATOR, …)` |
| `setNumberClickable(boolean)` | `setOption(Option.NAV_LINKS, …)`. The day and week numbers become navigation links, and `addDayNumberClickedListener` / `addWeekNumberClickedListener` fire only while it is `true` |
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
| `setHeaderToolbar(Header)`, `setFooterToolbar(Footer)` | `setOption(Option.HEADER_TOOLBAR, …)`, `setOption(Option.FOOTER_TOOLBAR, …)` with a `Map`. See [Toolbar model](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#toolbar-model) |
| `setDragScrollActive(boolean)` | `setOption(Option.DRAG_SCROLL, …)` |
| `setEntryDisplay(DisplayMode)` | `setOption(Option.ENTRY_DISPLAY, …)` |
| `setEntryClassNamesCallback(String)` | `setOption(Option.ENTRY_CLASS, …)` with `JsCallback.of(…)`, returning a class name string |
| `setEntryContentCallback(String)` | `setOption(Option.ENTRY_CONTENT, …)` with `JsCallback.of(…)` |
| `setEntryDidMountCallback(String)` | `setOption(Option.ENTRY_DID_MOUNT, …)` with `JsCallback.of(…)`. Listeners from `addEntryNativeEventListener` are still merged into it |
| `setEntryWillUnmountCallback(String)` | `setOption(Option.ENTRY_WILL_UNMOUNT, …)` with `JsCallback.of(…)` |

`getOption` returns an `Optional`, which is empty while the option is not set. The removed getters returned a fixed default instead. `getOptionOrDefault` with that default returns what the getter returned:

```java
// 7.x
boolean weekends = calendar.getWeekends();

// 8.0
boolean weekends = calendar.getOptionOrDefault(Option.WEEKENDS, true);
```

The removed getters defaulted to `true` for `getFixedWeekCount`, `getEntryStartEditable`, `getEntryDurationEditable`, `getWeekends` and `getColumnHeader`, and to `false` for `getEditable` and `getEntryResizableFromStart`.

### Remote entry sources

Entry sources that the browser loads itself (a JSON feed, Google Calendar, an iCalendar URL) are renamed to remote entry sources, and their event classes with them. The old names said "client side", "external" or "event" and did not say that the entries come from outside the server. FullCalendar itself calls these sources event sources. 8.0 removes the old names. 7.3 already has the new names and deprecates the old ones, so you can rename them on 7.x:

| 7.x | 8.0 |
|---|---|
| `ClientSideEventSource` | `RemoteEntrySource` |
| `JsonFeedEventSource` | `JsonFeedEntrySource` |
| `GoogleCalendarEventSource` | `GoogleCalendarEntrySource` |
| `ICalendarEventSource` | `ICalendarEntrySource` |
| `addClientSideEventSource(...)`, `removeClientSideEventSource(...)`, `setClientSideEventSources(...)` | `addRemoteEntrySource(...)`, `removeRemoteEntrySource(...)`, `setRemoteEntrySources(...)` |
| `getClientSideEventSources()`, `getClientSideEventSourceById(...)`, `refetchClientSideEventSource(...)` | `getRemoteEntrySources()`, `getRemoteEntrySourceById(...)`, `refetchRemoteEntrySource(...)` |
| `EventSourceFailureEvent`, `addEventSourceFailureListener(...)` | `RemoteEntrySourceFailureEvent`, `addRemoteEntrySourceFailureListener(...)` |
| `ExternalEntryDroppedEvent`, `addExternalEntryDroppedListener(...)` | `RemoteEntryDroppedEvent`, `addRemoteEntryDroppedListener(...)` |
| `ExternalEntryResizedEvent`, `addExternalEntryResizedListener(...)` | `RemoteEntryResizedEvent`, `addRemoteEntryResizedListener(...)` |
| `ExternalEntryEvent` | `RemoteEntryEvent` |

`getEntry().getId()` of the drop and resize events returns the id the entry has in its source. 7.x returned a generated id there.

## Deprecated API

8.0 deprecates the following API. It keeps working in 8.0 and will be removed in a later major version. The deprecation notes in the Javadoc name the replacement as well.

### Typed setters and getters that duplicate an option

These setters and getters are deprecated, because the option API is the one way to configure a calendar. They set the option, so `getOption` returns the same value whichever way you use.

| Deprecated | Replacement |
|---|---|
| `setTimezone(Timezone)` | `setOption(Option.TIMEZONE, …)` with a `Timezone` or a zone id such as `"Europe/Berlin"`. The deprecated `setTimezone` now always sets the option, also for the zone already in effect, so `setTimezone(Timezone.UTC)` makes `getOption(Option.TIMEZONE)` return UTC |
| `getTimezone()` | `getOption(Option.TIMEZONE)`. It is empty while the option is not set, where `getTimezone()` assumed UTC. `getOptionOrDefault(Option.TIMEZONE, Timezone.UTC)` returns what `getTimezone()` returned |
| `setMaxEntriesPerDay(int)`, `setMaxEntriesPerDayFitToCell()`, `setMaxEntriesPerDayUnlimited()` | `setOption(Option.DAY_MAX_ENTRIES, …)` with the number, `true` or `false` |
| `setValidRange(start, end)`, `setValidRangeStart(start)`, `setValidRangeEnd(end)`, `clearValidRange()` | `setOption(Option.VALID_RANGE, …)` with a `DateRange`, or `null` to remove it |
| `setMoreLinkClickAction(MoreLinkClickAction)` | `setOption(Option.MORE_LINK_CLICK, …)` with the `MoreLinkClickAction` |

```java
// 7.x
calendar.setTimezone(new Timezone(ZoneId.of("Europe/Berlin")));
calendar.setValidRange(LocalDate.of(2025, 1, 1), LocalDate.of(2026, 1, 1));
calendar.setMoreLinkClickAction(FullCalendar.MoreLinkClickAction.DAY);

// 8.0
calendar.setOption(Option.TIMEZONE, "Europe/Berlin");
calendar.setOption(Option.VALID_RANGE, new DateRange(LocalDate.of(2025, 1, 1), LocalDate.of(2026, 1, 1)));
calendar.setOption(Option.MORE_LINK_CLICK, FullCalendar.MoreLinkClickAction.DAY);
```

### Options with a separate server-side value

The `setOption` overloads that take a separate value for the server side are deprecated: `FullCalendar.setOption(String, Object, Object, JsonItemPropertyConverter...)`, `FullCalendar.setOption(Option, Object, Object)` and `FullCalendarScheduler.setOption(SchedulerOption, Object, Object)`. They stored two values per option that nothing kept in line. Pass the typed value instead. The option's converter creates the client-side value from it, and `getOption` returns the typed value:

```java
// 7.x
calendar.setOption(Option.LOCALE, locale.toLanguageTag().toLowerCase(), locale);

// 8.0
calendar.setOption(Option.LOCALE, locale);
```

For an option without a constant, `setOption(String, Object, JsonItemPropertyConverter...)` takes your own converter.

### Toolbar model

`Header`, `Footer`, `AbstractHeaderFooter`, `HeaderFooterPart`, `HeaderFooterItem`, `HeaderFooterPartPosition` and `ToolbarConverter` are deprecated. The model knows only some of FullCalendar's buttons. View buttons and custom buttons cannot be expressed with it. Set the toolbar options with a `Map` of the positions to FullCalendar's button string instead:

```java
// 7.x
HeaderFooterPart start = new HeaderFooterPart(HeaderFooterPartPosition.START);
start.addItem(HeaderFooterItem.BUTTON_PREVIOUS);
start.addItem(HeaderFooterItem.BUTTON_NEXT);
HeaderFooterPart center = new HeaderFooterPart(HeaderFooterPartPosition.CENTER);
center.addItem(HeaderFooterItem.TITLE);
calendar.setOption(Option.HEADER_TOOLBAR, new Header(List.of(start, center)));

// 8.0
calendar.setOption(Option.HEADER_TOOLBAR, Map.of(
    "start", "prev,next",
    "center", "title",
    "end", "dayGridMonth,timeGridWeek"));
```

Comma-separated buttons are shown as a group, space-separated ones with a gap. `false` hides the toolbar. `NativeToolbarParts` has constants for the positions (`START`, `CENTER`, `END`) and the built-in items (`TITLE`, `PREV`, `NEXT`, `PREV_YEAR`, `NEXT_YEAR`, `TODAY`). A view button is the view's name, for example `CalendarViewImpl.DAY_GRID_MONTH.getClientSideValue()`. Custom buttons and button texts are set with `Option.BUTTONS`.

### JsonPropertyConverter

`JsonPropertyConverter` is deprecated. No method of the addon accepts it. Use `JsonItemPropertyConverter`, which `setOption` takes.
