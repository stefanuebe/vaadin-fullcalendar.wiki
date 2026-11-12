The calendar fires Java events on the server when the user works with it in the browser, when it renders, and when the browser reports something back, such as its time zone. This page explains how to react to:

- clicks and selections on time slots
- clicks on entries and the mouse moving over them
- entries the user drags or resizes, and the steps of each gesture
- rendering and navigation
- the browser's time zone
- the resource of an entry or time slot in the scheduler

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) explains how to add and change entries and their properties.

> **Note:** On this page, an event is a Java event of a Vaadin component. The FullCalendar library itself calls calendar entries "events", and the add-on calls them entries.

## Adding a listener

Each event is a Vaadin `ComponentEvent` of the calendar. The calendar has a listener method for each, named `add…Listener`. The following listener reacts when the user clicks an entry, which fires an `EntryClickedEvent`:

```java
calendar.addEntryClickedListener(event -> {
    Entry entry = event.getEntry();
    Notification.show("Clicked: " + entry.getTitle());
});
```

Every `add…Listener` method returns a `Registration`. Call `remove()` on it to remove the listener again.

## Clicking and selecting time slots

A click on an empty time slot or day slot fires a `TimeslotClickedEvent`. A time slot is a span of time in a view such as the week view. A day slot is a day in the month view or in the all-day row of a week view. Use the event, for example, to create an entry at the clicked time:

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
- `isAllDay()` is `true` when the user clicked a day slot. Both getters then return the start of the clicked day.

To let the user select a range of slots by clicking and dragging, set `options().setSelectable(true)`. Each selection fires a `TimeslotsSelectedEvent`:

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

The selection stays highlighted until the user clicks elsewhere, makes a new selection, or navigates or switches the view. To remove it from the server, for example after your editor has closed, call `calendar.clearSelection()`.

Whenever the selection is cleared, the calendar fires a `TimeslotsUnselectEvent`. This also happens when a new selection replaces the old one, and after `clearSelection()`. Its listener is added with `addTimeslotsUnselectListener`.

## Clicking and hovering entries

Each of these events reports the entry the user clicked or moved the mouse over. `getEntry()` returns it as the server-side `Entry`.

A click on an entry fires an `EntryClickedEvent`, as shown in [Adding a listener](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#adding-a-listener). So does Enter or Space on a focused entry. [Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) explains which entries the user can reach with the Tab key.

When the mouse moves onto an entry and off it again, the calendar fires an `EntryMouseEnterEvent` and an `EntryMouseLeaveEvent`:

```java
calendar.addEntryMouseEnterListener(event -> details.setText(event.getEntry().getTitle()));
calendar.addEntryMouseLeaveListener(event -> details.setText(""));
```

Some browser events have no Java event, such as a right click. Some feedback should not wait for the server, such as a hover effect. For both, attach a JavaScript listener to the entries, as [Native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events) describes.

## Dragging and resizing entries

Entries can be dragged and resized once `options().setEditable(true)` is set. A single entry can override this with `entry.setEditable(…)`.

When the user drops an entry at another time, the calendar fires an `EntryDroppedEvent`. It carries the new times and the all-day flag, but the server-side entry still has the old values. A listener applies them with `applyChangesOnEntry()`. By default, the browser moves an entry back to its old place when no listener applies the change:

```java
calendar.options().setEditable(true);

calendar.addEntryDroppedListener(event -> {
    event.applyChangesOnEntry();

    // ... save the entry in your backend
});
```

- `applyChangesOnEntry()` writes the new times and the all-day flag into the entry and returns it. It does not save anything in your backend.
- The browser already shows the change, so no refresh is needed. If your listener changes the entry further, for example to normalize its times, call `refreshItem(…)` of the entry provider afterwards. See [In an event listener](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#in-an-event-listener).
- `getDelta()` returns how far the entry moved, or by how much its end changed, as days, hours, minutes and seconds.

Resizing works the same way. A resize fires an `EntryResizedEvent`. Its listener is added with `addEntryResizedListener`, and the methods above work on it too.

[Drag and drop](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Drag-and-drop) explains how to drop Vaadin components onto the calendar, drag entries between calendars and limit where entries may be dropped. Entries of a remote entry source fire events of their own, which [Remote entry sources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Remote-entry-sources#dragging-and-resizing-entries-of-a-source) describes.

### Checking a change before applying it

`getChangesAsEntry()` returns a copy of the entry with the new times. The entry itself stays unchanged. Use the copy to check the change before you apply it:

```java
calendar.addEntryDroppedListener(event -> {
    Entry changed = event.getChangesAsEntry();

    if (changed.getStart().getDayOfWeek() != DayOfWeek.SUNDAY) {
        event.applyChangesOnEntry();
    }
});
```

### Reverting an unapplied change

In the Sunday example above, a drop on a Sunday is not applied and jumps back. This way, the browser and the server keep the same times.

- The add-on decides once per drop or resize, after all listeners have run, whether to revert. It is enough when one of them applies the change.
- Drops and resizes are handled separately. Without a drop listener, the browser reverts every drop right away, and the server does not learn of it. The same applies to resizes without a resize listener.
- `calendar.setAutoRevertUnappliedEntryChanges(false)` turns the revert off. The browser then keeps every change, applied or not, and can show other times than the server.

### Drag and resize lifecycle

A drag fires these events in this order:

1. `EntryDragStartEvent` when the user starts dragging the entry.
2. `EntryDragStopEvent` when the user releases it, whether it moved or not.
3. `EntryDroppedEvent`, only when the entry moved to another time or, in the scheduler, to another resource.

Resizing works the same way with `EntryResizeStartEvent`, `EntryResizeStopEvent` and `EntryResizedEvent`.

The start and stop events are meant for feedback during the gesture. This example disables a delete button while an entry is dragged or resized:

```java
Button delete = new Button("Delete");

calendar.addEntryDragStartListener(event -> delete.setEnabled(false));
calendar.addEntryDragStopListener(event -> delete.setEnabled(true));

calendar.addEntryResizeStartListener(event -> delete.setEnabled(false));
calendar.addEntryResizeStopListener(event -> delete.setEnabled(true));
```

The start and stop events report the entry at its old place and carry no change.

## Rendering and navigation

These events report what the calendar shows:

- A `ViewSkeletonRenderedEvent` fires when the calendar has rendered its first view and after each view switch. Listen with `addViewChangedListener`. `addViewSkeletonRenderedListener` is the same method under the name of the event. [Switching views](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#switching-views) shows an example.
- A `DatesRenderedEvent` fires when the calendar has rendered its first interval and after each navigation and each view switch. Listen with `addDatesRenderedListener`. [Showing the current interval](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#showing-the-current-interval) shows an example.

  An option change that moves the shown dates, such as `options().setFirstDay(…)` in a week view, fires no `DatesRenderedEvent` by default. `calendar.allowDatesRenderEventOnOptionChange(true)` turns it on.
- A `MoreLinkClickedEvent` fires when the user clicks the "+N more" link of a day. Listen with `addMoreLinkClickedListener`. `getClickedDate()` returns the day, and `getEntries()` the entries of that day. [The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link) explains the link and its actions.

With `options().setNavLinks(true)`, the day numbers and week numbers become links. A click on them fires a `DayNumberClickedEvent` or a `WeekNumberClickedEvent`. `getDate()` returns the clicked day, or the first day of the clicked week.

The calendar does not move to the clicked day or week on its own. Your listener decides what happens, for example with `changeView` and `gotoDate`:

```java
calendar.options().setNavLinks(true);

calendar.addDayNumberClickedListener(event -> {
    calendar.changeView(CalendarViewImpl.TIME_GRID_DAY);
    calendar.gotoDate(event.getDate());
});
```

Screen readers read a label for these links. `options().setNavLinkHint(…)` changes it, where `$0` stands for the date, for example `"Go to $0"`.

## Browser time zone

Each time the calendar is attached, the browser reports its time zone to the server. The calendar then fires a `BrowserTimezoneObtainedEvent`.

Its listener is added with `addBrowserTimezoneObtainedListener`, and `event.getTimezone()` returns the zone as a `Timezone`. Use it, for example, to show the times of your own components in this zone.

The event arrives after the calendar is attached. In an attach listener or `onAttach` of the first attach, no zone is known yet, and `calendar.getBrowserTimezone()` returns an empty `Optional`. Once the event has fired, it returns the reported zone. [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale#time-zone) explains how the calendar can show entries in this zone.

## Scheduler events

`FullCalendarScheduler` fires subclasses of some events, which also carry the resource. The plain `add…Listener` methods, such as `addTimeslotClickedListener`, also work on the scheduler, but their listeners are typed with the plain event class, which has no resource getter. To read the resource, use the scheduler listeners:

| Listener | Event | Additional information |
|---|---|---|
| `addTimeslotClickedSchedulerListener` | `TimeslotClickedSchedulerEvent` | `getResource()`, the resource of the clicked slot |
| `addTimeslotsSelectedSchedulerListener` | `TimeslotsSelectedSchedulerEvent` | `getResource()`, the resource of the selection |
| `addEntryDroppedSchedulerListener` | `EntryDroppedSchedulerEvent` | `getOldResource()` and `getNewResource()` |

Each of these getters returns an `Optional`. It is empty in a view without resources. `getOldResource()` and `getNewResource()` are also empty when the entry stayed on its resource.

```java
scheduler.addTimeslotClickedSchedulerListener(event -> {
    ResourceEntry entry = new ResourceEntry();
    entry.setStart(event.getDateTime());
    entry.setEnd(event.getDateTime().plusHours(1));
    event.getResource().ifPresent(resource -> entry.addResources(resource));

    // ... show an editor for the new entry
});
```

When the user drops an entry onto another resource, `applyChangesOnEntry()` of the `EntryDroppedSchedulerEvent` also moves the entry to that resource. An entry whose resource the user must not change (`ResourceEntry.setResourceEditable(false)`) stays on its resource:

```java
scheduler.addEntryDroppedSchedulerListener(event -> {
    event.applyChangesOnEntry();

    // ... save the entry in your backend
});
```
