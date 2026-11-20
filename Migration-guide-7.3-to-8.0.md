This guide covers the upgrade from 7.3 to 8.0. Please check the [release notes of 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0) for a general overview of changes and new features.

Where this guide says "the previous version", it means 7.3, the version that step 0 brings you to.

This version wraps the FullCalendar library 7.1, up from the library 6.1. Vaadin 25.3 and Java 21 stay the same as in the previous version.

The details of the upgrade are on four pages, one per area:

- [FullCalendar and options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options): the calendar class, the option API and the option constants
- [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries): entries, entry events, entry sources and entry providers
- [Theming](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming): theme variants, class names and CSS variables
- [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler): what only the scheduler has, such as resources and the license key

Skip the Scheduler page if you don't use `FullCalendarScheduler`.

## Upgrade steps

0. **Upgrade to 7.3 first and replace the deprecated API, except the builder, setters and getters of the calendar.** This version removes most of the API that the previous version deprecated. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) shows how to replace it. Compiling against 7.3 with `-Xlint:deprecation` lists every use.

   Leave `FullCalendarBuilder` and the deprecated setters and getters of `FullCalendar` and `FullCalendarScheduler` as they are. Their Javadoc points to `setOption`, which this version removes. Step 2 maps them to this version directly.
1. **Raise the add-on dependency to 8.0 and change the [imports of option types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#changed-imports-of-option-types).** If your own frontend code imports FullCalendar packages, see [Client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#client-packages).
2. **Fix the remaining compile errors.** This version also removes or changes API that the previous version did not deprecate. The section of the area pages that names the removed class or method shows its replacement. Many replacements take a value type, which [Value type options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#value-type-options) explains.
3. **Check what compiles but behaves differently.** Some changes show no compile error, for example options the add-on no longer sets, a different default locale, or CSS that targets the old class names of the library. Go through the area pages that apply to your code. Each section says what to do.
4. **Replace the API that this version deprecates.** This API still compiles and will be removed in a future major version. The deprecation notes in the Javadoc and the area pages name the replacements.

   Most of it can wait. If you use the GPL license key of the scheduler, change it now, see [Scheduler license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-license-key).
