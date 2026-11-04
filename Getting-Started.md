FullCalendar for Flow brings the FullCalendar JavaScript library to Vaadin as a Java component. This guide shows how to add the add-on to your project and build a first calendar that shows one entry, sets a few options and has buttons to navigate.

> **Note:** The FullCalendar library calls the items of a calendar, such as a meeting, "events". The add-on says "entry", so the term does not clash with the component events of Vaadin. Method names say "entry" where the library says "event". For example, `setEntryOverlap` sets the library option `eventOverlap`. See the [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary#entry).

## Requirements

- **Version 8.x**: Vaadin 25.3+ / Java 21+
- **Version 7.x**: Vaadin 25+ / Java 21+
- **Version 6.x**: Vaadin 14-24 / Java 11+

## Maven dependency

Add the Vaadin Directory repository to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>vaadin-addons</id>
        <url>https://maven.vaadin.com/vaadin-addons</url>
    </repository>
</repositories>
```

Add the core dependency:

```xml
<dependency>
    <groupId>org.vaadin.stefan</groupId>
    <artifactId>fullcalendar2</artifactId>
    <version>8.0.0</version>
</dependency>
```

### Scheduler extension (optional)

The Scheduler extension adds resource views. Resource views show entries per resource, such as a room or a person. The timeline views are among them. If you need them, add:

```xml
<dependency>
    <groupId>org.vaadin.stefan</groupId>
    <artifactId>fullcalendar2-scheduler</artifactId>
    <version>8.0.0</version>
</dependency>
```

> **Note:** Commercial use of the Scheduler extension needs a separate [license](https://fullcalendar.io/pricing) from FullCalendar LLC. It is free for open source projects under the AGPLv3 and for non-commercial use. The MIT license of the add-on covers only the code of the add-on. See [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license) for details.

## Your first calendar

The following view creates a calendar, sets some of its options, gives it one entry and adds the calendar to the view:

```java
import com.vaadin.flow.component.orderedlayout.VerticalLayout;
import com.vaadin.flow.router.Route;
import org.vaadin.stefan.fullcalendar.CalendarViewImpl;
import org.vaadin.stefan.fullcalendar.Entry;
import org.vaadin.stefan.fullcalendar.FullCalendar;
import org.vaadin.stefan.fullcalendar.FullCalendarOptions;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Locale;

@Route("calendar")
public class MyCalendarView extends VerticalLayout {

    public MyCalendarView() {
        setSizeFull();

        FullCalendar calendar = new FullCalendar();
        calendar.setSizeFull();

        FullCalendarOptions options = calendar.options();
        options.setInitialView(CalendarViewImpl.TIME_GRID_WEEK);
        options.setLocale(Locale.US);
        options.setFirstDay(DayOfWeek.MONDAY);

        Entry entry = new Entry();
        entry.setTitle("My Entry");
        entry.setStart(LocalDate.now().atTime(10, 0));
        entry.setEnd(LocalDate.now().atTime(12, 0));

        calendar.getEntryProvider().asInMemory().setItems(entry);

        add(calendar);
    }
}
```

Start the application and open `/calendar` in the browser. The calendar opens in the week view, uses US English for labels and date formats and starts the week on Monday. The entry shows up today from 10:00 to 12:00.

A new calendar gets its entries from an in-memory entry provider, which holds a list of entries. `getEntryProvider().asInMemory().setItems(…)` sets this list, like `setItems` of a Vaadin `Grid`. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) describes the in-memory entry provider and how to load entries from a backend instead.

### Setting options

Most settings, such as the view the calendar starts with, the locale or the first day of the week, are options of the FullCalendar library. `calendar.options()` returns an object with a setter and a getter for each option. The Javadoc of each setter describes its option. [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration) explains how the options work.

### Navigating

By default the add-on hides the built-in toolbar with the intention to control it using Vaadin components.

Add these lines to the previous example to create a small toolbar above the calendar:

```java
Button previous = new Button("Previous", e -> calendar.previous());
Button today = new Button("Today", e -> calendar.today());
Button next = new Button("Next", e -> calendar.next());
Button month = new Button("Month", e -> calendar.changeView(CalendarViewImpl.DAY_GRID_MONTH));
Button week = new Button("Week", e -> calendar.changeView(CalendarViewImpl.TIME_GRID_WEEK));

addComponentAsFirst(new HorizontalLayout(previous, today, next, month, week));
```

The lines go at the end of the constructor and need imports for `Button` and `HorizontalLayout`.

- `previous()` and `next()` switch the shown interval, for instance to the previous or next month.
- `today()` moves to the interval that contains today.
- `changeView(…)` switches to another view. `CalendarViewImpl` lists the built-in views.

The initial view set with `options.setInitialView(…)` applies only when the calendar is shown for the first time.

[Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation) describes more ways to navigate and how to show the current interval in a label, such as "October 2025".

## Next steps

[Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features) gives an overview of what the add-on can do. The topic pages describe each area in detail:

- [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration): the options of the calendar, such as the locale, the time zone and business hours
- [Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation): switching views, moving between dates and custom views
- [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries): creating and changing entries and their properties
- [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers): where the calendar gets its entries from
- [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners): reacting to clicks, selections, drag and drop and navigation
- [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes): the look of the calendar

The [FAQ](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FAQ) answers common questions and helps with troubleshooting. The [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary) explains the terms the add-on uses.
