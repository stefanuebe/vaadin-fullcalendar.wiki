## Entry Provider and old CRUD operations

4.1's most important change is the introduction of `EntryProvider`. The direct entry CRUD API on `FullCalendar` is deprecated; use an `EntryProvider` instead.

```java
// Old (4.0)
calendar.addEntry(entry);
calendar.removeEntry(entry);
calendar.getEntries();
```

```java
// New (4.1) — eager in-memory variant (same behavior as before 4.1)
EagerInMemoryEntryProvider<Entry> provider = new EagerInMemoryEntryProvider<>();
calendar.setEntryProvider(provider);

provider.addEntry(entry);
provider.removeEntry(entry);
provider.getEntries();
```

By default the `FullCalendar` still uses an `EagerInMemoryEntryProvider`, so the old behavior is preserved if you do not explicitly set a provider. The old CRUD API on `FullCalendar` keeps working but is marked `@Deprecated`.

## Recommended: lazy or callback variant

For larger data sets, we recommend switching to `LazyInMemoryEntryProvider` or a callback-based provider:

```java
// Callback variant — backend fetches entries on demand per time range
CallbackEntryProvider<Entry> provider = EntryProvider.fromCallbacks(
    query -> myRepository.findByRange(query.getStart(), query.getEnd()).stream(),
    id -> myRepository.findById(id).orElse(null)
);
calendar.setEntryProvider(provider);
```

See the [FullCalendar Examples wiki page](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FullCalendar-Examples#entry-providers) for complete code samples of each variant.

> **Note:** `EagerInMemoryEntryProvider` was removed in v6.0. If you skip v5.x and jump to 6.x, see the [4.1 → 6.0 guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-4.1-to-6.0) for the replacement (`InMemoryEntryProvider`, now lazy-only).
