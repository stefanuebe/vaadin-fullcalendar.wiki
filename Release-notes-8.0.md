This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0) lists every step. The 7.x line stays available and keeps receiving fixes.

## FullCalendar library, v7.1

The addon <!-- CR: add-on is the variant we decided to use --> version 8.0 ships with the [FullCalendar library v7.1](https://fullcalendar.io/blog/2026/10/new-look-new-major-release). 
For additional info beside our release notes and migration guide, see the [FullCalendar v7 upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6) for what changed in the library itself.

### Glossar

Plese note, that we list two different types of versions in here. **FullCalendar** or **FullCalendar for Flow 7.x** means the previous version of this addon, 8.0 the new one. **FullCalendar library 7(.1)**, **library** and **client** means the wrapped javascript library, this add-on wraps.

<!-- CR: apply the glossar through this document and if necessary other documents (maybe needs an additional glossar or moving the glossar somewhere else. but especially with these versions, talking of FullCalendar 7 can be very confusing -->

## New options and render hooks

Every option and render hook that FullCalendar 7.1.0 <!-- CR: if that means the client, please stick with 7.1 -->documents has a constant in `Option` or `SchedulerOption` now, about 140 new ones. The Javadoc of each constant has its type, default, an example and a link to the FullCalendar docs, so the list is not repeated here. The families:

- **Render hooks** (`*_CLASS`, `*_INNER_CLASS`, `*_CONTENT`, `*_DID_MOUNT`, `*_WILL_UNMOUNT` <!-- CR: not sure if anyone really consumes this list. we are humans, no robots. the "for block..." part afterwards is much more interesting -->) for block, row, column, list item and background entries, "+more" links and their popover, day cells, day headers, day rows and lanes, slot headers, tables, list days, single months, the toolbar and its buttons, and in the scheduler for resource cells, headers, lanes, groups, rows, the expander and the timeline. Some hooks take a class name string only. The Javadoc says which.
- **Texts and hints:** `TODAY_TEXT`, `NO_ENTRIES_TEXT` (FullCalendar's `noEventsText`), `MORE_LINK_TEXT` and the other texts and accessibility hints a locale defines.
- **Appearance:** `BORDERLESS`, `BORDERLESS_TOP`, `BORDERLESS_BOTTOM` and `BORDERLESS_X`, `COLOR_SCHEME` (per calendar), `HEADING_LEVEL`, `DAY_NARROW_WIDTH`, `SLOT_MIN_HEIGHT`, `ENTRY_SLICING`, sticky entry titles, table headers and footer scrollbar.
- **Formats and view range:** `DAY_CELL_FORMAT`, `TITLE_FORMAT`, `DAY_COUNT`, `DURATION`, `VISIBLE_RANGE`, `NOW`, `DEFAULT_ALL_DAY_ENTRY_DURATION` and `DEFAULT_TIMED_ENTRY_DURATION`.
- **New value types:** `NativeToolbarButtonDisplay` (`BUTTON_DISPLAY` and a button's `display`), `HeaderAlign` (`DAY_HEADER_ALIGN`, `SLOT_HEADER_ALIGN`, `SchedulerOption.RESOURCE_DAY_HEADER_ALIGN`) and, in the scheduler, `EntryPrintLayout`.

<!-- CR: i said it already somewhere else: write for HUMANS, follow the documentation rules like you do for javadocs and comments regarding readaibility. no human consumes 10 lines full of enum listings. -->

The new `Option.INITIAL_DATE` takes a `LocalDate` for the date the calendar shows first. 

A few FullCalendar options deliberately have no constant: listeners the addon wires itself, entry and resource data, plugins, locales and views, options that only exist inside a custom view, and the internals of FullCalendar's framework integrations. Each can still be set with `setOption(String, Object)`.

## Removing options

`setOption(option, null)` now also removes an option from an attached calendar. The new `removeOption(option)` does the same. The calendar then behaves as if the option had never been set. The addon sets some options itself, for example `Option.EDITABLE`. Such an option gets the addon's value again. Earlier versions passed `null` to FullCalendar, which turned it into a value, for example the text "null" or `false`. A few options behave differently on an attached calendar. See [Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#options-toolbar-buttons-and-render-hooks).

## Scheduler

### License

The scheduler is released together with the core addon as 8.0. `Scheduler.AGPL_V3_LICENSE_KEY` is new, because FullCalendar 7 replaced the GPL key with an AGPLv3 key. `GPL_V3_LICENSE_KEY` is deprecated.

### Printing and virtualization

`FullCalendarScheduler` loads FullCalendar's `adaptive` premium plugin. Printing a scheduler uses FullCalendar's printer-friendly rendering because of it <!-- what is this sentence? -->. `SchedulerOption.ENTRY_PRINT_LAYOUT` (`EntryPrintLayout`) sets how time grid views lay out entries when printing. `SchedulerOption.PRINT_MAX_ROWS` limits the rows of a printout.

`SchedulerOption.VIRTUALIZATION` renders only the rows that are visible in a timeline view with resources, which improves the performance on large resource sets.

## Further additions

### Themes

- `setTheme(String)` selects a FullCalendar theme per calendar. The addon ships the FullCalendar Vaadin theme as the default and FullCalendar's stock themes classic, monarch, breezy, forma and pulse. The FullCalendar Vaadin theme is part of the main module. The other themes load only when a calendar uses them. Custom themes are registered in the browser with `FullCalendar.registerTheme(name, loader)`. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes).
- `FullCalendarPalette.availablePalettesFor(String)` lists the palettes of a stock theme. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#colors-and-palettes).
- The FullCalendar Vaadin theme takes its look from Lumo or Aura and follows the application's light or dark color scheme. `Option.COLOR_SCHEME` overrides it per calendar, except that with Lumo a calendar cannot be made light in a dark application.

### Toolbar buttons

`Option.BUTTONS` takes a `Map` of button name to a `Map` of button properties: text, hint, icon, class, `display`, and the callbacks `click`, `didMount` and `willUnmount`. It overrides the built-in buttons (the names are the `NativeToolbarParts` constants) and defines custom ones. <!-- CR: Here we are again with "add a paragraph, if one portion of information is done and another one starts. Apply the same rules regarding readability as you do for javadocs! -->A custom button shows up when its name is part of `HEADER_TOOLBAR` or `FOOTER_TOOLBAR`. `Option.TOOLBAR_ELEMENTS` does the same for custom content that is not a button. Callbacks run in the browser only.

<!-- CR: release notes also should show simple / basic examples and forward to the features for additional samples. review the document regarding that (of course not for all the new option constnats, but for sections like this one with a particular narrow scoped feature) -->
See [Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#toolbar-buttons) for an example.

## Changes that need action

- `Option` and `SchedulerOption` are top-level enums, so their imports change. See [Option enums are top-level types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-enums-are-top-level-types).
- JavaScript callbacks read custom properties as `info.event.extendedProps.<key>`. `info.event.getCustomProperty(...)` no longer exists. See [Custom properties become extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#custom-properties-become-extended-props).
- Callbacks are passed to the client unwrapped. A render hook that used `this` for the calendar uses `info.view.calendar` instead. See [Callbacks are passed to FullCalendar unwrapped](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#callbacks-are-passed-to-fullcalendar-unwrapped).
- Everything deprecated in FullCalendar for Flow 7.x is removed, including `FullCalendarBuilder`, the custom property API and the theme variants. See [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-api) and [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-theme-variants).
- More API changes beyond the 7.x deprecations:
  - The recurrence methods that combine date and time are removed. See [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-recurrence).
  - `Delta` has no years and months. See [Entries and event classes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entries-and-event-classes).
  - `addTimeslotClickedListener` and `addTimeslotsSelectedListener` take listeners for exactly their event type. See [Scheduler listener types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-listener-types).
- Options that the library removed or split have no constant of their own anymore, and class name options take a string instead of an array. See [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames).
- The library renders different HTML and ships its styling as themes. CSS written for the calendar may have to move to the stable class names. See [Theming and CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#theming-and-css).
- The library treats the GPL scheduler license key as invalid. See [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-and-license).

### Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums now, no longer nested in `FullCalendar` and `FullCalendarScheduler`, so their imports change. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-enums-are-top-level-types).

### Option renames

Option constants follow the FullCalendar 7 option names. Options that FullCalendar renamed one to one keep their 7.x constant as a deprecated alias, so existing code keeps working once the imports are changed. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames) has the complete table.

Render hooks that FullCalendar 7 split by view part get one constant per part, for example <!-- CR: never list such a nmber of enums inline in senteces, either bullet points or table -->`NOW_INDICATOR_HEADER_*` and `NOW_INDICATOR_LINE_*`, `INLINE_WEEK_NUMBER_*` and `WEEK_NUMBER_HEADER_*`, `ALL_DAY_HEADER_*`, `DAY_LANE_*` and `LIST_DAY_HEADER_*`. The toolbar button hints are `TODAY_HINT`, `PREV_HINT` and `NEXT_HINT`. Options that FullCalendar 7 removed without a successor are gone from the API. Class name options (`ENTRY_CLASS` and the other `*_CLASS` constants) take a string of space-separated class names instead of an array.

### Option values

A calendar created without a locale gets `CalendarLocale.getDefaultLocale()` as its `Option.LOCALE`, so `getOption(Option.LOCALE)` is never empty by default.

`Option.TIMEZONE` rejects the id `"local"`.

### Entry colors

FullCalendar 7 has one entry color and a contrast color for the text on it. `Entry.setContrastColor` and `RemoteEntrySource.withContrastColor` replace the text color methods, which remain as deprecated aliases. The separate background and border colors are removed. `setColor` covers both. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors).

### Extended props

Custom properties are now FullCalendar's `extendedProps`: `Entry.setExtendedProp(key, value)` on the server, `info.event.extendedProps.key` in every entry callback, including the split class hooks of FullCalendar 7. <!-- CR: just another minor marker for new paragraph, but not solely the only one --> `Resource` uses the same method names. `hasExtendedProp(key)` tells a key set to `null` apart from an absent one. The `*CustomProperty*` API, the injected `getCustomProperty` and `Entry.getDescription()` / `setDescription(String)` are removed. Objects are serialized with Jackson instead of being sent as their `toString()`. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#custom-properties-become-extended-props).

### Entry recurrence

The built-in recurrence of an entry and an `RRule` now exclude each other. Setting one removes the other, while the recurring duration is kept for both. `setRecurringDuration` takes a `java.time.Duration`, which FullCalendar actually reads. The ISO 8601 strings that earlier versions suggested were silently ignored. The methods that combined the recurrence date and time into a `LocalDateTime` (`setRecurringStart`, `getRecurringEnd` and the like) are removed. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-recurrence).

### Theming and CSS

`HasTheme` and `FullCalendarVariant` are removed. FullCalendar themes replace them. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-theme-variants).

- The `--vaadin-fc-*` CSS variables of the 7.x Vaadin theme variant are removed. Restyle the theme with the `--fc-classic-*` variables. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#fullcalendar-vaadin-theme).
- A documented set of the former v6 class names stays on the rendered elements, so CSS written against these classes keeps working. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

### Scheduler API

- `SchedulerOption` constants follow the FullCalendar 7 names, for example `RESOURCE_COLUMNS` and `RESOURCE_COLUMNS_WIDTH`. The former names stay as deprecated aliases. Hooks that FullCalendar split by view part get one constant per part (`RESOURCE_CELL_*`, `RESOURCE_DAY_HEADER_*`, `RESOURCE_LANE_TOP_*`, `RESOURCE_LANE_BOTTOM_*`). The group header constants send the correct option key now. They never worked before.
- `ResourceColumn` and `ComponentResourceColumn` replace `ResourceAreaColumn` and `ComponentResourceAreaColumn`. `Scheduler.setResourceColumns(...)` replaces `setResourceAreaColumns(...)`.
- `Resource.setEntryContrastColor` replaces `setEntryTextColor`. `setEntryBackgroundColor` and `setEntryBorderColor` are removed. Use `Resource.setColor` instead.

### Timeslot listener types

`FullCalendar.addTimeslotClickedListener` and `addTimeslotsSelectedListener` take a listener for exactly `TimeslotClickedEvent` or `TimeslotsSelectedEvent`. Earlier versions also accepted a listener for the scheduler event on a plain `FullCalendar`, where it failed at runtime.

## Removed API

Everything deprecated in 7.x is removed, including `FullCalendarBuilder`. <!-- CR: "Use the option API instead to ..." -->The option API (`setOption` with the `Option` constants and their converters) is the central way to configure a calendar.

`Delta` has no years and months parts anymore. Its constructor and builder take days, hours, minutes and seconds. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entries-and-event-classes).

The former `ClientSideEventSource` and `ExternalEntry*` names are removed without aliases. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#remote-entry-sources).

`Scheduler.setGroupEntriesBy`, `GroupEntriesBy`, `GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE` are removed. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler).

## Deprecated API

8.0 deprecates API that duplicates the option API or carries a misleading name. It keeps working and will be removed in a later major version. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#deprecated-api) lists each replacement.

- Typed setters and getters that duplicate an option are deprecated: `setTimezone` / `getTimezone`, `setMaxEntriesPerDay*` and `setMoreLinkClickAction`.
- The `setOption` overloads with a separate server-side value and `JsonPropertyConverter` are deprecated.

## Fixes for options

View-specific options of the initial JSON options and those set with `setViewSpecificOption` now apply together. Earlier versions dropped one of them for a view that had both.

An option set to a value that equals the current FullCalendar default is kept. Earlier versions dropped it, so it no longer applied after the default changed, for example with the locale.

Attaching a calendar again no longer reloads its entries once per option set on the calendar. Options set or removed while the calendar was detached now apply when it is attached again. Earlier versions kept the value the calendar had before.

A `JsCallback` inside a `Map` or `Collection` option value is sent as a callback now, set before or after the calendar is attached. Earlier versions sent it as text.

A negative `Duration` passed to a duration option, such as `Option.SLOT_DURATION`, or to `Entry.setRecurringDuration` is sent with one leading sign, and milliseconds are kept. Earlier versions sent a value like `"00:-30:00"`, which FullCalendar ignored without an error, and dropped the milliseconds.

`Option.MORE_LINK_CLICK` keeps the server informed. `MoreLinkClickedEvent` now also fires when the option is a `JsCallback`, and a value set before the calendar is attached takes effect. Earlier versions replaced the client handler in both cases.

## Fixes for entry providers

`InMemoryEntryProvider` returns a recurring entry for a range as long as its last occurrence lasts into that range. Earlier versions ignored the recurring duration, so an occurrence that lasted beyond the recurring end date was missing in a view that started after that date.

## Fixes for the scheduler

Component columns render again with FullCalendar 7.
