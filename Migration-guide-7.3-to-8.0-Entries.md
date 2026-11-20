This page is part of the [Migration guide 7.3 to 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0), which lists the upgrade steps. Where this page says "the previous version", it means 7.3.

## Entries

This section goes from the API of entries to entry events, and then to entry providers and remote entry sources.

### Entry and entry source colors

The FullCalendar library 7.1 has one entry color and a contrast color for the text on it. The separate background and border colors are removed.

```java
// was: entry.setBackgroundColor("#d33");
entry.setColor("#d33");
```

| Removed or deprecated | Replacement |
|---|---|
| `Entry.setBackgroundColor(String)`, `getBackgroundColor()`, `setBorderColor(String)`, `getBorderColor()` (removed) | `setColor(String)`, `getColor()` |
| `Entry.setTextColor(String)`, `getTextColor()` (deprecated) | `setContrastColor(String)`, `getContrastColor()` |
| `RemoteEntrySource.withBackgroundColor(String)`, `withBorderColor(String)` (removed) | `withColor(String)` |
| `RemoteEntrySource.getBackgroundColor()`, `getBorderColor()` (removed) | `getColor()` |
| `RemoteEntrySource.withTextColor(String)` (deprecated) | `withContrastColor(String)` |
| `RemoteEntrySource.getTextColor()` (removed) | `getContrastColor()` |
| `Entry.Fields.TEXT_COLOR` (removed) | `Entry.Fields.CONTRAST_COLOR` |
| `Entry.Fields.BACKGROUND_COLOR`, `Entry.Fields.BORDER_COLOR` (removed) | `Entry.Fields.COLOR` |

The deprecated text color methods are aliases of the contrast color methods, so replacing them is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)).

If you used `setBorderColor` with a color different from the background color, `setColor` cannot keep it. To style the border, add a class name to the entry and set the border color in your CSS, using the [stable class name](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names) `fc-event`:

```java
entry.addClassNames("important");
```

```css
.fc-event.important {
    border-left: 4px solid #a00;
}
```

### Entry colors in CSS

The library 7.1 also renamed the CSS variables of the entry colors. If your own CSS uses the library 6.1 variables to get the color of an entry, use the new variables:

| Removed variable | Replacement |
|---|---|
| `--fc-event-bg-color`, `--fc-event-border-color` | `--fc-event-color` |
| `--fc-event-text-color` | `--fc-event-contrast-color` |

How to set the entry colors with the new variables is described in [Library 6.1 variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#library-61-variables).

### Entry class names

The methods that assign class names to an entry were deprecated in the previous version or earlier, and this version removes them. Use the `add…` and `remove…` methods:

```java
// was: entry.assignClassNames("urgent");
entry.addClassNames("urgent");
```

| Removed | Replacement |
|---|---|
| `Entry.assignClassName(String)`, `assignClassNames(String...)` | `addClassNames(String...)` |
| `Entry.assignClassNames(Collection)` | `addClassNames(Collection)` |
| `Entry.unassignClassName(String)`, `unassignClassNames(String...)` | `removeClassNames(String...)` |
| `Entry.unassignClassNames(Collection)` | `removeClassNames(Collection)` |
| `Entry.unassignAllClassNames()` | `removeClassNames()` |

### Entry recurrence

An entry repeats either through the basic recurrence or through an `RRule`. The basic recurrence is the days of the week, the start and end date and the start and end time, set with the `setRecurring…` setters other than `setRecurringDuration`.

If you set both kinds on one entry, the later call now removes the other kind, so set only one:

```java
entry.setRRule(rule);
entry.setRecurringDaysOfWeek(DayOfWeek.MONDAY); // removes the RRule set before
```

- `setRRule` with a rule removes the basic recurrence.
- Each setter of the basic recurrence removes the `RRule`, including its excluded dates and rules, when called with a value. For the days of the week, that is a non-empty set.
- The recurring duration applies to both and is kept.

#### Recurring start and end

The methods that combined the recurring date and time into a `LocalDateTime` are removed, because the date and the time apply independently. The previous version did not deprecate them. If you call one of them, set the date and the time separately:

```java
// was: entry.setRecurringStart(LocalDateTime.of(2025, 3, 1, 9, 0));
entry.setRecurringStartDate(LocalDate.of(2025, 3, 1));
entry.setRecurringStartTime(LocalTime.of(9, 0));
```

| Removed | Replacement |
|---|---|
| `Entry.setRecurringStart(LocalDateTime)` | `setRecurringStartDate(LocalDate)` and `setRecurringStartTime(LocalTime)` |
| `Entry.setRecurringEnd(LocalDateTime)` | `setRecurringEndDate(LocalDate)` and `setRecurringEndTime(LocalTime)` |
| `Entry.getRecurringStart()` | `getRecurringStartDate()` and `getRecurringStartTime()` |
| `Entry.getRecurringEnd()` | `getRecurringEndDate()` and `getRecurringEndTime()` |
| `Entry.clearRecurringStart()` | `setRecurringStartDate(null)` and `setRecurringStartTime((LocalTime) null)` |
| `Entry.clearRecurringEnd()` | `setRecurringEndDate(null)` and `setRecurringEndTime((LocalTime) null)` |

To get the `LocalDateTime` the removed getters returned, add the time to the start of the date, for example `getRecurringStartDate().atStartOfDay().plus(getRecurringStartTime().toDuration())`. This also works for times of 24 hours or more. The example needs both a recurring start date and a start time.

The removed `getRecurringStart()` returned `null` when the entry had no recurring start date, and `getRecurringEnd()` the same without an end date.

For an entry without a time, the time getters return `null`. The removed `getRecurringStart()` then returned the start of the day, and `getRecurringEnd()` the end date at 23:59:59. If your code relies on these values, use them when the time getter returns `null`.

#### `RecurringTime` renamed

`RecurringTime` is renamed to `ExtendedLocalTime` and moved to another package. Its methods stay the same. `Entry.getRecurringStartTime()` and `getRecurringEndTime()` return it, and the setters take it or a `LocalTime`. If your code names `RecurringTime`, rename it and change its import:

```java
// was: import org.vaadin.stefan.fullcalendar.RecurringTime;
import org.vaadin.stefan.fullcalendar.option.ExtendedLocalTime;
```

#### Recurring duration

`setRecurringDuration` takes a `java.time.Duration` instead of a `String`, and `getRecurringDuration` returns one. Replace the `String` with a `Duration`:

```java
// was: entry.setRecurringDuration("48:00:00");
entry.setRecurringDuration(Duration.ofHours(48));
```

### Entry constraints

The constraint of an entry and of a remote entry source takes a `ConstraintValue`, like the constraint of the calendar. The setters that take a `String` or `BusinessHours` are deprecated, so replacing them is optional ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)):

```java
// was: entry.setConstraint("businessHours");
entry.setConstraint(ConstraintValue.BUSINESS_HOURS);
```

| Deprecated | Replacement |
|---|---|
| `Entry.setConstraint(String)` with a group id | `setConstraint(ConstraintValue.ofGroupId(…))` |
| `Entry.setConstraint(String)` with `"businessHours"`, `setConstraintToBusinessHours()` | `setConstraint(ConstraintValue.BUSINESS_HOURS)` |
| `Entry.setConstraint(BusinessHours)` | `setConstraint(ConstraintValue.ofWindows(…))` |
| `RemoteEntrySource.withConstraint(String)` | `withConstraint(ConstraintValue.ofGroupId(…))` or `withConstraint(ConstraintValue.BUSINESS_HOURS)` |

The deprecated `Entry.setConstraint(String)` and `RemoteEntrySource.withConstraint(String)` turn `"businessHours"` into `ConstraintValue.BUSINESS_HOURS` and any other string into a group id.

If your code reads the constraint, you have to change it. `Entry.getConstraint()` returns a `ConstraintValue` instead of a `String` or an `ObjectNode`, and `RemoteEntrySource.getConstraint()` returns a `ConstraintValue` instead of a `String`. Compare with the `ConstraintValue` constants instead of the strings:

```java
// was: if ("businessHours".equals(entry.getConstraint())) { … }
if (ConstraintValue.BUSINESS_HOURS.equals(entry.getConstraint())) { … }
```

The old comparison still compiles, but is always false.

To read a group id, check `entry.getConstraint() instanceof ConstraintValue.GroupId g` and call `g.groupId()`.

If you call `withConstraint(null)` on a remote entry source, add a cast:

```java
// was: source.withConstraint(null);
source.withConstraint((ConstraintValue) null);
```

### Display mode of entries

An entry without a display mode now follows the display mode the calendar sets for all entries (`options().setEntryDisplay(…)`):

- `Entry.getDisplayMode()` returns `null` while no display mode is set. It returned `DisplayMode.AUTO` before.
- `setDisplayMode(null)` removes the display mode of the entry. It set `AUTO` before.
- An entry set to `AUTO` keeps `AUTO`, even if the calendar sets another `entryDisplay`.

If your code compares the display mode with `AUTO`, check for `null` as well:

```java
// was: if (entry.getDisplayMode() == DisplayMode.AUTO) { … }
if (entry.getDisplayMode() == null || entry.getDisplayMode() == DisplayMode.AUTO) { … }
```

`DisplayMode.NONE` hides the entry. It stayed visible before. If you set `NONE` and expect the entry to stay visible, remove the call.

### Custom properties become extended props

This version removes the custom property API, which the previous version deprecated. Replace the custom property calls with extended props, as described in the [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#custom-properties-to-extended-props).

The description methods of `Entry` are removed as well, together with the key `Entry.EntryCustomProperties.DESCRIPTION`. Use the extended prop `description`:

- `setDescription(x)` becomes `setExtendedProp("description", x)`.
- `getDescription()` becomes `(String) entry.getExtendedProp("description")`, or `getExtendedProp("description", "")` with a default value.

The constant `Entry.Fields.CUSTOM_PROPERTIES` is removed as well. Use `Entry.Fields.EXTENDED_PROPS` instead.

**Change the Java calls and the JavaScript that reads the values together.** A custom property and an extended prop are stored apart, so JavaScript that reads a custom property does not find an extended prop.

Search your Java code for `CustomProperty`, `EntryCustomProperties` and `Description`, and your JavaScript callbacks for `getCustomProperty`.

The add-on no longer adds `getCustomProperty` to the entry objects of the library. A JavaScript callback reads an extended prop as `info.event.extendedProps.<key>`:

```java
calendar.options().setEntryDidMount(JsCallback.of(
        // was: "info => info.el.title = info.event.getCustomProperty('department', '')"
        "info => info.el.title = info.event.extendedProps.department ?? ''"));
```

This works in every JavaScript callback that receives an entry, including the render hooks that the library 7.1 split. [Split render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#split-render-hooks) lists them.

| Removed JavaScript | Replacement |
|---|---|
| `info.event.getCustomProperty(key, defaultValue)` | `info.event.extendedProps[key] ?? defaultValue` |
| `FullCalendar.getCustomProperty(event, key, defaultValue)` | `event.extendedProps[key] ?? defaultValue` |
| `FullCalendar.setCustomProperty(event, key, value)` | the library method `event.setExtendedProp(key, value)`. It stores the value as a separate extended prop, not under `customProperties` |

### Entries hold no calendar

An entry no longer refers to its calendar. The methods that converted a time with the calendar's time zone now take the time zone as a parameter. Pass the calendar's time zone:

```java
Timezone timezone = calendar.options().getTimeZone();

// was: entry.setStartWithOffset(value);
entry.setStartWithOffset(value, timezone);
```

| Removed | Replacement |
|---|---|
| `Entry.getStartWithOffset()`, `getEndWithOffset()` | `getStartWithOffset(timezone)`, `getEndWithOffset(timezone)` |
| `Entry.setStartWithOffset(LocalDateTime)`, `setEndWithOffset(LocalDateTime)` | `setStartWithOffset(value, timezone)`, `setEndWithOffset(value, timezone)` |
| `Entry.getStartWithTimezone()`, `getEndWithTimezone()` | `getStartWithTimezone(timezone)`, `getEndWithTimezone(timezone)` |
| `Entry.getStartTimezone()`, `getEndTimezone()` | `calendar.options().getTimeZone()` |
| `Entry.getCalendar()` | none. In an event listener, `event.getSource()` returns the calendar |
| `Entry.setCalendar(FullCalendar)` | none, remove the call |
| `Entry.Fields.CALENDAR` | none, remove it |

If your code called one of the removed methods on an entry not yet added to a calendar, it got UTC times. If your code corrected for that, remove the correction and pass the calendar's time zone, or pass `Timezone.UTC` to keep the UTC times.

### Entry events without a change

`applyChangesOnEntry()` and `isChangesApplied()` are now only available on the events that carry a change. These are the subclasses of `EntryChangedEvent`, such as `EntryDroppedEvent`. The other entry events, such as `EntryClickedEvent` or the drag start and stop events, no longer offer them, because they carry no change. If you call one of them on such an event, remove the call.

On the events without a change, `getChangesAsEntry()` is deprecated. You can use `getDetailsAsEntry()` instead ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)). It returns the same as `getChangesAsEntry()`, a copy of the entry with the values the browser sent with the event, for example the start and end of a clicked occurrence:

```java
// was: Entry clicked = event.getChangesAsEntry();
Entry clicked = event.getDetailsAsEntry();
```

On `EntryDroppedEvent` and `EntryResizedEvent`, `getChangesAsEntry()` needs no change.

`EntryDataEvent.createCopyBasedOnChanges()`, deprecated in the previous version or earlier, is removed. Replace it with `getChangesAsEntry()`, or with `getDetailsAsEntry()` on an event without a change, such as `EntryClickedEvent`.

If a subclass of `FullCalendar` passes an entry event that is not an `EntryChangedEvent` to the protected `addAutoRevertAwareListener`, that call no longer compiles. The method now accepts only subclasses of `EntryChangedEvent`. Register such a listener with `addListener` instead.

### Drops without entry data

A `Draggable` without entry data, that is without an `Entry` and without an entry data callback (`withEventDataCallback`), no longer fires an `EntryReceiveEvent`. Its drop fires only the `DropEvent`. If you reacted to such drops in an `EntryReceiveEvent` listener, move that code to a `DropEvent` listener:

```java
// was: calendar.addEntryReceiveListener(event -> openDialog(event.getEntry().getStart()));
calendar.addDropListener(event -> openDialog(event.getDateTime()));
```

A `Draggable` with entry data fires both events as before. Your code needs no change for it.

### Years and months of a `Delta`

A `Delta` has no years and months anymore. Remove them from the constructor call:

```java
// was: new Delta(0, 0, 1, 2, 0, 0);
new Delta(1, 2, 0, 0);
```

| Removed | Replacement |
|---|---|
| `new Delta(years, months, days, hours, minutes, seconds)` | `new Delta(days, hours, minutes, seconds)`, or `Delta.builder()` without years and months |
| `Delta.builder().years(…)`, `months(…)` | `java.time` to shift a date by years or months, see [Years and months of a `Delta`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#years-and-months-of-a-delta) in the Migration guide 7.2 to 7.3 |
| `Delta.getYears()`, `Delta.getMonths()` | none. For the delta of a drop or resize, they always returned 0. Remove the calls |

### In-memory entry provider

`InMemoryEntryProvider` works like the `ListDataProvider` of Vaadin now. It holds the list you pass to the constructor or to `setItems`, and `getItems()` returns that list itself as a `Collection`. Change the list, then call `refreshAll()`:

```java
InMemoryEntryProvider<Entry> provider = calendar.getEntryProvider().asInMemory();

// was: provider.addEntry(entry);
provider.getItems().add(entry);
provider.refreshAll();
```

| Removed | Replacement |
|---|---|
| `addEntry(entry)`, `addEntries(…)` | `getItems().add(entry)`, `getItems().addAll(List.of(a, b))`, or `setItems(…)` for a whole set |
| `removeEntry(entry)`, `removeEntries(…)` | `getItems().remove(entry)`, `getItems().removeAll(…)` |
| `removeAllEntries()` | `getItems().clear()` |
| `updateEntries(entries)` | `refreshAll()`, or `refreshItem(entry)` for each entry |
| `getEntryById(id)` | `fetchById(id)` |
| `getEntriesMap()` (protected) | `getItems()`, or `fetchById(id)` for one entry |
| `onEntryAdd`, `onEntryRemove`, `onEntryUpdate` | none. Run your code where you change the list, or write a [custom entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#custom-entry-provider) |
| `EntryProvider.inMemoryFrom(Iterable)`, `InMemoryEntryProvider.from(Iterable)`, `new InMemoryEntryProvider(Iterable)` | the same with a `Collection` |

#### Code that compiles but behaves differently

The constructors, `from(list)` and `inMemoryFrom(list)` now keep the given list instead of copying it, and so does the new `setItems(list)`. With an unmodifiable list, such as one from `List.of(…)`, `getItems().add(entry)` throws an `UnsupportedOperationException`. If you change the entries through `getItems()`, pass a modifiable list. To create the entry provider from single entries, pass them directly, which creates a modifiable list:

```java
// was: EntryProvider.inMemoryFrom(List.of(meeting, review));
EntryProvider.inMemoryFrom(meeting, review);
```

If your code changes a list after it passed the list to the entry provider, and the change is not meant for the calendar, pass a copy, such as `new ArrayList<>(entries)`. The previous version copied the entries, so later changes to your list did not reach the calendar. Now they do, after the next `refreshAll()`.

If your code may add an entry whose id is already in the list, check `getItems().contains(entry)` first. Entries with the same id are equal. Two entries with the same id in the list make the next fetch throw an `IllegalStateException`. The previous version ignored the second entry.

If you call `fetchById`, `refreshItem` or `getEntries` after a change to the list, call `refreshAll()` first. Once the entry provider has looked up entries, for example when the calendar fetched them, these methods see added or removed entries only after `refreshAll()`.

### Entry providers hold no calendar

An entry provider no longer keeps the calendar it is set on, so one instance can now serve several calendars.

`EntryProvider.setCalendar(FullCalendar)` and `AbstractEntryProvider.getCalendar()` are removed. This affects code that calls one of them and a custom entry provider that implements `setCalendar`. Code with `@Override` no longer compiles. Without `@Override`, it compiles, but the calendar no longer calls the method. To migrate:

- Remove the call or the method.
- If your code needs the calendar, keep it yourself, for example in a field your entry provider gets through its constructor.

Code that only sets the entry provider on a calendar needs no change, as the calendar called `setCalendar` itself before.

### Removed client-side event sources

The previous version renamed the client-side event sources to remote entry sources, together with their methods and event classes. This version removes the old names. If you still use them, replace them. Examples are `ClientSideEventSource`, `addClientSideEventSource` and `ExternalEntryDroppedEvent`. The [Migration guide 7.2 to 7.3](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.2-to-7.3#replacing-deprecated-api) has the table of the old and the new names.

### Renamed refresh methods

The calendar methods that fetch the entries again now use the word *refresh*, like the methods of the entry providers. The old names are removed. Replace them:

| Removed | Replacement |
|---|---|
| `refetchEvents()` | `refreshAllEntries()` |
| `refetchRemoteEntrySource(String)` | `refreshRemoteEntrySource(String)` |
| `refetchClientSideEventSource(String)` | `refreshRemoteEntrySource(String)` |

### Deprecated `JsonPropertyConverter`

`JsonPropertyConverter` is deprecated, because no method of the add-on accepts it. If your code implements it, you can replace it with `JsonItemPropertyConverter` from the package `org.vaadin.stefan.fullcalendar.converters` ([step 4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0#upgrade-steps)). It is the converter type that the `@JsonConverter` annotation of entry fields takes. It has the methods `supports`, `toClientModel` and `toServerModel`. The conversion methods also take the object that holds the value, such as the entry.

### Other removed methods

`ViewRenderEvent.getName()`, deprecated in the previous version or earlier, is removed. Use `getViewName()` instead.

This version also removes `Entry.isKnownToTheClient()` and `setKnownToTheClient(boolean)` without a replacement. The previous version did not deprecate them. If you call one of them, remove the call.

The constant `Entry.Fields.KNOWN_TO_THE_CLIENT` is removed as well, without a replacement. If you use it, remove it.
