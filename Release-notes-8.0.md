This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 8.0](https://vaadin.com/directory/component/full-calendar-flow).

**Platform:** FullCalendar JS 7.1, Vaadin 25.x, Java 21, Jackson 3. 8.0 is a major release with breaking changes. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0) lists every step. The 7.x line stays available and keeps receiving fixes.

## FullCalendar 7.1

The addon wraps FullCalendar JS 7.1 and FullCalendar Scheduler 7.1. FullCalendar 7 resizes itself, renders through Preact and ships its styling as themes. See the [FullCalendar v7 upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6) for what changed in the library itself.

## Option renames

Option constants follow the FullCalendar 7 option names. Options that FullCalendar renamed one to one keep their 7.x constant as a deprecated alias, so existing code compiles and works. The [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.x-to-8.0#option-renames) has the complete table.

The new `Option.INITIAL_DATE` takes a `LocalDate` for the date the calendar shows first.

## Removed API

Everything deprecated in 7.x is removed, including `FullCalendarBuilder`. The option API (`setOption` with the `Option` constants and their converters) is the central way to configure a calendar.

## Behaviour changes

A calendar created without a locale gets `CalendarLocale.getDefaultLocale()` as its `Option.LOCALE`, so `getOption(Option.LOCALE)` is never empty by default.

## Theming and CSS

- `setTheme(String)` selects an FC theme per calendar. The addon ships the Vaadin FC theme as the default and FullCalendar's stock themes classic, monarch, breezy, forma and pulse. Stock themes load only when a calendar uses them.
- The Vaadin FC theme takes its look from Lumo or Aura and follows the application's light or dark color scheme. `Option.COLOR_SCHEME` overrides it per calendar.
- A documented set of the former v6 class names stays on the rendered elements, so CSS written against these classes keeps working. See [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

## Scheduler and license

The scheduler is released together with the core addon as 8.0. `Scheduler.AGPL_V3_LICENSE_KEY` is new, because FullCalendar 7 replaced the GPL key with an AGPLv3 key. `GPL_V3_LICENSE_KEY` is deprecated.

## Removed theme variants

`HasTheme` and `FullCalendarVariant` are removed. FC themes replace them.
