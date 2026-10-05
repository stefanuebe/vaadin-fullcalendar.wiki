This guide covers upgrading from any 7.x release to 8.0.

**Platform:** 8.0 wraps FullCalendar JS 7.1. Vaadin 25.x and Java 21 stay the same as in 7.x, so the upgrade touches the addon only, not your platform.

**No forced upgrade:** the 7.x line stays available and keeps receiving fixes. Upgrade when the new FullCalendar version or the new themes are worth the migration to you.

**Before you start:** remove every use of API that is deprecated in your current 7.x version. 8.0 removes all of it, and the deprecation notes in 7.x name the replacement. Compiling against 7.2 with deprecation warnings enabled gives you the complete list.

## Platform and client packages

FullCalendar 7 ships as one `fullcalendar` package with subpaths instead of one package per plugin, and the scheduler as one `fullcalendar-scheduler` package. The addon declares these packages itself, so an application that uses the addon's Java API needs no change.

You need to act if your application imports FullCalendar packages in its own frontend code (custom views, own plugins). Replace the `@fullcalendar/*` v6 imports with the v7 subpaths, see the [FullCalendar v7 upgrade guide](https://fullcalendar.io/docs/upgrading-from-v6). The moment, moment-timezone and luxon plugins no longer exist in FullCalendar 7.

The client element's `updateSize()` is removed, because FullCalendar 7 resizes itself. If you call it through JavaScript, remove the call:

```java
// 7.x, remove in 8.0
calendar.getElement().callJsFunction("updateSize");
```

## Option renames

Option constants follow the FullCalendar 7 option names. Where FullCalendar renamed an option one to one, the 8.0 constant carries the new name and the old constant remains as a deprecated alias for the same option, so your code still compiles. Where FullCalendar split an option or removed it without a successor, the constant is gone and the table below names what to use instead.

The same applies to constants the addon had named differently from FullCalendar. They now carry the FullCalendar name.

| 7.x constant | 8.0 constant | Note |
|---|---|---|

## Removed API

All members that were deprecated in 7.x are removed in 8.0, as is `FullCalendarBuilder`. Construct `FullCalendar` or `FullCalendarScheduler` directly and configure it through `setOption`, as described in the [7.1 → 7.2 migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.1-to-7.2).

Most removed members have a direct replacement that the 7.x deprecation note names. The cases below need more than a rename.

| Removed | Replacement |
|---|---|
| `Delta.getYears()`, `Delta.getMonths()` | none, because FullCalendar never reports a year or month delta |

## Theming and CSS

FullCalendar 7 renders no semantic `fc-*` class names and ships its styling as themes. This is the largest change in 8.0 if your application styles the calendar.

- **FC themes:** choose a theme per calendar with `setTheme(String)`. `FullCalendarTheme` holds the names of the themes the addon ships: `VAADIN` (the default), `CLASSIC`, `MONARCH`, `BREEZY`, `FORMA` and `PULSE`.
- **Vaadin FC theme:** the default theme takes its look from the Vaadin application theme (Lumo or Aura) and follows the application's light or dark color scheme. `Option.COLOR_SCHEME` overrides the color scheme per calendar.
- **Stable class names:** the addon adds a documented set of the former v6 class names to the elements FullCalendar renders, the popover and the drag mirror included. CSS that targets these classes keeps working. CSS that targets any other `fc-*` class has to move to these classes or to FullCalendar's class name options.
- **Palettes:** each stock theme brings its default palette. Your own palette or CSS variable overrides take precedence over it without any extra specificity.

## Scheduler and license

The scheduler moves to FullCalendar Scheduler 7.1 together with the core addon, so both are released as 8.0.

FullCalendar 7 replaced the GPLv3 license with the AGPLv3 for open-source projects, so it treats the GPL key as invalid and shows its license warning. Use `Scheduler.AGPL_V3_LICENSE_KEY` if your project's frontend and backend are open source under the AGPLv3. `GPL_V3_LICENSE_KEY` is deprecated.

`DEVELOPER_LICENSE_KEY` and `NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` hold the Creative Commons non-commercial key, which FullCalendar 7 still accepts. A commercial key works only if its free upgrade period covers the FullCalendar 7 release. Otherwise FullCalendar shows the outdated license warning, see [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated). See [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license).

## Removed theme variants

`HasTheme` and `FullCalendarVariant` are removed, because FC themes replace theme variants. Replace `addThemeVariants(FullCalendarVariant.VAADIN)` with nothing, since the Vaadin FC theme is the default.
