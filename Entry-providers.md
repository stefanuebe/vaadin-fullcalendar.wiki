An entry provider is the server-side source of a calendar's entries. Whenever the calendar shows a period, the client asks the entry provider for the entries of that period and around it, and only those are sent to the browser. This page explains:

- the in-memory entry provider, which a new calendar uses
- an entry provider that loads its entries from your backend with callbacks
- filtering a stream of entries by the shown period with `applyFilter`
- your own entry provider class
- the prefetch mode, which is on by default and also loads entries before and after the shown period

Which entry provider to use depends on where the entries are and how many there are:

- All entries of a calendar fit into the server memory, with one copy for each session: the [in-memory entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#in-memory-entry-provider).
- The entries are in a database or another backend and are too many to keep in memory: the [callback entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#callback-entry-provider).
- You need your own logic, for example a cache in front of the backend, or reacting when in-memory entries change: a [custom entry provider](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#custom-entry-provider).

The classes are in the package `org.vaadin.stefan.fullcalendar.dataprovider`. [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) describes the properties of an entry and how to add, update and remove single entries. In the samples, `backend` and `EntryService` stand for your own backend classes.

`FullCalendarScheduler` uses the same entry providers, also for resource entries (`ResourceEntry`).

## In-memory entry provider

A new calendar keeps its entries in an `InMemoryEntryProvider`, similar to the `ListDataProvider` of a Vaadin `Grid`. `asInMemory()` gives access to it:

```java
FullCalendar calendar = new FullCalendar();

Entry entry = new Entry();
entry.setTitle("Team meeting");
entry.setStart(LocalDateTime.of(2025, 10, 15, 10, 0));
entry.setEnd(LocalDateTime.of(2025, 10, 15, 11, 0));

calendar.getEntryProvider().asInMemory().addEntry(entry);
```

- The entry provider holds all its entries on the server, but sends only the entries of the fetched period to the client. That is the shown period, widened by the [prefetch mode](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#prefetch-mode).
- It registers an entry by its id. Adding an entry whose id is already registered does nothing.
- `asInMemory()` throws a `ClassCastException` when the calendar uses another kind of entry provider. `calendar.isInMemoryEntryProvider()` tells whether the calendar's entry provider is an in-memory one.

Adding and removing entries changes only the entry provider. To show the change, call the entry provider's methods:

- After adding or removing entries, call `refreshAll()`, so the calendar loads its entries again. Before the calendar is shown for the first time, the call is not needed.
- After changing an entry that is already shown, such as its title or times, call `refreshItem(entry)`. The client then fetches the whole shown period again, because the library cannot reload a single entry. This applies to every entry provider.

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#updating-and-removing-entries) shows adding, updating and removing in detail.

To start with a set of entries, create the entry provider from them and set it on the calendar:

```java
import org.vaadin.stefan.fullcalendar.dataprovider.EntryProvider;
import org.vaadin.stefan.fullcalendar.dataprovider.InMemoryEntryProvider;

List<Entry> entries = backend.loadEntries();

InMemoryEntryProvider<Entry> entryProvider = EntryProvider.inMemoryFrom(entries);
calendar.setEntryProvider(entryProvider);
```

- `inMemoryFrom` copies the given entries. It does not keep the list as its backing collection and never modifies it. Later changes to the list do not reach the calendar.
- `inMemoryFrom` also takes the entries as varargs. `EntryProvider.emptyInMemory()` creates an empty one.

## Callback entry provider

For entries from a backend, `EntryProvider.fromCallbacks` creates a `CallbackEntryProvider`. It holds no entries itself. Each time the client needs entries, the entry provider calls your callbacks:

```java
import org.vaadin.stefan.fullcalendar.dataprovider.CallbackEntryProvider;

CallbackEntryProvider<Entry> entryProvider = EntryProvider.fromCallbacks(
        query -> backend.streamEntries(query.getStart(), query.getEnd()),
        entryId -> backend.getEntry(entryId).orElse(null));

calendar.setEntryProvider(entryProvider);
```

- The first callback receives an `EntryQuery` and returns the entries of its period as a stream. The calendar calls it with the start and end of the shown period. With the prefetch mode, the query also covers some time before and after the shown period, see [Prefetch mode](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#prefetch-mode).
- `query.getStart()` and `query.getEnd()` are `LocalDateTime` values in UTC, like the start and end of an entry. The end is exclusive. See [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#time-zone).
- The second callback returns the entry with the given id, or `null` when there is none. The calendar uses it for `refreshItem(entry)`.
- `fromCallbacks` throws a `NullPointerException` when a callback is `null`.

Your backend stores the entries and handles every change to them. After a change, call `refreshAll()` on the entry provider, so the client fetches the shown period again:

```java
backend.save(entry);
entryProvider.refreshAll();
```

Changes the user makes in the browser, such as dragging or resizing an entry, arrive as server-side events, see [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners). In the listener, apply the change to the entry with `applyChangesOnEntry()`, save it to your backend, then call `refreshItem(entry)`.

`refreshItem(entry)` asks the second callback for the entry and only refreshes the client when it returns one.

## Filtering entries with `applyFilter`

`EntryQuery.applyFilter` filters a stream of entries by the query. It is meant for backends that cannot filter by time themselves:

```java
CallbackEntryProvider<Entry> entryProvider = EntryProvider.fromCallbacks(
        query -> query.applyFilter(backend.streamAllEntries()),
        entryId -> backend.getEntry(entryId).orElse(null));
```

- An entry is kept when it lies inside the period or crosses its start or end.
- A recurring entry is kept when its recurrence may cover the period. Without a recurring end date, it is kept for every later period. Without a recurring start date, it is kept for every earlier period.
- The query also has `getAllDay()`. The calendar always queries with `EntryQuery.AllDay.BOTH`, so `applyFilter` keeps all-day and timed entries alike.

The in-memory entry provider uses the same filter.

## Custom entry provider

For your own logic, for example a cache in front of the backend, write your own entry provider class. Extend `AbstractEntryProvider` and implement `fetch` and `fetchById`:

```java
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
- `AbstractEntryProvider` implements `refreshAll()` and `refreshItem(entry)`. They fire the events the calendar listens to, so the client fetches the entries again.
- Create one instance per calendar. Setting it on a second calendar throws an `UnsupportedOperationException`. After `setEntryProvider` has replaced it on its calendar, it can be set on another calendar.

To keep the entries in memory and react when entries are added, updated or removed, extend `InMemoryEntryProvider` instead. It calls a hook for each entry:

- `addEntry` and `addEntries` call `onEntryAdd`.
- `removeEntry`, `removeEntries` and `removeAllEntries` call `onEntryRemove`.
- `updateEntries` calls `onEntryUpdate`.

The hooks are protected and do nothing by default. In 7.x, `onEntryUpdate` is public.

`updateEntries` is the bulk counterpart of `refreshItem(entry)`. It skips entries this entry provider does not hold or the client has not received yet. It neither refreshes them nor calls `onEntryUpdate` for them.

`EntryProvider` is the interface behind all of these. Implementing it directly also means implementing the refresh methods, the listener registration and `setCalendar`, which `AbstractEntryProvider` already does.

## Prefetch mode

When the calendar moves to the next or previous period, the client fetches the entries of the new period. Until they arrive, the calendar shows the new period without entries, and its cells change their size when the entries come in.

To avoid this, the prefetch mode widens each fetch by one unit of the view on each side, for example by one month in a month view. On a move to the next or previous period, the calendar shows the prefetched entries of the new period at once. At the same time, the client fetches the new period, widened the same way. The result of that fetch replaces the prefetched entries, so the shown entries are up to date. The client does not keep prefetched entries beyond the next fetch.

The unit depends on the view, see [Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation). The fetch grows by:

- one day on each side in views that show one day or a number of days, such as `CalendarViewImpl.TIME_GRID_DAY`
- one month on each side in month views, such as `CalendarViewImpl.DAY_GRID_MONTH`
- one year on each side in year views, such as `CalendarViewImpl.MULTI_MONTH`

In a view that shows exactly one day, one month or one year, this covers the whole previous and next period. A view that shows three days, for example, gets only one extra day on each side.

Week views get no prefetch, even though the prefetch mode is on by default. They fetch only the shown period, as if the prefetch mode were off. The same applies to a custom view whose duration is set in weeks, such as `CalendarDuration.ofWeeks(2)`. A duration set in days, such as `CalendarDuration.ofDays(14)`, uses the unit day, even when the duration is a whole number of weeks. When the client cannot determine the unit, it logs a warning in the browser console and also fetches only the shown period.

The prefetch mode is on by default. It widens each fetch, so more entries travel between server and client. If that is a problem, for example with slow connections or a large number of entries, switch it off:

```java
calendar.setPrefetchEnabled(false);
```
