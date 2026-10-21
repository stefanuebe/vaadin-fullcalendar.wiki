An entry is a single item on the calendar, such as a meeting or a holiday. The FullCalendar library calls it an "event". This page explains how to:

- create an entry and add it to the calendar
- update and remove entries
- set the properties of an entry
- choose how an entry is rendered, for example as a background entry
- store values of your own on an entry
- give an entry a URL and control its keyboard access
- apply the changes the user makes, and copy an entry

The calendar gets its entries from an entry provider. The examples on this page use the in-memory entry provider, which a new calendar has by default. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) describes it and the other kinds, for example one that loads the entries from a backend.

How to react when the user clicks, drags or resizes an entry is described on [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners).

## Creating an entry

Create an `Entry`, set its title and times, and add it to the entry provider of the calendar:

```java
FullCalendar calendar = new FullCalendar();

Entry entry = new Entry();
entry.setTitle("Team meeting");
entry.setStart(LocalDateTime.of(2025, 3, 3, 9, 0));
entry.setEnd(LocalDateTime.of(2025, 3, 3, 10, 0));

calendar.getEntryProvider().asInMemory().addEntry(entry);
```

An entry added while the calendar is already shown also needs `refreshAll()`, see [Updating and removing entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#updating-and-removing-entries).

- The start and end are UTC times. The calendar shows them in its time zone, see [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone).
- `setStart` and `setEnd` also take a `LocalDate` or an `Instant`. A `LocalDate` stands for the start of that day, 00:00 UTC.
- The end is exclusive. An entry from 9:00 to 10:00 does not include the 10:00 slot.
- Without an end, the library shows the entry with a default length. `options().setDefaultTimedEntryDuration(…)` and `options().setDefaultAllDayEntryDuration(…)` change it.
- `asInMemory()` throws a `ClassCastException` when the calendar has another kind of entry provider.

The other examples on this page reuse `calendar` and `entry`, and `holiday` from [All-day entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#all-day-entries).

### All-day entries

An entry is all-day only after `setAllDay(true)`. A `LocalDate` as start is not enough:

```java
Entry holiday = new Entry();
holiday.setTitle("Company holiday");
holiday.setAllDay(true);
holiday.setStart(LocalDate.of(2025, 3, 3));
holiday.setEnd(LocalDate.of(2025, 3, 5));
```

The end is exclusive here as well, so this entry covers 3 and 4 March.

### Entry ids

Each entry has an id. `new Entry()` generates one. `new Entry("booking-42")` takes yours, for example the id of a record in your backend. `equals` compares only the id, so the entry provider treats two entries with the same id as the same entry. Two entries that stand for different items must not share an id.

## Updating and removing entries

The in-memory entry provider has methods to add and remove entries.

To change an entry, you first need it. In a click listener, `event.getEntry()` returns the entry, see [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners). The in-memory entry provider also finds it by its id: `getEntryById(id)` returns an `Optional<Entry>`.

After a change, tell the calendar to show it:

```java
import org.vaadin.stefan.fullcalendar.dataprovider.InMemoryEntryProvider;

InMemoryEntryProvider<Entry> entryProvider = calendar.getEntryProvider().asInMemory();

// add
Entry workshop = new Entry();
workshop.setTitle("Workshop");
workshop.setStart(LocalDateTime.of(2025, 3, 4, 13, 0));
workshop.setEnd(LocalDateTime.of(2025, 3, 4, 15, 0));
entryProvider.addEntry(workshop);
entryProvider.refreshAll();

// change
entry.setTitle("Team meeting, room 2");
entryProvider.refreshItem(entry);

// remove
entryProvider.removeEntry(workshop);
entryProvider.refreshAll();
```

- `addEntry` and `removeEntry` change only the entry provider. `refreshAll()` makes the calendar load its entries again, so it shows the change. Before the calendar is shown for the first time, the call is not needed.
- After changing an entry that is already shown, such as its title or times, call `refreshItem(entry)`.
- `addEntries` and `removeEntries` do the same as `addEntry` and `removeEntry` for several entries, so they need `refreshAll()` as well.
- `updateEntries` calls `refreshItem` for each of the given entries. It skips entries the calendar has not received yet.
- `removeAllEntries()` removes all entries and needs `refreshAll()` as well.
- `addEntry` does nothing for an entry whose id is already in the entry provider. `removeEntry` does nothing for an unknown entry. Passing `null` throws a `NullPointerException`.

An entry provider that loads its entries from a backend has no add and remove methods. You change the data in the backend and then call `refreshAll()` or `refreshItem(entry)`. See [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers).

## Entry properties

An entry has these properties besides its title and times. Most of them override an option of the calendar for this entry:

| Property | Method | Description |
|---|---|---|
| Color | `setColor(String)` | Color of the entry, a CSS color such as `"#ff3333"` or `"red"`. Overrides `options().setEntryColor(…)` |
| Contrast color | `setContrastColor(String)` | Color of the text and other parts drawn on the entry color |
| Class names | `addClassNames(String...)`, `removeClassNames(String...)` | CSS class names added to the element of the entry |
| Display mode | `setDisplayMode(DisplayMode)` | How the entry is rendered, see [Display modes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#display-modes) |
| Editable | `setEditable(Boolean)` | Whether the user may drag and resize the entry. `null` takes the value of `options().setEditable(…)` |
| Start or duration editable | `setStartEditable(Boolean)`, `setDurationEditable(Boolean)` | Whether the user may drag the entry, or resize it. Overrides the editable property for that part |
| Group | `setGroupId(String)` | Entries with the same group id are dragged and resized together |
| Overlap | `setOverlap(Boolean)` | Whether other entries may be dragged or resized over this entry, and this entry over others. `null` takes the value of `options().setEntryOverlap(…)` |
| Constraint | `setConstraint(String)`, `setConstraint(BusinessHours)`, `setConstraintToBusinessHours()` | Where the user may drop or resize the entry: only within the time of the entries with the given group id, or within business hours |
| URL | `setUrl(String)` | The browser opens it when the user clicks the entry, see [Entry URLs](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#entry-urls) |
| Interactive | `setInteractive(Boolean)` | Whether the user can reach the entry with the keyboard, see [Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) |
| Extended props | `setExtendedProp(String, Object)` | Values of your own, see [Extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#extended-props) |

An entry can also repeat, for example every Monday, with the recurrence properties such as `setRecurringDaysOfWeek` or with an `RRule`. The Javadoc of `Entry` describes each property.

In 7.x, an entry has `setBackgroundColor`, `setBorderColor` and `setTextColor` instead of the contrast color. Since 8.0, `setTextColor` is a deprecated alias of `setContrastColor`.

### Colors and class names

The library sets the color and the contrast color on the element of the entry as the CSS variables `--fc-event-color` and `--fc-event-contrast-color`. Where the colors show depends on the [FullCalendar theme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes).

Your own CSS can read the variables too, for example for entries with a class name:

```java
entry.setColor("#d33");
entry.addClassNames("important");
```

```css
.fc-event.important {
    border-left: 4px solid var(--fc-event-color);
}
```

`fc-event` marks foreground entries and `fc-bg-event` background entries. [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names) lists the class names you can rely on.

### Allowing drag and resize

The user can drag and resize entries only when the calendar allows it. The library default is that entries are not editable:

```java
calendar.options().setEditable(true);

holiday.setEditable(false); // this entry stays where it is
```

The changes the user makes reach the server as an `EntryDroppedEvent` or an `EntryResizedEvent`, see [Changes made by the user](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changes-made-by-the-user).

### Extended props

Extended props are values of your own, stored on the entry under a key of your choice. The library does not use them itself, but your JavaScript callbacks can read them:

```java
import org.vaadin.stefan.fullcalendar.option.JsCallback;

entry.setExtendedProp("department", "Engineering");

String department = entry.getExtendedProp("department", "none");

calendar.options().setEntryDidMount(JsCallback.of(
        "info => info.el.title = info.event.extendedProps.department"));
```

- `getExtendedProp(key, defaultValue)` returns the default value when the key is not set. `getExtendedProp(key)` returns `null` then.
- `removeExtendedProp(key)` removes an extended prop. `setExtendedProps(Map)` replaces all of them.
- Strings, numbers, booleans, maps, collections and arrays are sent as the matching JSON values. Other objects are serialized with Jackson.

## Display modes

The display mode decides how the calendar renders an entry. Without one, the entry follows `options().setEntryDisplay(…)`, which is `DisplayMode.AUTO` by default:

| Mode | Rendering |
|---|---|
| `AUTO` | in the day grid, `BLOCK` for all-day and multi-day entries, otherwise `LIST_ITEM` |
| `BLOCK` | a solid rectangle in the day grid |
| `LIST_ITEM` | a dot in front of the text in the day grid |
| `BACKGROUND` | a background entry, see below |
| `INVERSE_BACKGROUND` | a background entry that fills everything except the entry's time span |
| `NONE` | not rendered |

`NONE` only hides the entry in the browser. The entry is still sent to the browser with all its data, so `NONE` does not hide the entry's data from a user who must not see it. Leave such an entry out on the server instead, for example in the entry provider.

In 7.x, `NONE` does not hide the entry. The browser gets no display mode for it and renders it with the calendar's entry display.

### Background entries

A background entry is drawn behind the other entries and fills its time span, for example to mark a vacation:

```java
import org.vaadin.stefan.fullcalendar.option.DisplayMode;

Entry vacation = new Entry();
vacation.setAllDay(true);
vacation.setStart(LocalDate.of(2025, 3, 10));
vacation.setEnd(LocalDate.of(2025, 3, 15));
vacation.setDisplayMode(DisplayMode.BACKGROUND);

calendar.getEntryProvider().asInMemory().addEntry(vacation);
```

- The user cannot drag or resize a background entry.
- A background entry that is not all-day is shown only in views with time slots.
- `options().setBackgroundEntryColor(…)` sets the color of all background entries. The color of an entry overrides it.
- The render hooks of entries, such as `options().setEntryClass(…)`, do not apply to background entries. They have their own hooks, such as `options().setBackgroundEntryClass(…)`.

With `INVERSE_BACKGROUND`, the calendar fills the time outside the entry. Inverse background entries with the same group id are filled as one, so the time outside all of them is marked.

## Entry URLs

An entry with a URL is rendered as a link. When the user clicks it, the browser opens the URL in the same tab:

```java
Entry link = new Entry();
link.setTitle("Release notes");
link.setAllDay(true);
link.setStart(LocalDate.of(2025, 3, 3));
link.setUrl("https://vaadin.com/docs");
```

The calendar still fires the `EntryClickedEvent` for such an entry, but the browser may already be leaving the page. Use either a URL or a click listener for an entry, not both.

## Keyboard access

An entry the user can reach with the Tab key is called interactive. The user then activates it with Enter or Space, which fires the `EntryClickedEvent` like a mouse click. Entries with a URL are always interactive.

By default, every entry is interactive, because the add-on listens to entry clicks. To take a single entry out of the Tab order, set its interactive property to `false`. This works as long as `options().setEntryInteractive(…)` is not set:

```java
holiday.setInteractive(false);
```

`options().setEntryInteractive(…)` sets it for all entries. A value set there applies to every entry without a URL, and the interactive property of the entries is then ignored:

```java
calendar.options().setEntryInteractive(false); // only entries with a URL stay interactive
```

Keep the entries interactive where keyboard users have to open them. WCAG 2.1, success criterion 2.1.1, asks for everything to be usable with the keyboard.

## Changes made by the user

When the user drags or resizes an entry, the calendar fires an `EntryDroppedEvent` or an `EntryResizedEvent`. The event holds the changed times, but the entry itself is not changed yet. [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes these events.

`applyChangesOnEntry()` writes the changes into the entry:

```java
calendar.addEntryDroppedListener(event -> {
    Entry dropped = event.applyChangesOnEntry();
    calendar.getEntryProvider().refreshItem(dropped);

    // ... save the entry in your backend
});
```

To check the changes first, `getChangesAsEntry()` returns a copy of the entry with the changes applied. The entry itself stays as it is:

```java
calendar.addEntryDroppedListener(event -> {
    Entry changed = event.getChangesAsEntry();

    if (!changed.getStartAsLocalDate().isBefore(LocalDate.now(ZoneOffset.UTC))) {
        event.applyChangesOnEntry();
        calendar.getEntryProvider().refreshItem(event.getEntry());
    }
});
```

- `applyChangesOnEntry()` writes the changes into the entry on the server but does not update the browser. `refreshItem(…)` does.
- When no listener of these events calls `applyChangesOnEntry()`, the calendar moves the entry in the browser back to where it was, so it matches the server. `calendar.setAutoRevertUnappliedEntryChanges(false)` turns this off.
- `applyChangesOnEntry()` changes the start, the end and the all-day flag of the entry. For a `ResourceEntry` of the scheduler, it also changes the resources.
- Use both methods on `EntryDroppedEvent` and `EntryResizedEvent`.

## Copying an entry

`copy()` creates a copy of an entry with the same id. `copyFrom(other)` writes the values of another entry into this one. Together they let a form edit a copy, so the shown entry changes only when the user saves:

```java
Entry draft = entry.copy();

Binder<Entry> binder = new Binder<>();
// ... bind the fields
binder.setBean(draft);

Button save = new Button("Save", e -> {
    if (binder.validate().isOk()) {
        entry.copyFrom(draft);
        calendar.getEntryProvider().refreshItem(entry);
    }
});
```

- Collections and maps, such as the class names and the extended props, get new collections in the copy, but the values in them are the same instances. The `RRule` of a recurring entry is the same instance in both entries.
- `copyFrom` throws an `IllegalArgumentException` when the ids of the entries differ. `copyFrom(other, true)` skips this check. The entry keeps its own id.
- `copy()` creates an entry of the same class. `copyFrom` needs an entry of the same class too and throws an `IllegalArgumentException` for another subclass of `Entry`.
- `copyAsType(Class)` creates the copy as another subclass of `Entry`. Copying to a type that lacks a property of the source can throw, see the Javadoc of `copyAsType`.
- A subclass of `Entry` needs a public constructor that takes the id. Otherwise `copy()` and `copyAsType` throw a `RuntimeException`.
