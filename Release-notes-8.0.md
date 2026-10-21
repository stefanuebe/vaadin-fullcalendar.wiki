> This page was written with the help of AI. If you find an error or something that does not add up, please [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new).

This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

8.0 wraps the FullCalendar library 7.1 and brings these new features:

- new and updated constants for the options and render hooks of the library
- `removeOption`, which removes an option from a calendar
- printer-friendly rendering and virtualization for the scheduler
- FullCalendar themes, with the FullCalendar Vaadin theme active by default
- custom buttons for the built-in toolbar

This major version changes API where the library changed, and removes most of the deprecated API. [Changes that need action](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#changes-that-need-action) and [Removed API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removed-api) describe these changes. This version also deprecates some API and fixes bugs around options, entry providers and the scheduler.

This page describes the changes from 7.3. Where it says "the previous version", it means 7.3. If you upgrade from 7.2 or earlier, we recommend reading the [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3), too. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) starts with the upgrade to 7.3 and lists every step.

The 7.x line stays available and keeps receiving fixes.

## FullCalendar library 7.1

The add-on wraps the [FullCalendar library 7.1](https://fullcalendar.io/blog/2026/10/new-look-new-major-release). For what changed in the library itself, see its [upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6).

Vaadin 25.3 and Java 21 stay the same as in 7.3.

The version numbers of the add-on and the library sometimes overlap. On this page, a version number on its own, such as 8.0 or 7.3, means the add-on. A version of the library always carries the word "library", for example "the FullCalendar library 7.1". The [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary) defines these and the other terms of this wiki.

## New options and render hooks

The constants in `Option` and `SchedulerOption` have been updated to match the options and render hooks that the FullCalendar library 7.1 documents. Among the new constants are:

- render hooks for the parts of a view, such as entries, day cells, headers, list days and the toolbar, and in the scheduler for resource cells and lanes
- the texts and accessibility hints of a locale, such as `TODAY_TEXT` and `NO_ENTRIES_TEXT`
- appearance options, such as borders, sticky headers and `COLOR_SCHEME`, which sets light or dark for one calendar
- formats and the visible range, such as `TITLE_FORMAT`, `DAY_COUNT` and `VISIBLE_RANGE`
- `INITIAL_DATE`, the date the calendar shows first

The Javadoc of each constant has its type, its default, an example and a link to the docs of the library.

Options that only exist inside a custom view have no constant. They can still be set with `setOption(String, Object)`.

### Render hooks

Each render hook is a set of options: one for class names, one for content, and callbacks for when the element is mounted or unmounted. This example marks today's cell with a class:

```java
calendar.setOption(Option.DAY_CELL_CLASS,
    JsCallback.of("function(info) { return info.isToday ? 'my-today' : ''; }"));
```

Some hooks take a class name string only. The Javadoc says which.

## Removing options

`removeOption(option)` removes an option from a calendar. The calendar then behaves as if the option had never been set.

```java
calendar.setOption(Option.WEEKENDS, false);
calendar.removeOption(Option.WEEKENDS); // weekends are shown again
```

> **Note:** `removeOption` calls `setOption(option, null)` internally, which now removes the value on the client as well. Earlier versions passed `null` on to the library as the value of the option, which the library may read differently than an option that is not set.

The add-on sets some options itself, for example `Option.EDITABLE`. Such an option falls back to the add-on's value, not to the default of the library.

Some options have no effect on an attached calendar, such as `Option.INITIAL_DATE`. Others apply only from the next change of the date range, such as `Option.SCROLL_TIME`. The Javadoc of each option tells you.

See [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#removing-an-option) for more details.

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

Most of these changes follow changes in the library. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0) shows what to do for each.

### Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums now. They are no longer nested in `FullCalendar` and `FullCalendarScheduler`, so their imports change. See [Option enums are top-level types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-enums-are-top-level-types).

### Option constants follow the library

The constants of `Option` and `SchedulerOption` follow the option names of the library 7.1, for example `SchedulerOption.RESOURCE_COLUMNS`. When the library only renamed an option, the former constant stays as a deprecated alias, like the aliases that 7.3 introduced. Code that uses an alias keeps working once the imports are changed, unless the value type of the option changed, as for the class name options below, or the hook covers fewer parts of the view, as for the split render hooks, or the hook did not run before, as for the resource group hooks. Options that the library removed without a successor have no constant any more.

Class name options such as `Option.ENTRY_CLASS` take a string of space-separated class names instead of an array.

The library split some render hooks into one hook per part of a view, for example the now indicator, the week numbers and the resource cells. These hooks get one constant per part.

See [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-renames).

### Options set to null

`setOption(option, null)` now removes the option, also on an attached calendar. See [Removing options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0#removing-options).

### Option values

8.0 unifies how option values are converted and sent to the client. Earlier versions sent the `toString()` text of a value in some cases. Now such a value is serialized with Jackson, or with a custom converter if you set one. See [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#option-values-sent-to-the-client).

A `LocalTime` or `LocalDateTime` option value always reaches the client without seconds when the seconds are zero, for example `"10:00"`. The previous version sometimes sent `"10:00:00"`.

The no-arg calendar constructors now set `CalendarLocale.getDefaultLocale()` as `Option.LOCALE`, so `getOption(Option.LOCALE)` is no longer empty. The default locale also falls back to the language of the Java VM locale now, for example `fr` for `fr_FR`, which also applies to calendars created with initial options. Both can change the language that the calendar shows. See [Default locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#default-locale).

`setOption(Option.TIMEZONE, …)` with a string that is neither a Java time zone id nor `"local"` now throws an `IllegalArgumentException`. The previous version passed the string on to the client, regardless of whether the server could understand it. See [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#time-zone-option).

### Extended props of resources

`Resource.getExtendedProps()` returns a read-only map. In the previous version, it returned a modifiable `HashMap`, but a change to it reached the client only with `Scheduler.updateResource`. Change the extended props with `setExtendedProp`, `removeExtendedProp` or `setExtendedProps`, which send the change to the client immediately. See [Extended props of resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#extended-props-of-resources).

### Entry colors

With version 7.1, the library has a unified entry color (instead of background and border colors) and a contrast color for the text on it. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-and-entry-source-colors).

### Entry recurrence

The built-in recurrence of an entry and an `RRule` exclude each other now. Setting one removes the other. The recurring duration applies to both and stays when you switch.

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`. The ISO 8601 strings that the Javadoc of earlier versions suggested had no effect.

The methods that combined the recurrence date and time into a `LocalDateTime`, such as `setRecurringStart` and `getRecurringEnd`, are removed.

See [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#entry-recurrence).

### Theming and CSS

The library 7.1 renders different HTML and ships its styling as themes. A documented set of the former class names stays on the rendered elements, so CSS written against them keeps working. CSS that uses other class names has to move to the stable class names. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

`FullCalendarVariant` is removed, and `FullCalendar` no longer implements `HasTheme`, because FullCalendar themes replace theme variants. See [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-theme-variants).

The `--vaadin-fc-*` CSS variables are named by purpose now. Three keep their name, and the theme does not read the names that changed. `--vaadin-fc-highlight-color` is `--vaadin-fc-accent-color`, for example. Some former variables have no successor, because the library 7.1 has no counterpart or the previous version did not use them for what their name says. The migration guide maps every former variable in [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#theme-variables).

### Entry providers

`InMemoryEntryProvider.onEntryUpdate` is `protected` now, because it is a hook for subclasses. `updateEntries` calls it after refreshing the client. Calling it alone never refreshed the client. Code that called it directly calls `updateEntries` instead.

### Scheduler license key

The library 7.1 treats the GPL key of the scheduler as invalid, because the library replaced the GPL key with an AGPLv3 key. The add-on provides it as `Scheduler.AGPL_V3_LICENSE_KEY`. See [Scheduler and license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-and-license).

### Scheduler API

`Resource.setEntryBackgroundColor` and `setEntryBorderColor` are removed. Use `Resource.setColor` instead.

`FullCalendar.addTimeslotClickedListener` and `addTimeslotsSelectedListener` take a listener for exactly `TimeslotClickedEvent` or `TimeslotsSelectedEvent`. Earlier versions also accepted a listener for the scheduler event on a plain `FullCalendar`, where the listener failed at runtime. See [Scheduler listener types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-listener-types).

### Client API and packages

The library 7.1 ships as one package, `fullcalendar`, which is split into subpaths. The scheduler ships as `fullcalendar-scheduler`. The add-on declares these packages itself, so an application that only uses the Java API needs no change.

Frontend code of your own that imports the `@fullcalendar/*` packages has to switch to the subpaths.

The client element's `updateSize()` is removed, because the library 7.1 resizes itself. See [Platform and client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#platform-and-client-packages).

## Removed API

8.0 removes the API that the previous version deprecated, with a few exceptions listed below. Among the removed API are:

- `FullCalendarBuilder`
- the deprecated typed setters and getters, such as `setFirstDay` and `setLocale`
- the custom property API
- the former names of the remote entry source classes and events
- the year and month arguments of `Delta`
- the scheduler grouping API
- the class name methods of `Entry` and smaller deprecated methods

The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps) names the replacement of each, in the section of its area.

Some API that 7.3 deprecated stays in 8.0, still deprecated:

- the toolbar model, such as `Header` and `Footer`
- the valid range methods, such as `setValidRange`
- the former names of the option constants that 7.3 renamed

The [7.3 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.3) explain why they are deprecated.

## Deprecated API

8.0 deprecates the following API. It compiles and will be removed in a future major version. Some of it needs a change now, see [step 3 of the migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps). The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps) names the replacement of each, in the section of its area.

- typed setters and getters that duplicate an option, such as `setTimezone`
- the `setOption` overloads with a separate server-side value
- `JsonPropertyConverter`
- the text color methods
- `ResourceAreaColumn` and `ComponentResourceAreaColumn`
- `Scheduler.GPL_V3_LICENSE_KEY`, which compiles, but the library rejects the key
- the former constants of options that the library renamed

> **Why are the typed setters and getters deprecated?** FullCalendar has a large number of options, and they change from version to version. It is easier to provide one option API and extend or change the enums `Option` and `SchedulerOption` than to rewrite half of the class all the time. Together they have constants for about 350 options. Typed methods for all of them would mean about 900 methods, counting a setter and a getter each and the overloads for options that take more than one type. The calendar classes would grow from about 3,000 to about 14,000 lines. If you want the typed API back, [open an issue](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new). We will decide based on the upvotes how to handle this in the future.

## Fixes for options

View-specific options in the initial options JSON and those set with `setViewSpecificOption` now apply together. Earlier versions dropped one of them for a view that had both.

An option that you set to the current default value of the library now keeps your value when the default changes later, for example after a locale change. Earlier versions dropped such a value on the client, so the calendar used the new default.

When a calendar was removed from the UI and attached again, earlier versions reloaded its entries once for every option set on the calendar. This no longer happens.

Options set or removed while the calendar was detached now apply when it is attached again. Earlier versions kept the value the calendar had before.

A `JsCallback` inside a `Map` or `Collection` option value now reaches the client as a callback. Earlier versions sent it as text or as a JSON object, so the callback never ran.

A negative `Duration` passed to a duration option, such as `Option.SLOT_DURATION`, is sent with one leading sign, and milliseconds are kept. Earlier versions sent a value like `"00:-30:00"`, which the library ignored without an error. They also dropped the milliseconds.

`MoreLinkClickedEvent` now also fires when `Option.MORE_LINK_CLICK` is a `JsCallback`. The option also takes effect when it is set before the calendar is attached. Earlier versions sent no event for a `JsCallback`, and the add-on's own handler replaced a value set before the calendar was attached.

`Option.TIMEZONE` set to `"local"` now also sets the browser's time zone on the server once the browser reports it, the same as `withAutoBrowserTimezone()`. Earlier versions passed `"local"` only to the client, so `getTimezone()` and the server-side date conversions failed.

## Fixes for entry providers

`InMemoryEntryProvider` returns a recurring entry for a range as long as its last occurrence lasts into that range. Earlier versions ignored the recurring duration, so an occurrence that lasted beyond the recurring end date was missing in a view that started after that date.

## Fixes for dragging and resizing

The automatic revert of unapplied changes also works without a drop or resize listener. Without a listener for the gesture, the browser now reverts the drop or resize right away. Earlier versions reverted only while a matching listener was registered. Without one, the browser kept the change, and the server did not learn of it. A calendar that relied on this needs a listener that calls `applyChangesOnEntry()`, or `setAutoRevertUnappliedEntryChanges(false)`. See [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#reverting-an-unapplied-change).

## Fixes for the scheduler

The group header hooks of `SchedulerOption` take effect now. Earlier versions sent them under keys such as `resourceGroupClassNames`, which the library does not read.
