This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

**Platform:** FullCalendar JS 7.1, Vaadin 25.x, Java 21, Jackson 3. 8.0 is a major release with breaking changes. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0) lists every step. The 7.x line stays available and keeps receiving fixes.

## FullCalendar 7.1

The addon wraps FullCalendar JS 7.1 and FullCalendar Scheduler 7.1. FullCalendar 7 resizes itself, renders through Preact and ships its styling as themes. See the [FullCalendar v7 upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6) for what changed in the library itself.

## Option enums are top-level types

`Option` and `SchedulerOption` are top-level enums now, no longer nested in `FullCalendar` and `FullCalendarScheduler`, so their imports change. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-enums-are-top-level-types).

## Option renames

Option constants follow the FullCalendar 7 option names. Options that FullCalendar renamed one to one keep their 7.x constant as a deprecated alias, so existing code keeps working once the imports are changed. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames) has the complete table.

Render hooks that FullCalendar 7 split by view part get one constant per part, for example `NOW_INDICATOR_HEADER_*` and `NOW_INDICATOR_LINE_*`, `INLINE_WEEK_NUMBER_*` and `WEEK_NUMBER_HEADER_*`, `ALL_DAY_HEADER_*`, `DAY_LANE_*` and `LIST_DAY_HEADER_*`. The toolbar button hints are `TODAY_HINT`, `PREV_HINT` and `NEXT_HINT`. Options that FullCalendar 7 removed without a successor are gone from the API. Class name options (`ENTRY_CLASS` and the other `*_CLASS` constants) take a string of space-separated class names instead of an array.

The new `Option.INITIAL_DATE` takes a `LocalDate` for the date the calendar shows first.

`getOptionOrDefault(option, defaultValue)` returns an option's value or the given default, for example `getOptionOrDefault(Option.TIMEZONE, Timezone.UTC)`.

## Entry colors

FullCalendar 7 has one entry color and a contrast color for the text on it. `Entry.setContrastColor` and `RemoteEntrySource.withContrastColor` replace the text color methods, which remain as deprecated aliases. The separate background and border colors are removed, `setColor` covers both.

## Extended props

Custom properties are now FullCalendar's `extendedProps`: `Entry.setExtendedProp(key, value)` on the server, `info.event.extendedProps.key` in every entry callback, including the split class hooks of FullCalendar 7. `Resource` uses the same method names. `hasExtendedProp(key)` tells a key set to `null` apart from an absent one. The `*CustomProperty*` API, the injected `getCustomProperty` and `Entry.getDescription()` / `setDescription(String)` are removed. Objects are serialized with Jackson instead of being sent as their `toString()`. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0).

## Remote entry sources

Entry sources that the browser loads itself, such as a JSON feed, Google Calendar or an iCalendar URL, are called remote entry sources now: `RemoteEntrySource` with `JsonFeedEntrySource`, `GoogleCalendarEntrySource` and `ICalendarEntrySource`. The calendar methods follow (`addRemoteEntrySource`, `setRemoteEntrySources` and so on), and so do the events: `RemoteEntryDroppedEvent`, `RemoteEntryResizedEvent` and `RemoteEntrySourceFailureEvent`. The former `ClientSideEventSource` and `ExternalEntry*` names are removed without aliases. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#remote-entry-sources).

## Browser time zone and UI locale

`withAutoBrowserTimezone()` lets a calendar follow the time zone the browser reports, `withAutoUiLocale()` sets the UI locale and follows `UI.setLocale`. Both return the calendar for chaining, for example `new FullCalendar().withAutoBrowserTimezone().withAutoUiLocale()`. They replace the builder methods of 7.x.

## Removed API

Everything deprecated in 7.x is removed, including `FullCalendarBuilder`. The option API (`setOption` with the `Option` constants and their converters) is the central way to configure a calendar.

## Deprecated API

8.0 deprecates API that duplicates the option API or carries a misleading name. It keeps working and will be removed in a later major version. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#deprecated-api) lists each replacement.

- The toolbar model (`Header`, `Footer` and their parts) is deprecated. `Option.HEADER_TOOLBAR` and `Option.FOOTER_TOOLBAR` take a `Map` of the positions to FullCalendar's button string, which also covers view buttons. `ToolbarParts` has constants for the positions and the built-in buttons.
- Typed setters and getters that duplicate an option are deprecated: `setTimezone` / `getTimezone`, `setMaxEntriesPerDay*`, `setValidRange*` / `clearValidRange` and `setMoreLinkClickAction`. The new `DateRange` is the typed value of `Option.VALID_RANGE`.
- The `setOption` overloads with a separate server-side value and `JsonPropertyConverter` are deprecated.

## Behaviour changes

A calendar created without a locale gets `CalendarLocale.getDefaultLocale()` as its `Option.LOCALE`, so `getOption(Option.LOCALE)` is never empty by default.

A callback set with `RemoteEntrySource.withAllow` now takes effect. Earlier versions sent it under a key FullCalendar does not read for entry sources.

`RemoteEntryDroppedEvent.getEntry().getId()` and `RemoteEntryResizedEvent.getEntry().getId()` return the id the entry has in its source. Earlier versions returned a generated id.

`Option.TIMEZONE` set as zone id is stored as `Timezone`, so `getOption(Option.TIMEZONE)` returns a `Timezone` for it. The id `"local"` is rejected.

`Option.MORE_LINK_CLICK` keeps the server informed: `MoreLinkClickedEvent` now also fires when the option is a `JsCallback`, and a value set before the calendar is attached takes effect. Earlier versions replaced the client handler in both cases.

In `Entry.isStartEditable()` and `isDurationEditable()`, an explicitly set `startEditable` or `durationEditable` wins over `editable`. The client already treated them this way. Earlier versions returned `true` whenever the entry was editable.

`ResourceEntry` no longer sends `resourceEditable: true` by default. An entry that does not set it follows `SchedulerOption.ENTRY_RESOURCE_EDITABLE`, so a calendar-level `false` takes effect. In resource views, entries of a calendar with `Option.EDITABLE` set to `false` can no longer be dragged, see the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler).

`InMemoryEntryProvider.updateEntries` refreshes the given entries on the client. Earlier versions did nothing.

Removing an extended prop of a shown `Resource` now reaches the client. Earlier versions kept the old value there. FullCalendar cannot delete the key, so it stays with the value `undefined`.

## Theming and CSS

- `setTheme(String)` selects an FC theme per calendar. The addon ships the Vaadin FC theme as the default and FullCalendar's stock themes classic, monarch, breezy, forma and pulse. Stock themes load only when a calendar uses them.
- The Vaadin FC theme takes its look from Lumo or Aura and follows the application's light or dark color scheme. `Option.COLOR_SCHEME` overrides it per calendar.
- A documented set of the former v6 class names stays on the rendered elements, so CSS written against these classes keeps working. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

## Scheduler and license

The scheduler is released together with the core addon as 8.0. `Scheduler.AGPL_V3_LICENSE_KEY` is new, because FullCalendar 7 replaced the GPL key with an AGPLv3 key. `GPL_V3_LICENSE_KEY` is deprecated.

Further scheduler changes:

- `SchedulerOption` constants follow the FullCalendar 7 names, for example `RESOURCE_COLUMNS` and `RESOURCE_COLUMNS_WIDTH`. The former names stay as deprecated aliases. Hooks that FullCalendar split by view part get one constant per part (`RESOURCE_CELL_*`, `RESOURCE_DAY_HEADER_*`, `RESOURCE_LANE_TOP_*`, `RESOURCE_LANE_BOTTOM_*`). The group header constants send the correct option key now. They never worked before.
- `ResourceColumn` and `ComponentResourceColumn` replace `ResourceAreaColumn` and `ComponentResourceAreaColumn`. `Scheduler.setResourceColumns(...)` replaces `setResourceAreaColumns(...)`.
- `Resource.setEntryContrastColor` replaces `setEntryTextColor`. `setEntryBackgroundColor` and `setEntryBorderColor` are removed, use `Resource.setColor`.
- `Scheduler.setGroupEntriesBy`, `GroupEntriesBy`, `GROUP_BY_RESOURCE` and `GROUP_BY_DATE_AND_RESOURCE` are removed, see the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#scheduler).
- Component columns render again with FullCalendar 7.

## Removed theme variants

`HasTheme` and `FullCalendarVariant` are removed. FC themes replace them.
