The calendar shows its entries in a view, such as a month grid, a week with time slots or a list. A view shows one interval at a time, for example one month or one week. This page explains how to:

- move between intervals
- switch views
- show the current interval in your own components
- limit the dates the user can reach
- define your own views

By default the add-on hides the built-in toolbar with the intention to control it using Vaadin components. You build these controls with Vaadin components, and they call the methods of the calendar. [Native toolbar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-toolbar) explains how to show the built-in toolbar instead.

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

You can set the initial period to be shown with the `options().setInitialDate(…)` option. Please note that it only affects the calendar before attachment.

## Switching views

`changeView` switches to another view:

```java
Button month = new Button("Month", e -> calendar.changeView(CalendarViewImpl.DAY_GRID_MONTH));
Button week = new Button("Week", e -> calendar.changeView(CalendarViewImpl.TIME_GRID_WEEK));
Button day = new Button("Day", e -> calendar.changeView(CalendarViewImpl.TIME_GRID_DAY));
```

`CalendarViewImpl` lists the built-in views. To define your own view, see [Custom views](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#custom-views).

You can set the initial view with the `options().setInitialView(…)` option. Without it, the calendar shows the month view. Like the initial date, it only affects the calendar before attachment.

The add-on provides an event to listen to view switches. You can add it with `addViewChangedListener`. The event provides information about the new view when the view is changed. The event is also fired when the calendar has rendered its first view.

This example disables the button of the shown view:

```java
calendar.addViewChangedListener(event -> {
    CalendarView view = event.getCalendarView().orElse(null);
    month.setEnabled(view != CalendarViewImpl.DAY_GRID_MONTH);
    week.setEnabled(view != CalendarViewImpl.TIME_GRID_WEEK);
    day.setEnabled(view != CalendarViewImpl.TIME_GRID_DAY);
});
```

To react to the shown dates, use the `DatesRenderedEvent` described in [Showing the current interval](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#showing-the-current-interval).

## Showing the current interval

A label such as "October 2025" next to your buttons tells the user what the calendar shows. The calendar fires a `DatesRenderedEvent` when it has rendered its first interval, and again after each navigation and each view switch:

```java
Span intervalLabel = new Span();

calendar.addDatesRenderedListener(event -> {
    LocalDate intervalStart = event.getIntervalStart();
    intervalLabel.setText(intervalStart.format(DateTimeFormatter.ofPattern("MMMM yyyy", Locale.ENGLISH)));
});
```

The event provides these dates:

- `getIntervalStart()` and `getIntervalEnd()` return the interval, for example the first day of the month and the first day of the next month. The end is exclusive.
- `getStart()` is the first shown date, and `getEnd()` is the day after the last shown date. In a month view, they often lie in the previous and the next month.
- `getCalendarView()` returns the view the dates belong to, as an `Optional`. A label can use it to choose a format, such as "October 2025" for a month view and "13 – 19 October 2025" for a week view.

The calendar also keeps the interval of the last `DatesRenderedEvent`:

- `getCurrentIntervalStart()` and `getCurrentIntervalEnd()` return it.
- Right after a call to `next()` or another navigation method, they still return the interval shown before.
- They return the new interval once the next `DatesRenderedEvent` has arrived.

## Restricting navigation

The [valid range](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#valid-range), set with `options().setValidRange(…)`, limits the dates the user can navigate to. Dates outside it are grayed out, and entries cannot be dragged or resized into them. The end of the range is exclusive.

For a range with one open end, use `DateRange.withOpenEnd` or `DateRange.withOpenStart`:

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

The calendar does not disable your own buttons at the end of the range. To disable the next button from [Navigating](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#navigating), compare the end of the interval with the end of the range each time the calendar shows new dates:

```java
LocalDate rangeEnd = LocalDate.of(2026, 1, 1); // the end of the "only 2025" range above

calendar.addDatesRenderedListener(event -> next.setEnabled(event.getIntervalEnd().isBefore(rangeEnd)));
```

## Custom views

A custom view is a view type you define yourself, based on a built-in type, for example a time grid that only shows four days.

To create a custom view, you simply need to implement `CustomCalendarView` and implement the following methods:

- `getClientSideValue()` returns the name the library uses for the view.
- `getViewSettings()` returns the options of the view as JSON, like the [initial options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#options-in-the-constructor) you pass to the constructor of the calendar. The keys are the option names of the library:
  - `type` names the built-in type the view is based on.
  - Other options configure the view, for example `duration` sets how much time it shows.

```java
import tools.jackson.databind.node.ObjectNode;
import org.vaadin.stefan.fullcalendar.CustomCalendarView;
import org.vaadin.stefan.fullcalendar.JsonFactory;

public class FourDayView implements CustomCalendarView {

    @Override
    public String getClientSideValue() {
        return "timeGridFourDay";
    }

    @Override
    public ObjectNode getViewSettings() {
        // JsonFactory is the add-on's helper to create JSON nodes
        ObjectNode duration = JsonFactory.createObject();
        duration.put("days", 4);

        ObjectNode options = JsonFactory.createObject();
        options.put("type", "timeGrid");
        options.set("duration", duration);
        return options;
    }
}
```

Register the view, then switch to it the same way as to a built-in view:

```java
FourDayView fourDays = new FourDayView();
calendar.setCustomCalendarViews(fourDays);

Button fourDaysButton = new Button("4 days", e -> calendar.changeView(fourDays));
```

- `setCustomCalendarViews` can be called only once, and only before the calendar is attached. Pass all custom views in that call. A second call, or a call after the calendar is attached, throws an `UnsupportedOperationException`.
- `changeView` with a view that is not registered throws an `IllegalArgumentException`.

The library documentation describes the options of a custom view: [Custom view with settings](https://fullcalendar.io/docs/custom-view-with-settings).
