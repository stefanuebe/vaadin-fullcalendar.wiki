An entry is a single item on the calendar, such as a meeting or a holiday. This page explains how to:

- create an entry and add it to the calendar
- update and remove entries
- apply the changes the user makes
- set the properties of an entry
- choose how an entry is rendered, for example as a background entry
- control the keyboard access to entries
- copy an entry

The calendar gets its entries from an entry provider. The examples on this page use the in-memory entry provider, which a new calendar has by default. There are also other kinds of entry providers, for example one that loads the entries from a backend. See [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) for details on how to use them.

[Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes how to react when the user clicks, drags or resizes an entry.

> **Note:** The FullCalendar library itself calls calendar entries "events". To prevent confusion with Java event objects, the add-on calls them entries.

## Creating an entry

An entry is a Java object of the class `Entry`. It holds everything the calendar needs to show the entry, such as its title, its start and its end. The calendar shows an entry once it is added to the calendar's entry provider:

```java
FullCalendar calendar = new FullCalendar();

Entry entry = new Entry();
entry.setTitle("Team meeting");
entry.setStart(LocalDateTime.of(2025, 3, 3, 9, 0));
entry.setEnd(LocalDateTime.of(2025, 3, 3, 10, 0));

calendar.getEntryProvider().asInMemory().addEntry(entry);
```

The end is exclusive. An entry from 9:00 to 10:00 does not include the 10:00 slot. [Dates and times](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#dates-and-times) describes the times of an entry in more detail.

### All-day entries

An all-day entry covers whole days and is shown without times. Setting a `LocalDate` as start alone does not make an entry all-day. To create an all-day entry, call `setAllDay(true)`:

```java
Entry holiday = new Entry();
holiday.setTitle("Company holiday");
holiday.setAllDay(true);
holiday.setStart(LocalDate.of(2025, 3, 3));
holiday.setEnd(LocalDate.of(2025, 3, 5));
```

The end is exclusive here as well, so this entry covers 3 and 4 March.

## Updating and removing entries

Entries often change after they are shown, for example when the user edits a booking in a form. The calendar then needs to know about the change.

To update or remove an entry, you need the entry object. In a click listener, `event.getEntry()` returns it, see [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners). The in-memory entry provider also finds an entry by its id (`getEntryById(id)`, which returns an `Optional<Entry>`).

Adding, changing or removing an entry changes the data only on the server. The calendar in the browser learns about it when you call one of the refresh methods of the entry provider. Only then does it load its entries again and show that changed info:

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

- `refreshItem(entry)` tells the calendar that this one entry has changed. Use it after changing an entry that is already shown, such as its title or times.
- `refreshAll()` tells the calendar that its entries have changed as a whole. Use it after adding or removing entries, or after changing many entries at once.
- Both make the calendar load the entries of the shown period again. As long as the entry provider delivers the entries quickly, this costs no noticeable time.
- Before the calendar is shown for the first time, neither call is needed.

With an entry provider that loads its entries from a backend, you change the data in the backend and then call the same refresh methods, see [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#refreshing-the-calendar).

## Changes made by the user

When the user drags or resizes an entry, the calendar fires an `EntryDroppedEvent` or an `EntryResizedEvent`. The event holds the changed times, but the entry itself is not changed yet. [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes these events.

To take over the user's changes, apply them to the entry (`applyChangesOnEntry()`):

```java
calendar.addEntryDroppedListener(event -> {
    Entry dropped = event.applyChangesOnEntry();
    calendar.getEntryProvider().refreshItem(dropped);

    // ... save the entry in your backend
});
```

To check the changes before applying them, for example to refuse a drop into the past, get a copy of the entry with the changes applied (`getChangesAsEntry()`). The entry itself stays as it is:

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
- `EntryDroppedEvent` and `EntryResizedEvent` both offer these methods.

## Entry properties

An entry has these properties besides its title and times. Most of them override an option of the calendar for this entry:

| Property | Method | Description |
|---|---|---|
| Id | `new Entry(String)` | Identifies the entry, see [Entry ids](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#entry-ids) |
| Color | `setColor(String)` | Color of the entry, a CSS color such as `"#ff3333"` or `"red"`. Overrides the calendar's entry color (`options().setEntryColor(…)`) |
| Contrast color | `setContrastColor(String)` | Color of the text and other parts drawn on the entry color |
| Class names | `addClassNames(String...)`, `removeClassNames(String...)` | CSS class names added to the element of the entry |
| Display mode | `setDisplayMode(DisplayMode)` | How the entry is rendered, see [Display modes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#display-modes) |
| Editable | `setEditable(Boolean)` | Whether the user may drag and resize the entry. `null` takes the calendar's setting (`options().setEditable(…)`) |
| Start or duration editable | `setStartEditable(Boolean)`, `setDurationEditable(Boolean)` | Whether the user may drag the entry, or resize it. Overrides the editable property for that part |
| Group | `setGroupId(String)` | Entries with the same group id are dragged and resized together |
| Overlap | `setOverlap(Boolean)` | Whether other entries may be dragged or resized over this entry, and this entry over others. `null` takes the calendar's setting (`options().setEntryOverlap(…)`) |
| Constraint | `setConstraint(String)`, `setConstraint(BusinessHours)`, `setConstraintToBusinessHours()` | Limits where the user may drop or resize the entry, for example to the business hours or to the time of the entries with a given group id |
| Interactive | `setInteractive(Boolean)` | Whether the user can reach the entry with the keyboard, see [Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) |
| Extended props | `setExtendedProp(String, Object)` | Custom properties for your own JavaScript callbacks and render hooks, which can read them in the browser. The Javadoc of `setExtendedProp` describes how the values are sent |

An entry can also repeat, for example every Monday, see [Recurring entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#rrule--rich-recurrence-patterns). The Javadoc of `Entry` describes all further properties.

### Entry ids

Each entry has an id. `new Entry()` generates one. To use your own, for example the id of a record in your backend, pass it to the constructor (`new Entry("booking-42")`).

`equals` compares only the id, so the entry provider treats two entries with the same id as the same entry. Two entries that stand for different items must not share an id.

### Dates and times

The start and the end decide where the calendar places an entry. Keep these points in mind when you set them:

- The start and end are UTC times. The calendar shows them in its time zone, see [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone).
- `setStart` and `setEnd` also take a `LocalDate` or an `Instant`. A `LocalDate` stands for the start of that day, 00:00 UTC.
- The end is exclusive. An entry from 9:00 to 10:00 does not include the 10:00 slot.
- Without an end, the library shows the entry with a default length. `options().setDefaultTimedEntryDuration(…)` and `options().setDefaultAllDayEntryDuration(…)` change this default length.

### Colors and class names

You can style entries either with the Java API or with CSS. In Java, set the color and the contrast color of the entry:

```java
entry.setColor("#d33");
entry.setContrastColor("white");
```

The library sets both colors on the element of the entry as the CSS variables `--fc-event-color` and `--fc-event-contrast-color`. Which parts of the entry use these colors depends on the [FullCalendar theme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes).

For CSS, give the entry a class name. Your CSS can then style it and read the variables too:

```java
entry.addClassNames("important");
```

```css
.fc-event.important {
    border-left: 4px solid var(--fc-event-color);
}
```

`fc-event` marks foreground entries and `fc-bg-event` background entries. [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names) lists the class names you can rely on.

### Allowing drag and resize

The user can drag and resize entries only when the calendar allows it. By default, entries are not editable. Enable editing for the calendar and switch it off for single entries where needed:

```java
calendar.options().setEditable(true);

holiday.setEditable(false); // this entry stays where it is
```

The changes the user makes reach the server as an `EntryDroppedEvent` or an `EntryResizedEvent`, see [Changes made by the user](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changes-made-by-the-user).

## Display modes

The display mode decides how the calendar renders an entry. An entry without a display mode of its own follows the display mode the calendar sets for all entries (`options().setEntryDisplay(…)`). That is `DisplayMode.AUTO` by default:

| Mode | Rendering |
|---|---|
| `AUTO` | in the day grid, `BLOCK` for all-day and multi-day entries, otherwise `LIST_ITEM` |
| `BLOCK` | a solid rectangle in the day grid |
| `LIST_ITEM` | a dot in front of the text in the day grid |
| `BACKGROUND` | a background entry, see below |
| `INVERSE_BACKGROUND` | a background entry that fills everything except the entry's time span |
| `NONE` | not rendered |

`AUTO`, `BLOCK` and `LIST_ITEM` differ only in the day grid, the grid of day cells in views such as the month view. Other views render the entry the same way for all three.

`NONE` only hides the entry in the browser. The entry is still sent to the browser with all its data, so `NONE` does not hide the entry's data from a user who must not see it. Leave such an entry out on the server instead, for example in the entry provider.

### Background entries

A background entry is drawn behind the other entries and fills its time span, for example to mark a vacation. In the month view, it fills the date cells it covers with its color.

- The user cannot drag or resize a background entry.
- A background entry that is not all-day is shown only in views with time slots.
- `options().setBackgroundEntryColor(…)` sets the color of all background entries. The color of an entry overrides it.
- The options that customize how entries are drawn (render hooks, such as `options().setEntryClass(…)`) do not apply to background entries. Background entries have their own, such as `options().setBackgroundEntryClass(…)`.

With `INVERSE_BACKGROUND`, the calendar fills the time outside the entry. Inverse background entries with the same group id are filled as one, so the time outside all of them is marked.

## Keyboard access

An entry the user can reach with the Tab key is called interactive. The user then activates it with Enter or Space, which fires the `EntryClickedEvent` like a mouse click. By default, every entry is interactive.

To take a single entry out of the Tab order, call `setInteractive(false)` on it. The calendar option `options().setEntryInteractive(false)` does the same for all entries.

The calendar option takes precedence. Once it is set, it applies to every entry, including entries with `setInteractive(true)`.

Keep the entries interactive where keyboard users have to open them. WCAG 2.1, success criterion 2.1.1, asks for everything to be usable with the keyboard.

## Copying an entry

A form often edits a copy of an entry, so the shown entry changes only when the user saves. Create the copy with `copy()`, which keeps the id. Write it back with `copyFrom(other)`, which takes over the values of the other entry:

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

- `copyFrom` throws an `IllegalArgumentException` when the ids of the entries differ. `copyFrom(other, true)` skips this check. The entry keeps its own id.
- The Javadoc of `copy` and `copyAsType` describes further details, such as how collections are copied and how to copy an entry as another subclass of `Entry`.
