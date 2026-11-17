The calendar fires Java events on the server when the user works with it in the browser, when it renders, and when the browser reports something back, such as its time zone. This page explains how to react to:

- clicks and selections on time slots
- clicks on entries
- entries the user drags or resizes, and the steps of each gesture
- the mouse moving over entries, and browser events without a Java event
- rendering and navigation
- the browser's time zone

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) explains how to add and change entries and their properties. The scheduler fires variants of some of these events that also carry the resource, which [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#events-with-resources) describes.

## Adding a listener

Like most other Vaadin components, the calendar allows listening to events. Adding event listeners follows the same Vaadin scheme. The following sample shows how to add an event listener that reacts to a click on a calendar entry:

```java
calendar.addEntryClickedListener(event -> {
    Entry entry = event.getEntry();
    Notification.show("Clicked: " + entry.getTitle());
});
```

Every add listener method returns a `Registration`. Call `remove()` on it to remove the listener again.

## Clicking and selecting time slots

A time slot is a span of time in a view such as the week view. The user can click a single slot or select a range of them, for example to create an entry there.

### Clicking a time slot

A click on an empty slot fires a `TimeslotClickedEvent`. Use the event, for example, to create an entry at the clicked time:

```java
calendar.addTimeslotClickedListener(event -> {
    Entry entry = new Entry();
    entry.setStart(event.getDateTime());
    entry.setEnd(event.getDateTime().plusHours(1));
    entry.setAllDay(event.isAllDay());

    // ... show an editor for the new entry
});
```

- `getDateTime()` returns the clicked time in UTC, the same way entries store their times.
- `getDateTimeWithOffset()` returns the clicked time in the time zone of the calendar.
- `isAllDay()` is `true` when the user clicked a day slot, that is a day in the month view or in the all-day row of a week view. Both getters then return the start of the clicked day.

### Selecting time slots

The user can select a range of slots by clicking and dragging, once the calendar is selectable. Each selection fires a `TimeslotsSelectedEvent`:

```java
calendar.options().setSelectable(true);

calendar.addTimeslotsSelectedListener(event -> {
    Entry entry = new Entry();
    entry.setStart(event.getStart());
    entry.setEnd(event.getEnd());
    entry.setAllDay(event.isAllDay());

    // ... show an editor for the new entry
});
```

- `getStart()` and `getEnd()` return the selected range in UTC. The end is exclusive.
- `getStartWithOffset()` and `getEndWithOffset()` return them in the time zone of the calendar.

While the calendar is selectable, a click on a single slot also counts as a selection. With both listeners added, that click fires both events. To get only one of them, add only one listener, or set a minimum distance the mouse has to move before a selection starts (`options().setSelectMinDistance(…)`). A plain click then no longer counts as a selection.

### Clearing the selection

The selection stays highlighted until the user clicks elsewhere, makes a new selection, or navigates or switches the view. To remove it from the server, for example after your editor has closed, call `calendar.clearSelection()`.

Whenever the selection is cleared, the calendar fires a `TimeslotsUnselectEvent`. Use it, for example, to close an editor that belongs to the selection:

```java
calendar.addTimeslotsUnselectListener(event -> editor.close());
```

## Clicking an entry

A click on an entry fires an `EntryClickedEvent`. So does Enter or Space on a focused entry. Use it, for example, to open an editor for the entry:

```java
calendar.addEntryClickedListener(event -> {
    Entry entry = event.getEntry();

    // ... show an editor for the entry
});
```

## Dragging and resizing entries

The user can move an entry to another time slot or change its length, once the calendar is editable. When the user drops an entry on another time slot, the calendar fires an `EntryDroppedEvent`:

```java
calendar.options().setEditable(true); // allows dragging and resizing entries

calendar.addEntryDroppedListener(event -> {
    event.applyChangesOnEntry();

    // ... save the entry in your backend
});
```

`getDelta()` returns how far the entry moved, as days, hours, minutes and seconds.

Resizing works the same way. A resize fires an `EntryResizedEvent`, and its listener is added with `addEntryResizedListener`.

### Applying changes and auto-revert

The browser shows a drop or resize right away. The entry on the server keeps its old values until a listener calls `applyChangesOnEntry()`, which writes the new times and the all-day flag into the entry.

When no listener applies the change, the add-on moves the entry in the browser back to its old place. This prevents the client and the server from getting out of sync.

If you change the entry after calling `applyChangesOnEntry()`, you need to inform the calendar about that additional change using `refreshItem(…)` of the entry provider.

To keep unapplied changes in the browser, turn the revert off with `calendar.setAutoRevertUnappliedEntryChanges(false)`. The browser can then show different times than the server. Please note that this should only be used in special cases where you want to have full control over the client-side and server-side state.

### Checking a change before applying it

Sometimes a listener applies a change only under specific conditions, to ensure entries stay in certain boundaries, like "not before today". `getChangesAsEntry()` returns a copy of the entry with the new times and the all-day flag. It lets you use the `Entry` API to check the change without parsing raw JSON:

```java
calendar.addEntryDroppedListener(event -> {
    Entry changed = event.getChangesAsEntry();
    Timezone timezone = calendar.options().getTimeZone();
    LocalDate today = LocalDate.now(timezone.getZoneId());

    if (!changed.getStartWithOffset(timezone).toLocalDate().isBefore(today)) {
        event.applyChangesOnEntry();
    }
});
```

A drop before today is not applied and jumps back.

### Drag and resize lifecycle

There are more lifecycle events that allow reacting to all aspects of dragging and resizing entries. A drag fires these events in this order:

1. `EntryDragStartEvent` when the user starts dragging the entry.
2. `EntryDragStopEvent` when the user releases it, whether it moved or not.
3. `EntryDroppedEvent`, only when the user drops the entry on another time slot.

A resize fires `EntryResizeStartEvent`, `EntryResizeStopEvent` and `EntryResizedEvent` in the same order.

The start and stop events let your server-side components react to the gesture. This example shows a hint while the user drags an entry:

```java
Span hint = new Span("Entries cannot be moved before today");
hint.setVisible(false);

calendar.addEntryDragStartListener(event -> hint.setVisible(true));
calendar.addEntryDragStopListener(event -> hint.setVisible(false));
```

The start and stop events report the entry at its old place and carry no change.

### More on drag and drop

[Drag and drop](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Drag-and-drop) explains how to drop Vaadin components onto the calendar, drag entries between calendars and limit where entries may be dropped. Entries of a remote entry source fire events of their own, which [Remote entry sources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Remote-entry-sources#dragging-and-resizing-entries-of-a-source) describes.

## Advanced entry events

Some applications also react to the mouse moving over an entry, or to browser events that have no Java event.

### Hovering an entry

When the mouse moves onto an entry and off it again, the calendar fires an `EntryMouseEnterEvent` and an `EntryMouseLeaveEvent`:

```java
Span details = new Span();

calendar.addEntryMouseEnterListener(event -> details.setText(event.getEntry().getTitle()));
calendar.addEntryMouseLeaveListener(event -> details.setText(""));
```

### Browser events without a Java event

Some browser events have no Java event, such as a right click. Some feedback has to appear without a round trip to the server, such as a style change while the mouse is over an entry. For both, attach a JavaScript listener to the entries, as [Native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events) describes.

## Rendering and navigation

The following events tell your code what the calendar shows, and let it react to clicks on links such as "+N more" and the day numbers.

### Switching views

When the calendar has rendered its first view, and after each view switch, it fires a `ViewSkeletonRenderedEvent`. Listen to it with `addViewChangedListener`, for example to disable the button of the shown view:

```java
calendar.addViewChangedListener(event -> event.getCalendarView()
        .ifPresent(view -> monthButton.setEnabled(view != CalendarViewImpl.DAY_GRID_MONTH)));
```

`addViewSkeletonRenderedListener` does the same and is named after the event. [Switching views](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#switching-views) shows a view switcher built on this listener.

### Showing new dates

When the calendar has rendered its first interval, and after each navigation and each view switch, it fires a `DatesRenderedEvent`. Use it, for example, to show the displayed month next to your navigation buttons:

```java
Span intervalLabel = new Span();

calendar.addDatesRenderedListener(event -> {
    LocalDate intervalStart = event.getIntervalStart();
    intervalLabel.setText(intervalStart.format(DateTimeFormatter.ofPattern("MMMM yyyy", Locale.ENGLISH)));
});
```

- `getIntervalStart()` and `getIntervalEnd()` return the interval of the view, for example the month in the month view. The end is exclusive.
- `getStart()` and `getEnd()` return the first visible day and the day after the last one. In the month view, these include the days of the neighbouring months that fill the first and last week.

An option change on a calendar that is already shown can move the shown dates, such as `options().setFirstDay(…)` in a week view. By default, such a change fires no `DatesRenderedEvent`. To fire it in this case too, call `calendar.allowDatesRenderEventOnOptionChange(true)`.

### Clicking the "+N more" link

When a day has more entries than fit, the calendar shows a "+N more" link. A click on it fires a `MoreLinkClickedEvent`:

```java
calendar.addMoreLinkClickedListener(event ->
        Notification.show(event.getEntries().size() + " entries on " + event.getClickedDate()));
```

`getClickedDate()` returns the day, and `getEntries()` the entries of that day.

[The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link) explains the link and how to replace the popover it opens with your own dialog.

### Clicking day and week numbers

The day numbers and week numbers can be links. A click on them fires a `DayNumberClickedEvent` or a `WeekNumberClickedEvent`. By default, the FullCalendar library moves to a day view or a week view when the user clicks such a link. The add-on fires these events instead, so your listener decides what happens, for example with `changeView` and `gotoDate`:

```java
calendar.options().setNavLinks(true);

calendar.addDayNumberClickedListener(event -> {
    calendar.changeView(CalendarViewImpl.TIME_GRID_DAY);
    calendar.gotoDate(event.getDate());
});
```

`getDate()` returns the clicked day. For a week number, it returns the first day of the week, so a week listener can go to `CalendarViewImpl.TIME_GRID_WEEK` the same way.

Screen readers read a label for these links. `options().setNavLinkHint(…)` changes it, where `$0` stands for the date, for example `"Go to $0"`.

## Browser time zone

Each time the calendar is attached, the browser reports its time zone to the server, and the calendar fires a `BrowserTimezoneObtainedEvent`. Use it, for example, to show the times of your own components in this zone:

```java
calendar.addBrowserTimezoneObtainedListener(event -> {
    ZoneId zone = event.getTimezone().getZoneId();
    lastLogin.setText(lastLoginInstant.atZone(zone).toLocalDateTime().toString());
});
```

During the first attach, for example in an attach listener or `onAttach`, no zone is known yet, and `calendar.getBrowserTimezone()` returns an empty `Optional`. Once the event has fired, it returns the reported zone.

[Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale#time-zone) explains how the calendar can show entries in this zone.
