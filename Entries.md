An entry is a single item on the calendar, such as a meeting or a holiday. This page explains how to:

- create an entry
- change entries, in an event listener or from your own code such as a form, and copy them
- set the properties of an entry, for example its dates, its colors and how it is rendered
- control the keyboard access to entries

The calendar gets its entries from an entry provider. The examples on this page use the in-memory entry provider. See [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) for other variants and how to use them.

> **Note:** The FullCalendar library itself calls calendar entries "events". To prevent confusion with Java event objects, the add-on calls them entries in its Java code.

## Creating an entry

To show an item on the calendar, create an `Entry` and pass it to the calendar's entry provider:

```java
FullCalendar calendar = new FullCalendar();

Entry entry = new Entry();
entry.setTitle("Team meeting");
entry.setStart(LocalDateTime.of(2025, 3, 3, 9, 0));
entry.setEnd(LocalDateTime.of(2025, 3, 3, 10, 0));

calendar.getEntryProvider().asInMemory().setItems(entry);
```

The sample creates an entry with a title, a start and an end, here a meeting on 3 March from 9:00 to 10:00. [Entry properties](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#entry-properties) describes the dates and times, all-day entries, entry ids and the other properties of an entry.

`setItems` replaces all entries of the entry provider. To add or remove entries later, see [In-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#in-memory-entry-provider).

## Changing an entry

To change an entry, you simply modify the object using its setters. After modifying an entry, you have to inform the calendar about this change, unless the browser already shows it.

### In an event listener

The calendar has several entry-related event listeners. Some of them report a change the user made to an entry in the browser, for example the entry resized listener. The entry on the server keeps its old values until you apply the change.

The easiest way is to use `applyChangesOnEntry()`. The browser already shows the change, so no refresh is needed:

```java
// allows the user to drag and resize entries
calendar.options().setEditable(true);

calendar.addEntryResizedListener(event -> {
    event.applyChangesOnEntry();

    // ... save the entry in your backend
});
```

Additionally, you can modify the entry properties, for instance if you have to normalize values. Then call `refreshItem`, so that the browser shows the modified entry:

```java
calendar.addEntryResizedListener(event -> {
    Entry resized = event.applyChangesOnEntry();

    // Example: limit an entry to the end of the year
    LocalDateTime endOfYear = LocalDate.of(resized.getStart().getYear() + 1, 1, 1).atStartOfDay();
    if (resized.getEnd().isAfter(endOfYear)) {
        resized.setEnd(endOfYear);
    }

    calendar.getEntryProvider().refreshItem(resized);

    // ... save the entry in your backend
});
```

If you do not apply a change by calling `applyChangesOnEntry()`, the browser reverts it by default. See [Reverting an unapplied change](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#reverting-an-unapplied-change).

[Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes these listeners in detail, for example how to [check a change before applying it](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#checking-a-change-before-applying-it).

### From your own code

You may change entries at other places than event listeners, for instance when the user edits them in a form.

Obtain the entry from your entry provider or backend (see [Entry ids](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#entry-ids)). Then change it, for example with a binder in a form, and refresh it when the user saves:

```java
Entry entry = calendar.getEntryProvider().fetchById("booking-42").orElseThrow();

Binder<Entry> binder = new Binder<>();
// ... bind the fields
binder.readBean(entry);

Button save = new Button("Save", e -> {
    if (binder.writeBeanIfValid(entry)) {
        calendar.getEntryProvider().refreshItem(entry);
    }
});
```

Once the calendar is shown, it displays such changes only after you call one of the refresh methods of the entry provider. Before the calendar is shown for the first time, no refresh is needed.

- `refreshItem(entry)` tells the calendar that this one entry has changed. Use it after you change an entry that is already shown.
- `refreshAll()` tells the calendar that its entries have changed as a whole. Use it after adding or removing entries, or after changing many entries at once.

[Refreshing the calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#refreshing-the-calendar) describes the refresh methods in detail.

### Copying an entry

The form above changes the entry only on save. When the values pass through several steps before they are saved, for example several dialogs, work on a copy.

`copy()` creates one, which keeps the id. `copyFrom(other)` writes the values of the copy back into the entry you call it on:

```java
Entry draft = entry.copy();
draft.setTitle("Team meeting, room 2");

entry.copyFrom(draft);
calendar.getEntryProvider().refreshItem(entry);
```

- `copyFrom` throws an `IllegalArgumentException` when the ids or the classes of the entries differ. `copyFrom(other, true)` skips only the id check. The entry you call it on keeps its own id.
- Copies are not registered at the calendar's entry provider automatically. They are temporary copies that you have to manage yourself if you want to store them or show them in the calendar.
- The Javadoc of `copy` and `copyAsType` describes further details, such as how collections are copied and how to copy an entry as another type of entry.

## Entry properties

An entry has a title, a start and an end, an id and further properties that control how the calendar shows it and what the user may do with it:

| Property | Method | Description |
|---|---|---|
| Title | `setTitle(String)` | Text shown on the entry |
| Start and end | `setStart(…)`, `setEnd(…)` | Where the calendar places the entry. See [Dates and times](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#dates-and-times) |
| All-day | `setAllDay(boolean)` | Whether the entry covers whole days. See [All-day entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#all-day-entries) |
| Id | `new Entry(String)` | Identifies the entry. See [Entry ids](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#entry-ids) |
| Color | `setColor(String)` | Color of the entry, a CSS color such as `"#ff3333"` or `"red"`. Overrides the calendar's entry color (`options().setEntryColor(…)`). See [Colors and class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#colors-and-class-names) |
| Contrast color | `setContrastColor(String)` | Color of the text and other parts drawn on the entry color. See [Colors and class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#colors-and-class-names) |
| Class names | `addClassNames(String...)`, `removeClassNames(String...)` | CSS class names added to the element of the entry. See [Colors and class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#colors-and-class-names) |
| Display mode | `setDisplayMode(DisplayMode)` | How the entry is rendered. See [Display modes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#display-modes) |
| Editable | `setEditable(Boolean)` | Whether the user may drag and resize the entry. `null` takes the calendar's setting (`options().setEditable(…)`), which is off by default |
| Start or duration editable | `setStartEditable(Boolean)`, `setDurationEditable(Boolean)` | `setStartEditable` overrides the editable property for dragging, `setDurationEditable` for resizing |
| Group | `setGroupId(String)` | Entries with the same group id are dragged and resized together |
| Overlap | `setOverlap(Boolean)` | Whether other entries may be dragged or resized over this entry, and this entry over others. `null` takes the calendar's setting (`options().setEntryOverlap(…)`) |
| Constraint | `setConstraint(String)`, `setConstraint(BusinessHours)`, `setConstraintToBusinessHours()` | Limits where the user may drop or resize the entry, for example to the business hours or to the time of the entries with a given group id |
| Interactive | `setInteractive(Boolean)` | Whether the user can reach the entry with the keyboard. See [Keyboard access](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#keyboard-access) |
| URL | `setUrl(String)` | A URL the browser opens when the user clicks the entry. Do not combine it with a click listener, because the page may already be unloading when the listener runs |
| Extended props | `setExtendedProp(String, Object)` | Custom properties for your own JavaScript callbacks and render hooks, which can read them in the browser, see [Extended props](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks#entry-content-and-extended-props) |

### Dates and times

The start and the end decide where the calendar places an entry. They are UTC times, which the calendar shows in its own time zone. See [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale#time-zone).

Start and end can be set as a `LocalDateTime`, `LocalDate` or `Instant`. A `LocalDate` stands for 00:00 UTC of that day.

The end is exclusive, so an entry from 9:00 to 10:00 does not include the 10:00 slot.

An entry without an end is shown with a default length, which `options().setDefaultTimedEntryDuration(…)` changes.

For a time in the calendar's time zone, for example from a date time picker in a form, use `setStartWithOffset(value, timezone)` and `setEndWithOffset(value, timezone)`, and read the time with `getStartWithOffset(timezone)` and `getEndWithOffset(timezone)`. They convert between the given time zone and UTC.

Pass the calendar's time zone and bind the form fields to these methods:

```java
Timezone timezone = calendar.options().getTimeZone();
binder.forField(startPicker)
        .bind(entry -> entry.getStartWithOffset(timezone),
                (entry, value) -> entry.setStartWithOffset(value, timezone));
```

To repeat an entry, for example every Monday, see [Recurrence](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Recurrence).

### All-day entries

An all-day entry covers whole days and is shown without times.

To create an all-day entry, call `setAllDay(true)`. Setting a `LocalDate` as start alone does not make an entry all-day:

```java
Entry holiday = new Entry();
holiday.setTitle("Company holiday");
holiday.setAllDay(true);
holiday.setStart(LocalDate.of(2025, 3, 3));
holiday.setEnd(LocalDate.of(2025, 3, 5));
```

As with timed entries, the end is exclusive, so this entry covers 3 and 4 March. Without an end, an all-day entry gets the default length that `options().setDefaultAllDayEntryDuration(…)` sets.

### Entry ids

Each entry has an id. `new Entry()` generates one.

To use your own, for example the id of a record in your backend, pass it to the constructor (`new Entry("booking-42")`).

`equals` compares only the id, so the entry provider treats two entries with the same id as the same entry. Two entries that stand for different items must not share an id.

### Colors and class names

You can style entries either with the Java API or with CSS.

In Java, set the color and the contrast color of the entry:

```java
entry.setColor("#d33");
entry.setContrastColor("white");
```

The FullCalendar library sets both colors on the element of the entry as the CSS variables `--fc-event-color` and `--fc-event-contrast-color`. Which parts of the entry use these colors depends on the [FullCalendar theme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes).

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

### Display modes

The display mode decides how the calendar renders an entry. An entry without a display mode of its own follows the display mode the calendar sets for all entries (`options().setEntryDisplay(…)`). That is `DisplayMode.AUTO` by default.

`AUTO`, `BLOCK` and `LIST_ITEM` differ only in the day grid, the grid of day cells in views such as the month view. Other views render these three modes the same way.

The modes:

| Mode | Rendering |
|---|---|
| `AUTO` | in the day grid, `BLOCK` for all-day and multi-day entries, otherwise `LIST_ITEM` |
| `BLOCK` | a solid rectangle in the day grid |
| `LIST_ITEM` | a dot in front of the text in the day grid |
| `BACKGROUND` | a background entry, see below |
| `INVERSE_BACKGROUND` | a background entry that fills everything except the entry's time span |
| `NONE` | not rendered |

#### Background entries

A background entry is drawn behind the other entries and fills its time span, for example to mark a vacation. In the month view, an all-day background entry fills the date cells it covers with its color. A background entry that is not all-day is shown only in views with time slots.

To create one, call `setDisplayMode(DisplayMode.BACKGROUND)`.

Inverse background entries with the same group id (`setGroupId`) are filled as one, so the time outside all of them is marked.

- The user cannot drag or resize a background entry.
- `options().setBackgroundEntryColor(…)` sets the color of all background entries. The color of an entry overrides it.
- The options that customize how entries are drawn (render hooks, such as `options().setEntryClass(…)`) do not apply to background entries. Background entries have their own options, such as `options().setBackgroundEntryClass(…)`, and the class name `fc-bg-event` instead of `fc-event`.

#### Hiding an entry

The display mode `NONE` hides an entry, but only in the browser. The entry is still sent to the browser with all its data, so `NONE` does not hide the entry's data from a user who must not see it. Leave such an entry out on the server instead, for example in the entry provider.

## Keyboard access

An entry the user can reach with the Tab key is called interactive. By default, every entry is interactive. The user activates it with Enter or Space, which fires the `EntryClickedEvent` like a mouse click. For an entry with a URL, Enter opens the URL.

To take a single entry out of the Tab order, call `setInteractive(false)` on it.

The calendar option `options().setEntryInteractive(…)` sets this for all entries without a URL. Unlike most options, it overrides the entry. Once it is set, to `true` or `false`, `setInteractive` has no effect on entries without a URL. An entry with a URL always stays reachable with the Tab key.

Keep the entries interactive where keyboard users have to open them. WCAG 2.1, success criterion 2.1.1, asks for everything to be usable with the keyboard.
