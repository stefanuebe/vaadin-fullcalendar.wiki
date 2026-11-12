This page shows a summary of the most important features of the FullCalendar library, that this addon provides. It is
not a full list of all features. If you find any library features missing, please create a [feature request](https://github.com/stefanuebe/vaadin-fullcalendar/issues/new?template=BLANK_ISSUE).

## FullCalendar features
- Adding, updating, and removing calendar entries using a data provider pattern
- Switching between displayed intervals (next month, previous month, etc.)
- Navigating to a specific date or today
- Switching the calendar view (month, basic day/week, agenda day/week, list views, multi-month)
- Setting a locale for week days, number formatting, and first-day-of-week calculation, or following the UI locale with `withAutoUiLocale()`
- Overriding the first day of the week independently of the locale
- Limiting the maximum number of stacked entries per day (except basic views)
- Activating day/week numbers as navigation links
- Setting business hours with multiple time ranges per week
- Creating recurring events (simple recurrence and RFC 5545 RRule)
- Setting a client-side timezone, or following the browser's time zone with `withAutoBrowserTimezone()`
- FullCalendar themes per calendar: the FullCalendar Vaadin theme (default), FullCalendar's stock themes classic, monarch, breezy, forma and pulse, or your own. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes)
- Native JavaScript listeners for browser events on entries. See [Native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events)
- Remote entry sources (JSON feeds, Google Calendar, iCalendar)

### Entries

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) describes how to create and change entries and their properties. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) describes where the calendar gets its entries from.

### Recurrence

[Recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Recurrence) describes how to repeat an entry, with the built-in recurrence or a recurrence rule.

### Accessibility

[Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) describes how users reach entries with the keyboard.

[Native toolbar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-toolbar#labels-for-screen-readers) describes the labels that screen readers read for the toolbar buttons.

### Event handling

[Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes the events of the calendar and when they fire.

### Remote entry sources

[Remote entry sources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Remote-entry-sources) describes how the browser loads entries from JSON feeds, Google Calendar and iCalendar URLs.

### Navigation

[Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation) describes how to navigate, switch views, show the current interval and define custom views.

### Options, toolbar buttons and render hooks

The options and render hooks of the FullCalendar library 7.1 have constants in `Option` (and `SchedulerOption` for the scheduler). The Javadoc of the constants has type, default and an example for each, so look there for the full list. Options that only exist inside a custom view have no constant. Set those with `setOption(String, Object)`.

[Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration) describes how to set and remove options and when a change takes effect.

[Callbacks and render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) describes how to change the look of the parts of the calendar with render hooks and JavaScript callbacks.

[Native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events) describes how to attach JavaScript listeners for browser events to the entries.

[Subclassing FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Subclassing-FullCalendar) describes how to extend the client side of the calendar in a subclass.

[Tooltips with tippy.js](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Tooltips-with-tippy) describes how to show tooltips for entries.

#### Toolbar buttons

[Native toolbar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-toolbar) describes how to show the toolbar of the library and change or add its buttons.

## Scheduler features

[Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler) describes the Scheduler extension: resources, resource entries, resource views and dragging entries between resources. [Scheduler resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-columns) adds columns and Vaadin components to the resource area.

## Developer Tools

- **MCP Server**: discontinued — see [MCP-Server](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/MCP-Server) for why and what to use instead.
