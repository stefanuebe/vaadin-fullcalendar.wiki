This guide covers the upgrade from 7.3 to 8.0. Please check the [release notes of 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-8.0) for a general overview of changes and new features.

Where this guide says "the previous version", it means 7.3, the version that step 0 brings you to.

This version wraps the FullCalendar library 7.1, up from the library 6.1. Vaadin 25.3 and Java 21 stay the same as in the previous version.

## Upgrade steps

0. **Upgrade to 7.3 first and replace the deprecated API, except the builder, setters and getters of the calendar.** This version removes most of the API that the previous version deprecated. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3) covers the upgrade to 7.3 and shows how to replace what 7.3 deprecates. The Javadoc of each deprecated class, method or constant names its replacement. Compiling against 7.3 with `-Xlint:deprecation` lists every use.

   Leave these out:
   - `FullCalendarBuilder`
   - the deprecated setters and getters of `FullCalendar` and `FullCalendarScheduler`

   Their Javadoc points to `setOption`, which this version removes. Step 2 maps them to this version directly.
1. **Raise the add-on dependency to 8.0 and change the [imports of option types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#changed-imports-of-option-types).** If your own frontend code imports FullCalendar packages, see [Client packages](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#client-packages).
2. **Fix the remaining compile errors.** With the new library, this version also removes or changes API that the previous version did not deprecate. Many replacements take a value type, which [Value type options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#value-type-options) explains. These sections name what replaces the removed API:
   - [FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#fullcalendar), for the removed builder, setters and getters of the calendar
   - [Option API](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-api), for `setOption` and the other option methods, which `options()` replaces
   - [Option constants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-constants), for the constants of `Option` whose setter has another name or that have no setter
   - [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entries), for example for [entry constraints](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-constraints) and the [in-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#in-memory-entry-provider)
   - [Removed theme variants](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#removed-theme-variants), for `FullCalendarVariant` and the theme methods of the calendar
   - [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler), for the removed methods, options and resource label callbacks of the scheduler

   If step 0 left other API that 7.3 newly deprecated, the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) names the replacements or says to remove the call.
3. **Check what compiles but behaves differently.**
   - All calendars:
     - [Calendar locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#calendar-locale), in a subclass of `FullCalendar`
     - [Client size handling](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#client-size-handling), for `updateSize()` and the `ResizeObserver` message
     - [Getters return null](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#getters-return-null)
     - [Business hours](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#business-hours), for the end of the day
     - [Dropped defaults](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#dropped-defaults)
     - [Option values sent to the client](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-values-sent-to-the-client)
     - [Time serialization](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#time-serialization)
     - [Options set to null](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#options-set-to-null)
     - [Initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#initial-options)
     - [Callbacks for options the add-on handles](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#callbacks-for-options-the-add-on-handles)
     - [More link click event](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#more-link-click-event)
     - [Time zone option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#time-zone-option)
     - [Default locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#default-locale)
     - [Option renames](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#option-renames), for the minimum width of a month in the multi-month view
     - [Options set with a string key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#options-set-with-a-string-key)
     - [Properties of callback arguments](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#properties-of-callback-arguments)
     - [Class name options take a string](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#class-name-options-take-a-string)
     - [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#split-render-hooks)
     - [Hooks of background entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#hooks-of-background-entries), if you styled background entries with the entry render hooks
     - [Entry colors in CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-colors-in-css)
     - [Entry recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-recurrence)
     - [Display mode of entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#display-mode-of-entries)
     - [Drops without entry data](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#drops-without-entry-data), for an `EntryReceiveEvent` listener
     - [In-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#in-memory-entry-provider)
     - [Entry providers hold no calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-providers-hold-no-calendar), for a custom entry provider
     - [Custom properties become extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#custom-properties-become-extended-props), for JavaScript that reads custom properties
     - [Theming and CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#theming-and-css)
   - Scheduler only:
     - [Scheduler license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-license-key)
     - [Printing](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#printing)
     - [Resources from JSON](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resources-from-json)
     - [Extended props of resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#extended-props-of-resources)
     - [Resource group hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-group-hooks)
     - [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-columns), for class name callbacks
4. **Replace the API that this version deprecates.** This API still compiles and will be removed in a future major version. Most of it can wait, but the GPL license key of the scheduler needs a change now. The deprecation notes in the Javadoc name the replacements, and so do these sections:
   - [Scheduler license key](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#scheduler-license-key), for `Scheduler.GPL_V3_LICENSE_KEY`
   - [Toolbar model](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#toolbar-model), to remove the `Header` and `Footer` objects, which no setter takes anymore
   - [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors) and [Resource entry colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Scheduler#resource-entry-colors), for the text color methods
   - [Entry constraints](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-constraints), for the old constraint setters
   - [Entry events without a change](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-events-without-a-change), for `getChangesAsEntry()` on events such as `EntryClickedEvent`
   - [Deprecated JsonPropertyConverter](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#deprecated-jsonpropertyconverter)
