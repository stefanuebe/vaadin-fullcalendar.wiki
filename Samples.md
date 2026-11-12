This page contains some samples to get you started with the FullCalendar addon. The samples are always based on the
latest version of the addon.

Some samples use an in-memory entry provider when modifying the calendar data to keep things simple. You may
need to adapt those parts, if you use a different entry provider.

Also we tried to keep things short. So you may see variables like `calendar`, `entry` or `entryProvider`
without any declaration. In those cases these represent the basic types `FullCalendar`, `Entry` or `EntryProvider`.

If you find an outdated sample, please create an issue for that.

## Creating a basic calendar instance and add an entry

The FullCalendar is a normal Vaadin component, that can be added to your view as any other component. By default it uses
an eager loading in memory entry provider, with which you simply can add, update or remove calendar entries.

```java
// Create a new calendar instance and attach it to our layout
FullCalendar calendar = new FullCalendar();
calendar.setSizeFull();
container.add(calendar);

// Create an initial sample entry
Entry entry = new Entry();
entry.setTitle("Some event");
entry.setColor("#ff3333");

// the given times will be interpreted as utc based - useful when the times are fetched from your database
entry.setStart(LocalDate.now().withDayOfMonth(3).atTime(10, 0));
entry.setEnd(entry.getStart().plusHours(2));

// By default the calendar uses an in-memory entry provider, which works like Vaadin's ListDataProvider.
calendar.getEntryProvider().asInMemory().getItems().add(entry); // getItems().addAll(…) adds several entries
```
