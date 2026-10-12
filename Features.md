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
- Custom native JS event handlers for entries
- Remote entry sources (JSON feeds, Google Calendar, iCalendar)

### Entry model
The `Entry` class supports the following properties:

| Property | Method | Description |
|---|---|---|
| Title | `setTitle(String)` | Displayed label on the calendar |
| Start / End | `setStart(LocalDate)` / `setStart(LocalDateTime)` / `setStart(Instant)` and equivalently `setEnd(LocalDate)` / `setEnd(LocalDateTime)` / `setEnd(Instant)` | `LocalDate`, `LocalDateTime`, or `Instant`; `LocalDate` implies all-day. `setEnd` is optional — omitting it creates a single-day (or point-in-time) entry |
| All-day | `setAllDay(boolean)` | Force all-day rendering regardless of time part |
| Color | `setColor(String)` | HTML color string (`"#ff3333"`, `"red"`) |
| URL | `setUrl(String)` | FullCalendar renders the entry as an `<a>` tag and navigates on click |
| Interactive | `setInteractive(Boolean)` | Per-entry keyboard-focusability; `null` = inherit global `eventInteractive` |
| Editable | `setEditable(boolean)` | Enable/disable drag and resize for this entry |
| Display mode | `setDisplayMode(DisplayMode)` | `AUTO`, `BLOCK`, `LIST_ITEM`, `BACKGROUND`, `INVERSE_BACKGROUND`, `NONE` |
| Overlap | `setOverlap(Boolean)` | Whether this entry may overlap others; `null` = inherit global setting |
| Constraint | `setConstraint(String)` | Group id or `"businessHours"` restricting when this entry may be placed |
| Recurring (simple) | `setRecurringDaysOfWeek` / `setRecurringStartDate` / `setRecurringEndDate` / `setRecurringStartTime` / `setRecurringEndTime` | Built-in day-of-week recurrence. The end date is exclusive |
| Recurring duration | `setRecurringDuration(Duration)` | Length of each occurrence, for example `Duration.ofHours(48)` for a two-day occurrence. Applies to the built-in recurrence and to an RRule |
| RRule | `setRRule(RRule)` | RFC 5545 recurrence rule for complex patterns |
| Exclusion dates | `rrule.excludeDates(LocalDate...)` | Dates excluded from an RRule recurrence — set on the `RRule` builder instance, transferred automatically to the entry |
| Exclusion rules | `rrule.excludeRules(RRule...)` | Sub-RRules that exclude patterns of dates (EXRULE). Must be structured RRules built via the fluent API; passing `RRule.ofRaw(...)` throws `IllegalArgumentException`. Broken in 7.2.0 / 6.5.0; use 7.2.1 / 6.5.1 or later. |
| Extended props | `setExtendedProp(String, Object)` | Arbitrary data, read in JS callbacks as `info.event.extendedProps.<key>` |

### RRule — rich recurrence patterns

`RRule` provides a fluent Java API for RFC 5545 recurrence rules, backed by the `@fullcalendar/rrule` plugin (bundled automatically).

```java
// Weekly on Monday, Wednesday, Friday
Entry standup = new Entry();
standup.setTitle("Weekly Standup");
standup.setRRule(RRule.weekly()
    .byWeekday(DayOfWeek.MONDAY, DayOfWeek.WEDNESDAY, DayOfWeek.FRIDAY)
    .dtstart(LocalDate.of(2025, 1, 1))
    .until(LocalDate.of(2025, 12, 31)));

// Last Friday of each month
// byWeekday accepts RFC 5545 BYDAY strings: "-1fr" = last Friday, "1mo" = first Monday,
// "-2tu" = second-to-last Tuesday. Positive/negative numbers select the nth occurrence from
// the start/end of the period.
Entry endOfMonth = new Entry();
endOfMonth.setTitle("Monthly Review");
endOfMonth.setRRule(RRule.monthly().byWeekday("-1fr"));

// Raw RFC 5545 string (for patterns not supported by the fluent builder)
Entry custom = new Entry();
custom.setRRule(RRule.ofRaw("FREQ=WEEKLY;BYDAY=MO,WE;INTERVAL=2"));
```

**When to use RRule vs. built-in recurrence:**
- Use the built-in `recurringDaysOfWeek` / `recurringStartDate` / `recurringEndDate` / `recurringStartTime` / `recurringEndTime` for simple weekly patterns. They need less setup and no plugin.
- Use `RRule` for richer patterns: bi-weekly, monthly-by-weekday, yearly, exclusion dates, limited counts, etc.
- The two mechanisms are mutually exclusive per entry. `setRRule` removes the built-in recurrence fields, and setting a built-in recurrence field removes the `RRule`. The recurring duration is kept in both cases.

**DTSTART and the entry's start** (7.2.1+ / 6.5.1+): if the RRule has no explicit `dtstart(...)`, the addon uses the entry's `start` as the recurrence anchor — date-only for all-day entries, local datetime otherwise. An explicit `RRule#dtstart(...)` wins. Without an anchor, rrule-js generates zero occurrences, which is why an explicit `dtstart(...)` was effectively required in the earlier patch versions.

### Entry URL behaviour

When `entry.setUrl(url)` is set, FullCalendar renders the entry as an `<a>` tag and navigates to the URL when clicked. The server-side `EntryClickedEvent` **is still fired** when the entry is clicked.

### Accessibility

Set `setOption(Option.ENTRY_INTERACTIVE, true)` to make all entries keyboard-focusable (`tabindex="0"`), enabling keyboard-only users to Tab to entries and activate them with Enter or Space. By default, only entries with a `url` property are focusable. Enabling this globally is recommended for WCAG 2.1 AA, Success Criterion 2.1.1. For per-entry control, use `Entry.setInteractive(Boolean)` (pass `null` to inherit the global setting).

Additional accessibility options (set via `setOption`):
- `Option.TODAY_HINT` / `Option.PREV_HINT` / `Option.NEXT_HINT` — `aria-label` values for the today, prev and next toolbar buttons (use `$0` as a placeholder for the unit text of the current view, e.g. `"Previous $0"`)
- `Option.NAV_LINK_HINT` / `Option.MORE_LINK_HINT` / `Option.VIEW_HINT` — screen-reader labels for navigation links, "+N more" overflow links, and view-switcher buttons (use `$0` as a runtime placeholder for the count or date value, e.g. `"$0 more entries"`)
- `Option.CLOSE_HINT` — label for the popover close button

### Event handling

Server-side events fired by the calendar:

| Event | When fired |
|---|---|
| `TimeslotClickedEvent` | User clicks an empty time slot |
| `TimeslotsSelectedEvent` | User selects a range of time slots |
| `EntryClickedEvent` | User clicks an entry (including keyboard activation when `Option.ENTRY_INTERACTIVE` is true) |
| `EntryDroppedEvent` | User drops an entry after dragging (includes new start/end) |
| `EntryResizedEvent` | User resizes an entry (includes new start/end) |
| `EntryDragStartEvent` | User begins dragging an entry |
| `EntryDragStopEvent` | User releases an entry after dragging (fires regardless of whether a valid drop occurred) |
| `EntryResizeStartEvent` | User begins resizing an entry |
| `EntryResizeStopEvent` | User releases after resizing (fires regardless of whether a valid resize occurred) |
| `EntryMouseEnterEvent` / `EntryMouseLeaveEvent` | Mouse enters/leaves an entry |
| `DatesRenderedEvent` | The current view interval is rendered (use to update labels, refresh data, etc.) |
| `MoreLinkClickedEvent` | User clicks the "+N more" overflow link |
| `DayNumberClickedEvent` / `WeekNumberClickedEvent` | User clicks a day/week number (when `navLinks` is enabled) |
| `BrowserTimezoneObtainedEvent` | The client's local timezone is detected on first load |
| `RemoteEntrySourceFailureEvent` | A remote entry source (JSON feed, Google Calendar, iCal) failed to load |
| `RemoteEntryDroppedEvent` | An entry from a remote entry source (`RemoteEntrySource`) is dragged to a new time slot |
| `RemoteEntryResizedEvent` | An entry from a remote entry source (`RemoteEntrySource`) is resized |

### Remote entry sources

In addition to the server-managed `EntryProvider`, the calendar supports remote entry sources that load data directly in the browser:

```java
// JSON feed — FullCalendar fetches from your REST endpoint with start/end query parameters
JsonFeedEntrySource jsonFeed = new JsonFeedEntrySource("https://example.com/events");
// .withEditable(true)  // optional: enable drag/drop for entries from this source
calendar.addRemoteEntrySource(jsonFeed);

// Google Calendar
GoogleCalendarEntrySource google = new GoogleCalendarEntrySource("calendarId@gmail.com");
google.withApiKey("YOUR_API_KEY");  // or set globally: calendar.setOption(Option.ENTRY_SOURCE_GOOGLE_CALENDAR_API_KEY, key)
calendar.addRemoteEntrySource(google);

// iCalendar (.ics) feed
ICalendarEntrySource ical = new ICalendarEntrySource("https://example.com/calendar.ics");
calendar.addRemoteEntrySource(ical);
```

Entries of a remote entry source are read-only by default (`editable = false`). To enable drag/drop and resize for a source, call `.withEditable(true)` on the source instance before adding it to the calendar. A drag-drop fires a `RemoteEntryDroppedEvent`, and a resize fires a `RemoteEntryResizedEvent` (both instead of their server-managed counterparts `EntryDroppedEvent` / `EntryResizedEvent`). `event.getEntry().getId()` is the id the entry has in its source, so you can find the record there and persist the change.


### View-specific options

Override any option for a specific view type only. The view type string is the FullCalendar view name
(e.g. `"dayGridMonth"`, `"dayGridWeek"`, `"timeGridWeek"`, `"timeGridDay"`, `"listWeek"`) or a
prefix that matches multiple views (e.g. `"timeGrid"` matches both `timeGridWeek` and `timeGridDay`).
You can also pass a `CalendarView` enum value instead of a raw string.

```java
// Limit event rows to 3 in month view, no limit in other views
calendar.setViewSpecificOption("dayGridMonth", Option.DAY_MAX_ENTRY_ROWS, 3);

// Custom slot duration only in time-grid views
// All three forms work thanks to the DurationConverter:
calendar.setViewSpecificOption("timeGrid", Option.SLOT_DURATION, "00:30:00");     // string
calendar.setViewSpecificOption("timeGrid", Option.SLOT_DURATION, Duration.ofMinutes(30));  // Duration
calendar.setViewSpecificOption("timeGrid", Option.SLOT_DURATION, LocalTime.of(0, 30));    // LocalTime
```

### Navigation

```java
calendar.next();           // next interval
calendar.previous();       // previous interval
calendar.today();          // jump to today
calendar.gotoDate(date);   // jump to a specific date
```

### Options, toolbar buttons and render hooks

Every option and render hook of FullCalendar 7.1.0 has a constant in `Option` (and `SchedulerOption` for the scheduler). The Javadoc of the constants has type, default and an example for each, so look there for the full list. A few options have none on purpose (listeners the addon wires itself, entry and resource data, plugins, locales, views). Set those with `setOption(String, Object)`.

`removeOption(option)` removes an option. `setOption(option, null)` does the same. The calendar then behaves as if the option had never been set. The value from the initial JSON options applies again, or the addon's own value. If there is neither, the FullCalendar default applies. A removed `Option.HEIGHT` gets the height that was last set with Vaadin's `setHeight`, `setHeightFull` or `setSizeUndefined`.

On an attached calendar, a change takes effect at once. These are the exceptions:

- `Option.NOW` has no effect, also not after a detach and attach. Set it before the first attach.
- `Option.INITIAL_DATE` and `Option.INITIAL_VIEW` have no effect. Use `gotoDate` and `changeView` instead.
- The `*_DID_MOUNT` options only apply to newly rendered elements, for example after navigating to another view or period. Existing elements are not updated.
- A few options take effect later, for example `Option.SCROLL_TIME` from the next change of the date range. The Javadoc of the option says when.

View-specific options of the initial JSON options and those set with `setViewSpecificOption` apply together. For the same option of the same view, the value set with `setViewSpecificOption` wins.

Render hooks come as `*_CLASS` / `*_INNER_CLASS` (a class name string or a `JsCallback` returning one), `*_CONTENT`, `*_DID_MOUNT` and `*_WILL_UNMOUNT` for entries, "+more" links, day cells, headers, slots, list views, the toolbar and more.

```java
calendar.setOption(Option.DAY_CELL_CLASS,
    JsCallback.of("function(info) { return info.isToday ? 'my-today' : ''; }"));
```

#### Toolbar buttons

`Option.BUTTONS` overrides built-in buttons and defines custom ones. A custom button shows up when its name is used in `HEADER_TOOLBAR` or `FOOTER_TOOLBAR`. The `click` callback runs in the browser, so it cannot call server code by itself.

```java
calendar.setOption(Option.BUTTONS, Map.of(
    // override the text of a built-in button
    NativeToolbarParts.TODAY, Map.<String, Object>of("text", "Go to today", "display", NativeToolbarButtonDisplay.TEXT),
    // custom button with a click handler
    "refresh", Map.<String, Object>of(
        "text", "Refresh",
        "click", JsCallback.of("function(ev) { console.log('refresh clicked'); }"))));
<!-- CR: these samples should be swapped or is it just me? -->
calendar.setOption(Option.HEADER_TOOLBAR, Map.of(
    NativeToolbarParts.START, NativeToolbarParts.PREV + "," + NativeToolbarParts.NEXT + " " + NativeToolbarParts.TODAY + " refresh",
    NativeToolbarParts.CENTER, NativeToolbarParts.TITLE));
```

`Option.BUTTON_DISPLAY` (`NativeToolbarButtonDisplay`) sets icon, text or both for all buttons. `Option.TOOLBAR_ELEMENTS` defines custom toolbar content that is not a button.

## Scheduler features
The scheduler extension integrates the features of the commercial FullCalendar Scheduler plugin.
A valid license key is required for production use. See [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license).

- Adding and removing resources (including hierarchical resource trees)
- Linking one or multiple resources to entries (`ResourceEntry`)
- Resource grouping by field value (`setOption(SchedulerOption.RESOURCE_GROUP_FIELD, ...)`) with customisable group headers
- Multiple resource columns with support for static text and interactive Vaadin components (`setResourceColumns`)
- Timeline views and vertical resource views (`SchedulerView`)
- Filtering and ordering resources on the server side
- `SchedulerOption.VIRTUALIZATION`: render only the visible rows of a timeline view with many resources
- Printing with FullCalendar's printer-friendly rendering (the `adaptive` plugin is loaded by the scheduler), with `SchedulerOption.ENTRY_PRINT_LAYOUT` and `SchedulerOption.PRINT_MAX_ROWS`

Event handling:
- Timeslot clicked / selected
- Entry dropped (including the resource assignment after drop)

### Component Resource Columns

In addition to static text columns, the resource columns (the sidebar of timeline views) can display interactive Vaadin components (DatePicker, TextField, ComboBox, etc.), one component instance per resource. This pattern mirrors Vaadin Grid's `ComponentColumn` and is useful for:

- Inline editing of resource metadata (deadlines, priority, owner, notes)
- One-way binding to entry properties (display entry start/end dates, duration)
- Two-way binding (component change updates entry; entry change updates component)

Components are created by a callback that receives the `Resource` and returns a component instance. They are fully interactive — users can type, select, open dropdowns, etc. — and survive FullCalendar view changes and re-renders. Type-safe runtime access is provided at any time via `getComponent(resource)`.

```java
// Define a component column with a callback
ComponentResourceColumn<DatePicker> deadlineCol = new ComponentResourceColumn<>(
    "deadline", "Deadline",
    resource -> {
        DatePicker picker = new DatePicker();
        picker.setWidth("130px");
        return picker;
    }
);

// Mix with regular text columns
scheduler.setResourceColumns(
    new ResourceColumn("title", "Name").withWidth("200px"),
    deadlineCol.withWidth("160px")
);

// Update a component at any time (type-safe, no casting)
deadlineCol.getComponent(resource).ifPresent(picker ->
    picker.setValue(LocalDate.now())
);
```

## Developer Tools

- **MCP Server**: discontinued — see [MCP-Server](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/MCP-Server) for why and what to use instead.
