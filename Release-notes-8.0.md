This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

8.0 wraps the FullCalendar library 7.1 and brings these new features:

- a constant for every option and render hook of the library
- `removeOption`, which removes an option from a calendar
- printer-friendly rendering and virtualization for the scheduler
- FullCalendar themes, with the FullCalendar Vaadin theme active by default
- custom buttons for the built-in toolbar

8.0 is a major version. It changes API where the library changed, and removes most of the deprecated API. [Changes that need action](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#changes-that-need-action) and [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removed-api) describe these changes. 8.0 also deprecates some API and fixes bugs around options, entry providers and the scheduler.

This page describes the changes from 7.3. Where it says "the previous version", it means 7.3. If you upgrade from 7.2 or earlier, we recommend reading the [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3), too. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0) starts with the upgrade to 7.3 and lists every step.

The 7.x line stays available and keeps receiving fixes.

## FullCalendar library 7.1

8.0 wraps the [FullCalendar library 7.1](https://fullcalendar.io/blog/2026/10/new-look-new-major-release). For what changed in the library itself, see its [upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6).

Vaadin 25.3 and Java 21 stay the same as in 7.3.

The version numbers of the add-on and the library sometimes overlap. On this page, a version number on its own, such as 8.0 or 7.3, means the add-on. A version of the library always carries the word "library", for example "the FullCalendar library 7.1". The [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary) defines these and the other terms of this wiki.

## New options and render hooks

Every option and render hook that the FullCalendar library 7.1 documents has a constant in `Option` or `SchedulerOption` now. That is more than 100 new constants, besides the renamed ones. Among them are:

- render hooks for the parts of a view, such as entries, day cells, headers, list days and the toolbar, and in the scheduler for resource cells and lanes
- the texts and accessibility hints of a locale, such as `TODAY_TEXT` and `NO_ENTRIES_TEXT`
- appearance options, such as borders, sticky headers and `COLOR_SCHEME`, which sets light or dark for one calendar
- formats and the visible range, such as `TITLE_FORMAT`, `DAY_COUNT` and `VISIBLE_RANGE`
- `INITIAL_DATE`, the date the calendar shows first

Each render hook is a set of options: one for class names, one for content, and callbacks for when the element is mounted or unmounted. This example marks today's cell with a class:

```java
calendar.setOption(Option.DAY_CELL_CLASS,
    JsCallback.of("function(info) { return info.isToday ? 'my-today' : ''; }"));
```

The Javadoc of each constant has its type, its default, an example and a link to the docs of the library. Some hooks take a class name string only. The Javadoc says which.

A few options of the library deliberately have no constant:

- the listeners the add-on wires itself
- entry and resource data
- plugins, locales and views
- options that only exist inside a custom view
- the internals of the library's framework integrations

Each of them can still be set with `setOption(String, Object)`.

## Removing options

`removeOption(option)` removes an option from a calendar, also after the calendar is attached. The calendar then behaves as if the option had never been set.

```java
calendar.setOption(Option.WEEKENDS, false);
calendar.removeOption(Option.WEEKENDS); // weekends are shown again
```

> **Note:** `removeOption` calls `setOption(option, null)` internally, which now removes the value on the client as well. Earlier versions passed `null` on to the library as the value of the option, which the library may read differently than an option that is not set.

The add-on sets some options itself, for example `Option.EDITABLE`. Such an option falls back to the add-on's value, not to the default of the library.

Some options have no effect on an attached calendar, such as `Option.INITIAL_DATE`. Others apply only from the next change of the date range, such as `Option.SCROLL_TIME`. The Javadoc of each option tells you.

See [Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#options-toolbar-buttons-and-render-hooks) for more details.

## Scheduler

### Printing

The scheduler now comes with better [built-in support](https://fullcalendar.io/docs/print) for printing. It is active by default and can be customized with these options:

```java
calendar.setOption(SchedulerOption.ENTRY_PRINT_LAYOUT, EntryPrintLayout.STACK);
calendar.setOption(SchedulerOption.PRINT_MAX_ROWS, 200);
```

`ENTRY_PRINT_LAYOUT` sets how time grid views lay out entries when printing. `PRINT_MAX_ROWS` limits the rows of a printout.

### Virtualization

`SchedulerOption.VIRTUALIZATION` renders only the rows that are visible in a timeline view with resources. This makes a calendar with many resources faster. It is off by default:

```java
calendar.setOption(SchedulerOption.VIRTUALIZATION, true);
```

[Scheduler features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#scheduler-features) lists the other features of the scheduler.

## Further additions

### Themes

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

[Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#theme-variables) lists all variables with their defaults.

The [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes) page describes the themes, their palettes, the color scheme and custom themes.

### Toolbar buttons

`Option.BUTTONS` defines custom buttons for the built-in toolbar and can change the standard buttons of the library, such as `today`. A custom button shows up when its name is part of `Option.HEADER_TOOLBAR` or `Option.FOOTER_TOOLBAR`. Its callbacks run in the browser.

```java
calendar.setOption(Option.BUTTONS, Map.of("refresh", Map.<String, Object>of(
    "text", "Refresh",
    "click", JsCallback.of("function() { console.log('refresh clicked'); }"))));
calendar.setOption(Option.HEADER_TOOLBAR, Map.of(
    NativeToolbarParts.START, NativeToolbarParts.PREV + "," + NativeToolbarParts.NEXT + " refresh",
    NativeToolbarParts.CENTER, NativeToolbarParts.TITLE));
```

The toolbar `Map` with `NativeToolbarParts` came with 7.3, see its [release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3#built-in-toolbar).

`Option.TOOLBAR_ELEMENTS` adds content that is not a button. [Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#toolbar-buttons) has more examples.

## Changes that need action

The previous version did not deprecate the API that this section changes. Most of these changes follow changes in the library. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0) shows what to do for each.

### Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums now. They are no longer nested in `FullCalendar` and `FullCalendarScheduler`, so their imports change. See [Option enums are top-level types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-enums-are-top-level-types).

### Option constants follow the library

The constants of `Option` and `SchedulerOption` follow the option names of the library 7.1, for example `SchedulerOption.RESOURCE_COLUMNS`. When the library only renamed an option, the former constant stays as a deprecated alias. Code that uses it keeps working once the imports are changed, unless the value type changed as described below. These aliases are new in 8.0. The constants that 7.3 renamed keep their 7.3 aliases.

The library split some render hooks into one hook per part of a view, for example for the now indicator, the week numbers and the resource cells. These hooks get one constant per part.

Options that the library removed without a successor are gone.

Class name options such as `Option.ENTRY_CLASS` take a string of space-separated class names instead of an array.

See [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames).

### Options set to null

`setOption(option, null)` now removes the option, also on an attached calendar. See [Removing options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removing-options).

### Option values

The add-on now converts an option value to JSON the same way in every case: set before or after the calendar is attached, restored on a re-attach, or set for a single view. A value without its own converter is serialized with Jackson. Earlier versions sent the `toString()` text of such a value in some of these cases. See [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-values-sent-to-the-client).

A `LocalTime` or `LocalDateTime` option value always reaches the client without seconds when they are zero, for example `"10:00"`. The previous version sent `"10:00:00"` for an option set on an attached calendar.

A calendar created without a locale gets `CalendarLocale.getDefaultLocale()` as its `Option.LOCALE`, so `getOption(Option.LOCALE)` is never empty by default.

`setOption(Option.TIMEZONE, …)` with a string that is neither a Java time zone id nor `"local"` now throws an `IllegalArgumentException`. The previous version passed the string on to the client. See [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#time-zone-option).

### Extended props of resources

`Resource.getExtendedProps()` returns a read-only map. In the previous version, it returned a modifiable `HashMap`, but a change to it reached the client only with `Scheduler.updateResource`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, which send the change to the client immediately. See [Extended props of resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#extended-props-of-resources).

### Entry colors

The library 7.1 has one entry color and a contrast color for the text on it. `Entry.setBackgroundColor` and `setBorderColor` are removed, and `setColor` covers both. The text color methods became deprecated aliases of the contrast color methods. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-and-entry-source-colors).

### Entry recurrence

The built-in recurrence of an entry and an `RRule` exclude each other now. Setting one removes the other. The recurring duration applies to both and stays when you switch.

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`. The ISO 8601 strings that the Javadoc of earlier versions suggested had no effect.

The methods that combined the recurrence date and time into a `LocalDateTime`, such as `setRecurringStart` and `getRecurringEnd`, are removed.

See [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#entry-recurrence).

### Theming and CSS

The library 7.1 renders different HTML and ships its styling as themes. A documented set of the former class names stays on the rendered elements, so CSS written against them keeps working. CSS that uses other class names has to move to the stable class names. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

`HasTheme` and `FullCalendarVariant` are removed, because FullCalendar themes replace them. See [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-theme-variants).

The `--vaadin-fc-*` CSS variables are named by purpose now. Three keep their name, and the theme does not read the names that changed. `--vaadin-fc-highlight-color` is `--vaadin-fc-accent-color`, for example. Some former variables have no successor, because the library 7.1 has no counterpart or the previous version did not use them for what their name says. The migration guide maps every former variable in [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#theme-variables).

### Entry providers

`InMemoryEntryProvider.onEntryUpdate` is `protected` now, because it is a hook for subclasses. `updateEntries` calls it after refreshing the client. Calling it alone never refreshed the client. Code that called it directly calls `updateEntries` instead.

### Scheduler license key

The library 7.1 treats the GPL key of the scheduler as invalid, because the library replaced the GPL key with an AGPLv3 key. The add-on provides it as `Scheduler.AGPL_V3_LICENSE_KEY`. See [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-and-license).

### Scheduler API

`Resource.setEntryBackgroundColor` and `setEntryBorderColor` are removed. Use `Resource.setColor` instead.

`FullCalendar.addTimeslotClickedListener` and `addTimeslotsSelectedListener` take a listener for exactly `TimeslotClickedEvent` or `TimeslotsSelectedEvent`. Earlier versions also accepted a listener for the scheduler event on a plain `FullCalendar`, where the listener failed at runtime. See [Scheduler listener types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler-listener-types).

### Client API and packages

The library 7.1 ships as one package, `fullcalendar`, which is split into subpaths. The scheduler ships as `fullcalendar-scheduler`. The add-on declares these packages itself, so an application that only uses the Java API needs no change.

Frontend code of your own that imports the `@fullcalendar/*` packages has to switch to the subpaths.

The client element's `updateSize()` is removed, because the library 7.1 resizes itself. See [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#platform-and-client-packages).

## Removed API

8.0 removes the API that the previous version deprecated, with a few exceptions listed below. Among the removed API are:

- `FullCalendarBuilder`.
- The deprecated typed setters and getters, such as `setFirstDay` and `setLocale`.
- The custom property API, including `Entry.getDescription()` and `setDescription(String)`. The JavaScript helper `info.event.getCustomProperty(...)` goes with it, so entry callbacks read `info.event.extendedProps.<key>`.
- The former names of the remote entry source classes and events, such as `ClientSideEventSource` and `ExternalEntryDroppedEvent`.
- The constructor arguments and builder methods for the years and months of a `Delta`.
- The scheduler grouping API, such as `Scheduler.setGroupEntriesBy` and `SchedulerOption.GROUP_BY_RESOURCE`.
- The class name methods of `Entry`, such as `assignClassName`, and smaller deprecated methods, such as `ResourceEntry.assignResource` and `EntryDataEvent.createCopyBasedOnChanges`.

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#removed-api) has the complete list with the replacement of each.

Some API that 7.3 deprecated stays in 8.0, still deprecated:

- the toolbar model, such as `Header` and `Footer`
- the valid range methods, such as `setValidRange`
- the former names of the option constants that 7.3 renamed

The [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) explain why they are deprecated.

## Deprecated API

8.0 deprecates the following API. It keeps working and will be removed in a future major version. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#deprecated-api) names the replacement of each.

- **Typed setters and getters that duplicate an option**, because the option API is the one way to configure a calendar. These are `setTimezone` / `getTimezone`, `setMaxEntriesPerDay*` and `setMoreLinkClickAction`. Note that `getTimezone` returns UTC when no time zone is set, which is not necessarily the zone the client uses. `getOption(Option.TIMEZONE)` is empty in that case, and `getOptionOrDefault(Option.TIMEZONE, Timezone.UTC)` returns what `getTimezone` returns.
- **The `setOption` overloads with a separate server-side value**, because the value on the client and the value `getOption` returns can get out of step. Pass the typed value and let a converter create the client-side value.
- **`JsonPropertyConverter`**, because no method of the add-on accepts it.
- **The text color methods**, because the library 7.1 calls this color the contrast color. `Entry.setContrastColor`, `RemoteEntrySource.withContrastColor` and `Resource.setEntryContrastColor` replace them.
- **`ResourceAreaColumn` and `ComponentResourceAreaColumn`**, because the library 7.1 calls them resource columns. `ResourceColumn`, `ComponentResourceColumn` and `Scheduler.setResourceColumns(...)` replace them.
- **`Scheduler.GPL_V3_LICENSE_KEY`**, because the library 7.1 no longer accepts it.
- **The option constants of options that the library renamed**, because the constants follow the option names of the library, as described under [Option constants follow the library](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#option-constants-follow-the-library).

## Fixes for options

View-specific options in the initial options JSON and those set with `setViewSpecificOption` now apply together. Earlier versions dropped one of them for a view that had both.

An option set to a value that equals the current default of the library is now sent to the client. Earlier versions dropped it, so it no longer applied after the default changed, for example with the locale.

Attaching a calendar again no longer reloads its entries once for each option that is set on the calendar.

Options set or removed while the calendar was detached now apply when it is attached again. Earlier versions kept the value the calendar had before.

A `JsCallback` inside a `Map` or `Collection` option value now reaches the client as a callback. Earlier versions sent it as text or as a JSON object, so the callback never ran.

A negative `Duration` passed to a duration option, such as `Option.SLOT_DURATION`, is sent with one leading sign, and milliseconds are kept. Earlier versions sent a value like `"00:-30:00"`, which the library ignored without an error. They also dropped the milliseconds.

`MoreLinkClickedEvent` now also fires when `Option.MORE_LINK_CLICK` is a `JsCallback`. The option also takes effect when it is set before the calendar is attached. Earlier versions sent no event for a `JsCallback`, and the add-on's own handler replaced a value set before the calendar was attached.

`Option.TIMEZONE` set to `"local"` now also gives the server the time zone that the browser reports, once the browser has reported it, the same as `withAutoBrowserTimezone()`. Earlier versions passed `"local"` only to the client, so `getTimezone()` and the server-side date conversions failed.

A calendar with `withAutoBrowserTimezone()` or `Option.TIMEZONE` set to `"local"`, and no other time zone option, shows the local time of the browser until the browser has reported its time zone. Earlier versions showed UTC until then, so timed entries moved by the browser's UTC offset once the time zone arrived.

## Fixes for entry providers

`InMemoryEntryProvider` returns a recurring entry for a range as long as its last occurrence lasts into that range. Earlier versions ignored the recurring duration, so an occurrence that lasted beyond the recurring end date was missing in a view that started after that date.

## Fixes for the scheduler

The group header hooks of `SchedulerOption` take effect now. Earlier versions sent them under keys such as `resourceGroupClassNames`, which the library does not read.
