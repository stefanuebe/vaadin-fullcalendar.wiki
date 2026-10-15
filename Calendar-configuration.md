Most of the calendar is configured through options. An option is a named setting of the FullCalendar library, such as the first day of the week or the height of a time slot. This page shows how the option API works, with a few typical options as examples.

The constants of `Option` cover the options and render hooks of the library. The Javadoc of each constant gives its type, its default and an example, so this page does not list them. The scheduler has its own constants in `SchedulerOption`.

## Setting an option

`setOption` sets an option. The value has the Java type that the Javadoc of the constant names, and the add-on converts it for the library:

```java
FullCalendar calendar = new FullCalendar();

calendar.setOption(Option.FIRST_DAY, DayOfWeek.MONDAY);
calendar.setOption(Option.WEEK_NUMBERS, true);
calendar.setOption(Option.SLOT_DURATION, Duration.ofMinutes(15));
```

`getOption` returns the value that was set, as an `Optional`. `getOptionOrDefault` returns the value, or the given default when the option is not set:

```java
Optional<DayOfWeek> firstDay = calendar.getOption(Option.FIRST_DAY);
boolean weekNumbers = calendar.getOptionOrDefault(Option.WEEK_NUMBERS, false);
```

Both return only what was set through the option API. This includes the options the add-on sets itself, such as `Option.EDITABLE`. They do not return the default of the library, nor a value from the initial options of the constructor.

> **Note:** `getOptionOrDefault` was added in 7.3.

## When a change takes effect

On an attached calendar, a change takes effect at once. These are the exceptions:

- `Option.NOW` has no effect, not even after a detach and attach. Set it before the first attach.
- `Option.INITIAL_DATE` and `Option.INITIAL_VIEW` have no effect. Use `gotoDate` and `changeView` instead.
- The `*_DID_MOUNT` options only apply to newly rendered elements, for example after navigating to another view or period. Existing elements are not updated.
- A few options take effect later, for example `Option.SCROLL_TIME` from the next change of the date range. The Javadoc of the option says when.

## Removing an option

`removeOption` removes an option. `setOption(option, null)` does the same:

```java
calendar.setOption(Option.WEEKENDS, false); // hides the weekends
calendar.removeOption(Option.WEEKENDS);     // shows them again
```

The calendar then behaves as if the option had never been set. The add-on's own value applies again, for example `true` for `Option.EDITABLE`, or else the value from the initial options of the constructor. If there is neither, the default of the library applies.

A removed `Option.HEIGHT` gets the height that was last set with `setHeight`, `setHeightFull` or `setSizeUndefined`.

> **Note:** 7.x has no `removeOption`. In 7.x, `setOption(option, null)` passes `null` on to the library as the value of the option. The library may treat this differently from an option that is not set.

## Options without a constant

An option that has no constant, for example an option of a custom view, is set with its name as a string:

```java
calendar.setOption("myCustomViewOption", 3);
Optional<Integer> value = calendar.getOption("myCustomViewOption");
```

The add-on passes the value on as it is and does not check it. A constant, where one exists, is the safer choice.

## Initial options

The constructor `FullCalendar(ObjectNode)` takes options as JSON, with the option names of the library as keys. The calendar is created with them, before any `setOption` call:

```java
import tools.jackson.databind.node.ObjectNode;
import org.vaadin.stefan.fullcalendar.JsonFactory;

// ...

ObjectNode initialOptions = JsonFactory.createObject();
initialOptions.put("weekNumbers", true);
initialOptions.put("navLinks", true);
initialOptions.put("selectable", true);

FullCalendar calendar = new FullCalendar(initialOptions);
```

A `setOption` with the same option overrides the initial value.

The keys `plugins` and `locales` are always set by the add-on, so values for them have no effect. The Javadoc of the constructor describes the details.

## View-specific options

`setViewSpecificOption` sets an option for one view type only. The value overrides the general value of the option while that view is shown. Other views are not affected:

```java
// at most 3 rows of entries per day, only in the month view
calendar.setViewSpecificOption(CalendarViewImpl.DAY_GRID_MONTH, Option.DAY_MAX_ENTRY_ROWS, 3);

// 30-minute slots in all time grid views
calendar.setViewSpecificOption("timeGrid", Option.SLOT_DURATION, Duration.ofMinutes(30));
```

The view type is a `CalendarView` or the name of the view in the library, such as `"dayGridMonth"` or `"listWeek"`. A name can also cover several views, for example `"timeGrid"` for the time grid week and day views.

`setViewSpecificOptions` sets several options for one view type at once. Its keys are the option names of the library:

```java
calendar.setViewSpecificOptions("listWeek", Map.of(
        "noEventsText", "No entries this week"));
```

A `null` value removes the option from the view type.

View-specific options of the initial options and those set with `setViewSpecificOption` apply together. For the same option of the same view, the value set with `setViewSpecificOption` wins.

> **Note:** In 7.x, a view that has both keeps only one of the two values.

## Calendar size

The calendar fills the height of its parent by default, as after `setHeightFull()`. `setHeight`, `setWidth`, `setSizeFull` and the other size methods of Vaadin work as on any other component.

The library can also size the calendar itself, with `Option.CONTENT_HEIGHT` (the height of the view area) or `Option.ASPECT_RATIO` (the ratio of width to height). Both apply only while the calendar has no height, so remove it first:

```java
calendar.setHeight(null);
calendar.setOption(Option.ASPECT_RATIO, 1.5);
```

If the initial options of the constructor contain a height, the calendar keeps that height after `setHeight(null)`.

The [sizing docs of the library](https://fullcalendar.io/docs/sizing) describe how these options work together.

## Business hours

`Option.BUSINESS_HOURS` marks the hours in which someone is available. The calendar shows the time outside of them grayed out. Without this option, nothing is grayed out.

```java
// Monday to Friday, 9:00 to 17:00
calendar.setOption(Option.BUSINESS_HOURS,
        BusinessHours.businessWeek().start(LocalTime.of(9, 0)).end(LocalTime.of(17, 0)));
```

Several `BusinessHours` give different hours for different days:

```java
calendar.setOption(Option.BUSINESS_HOURS, new BusinessHours[] {
        BusinessHours.businessWeek().start(9).end(17),
        BusinessHours.of(DayOfWeek.SATURDAY).start(10).end(14)
});
```

`BusinessHours.allDays()` covers every day of the week. Without a start, the hours begin at 0:00. Without an end, they last until midnight.

## The "+N more" link

When a day has more entries than its row limit allows, the calendar shows a "+N more" link instead of the rest. `Option.DAY_MAX_ENTRY_ROWS` is one way to set that limit.

`Option.MORE_LINK_CLICK` sets what happens when the user clicks it:

```java
// go to the day view (the default is a popover with the hidden entries)
calendar.setOption(Option.MORE_LINK_CLICK, FullCalendar.MoreLinkClickAction.DAY);
```

`MoreLinkClickAction.WEEK` goes to the week view. `MoreLinkClickAction.NOTHING` leaves the click to your own code. `addMoreLinkClickedListener` receives the click, whatever the value of the option is.
