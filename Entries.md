An entry is a single item on the calendar, such as a meeting or a holiday. This page explains how to:

- create an entry
- add, update and remove entries, for example from a form or after the user drags or resizes them
- set the properties of an entry
- choose how an entry is rendered, for example as a background entry
- control the keyboard access to entries

The calendar gets its entries from an entry provider. The examples on this page use the in-memory entry provider, which a new calendar has by default. There are also other kinds of entry providers, for example one that loads the entries from a backend. See [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) for details on how to use them.

> **Note:** The FullCalendar library itself calls calendar entries "events". To prevent confusion with Java event objects, the add-on calls them entries in its Java code.

## Creating an entry

An entry is an object of the class `Entry`. It holds everything the calendar needs to show it, such as a title, a start and an end. The calendar shows an entry once it is added to the calendar's entry provider:

```java
FullCalendar calendar = new FullCalendar();

Entry entry = new Entry();
entry.setTitle("Team meeting");
entry.setStart(LocalDateTime.of(2025, 3, 3, 9, 0));
entry.setEnd(LocalDateTime.of(2025, 3, 3, 10, 0));

calendar.getEntryProvider().asInMemory().addEntry(entry);
```

This sample runs before the calendar is shown. Once it is shown, the browser displays added, changed and removed entries only after a refresh, see [Adding, updating and removing entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#adding-updating-and-removing-entries).

### Dates and times

The start and the end decide where the calendar places an entry. Keep these points in mind when you set them:

- The start and end are UTC times. The calendar shows them in its time zone, see [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone).
- `setStart` and `setEnd` also take a `LocalDate` or an `Instant`. A `LocalDate` stands for the start of that day, 00:00 UTC.
- The end is exclusive. An entry from 9:00 to 10:00 does not include the 10:00 slot.
- Without an end, the library shows the entry with a default length. `options().setDefaultTimedEntryDuration(…)` changes this default length.
- To repeat an entry, for example every Monday, see [Recurring entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features#rrule--rich-recurrence-patterns).

### All-day entries

An all-day entry covers whole days and is shown without times. To create an all-day entry, call `setAllDay(true)`. Setting a `LocalDate` as start alone does not make an entry all-day:

```java
Entry holiday = new Entry();
holiday.setTitle("Company holiday");
holiday.setAllDay(true);
holiday.setStart(LocalDate.of(2025, 3, 3));
holiday.setEnd(LocalDate.of(2025, 3, 5));
```

As with timed entries, the end is exclusive, so this entry covers 3 and 4 March. Without an end, an all-day entry gets the default length that `options().setDefaultAllDayEntryDuration(…)` sets.

### Entry ids

Each entry has an id. `new Entry()` generates one. To use your own, for example the id of a record in your backend, pass it to the constructor (`new Entry("booking-42")`).

`equals` compares only the id, so the entry provider treats two entries with the same id as the same entry. Two entries that stand for different items must not share an id.

## Adding, updating and removing entries

Entries often change after they are shown, for example when the user edits a booking in a form or drags an entry. To change an entry, change the entry object, for example with `setTitle(…)`. If you do not hold the entry object already, you get it from the entry provider or, in a listener such as a click listener, from `event.getEntry()`. To add or remove an entry, add it to or remove it from the entry provider.

Your code adds, changes and removes entries on the server. Once the calendar is shown, the browser shows these changes only after you call one of the refresh methods of the entry provider. The calendar then loads its entries again. Before the calendar is shown for the first time, no refresh is needed.

The refresh methods:

- `refreshItem(entry)` tells the calendar that this one entry has changed. Use it after you change an entry that is already shown, for example its title or times.
- `refreshAll()` tells the calendar that its entries have changed as a whole. Use it after adding or removing entries, or after changing many entries at once.

[Refreshing the calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#refreshing-the-calendar) describes the refresh methods in detail. With an entry provider that loads its entries from a backend, you change the data in the backend and then call the same refresh methods.

### With the entry provider

The in-memory entry provider finds an entry by its id (`getEntryById(id)`, which returns an `Optional<Entry>`). It also adds and removes entries:

```java
import org.vaadin.stefan.fullcalendar.dataprovider.InMemoryEntryProvider;

InMemoryEntryProvider<Entry> entryProvider = calendar.getEntryProvider().asInMemory();

// change
entryProvider.getEntryById("booking-42").ifPresent(entry -> {
    entry.setTitle("Team meeting, room 2");
    entryProvider.refreshItem(entry);
});

// add
Entry workshop = new Entry();
workshop.setTitle("Workshop");
workshop.setStart(LocalDateTime.of(2025, 3, 4, 13, 0));
workshop.setEnd(LocalDateTime.of(2025, 3, 4, 15, 0));
entryProvider.addEntry(workshop);
entryProvider.refreshAll();

// remove
entryProvider.getEntryById("booking-17").ifPresent(entry -> {
    entryProvider.removeEntry(entry);
    entryProvider.refreshAll();
});
```

### In a form

A form often edits a copy of an entry, so the shown entry changes only when the user saves. Create the copy with `copy()`, which keeps the id. When the user saves, write the copy back with `entry.copyFrom(draft)`, which copies the values of the draft into the shown entry. Then refresh the entry:

```java
Entry draft = entry.copy(); // entry: the shown entry, for example from getEntryById(…)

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

- `copyFrom` throws an `IllegalArgumentException` when the ids of the entries differ. `copyFrom(other, true)` skips this check. The entry you call it on keeps its own id.
- Both entries must be of the same class.
- The Javadoc of `copy` and `copyAsType` describes further details, such as how collections are copied and how to copy an entry as another type of entry.

### Dragging and resizing entries

Dragging and resizing need two steps. The calendar has to allow them, and your listener has to apply the change. By default, the user cannot drag or resize entries. Allow dragging and resizing for the calendar (`options().setEditable(true)`), and switch it off for single entries where needed:

```java
calendar.options().setEditable(true);

entry.setEditable(false); // this entry stays where it is
```

A drop or resize then makes the calendar fire an `EntryDroppedEvent` or an `EntryResizedEvent`. The event holds the changed times and the all-day flag, but the entry itself is not changed yet. To apply the user's changes to the entry, call `applyChangesOnEntry()` and refresh the entry:

```java
calendar.addEntryDroppedListener(event -> {
    Entry dropped = event.applyChangesOnEntry();
    calendar.getEntryProvider().refreshItem(dropped);

    // ... save the entry in your backend
});
```

`addEntryResizedListener` works the same way.

Further properties of an entry limit dragging and resizing:

- `setStartEditable(Boolean)` overrides `setEditable` of the entry for dragging, `setDurationEditable(Boolean)` for resizing.
- `setGroupId(String)` makes entries with the same group id drag and resize together.
- `setOverlap(Boolean)` decides whether other entries may be dragged or resized over this entry, and this entry over others. `null` takes the calendar's setting (`options().setEntryOverlap(…)`).
- `setConstraint(String)`, `setConstraint(BusinessHours)` and `setConstraintToBusinessHours()` limit where the user may drop or resize the entry, for example to the business hours or to the time of the entries with a given group id.

[Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#dragging-and-resizing-entries) describes these events, how to [check a change before applying it](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#checking-a-change-before-applying-it) and what happens to [a change no listener applies](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#reverting-an-unapplied-change).

## Entry properties

An entry has these properties besides its id, title, times, all-day flag and the drag and resize properties above:

| Property | Method | Description |
|---|---|---|
| Color | `setColor(String)` | Color of the entry, a CSS color such as `"#ff3333"` or `"red"`. Overrides the calendar's entry color (`options().setEntryColor(…)`) |
| Contrast color | `setContrastColor(String)` | Color of the text and other parts drawn on the entry color |
| Class names | `addClassNames(String...)`, `removeClassNames(String...)` | CSS class names added to the element of the entry |
| Display mode | `setDisplayMode(DisplayMode)` | How the entry is rendered, see [Display modes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#display-modes) |
| Interactive | `setInteractive(Boolean)` | Whether the user can reach the entry with the keyboard, see [Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) |
| URL | `setUrl(String)` | A URL the browser opens when the user clicks the entry. Do not combine it with a click listener, because the page may already be unloading when the listener runs |
| Extended props | `setExtendedProp(String, Object)` | Custom properties for your own JavaScript callbacks and render hooks, which can read them in the browser. The Javadoc of `setExtendedProp` describes how the values are sent |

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

`fc-event` marks the element of an entry. [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names) lists the class names you can rely on.

## Display modes

The display mode decides how the calendar renders an entry. An entry without a display mode of its own follows the display mode the calendar sets for all entries (`options().setEntryDisplay(…)`). That is `DisplayMode.AUTO` by default. `AUTO`, `BLOCK` and `LIST_ITEM` differ only in the day grid, the grid of day cells in views such as the month view. Other views render them the same way.

The modes:

| Mode | Rendering |
|---|---|
| `AUTO` | in the day grid, `BLOCK` for all-day and multi-day entries, otherwise `LIST_ITEM` |
| `BLOCK` | a solid rectangle in the day grid |
| `LIST_ITEM` | a dot in front of the text in the day grid |
| `BACKGROUND` | a background entry, see below |
| `INVERSE_BACKGROUND` | a background entry that fills everything except the entry's time span |
| `NONE` | not rendered |

### Background entries

A background entry is drawn behind the other entries and fills its time span, for example to mark a vacation. In the month view, an all-day background entry fills the date cells it covers with its color. A background entry that is not all-day is shown only in views with time slots.

Inverse background entries with the same group id (`setGroupId`) are filled as one, so the time outside all of them is marked.

- The user cannot drag or resize a background entry.
- `options().setBackgroundEntryColor(…)` sets the color of all background entries. The color of an entry overrides it.
- The options that customize how entries are drawn (render hooks, such as `options().setEntryClass(…)`) do not apply to background entries. Background entries have their own options, such as `options().setBackgroundEntryClass(…)`, and the class name `fc-bg-event` instead of `fc-event`.

### Hiding an entry

The display mode `NONE` hides an entry, but only in the browser. The entry is still sent to the browser with all its data, so `NONE` does not hide the entry's data from a user who must not see it. Leave such an entry out on the server instead, for example in the entry provider.

## Keyboard access

An entry the user can reach with the Tab key is called interactive. By default, every entry is interactive. The user activates it with Enter or Space, which fires the `EntryClickedEvent` like a mouse click. For an entry with a URL, Enter opens the URL.

To take a single entry out of the Tab order, call `setInteractive(false)` on it. The calendar option `options().setEntryInteractive(…)` sets this for all entries without a URL. Unlike most options, it overrides the setting of the entry. Once it is set, to `true` or `false`, `setInteractive` of entries without a URL has no effect. An entry with a URL always stays reachable with the Tab key.

Keep the entries interactive where keyboard users have to open them. WCAG 2.1, success criterion 2.1.1, asks for everything to be usable with the keyboard.
