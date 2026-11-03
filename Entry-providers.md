An entry provider is the server-side source of a calendar's entries. Whenever the calendar shows a period, the client asks the entry provider for the entries of that period, and only those are sent to the browser.

This page explains:

- how to set an entry provider on a calendar
- how to inform the client about changes
- the entry provider variants
- the prefetch mode

Which entry provider to use depends on where the entries are and how many there are:

| Entry provider | When to use |
|---|---|
| [In-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#in-memory-entry-provider) | All entries of a calendar fit into the server memory, keeping in mind that each session holds its own copy |
| [Callback entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#callback-entry-provider) | The entries are in a database or another backend and are too many to keep in memory |
| [Custom entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#custom-entry-provider) | You need your own logic, for example a cache in front of the backend |

In the samples on this page, `backend` and `EntryService` stand for your own backend code.

## Setting an entry provider

A new calendar starts with an [in-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#in-memory-entry-provider). `calendar.getEntryProvider()` returns the entry provider of a calendar.

To use another entry provider, create it and pass it to `calendar.setEntryProvider(…)`.

Create one entry provider instance per calendar. Setting it on a second calendar throws an `UnsupportedOperationException`. Once its calendar has received another entry provider, you can set it on a different calendar.

## Refreshing the calendar

Changes on the server, such as an added entry or a new title, reach the browser only when the calendar loads its entries again. Every entry provider has two methods that make it do so:

- `refreshAll()` tells the calendar that its entries have changed as a whole. Use it after adding or removing entries, or after changing many entries at once.
- `refreshItem(entry)` tells the calendar that one entry has changed, such as its title or times. At the end of the server round trip, the calendar looks the entry up by its id in the entry provider.

Both make the client fetch its entries again. `refreshItem` does so only when the entry provider finds the entry. Before the calendar is shown for the first time, neither call is needed.

The two methods differ when you call them several times in one server round trip. Each `refreshItem` call leads to its own fetch. Several `refreshAll()` calls in one round trip lead to a single fetch.

## In-memory entry provider

The `InMemoryEntryProvider` works like the `ListDataProvider` of a Vaadin `Grid`. It is backed by a collection of entries in memory. Changes to that collection are reflected by the entry provider when it gets refreshed.

To show entries, pass them with `setItems`. It takes a collection or varargs, replaces the entries of the entry provider and refreshes the calendar. `asInMemory()` gives access to the in-memory entry provider.

The entry provider keeps the collection you pass, not a copy. For varargs, it creates a list of its own. To add or remove entries later, pass your own modifiable collection, such as an `ArrayList`:

```java
FullCalendar calendar = new FullCalendar();

List<Entry> entries = new ArrayList<>(backend.loadEntries());
calendar.getEntryProvider().asInMemory().setItems(entries);
```

No two entries in the collection may share an id. If they do, the next fetch throws an `IllegalStateException`.

To add or remove entries, change that collection and call `refreshAll()`:

```java
Entry meeting = new Entry();
meeting.setTitle("Team meeting");
meeting.setStart(LocalDateTime.of(2025, 10, 15, 10, 0));
meeting.setEnd(LocalDateTime.of(2025, 10, 15, 11, 0));

Entry workshop = new Entry();
workshop.setTitle("Workshop");
workshop.setStart(LocalDateTime.of(2025, 10, 16, 9, 0));
workshop.setEnd(LocalDateTime.of(2025, 10, 16, 12, 0));

// entries: the list passed to setItems above
entries.add(meeting);
entries.add(workshop);
// cancelledId: the id of an entry your code removes
entries.removeIf(entry -> entry.getId().equals(cancelledId));

calendar.getEntryProvider().refreshAll();
```

- `asInMemory()` throws a `ClassCastException` when the calendar uses another kind of entry provider. `calendar.isInMemoryEntryProvider()` tells whether the calendar's entry provider is an in-memory one.
- To give a calendar a new in-memory entry provider, for example after it used another kind, create one with `EntryProvider.inMemoryFrom(entries)` or `EntryProvider.emptyInMemory()` and pass it to `calendar.setEntryProvider(…)`. Given a collection, `inMemoryFrom` keeps it, like `setItems`.

## Callback entry provider

For entries from a backend, `EntryProvider.fromCallbacks` creates a `CallbackEntryProvider`. It holds no entries itself. Each time the client needs entries, the entry provider calls the first callback. The second one looks up a single entry by its id:

```java
import org.vaadin.stefan.fullcalendar.dataprovider.CallbackEntryProvider;
import org.vaadin.stefan.fullcalendar.dataprovider.EntryProvider;

CallbackEntryProvider<Entry> entryProvider = EntryProvider.fromCallbacks(
        query -> backend.streamEntries(query.getStart(), query.getEnd()),
        entryId -> backend.getEntry(entryId).orElse(null));

calendar.setEntryProvider(entryProvider);
```

- The first callback receives an `EntryQuery` and returns the entries of its period as a stream. The query covers the shown period, widened by the prefetch mode, which is on by default. See [Prefetch mode](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#prefetch-mode).
- `query.getStart()` and `query.getEnd()` are `LocalDateTime` values in UTC, like the start and end of an entry. The end is exclusive. See [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone).
- The query also has `getAllDay()`. The calendar always queries with `EntryQuery.AllDay.BOTH`, so a callback does not need to check it.
- The second callback returns the entry with the given id, or `null` when there is none. The calendar uses it to look up the current state of an entry when you call `refreshItem(entry)`.
- `fromCallbacks` throws a `NullPointerException` when a callback is `null`.

Your backend stores the entries and handles every change to them. After the change, call the matching refresh method of the entry provider, see [Refreshing the calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#refreshing-the-calendar):

```java
backend.add(newEntry);
entryProvider.refreshAll();

backend.save(changedEntry);
entryProvider.refreshItem(changedEntry);
```

Changes the user makes in the browser, such as dragging an entry, arrive as server-side events, see [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners). Save such a change to your backend in the same way.

### Filtering entries with `applyFilter`

Some backends cannot filter their entries by time and return all of them. For this case, `EntryQuery` has the convenience method `applyFilter`. It filters a stream of entries in memory down to the queried period:

```java
CallbackEntryProvider<Entry> entryProvider = EntryProvider.fromCallbacks(
        query -> query.applyFilter(backend.streamAllEntries()),
        entryId -> backend.getEntry(entryId).orElse(null));
```

- An entry is kept when it overlaps the period. An entry without an end is kept for every period that ends after its start.
- A recurring entry is kept when its recurrence may cover the period. Without a recurring end date, it is kept for every later period. Without a recurring start date, it is kept for every earlier period.

## Custom entry provider

For custom logic that goes beyond a callback entry provider, for example a cache in front of the backend, we recommend implementing your own entry provider. For this, you need to extend `AbstractEntryProvider` and implement `fetch` and `fetchById`:

```java
import java.util.Optional;
import java.util.stream.Stream;

import org.vaadin.stefan.fullcalendar.dataprovider.AbstractEntryProvider;
import org.vaadin.stefan.fullcalendar.dataprovider.EntryQuery;

public class BackendEntryProvider extends AbstractEntryProvider<Entry> {

    private final EntryService service;

    public BackendEntryProvider(EntryService service) {
        this.service = service;
    }

    @Override
    public Stream<Entry> fetch(EntryQuery query) {
        return service.streamEntries(query.getStart(), query.getEnd());
    }

    @Override
    public Optional<Entry> fetchById(String id) {
        return service.getEntry(id);
    }
}
```

- `fetch` and `fetchById` work like the callbacks of the callback entry provider, except that `fetchById` returns an `Optional`.
- `AbstractEntryProvider` implements `refreshAll()` and `refreshItem(entry)`, so your class only provides the entries.

## Prefetch mode

When the calendar moves to the next or previous period, the client fetches the entries of the new period. Until they arrive, the calendar shows the new period without entries, and its cells change their size when the entries come in. The prefetch mode avoids this and is on by default.

It widens each fetch by one unit of the view on each side, for example by one month in a month view. On a move to the next or previous period, the calendar shows the prefetched entries of the new period at once. At the same time, the client fetches the new period, widened the same way. The result of that fetch replaces the prefetched entries, so the shown entries are up to date. The client does not keep prefetched entries beyond the next fetch.

The wider fetches send more entries between server and client. If that is a problem, for example with slow connections or a large number of entries, switch the prefetch mode off (`calendar.setPrefetchEnabled(false)`).

The unit depends on the view, see [Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation). The fetch grows by:

- one day on each side in views whose duration is set in days, such as `CalendarViewImpl.TIME_GRID_DAY`
- one month on each side in month views, such as `CalendarViewImpl.DAY_GRID_MONTH`
- one year on each side in year views, such as `CalendarViewImpl.MULTI_MONTH`

In a view that shows exactly one day, one month or one year, this covers the whole previous and next period. A view that shows three days, for example, gets only one extra day on each side.

Week views get no prefetch. They fetch only the shown period, as if the prefetch mode were off. The same applies to a custom view whose duration is set in weeks, such as `CalendarDuration.ofWeeks(2)`. A duration set in days, such as `CalendarDuration.ofDays(14)`, uses the unit day, even when it is a whole number of weeks.

When the client cannot determine the unit, it fetches only the shown period and logs a warning in the browser console.
