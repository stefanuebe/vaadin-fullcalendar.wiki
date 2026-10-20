The calendar shows its entries in a view, such as a month grid, a week with time slots or a list. A view shows one interval at a time, for example one month or one week. This page explains how to move between intervals, how to switch views, how to show the current interval in your own components and how to limit the dates the user can reach.

The calendar has no buttons for this. You build them with Vaadin components and call the methods of the calendar.

## Navigating

These methods move the calendar to another interval:

```java
Button previous = new Button("Previous", e -> calendar.previous());
Button today = new Button("Today", e -> calendar.today());
Button next = new Button("Next", e -> calendar.next());
```

- `previous()` and `next()` move by one interval, for example by one month in a month view.
- `today()` moves to the interval that contains today.
- `gotoDate(LocalDate)` moves to the interval that contains the given date, for example `calendar.gotoDate(LocalDate.of(2025, 10, 15))` to October 2025 in a month view.

The interval the calendar starts with is set with `options().setInitialDate(…)`. Without it, the calendar starts with the interval that contains today. The option has no effect after the calendar is shown. [When a change takes effect](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#when-a-change-takes-effect) explains the alternatives.

## Switching views

`changeView` switches to another view:

```java
Button month = new Button("Month", e -> calendar.changeView(CalendarViewImpl.DAY_GRID_MONTH));
Button week = new Button("Week", e -> calendar.changeView(CalendarViewImpl.TIME_GRID_WEEK));
Button day = new Button("Day", e -> calendar.changeView(CalendarViewImpl.TIME_GRID_DAY));
```

`CalendarViewImpl` lists the built-in views. A custom view, which is a view type you define yourself, must be registered before the calendar is attached, for example with `setCustomCalendarViews`. Otherwise `changeView` throws an `IllegalArgumentException`.

The view the calendar starts with is set with `options().setInitialView(…)`. Without it, the calendar starts with the month view. Like the initial date, the option has no effect after the calendar is shown.

A listener added with `addViewChangedListener` is called when the calendar has rendered its first view, and again after each view change. To react to the shown dates, use the `DatesRenderedEvent` described below.

## Showing the current interval

A label such as "October 2025" next to your buttons tells the user what the calendar shows. The calendar fires a `DatesRenderedEvent` when it has rendered its first interval, and again after each navigation and each switch of the view:

```java
Span intervalLabel = new Span();

calendar.addDatesRenderedListener(event -> {
    LocalDate intervalStart = event.getIntervalStart();
    intervalLabel.setText(intervalStart.format(DateTimeFormatter.ofPattern("MMMM yyyy", Locale.ENGLISH)));
});
```

The event has these dates:

- `getIntervalStart()` and `getIntervalEnd()` are the interval, for example the first day of the month and the first day of the next month. The end is exclusive.
- `getStart()` is the first shown date, and `getEnd()` is the day after the last shown date. In a month view, they often lie in the previous and the next month.
- `getCalendarView()` returns the view the dates belong to, as an `Optional`. A label can use it to choose a format, such as "October 2025" for a month view and "13 – 19 October 2025" for a week view.

The calendar also keeps the interval of the last `DatesRenderedEvent`. `getCurrentIntervalStart()` and `getCurrentIntervalEnd()` return it. Right after a call to `next()` or another navigation method, they still return the previous interval, because the new one arrives with the next `DatesRenderedEvent`.

## Restricting navigation

The valid range limits the dates the user can navigate to. Dates outside it are grayed out, and entries cannot be dragged or resized into them.

The end of the range is exclusive. For a range with one open end, use `DateRange.withOpenEnd` or `DateRange.withOpenStart`:

```java
// only 2025
calendar.options().setValidRange(new DateRange(LocalDate.of(2025, 1, 1), LocalDate.of(2026, 1, 1)));

// nothing before today
calendar.options().setValidRange(DateRange.withOpenEnd(LocalDate.now()));

// nothing from 2026 on
calendar.options().setValidRange(DateRange.withOpenStart(LocalDate.of(2026, 1, 1)));

// no restriction
calendar.options().setValidRange(null);
```

Your own buttons stay enabled at the end of the range. To disable the next button from the first example, compare the interval with the range each time the calendar shows new dates:

```java
LocalDate rangeEnd = LocalDate.of(2026, 1, 1); // the end of the "only 2025" range above

calendar.addDatesRenderedListener(event -> next.setEnabled(event.getIntervalEnd().isBefore(rangeEnd)));
```
