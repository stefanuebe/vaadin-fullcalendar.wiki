The calendar fires Java events on the server when the user works with it in the browser, when it renders, and when the browser reports something back, such as its time zone or a remote entry source that failed to load. This page explains how to react to:

- clicks and selections on time slots
- clicks on entries and the mouse moving over them
- entries the user drags or resizes, and the steps of each gesture
- components dropped from outside the calendar, and entries dragged to another calendar
- rendering and navigation
- the browser's time zone
- remote entry sources
- the resource of an entry or time slot in the scheduler
- native browser events on entries

Each listener is added with an `add…Listener` method of the calendar. [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) explains how to add and change entries and their properties.

## Adding a listener

This listener reacts when the user clicks an entry, which fires an `EntryClickedEvent`:

```java
calendar.addEntryClickedListener(event -> {
    Entry entry = event.getEntry();
    Notification.show("Clicked: " + entry.getTitle());
});
```

- `event.getEntry()` returns the server-side `Entry` the user clicked.
- `event.getSource()` returns the calendar, like for any Vaadin component event.

Every `add…Listener` method returns a `Registration`. Call `remove()` on it to remove the listener again.

Passing `null` as the listener throws a `NullPointerException`.

## Clicking and selecting time slots

A click on the empty space of a day or a time slot fires a `TimeslotClickedEvent`. Use it, for example, to create an entry at the clicked time:

```java
calendar.addTimeslotClickedListener(event -> {
    Entry entry = new Entry();
    entry.setStart(event.getDateTime());
    entry.setEnd(event.getDateTime().plusHours(1));
    entry.setAllDay(event.isAllDay());

    // ... show an editor for the new entry
});
```

- `getDateTime()` returns the clicked time in UTC, the same way entries store their times. For a day slot, it is the start of the day.
- `getDateTimeWithOffset()` returns the clicked time in the time zone of the calendar.
- `isAllDay()` is `true` when the user clicked a day slot, for example in the month view or in the all-day row of a week view.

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
- While the calendar is selectable, a click on a single slot is a selection too. With both listeners added, such a click fires both a `TimeslotClickedEvent` and a `TimeslotsSelectedEvent`. Add only one of them, or set `options().setSelectMinDistance(…)` so that a plain click no longer counts as a selection.

The selection stays highlighted until the user clicks elsewhere, makes a new selection, or navigates or switches the view. To remove it from the server, for example after your editor has closed, call `calendar.clearSelection()`.

Whenever the selection is cleared, the calendar fires a `TimeslotsUnselectEvent`. This also happens when a new selection replaces the old one, and after `clearSelection()`. Its listener is added with `addTimeslotsUnselectListener`.

## Clicking and hovering entries

The events of this section report the entry the user clicked or moved the mouse over. `getEntry()` returns it as the server-side `Entry`.

A click on an entry fires an `EntryClickedEvent`, as shown in [Adding a listener](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#adding-a-listener). So does Enter or Space on a focused entry. [Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) explains which entries can be focused.

When the mouse moves onto an entry and off it again, the calendar fires an `EntryMouseEnterEvent` and an `EntryMouseLeaveEvent`:

```java
calendar.addEntryMouseEnterListener(event -> details.setText(event.getEntry().getTitle()));
calendar.addEntryMouseLeaveListener(event -> details.setText(""));
```

Each of these events is a round trip to the server. For pure visual feedback, such as a tooltip, a listener for a [native browser event](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#native-browser-events-on-entries) reacts faster, because it runs in the browser.

## Dragging and resizing entries

Entries can be dragged and resized once `options().setEditable(true)` is set. A single entry can override this with `entry.setEditable(…)`.

When the user drops an entry at another time, the calendar fires an `EntryDroppedEvent`. When the user resizes an entry, it fires an `EntryResizedEvent`. Both carry the new times and the all-day flag, but the server-side entry still has the old values:

```java
calendar.options().setEditable(true);

calendar.addEntryDroppedListener(event -> {
    event.applyChangesOnEntry();
    calendar.getEntryProvider().refreshItem(event.getEntry());

    // ... save the entry in your backend
});

calendar.addEntryResizedListener(event -> {
    event.applyChangesOnEntry();
    calendar.getEntryProvider().refreshItem(event.getEntry());

    // ... save the entry in your backend
});
```

- `applyChangesOnEntry()` writes the new times and the all-day flag into the entry and returns it. It does not save anything in your backend.
- `applyChangesOnEntry()` does not update the browser. `refreshItem(…)` does, by making the browser fetch the shown period again. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) explains refreshing.
- `getDelta()` returns how far the entry moved, or by how much its end changed, as days, hours, minutes and seconds.

### Checking a change before applying it

`getChangesAsEntry()` returns a copy of the entry with the new times. The entry itself stays unchanged. Use the copy to check the change before you apply it:

```java
calendar.addEntryDroppedListener(event -> {
    Entry changed = event.getChangesAsEntry();

    if (changed.getStart().getDayOfWeek() != DayOfWeek.SUNDAY) {
        event.applyChangesOnEntry();
        calendar.getEntryProvider().refreshItem(event.getEntry());
    }
});
```

### Reverting an unapplied change

When no listener calls `applyChangesOnEntry()`, the calendar moves the entry in the browser back to its old place. In the example above, an entry dropped on a Sunday jumps back. This way, the browser and the server keep the same times.

- The add-on decides once per drop or resize, after all listeners have run, whether to revert. It is enough when one of them applies the change.
- The check runs per gesture. Drops are checked only when a drop listener is added, resizes only when a resize listener is added. Without the matching listener, the server does not learn of the change, and the browser keeps the entry as the user left it.
- `calendar.setAutoRevertUnappliedEntryChanges(false)` turns the revert off. The browser then keeps every change, applied or not.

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

Do not call `applyChangesOnEntry()` in these listeners. They report the entry at its old place, so there is no change to apply. Apply the change in the dropped and resized listeners.

## Dropping components from outside

The user can drag a Vaadin component from outside onto the calendar. The calendar must allow this with `options().setDroppable(true)`. The component is registered with `addDraggable`, optionally with an `Entry` that holds the data of the entry the drop creates:

```java
calendar.options().setDroppable(true);

Div meeting = new Div("New meeting");
Entry meetingData = new Entry();
meetingData.setTitle("New meeting");

calendar.addDraggable(new Draggable(meeting, meetingData));

calendar.addEntryReceiveListener(event -> {
    Entry created = event.getEntry();
    calendar.getEntryProvider().asInMemory().addEntry(created);
    calendar.getEntryProvider().refreshAll();
});
```

- `EntryReceiveEvent` fires when the drop has created an entry. The calendar does not keep it. To show it, add it to your entry provider and refresh.
- `event.getDraggable()` returns the registered `Draggable` as an `Optional`. It is empty when the dropped component was not registered on this calendar.
- The created entry has no `RRule`, even when the entry data of the `Draggable` has one. Read it from `getDraggable()` and `Draggable.getEntryData()` if you need it.

A `DropEvent` fires for every drop from outside the calendar, including components without entry data. Its listener is added with `addDropListener`:

- `getDate()` and `isAllDay()` return where the component was dropped.
- `getCreatedEntry()` returns an entry built from the drop. It is not added to your entry provider.
- `getDraggable()` returns the registered `Draggable` as an `Optional`, like above.

When a drop creates an entry, both events fire. Prefer `addEntryReceiveListener` for components with entry data.

### Dragging entries between calendars

An entry can be dragged from one calendar to another. The source calendar needs `options().setEditable(true)`, the target calendar `options().setDroppable(true)`.

- The source calendar fires an `EntryLeaveEvent`. Its listener is added with `addEntryLeaveListener`.
- The target calendar fires an `EntryReceiveEvent`, as for a component dropped from outside.

```java
source.addEntryLeaveListener(event -> {
    source.getEntryProvider().asInMemory().removeEntry(event.getEntry());
    source.getEntryProvider().refreshAll();
});
```

## Rendering and navigation

These events report what the calendar shows:

- A `ViewSkeletonRenderedEvent` fires when the calendar has rendered its first view and after each view switch. Listen with `addViewChangedListener`. `addViewSkeletonRenderedListener` is the same listener under its original name. [Switching views](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#switching-views) shows an example.
- A `DatesRenderedEvent` fires when the calendar has rendered its first interval and after each navigation and each view switch. Listen with `addDatesRenderedListener`. [Showing the current interval](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#showing-the-current-interval) shows an example.
- A `MoreLinkClickedEvent` fires when the user clicks the "+N more" link of a day. Listen with `addMoreLinkClickedListener`. `getClickedDate()` returns the day, and `getEntries()` the entries of that day. [The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link) explains the link and its actions.

With `options().setNavLinks(true)`, the day numbers and week numbers become links. A click on them fires a `DayNumberClickedEvent` or a `WeekNumberClickedEvent`. `getDate()` returns the clicked day, or the first day of the clicked week:

```java
calendar.options().setNavLinks(true);

calendar.addDayNumberClickedListener(event -> {
    calendar.changeView(CalendarViewImpl.TIME_GRID_DAY);
    calendar.gotoDate(event.getDate());
});
```

The calendar does not move to the clicked day or week on its own. Your listener decides what happens, as the example above does with `changeView` and `gotoDate`.

## Browser time zone

Each time the calendar is added to the page in the browser, the browser reports its time zone to the server in a request of its own. The calendar then fires a `BrowserTimezoneObtainedEvent`. The event therefore arrives after the attach, never during it.

```java
import org.vaadin.stefan.fullcalendar.option.Timezone;

calendar.addBrowserTimezoneObtainedListener(event -> {
    Timezone browserZone = event.getTimezone();
    // ... for example, show the times of your own components in this zone
});
```

`calendar.getBrowserTimezone()` returns the same zone afterwards, as an `Optional`. [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone) explains how the calendar can show entries in this zone.

## Remote entry sources

A remote entry source, such as a JSON feed or an iCalendar URL, is loaded by the browser on its own. Its entries are not in the entry provider, so the calendar fires separate events for them:

- A `RemoteEntrySourceFailureEvent` fires when a source fails to load. Its listener is added with `addRemoteEntrySourceFailureListener`. `getSourceId()` returns the id of the source, `getMessage()` the error message.
- A `RemoteEntryDroppedEvent` or `RemoteEntryResizedEvent` fires instead of an `EntryDroppedEvent` or `EntryResizedEvent` when the user drags or resizes an entry of a remote source. Their listeners are added with `addRemoteEntryDroppedListener` and `addRemoteEntryResizedListener`. The source must allow this with `withEditable(true)`.

```java
calendar.addRemoteEntrySourceFailureListener(event ->
        Notification.show("Could not load " + event.getSourceId() + ": " + event.getMessage()));

calendar.addRemoteEntryDroppedListener(event -> {
    Entry moved = event.getEntry(); // holds the id and the new times
    // ... save the change in the system the source comes from
});
```

- `getEntry()` returns a temporary entry with the id from the source and the new times. Do not add it to your entry provider.
- `getSourceId()` returns the id of the source, and `getDelta()` how far the entry moved.
- `RemoteEntryDroppedEvent.getOldStart()` and `getOldEnd()` return the times before the drag. `RemoteEntryResizedEvent.getOldEnd()` returns the end before the resize.
- These events have no `applyChangesOnEntry()`, and nothing is reverted. The browser keeps the change.

Up to 7.2, these listeners were named `addEventSourceFailureListener`, `addExternalEntryDroppedListener` and `addExternalEntryResizedListener`. 7.3 added the new names and deprecated the old ones, and 8.0 removed the old names. [Removed client-side event sources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#removed-client-side-event-sources) explains the change.

## Scheduler events

`FullCalendarScheduler` fires subclasses of some events, which also carry the resource:

| Listener | Event | Additional information |
|---|---|---|
| `addTimeslotClickedSchedulerListener` | `TimeslotClickedSchedulerEvent` | `getResource()`, the resource of the clicked slot |
| `addTimeslotsSelectedSchedulerListener` | `TimeslotsSelectedSchedulerEvent` | `getResource()`, the resource of the selection |
| `addEntryDroppedSchedulerListener` | `EntryDroppedSchedulerEvent` | `getOldResource()` and `getNewResource()`, when the entry moved to another resource |

Each of these getters returns an `Optional`. It is empty in a view without resources. `getOldResource()` and `getNewResource()` are also empty when the entry stayed on its resource.

```java
scheduler.addTimeslotClickedSchedulerListener(event -> {
    ResourceEntry entry = new ResourceEntry();
    entry.setStart(event.getDateTime());
    entry.setEnd(event.getDateTime().plusHours(1));
    event.getResource().ifPresent(resource -> entry.addResources(resource));

    // ... show an editor for the new entry
});

scheduler.addEntryDroppedSchedulerListener(event -> {
    event.applyChangesOnEntry(); // also moves the entry to the new resource
    scheduler.getEntryProvider().refreshItem(event.getEntry());
});
```

The plain `add…Listener` methods, such as `addTimeslotClickedListener`, also work on the scheduler. Their listeners are typed with the plain event class, which has no resource getter. Use the scheduler listeners to read the resource.

In 7.x, `addTimeslotClickedListener` and `addTimeslotsSelectedListener` also accepted a listener typed for the scheduler event. [Scheduler listener types](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#scheduler-listener-types) explains the change.

## Native browser events on entries

For a browser event the calendar has no listener for, such as a right click, `addEntryNativeEventListener` attaches a JavaScript function to the element of each entry:

```java
calendar.addEntryNativeEventListener("mouseover", "e => info.el.style.opacity = '0.5'");
calendar.addEntryNativeEventListener("mouseout", "e => info.el.style.opacity = ''");
```

- The first parameter is the name of the browser event, the second the function that handles it.
- The calendar keeps one function per event name. A second call with the same name replaces the first function.
- The function runs in the browser. `e` is the browser event, and `info` holds the entry (`info.event`) and its element (`info.el`), as described in the library's [entry render hooks](https://fullcalendar.io/docs/event-render-hooks).
- The add-on does not check or sanitize the JavaScript. Never build it from user input.
- Events such as `mousemove` fire very often and can slow the page down.

The listener is attached through the library's `eventDidMount` callback. It also works when you set your own callback with `options().setEntryDidMount(…)`.
