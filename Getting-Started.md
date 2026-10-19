This guide adds FullCalendar for Flow to your project and shows a first calendar.

## Requirements

- **Version 8.x**: Vaadin 25.3+ / Java 21+
- **Version 7.x**: Vaadin 25+ / Java 21+
- **Version 6.x**: Vaadin 14-24 / Java 11+

## Maven Dependency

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

### Scheduler Extension (Optional)

If you need resource views, such as the timeline and the vertical resource views, add the Scheduler extension:

```xml
<dependency>
    <groupId>org.vaadin.stefan</groupId>
    <artifactId>fullcalendar2-scheduler</artifactId>
    <version>8.0.0</version>
</dependency>
```

> **Note:** The Scheduler extension requires a separate [commercial license](https://fullcalendar.io/pricing) from FullCalendar LLC for production use. The MIT license of the add-on only covers the Java integration code. See [Scheduler license](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-license) for details.

## Your First Calendar

Create a calendar, configure it and add it to a view:

```java
import com.vaadin.flow.component.orderedlayout.VerticalLayout;
import com.vaadin.flow.router.Route;
import org.vaadin.stefan.fullcalendar.CalendarViewImpl;
import org.vaadin.stefan.fullcalendar.Entry;
import org.vaadin.stefan.fullcalendar.FullCalendar;
import org.vaadin.stefan.fullcalendar.Option;

import java.time.DayOfWeek;
import java.time.LocalDate;
import java.util.Locale;

@Route("calendar")
public class MyCalendarView extends VerticalLayout {

    public MyCalendarView() {
        setSizeFull();

        FullCalendar calendar = new FullCalendar();
        calendar.setSizeFull();

        // Configure the calendar through options
        calendar.setOption(Option.INITIAL_VIEW, CalendarViewImpl.TIME_GRID_WEEK);
        calendar.setOption(Option.LOCALE, Locale.US);
        calendar.setOption(Option.FIRST_DAY, DayOfWeek.MONDAY);

        // Create and add an entry
        Entry entry = new Entry();
        entry.setTitle("My Entry");
        entry.setStart(LocalDate.now().atTime(10, 0));
        entry.setEnd(LocalDate.now().atTime(12, 0));

        calendar.getEntryProvider().asInMemory().addEntry(entry);

        add(calendar);
    }
}
```

The calendar opens in the week view, uses US English for labels and date formats and starts the week on Monday. The entry shows up today from 10:00 to 12:00.

### Options

Most of the calendar is configured through the options of the `Option` enum, set with `setOption`. The Javadoc of `Option` describes each option. [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration) shows how the option API works.

> **Note:** `INITIAL_VIEW` has no effect once the calendar is attached. Use `calendar.changeView(CalendarViewImpl.DAY_GRID_MONTH)` to switch the view later.

### Entries

An entry is a single item on the calendar, such as a meeting. The FullCalendar library calls it an "event". The add-on says "entry", so the term does not clash with the component events of Vaadin. Methods follow this. `options().setEntryOverlap`, for example, sets the library option `eventOverlap`. See the [Glossary](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Glossary#entry).

A new calendar keeps its entries in an in-memory entry provider, similar to the `ListDataProvider` of a Vaadin `Grid`. `asInMemory()` gives access to it to add and remove entries. After changing an entry, for example its title, call `refreshItem(entry)` on the entry provider, so the calendar shows the change.

For entries from a backend, `EntryProvider.fromCallbacks` (package `org.vaadin.stefan.fullcalendar.dataprovider`) creates an entry provider that loads only the entries of the shown period:

```java
calendar.setEntryProvider(EntryProvider.fromCallbacks(
        query -> backend.streamEntries(query),
        entryId -> backend.getEntry(entryId).orElse(null)));
```

The `query` holds the start and end of the shown period, and the first callback returns the entries in it as a stream.

The [entry provider samples](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Samples#entry-providers) show both kinds in detail.

## Next Steps

- Check the [Samples](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Samples) for more code examples
- Review [Features](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Features) for a full feature overview
- See the [FAQ](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FAQ) for common questions and troubleshooting
