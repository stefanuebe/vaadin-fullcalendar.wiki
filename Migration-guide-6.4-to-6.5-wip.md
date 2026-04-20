> **Work in progress** — this page documents the in-development 6.5 release. On release, it will be renamed to `Migration-guide-6.4-to-6.5`.

This guide covers upgrading from v6.4.x to v6.5.0.

**What 6.5 is:** a **backport of the 7.2 feature set** to the v6 line (Vaadin 24 / Java 17 / elemental JSON). If you can move to Vaadin 25 / Java 21, upgrade to 7.2 instead — that's the forward line; 6.5 is for teams that need to stay on V24. 6.5 and 7.2 ship the same feature set; the choice is about platform, not functionality.

**Platform:** FullCalendar JS 6.1.20, Vaadin 24.9.x, Java 17, elemental JSON — same stack as 6.4.

**Source compatibility:** 6.5 is a minor release. Existing source compiles against 6.5 unchanged; all migration steps below are **optional** and deprecated API continues to work throughout 6.x.

**Binary compatibility (one caveat):** `Entry.setEditable(...)`'s JVM descriptor changed from `(Z)V` (primitive) to `(Ljava/lang/Boolean;)V` (boxed) as part of the fix for [#212](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-6.5-wip#per-entry-editable-default-no-longer-overrides-calendar-level-editable-false-212). Existing call sites that pass `true`/`false` continue to compile (Java auto-boxes at the call site). A downstream artifact that was compiled against 6.4 and runs unchanged on 6.5 would hit `NoSuchMethodError` on that single method — the normal "rebuild your app with the new addon on the classpath" flow avoids this. No other public method descriptors changed.

**Vocabulary used below:**
- *Start segment* — FullCalendar renders multi-day entries as one DOM element per day-cell; the "start segment" is the one rendered on the entry's first day.
- *`applyChangesOnEntry()`* — method on `EntryDataEvent` subclasses (drop/resize) that copies the client-side change onto the server-side `Entry`. Skipping this call is the trigger for auto-revert.

## Rolling back to 6.4 behaviour

Two new default-on behaviours landed in 6.5. The auto-revert change (#225) is the more behaviourally impactful one — see the upgrade-impact call-out under [#225](#new-auto-revert-for-unapplied-entry-changes-225) below. If you hit unexpected issues with either, switch them off in one place to get the 6.4 defaults back:

```java
calendar.setAutoProvideEntryIdOnClient(false);       // revert id propagation (#202)
calendar.setAutoRevertUnappliedEntryChanges(false);  // revert auto-revert (#225)
```

All other 6.5 changes are either opt-in (new API like `Option.INITIAL_VIEW`) or pure bug fixes (#212, #230, #231) — those have no runtime switch because reverting them would re-introduce the bug.

## New: Client-side entry IDs provided automatically (#202)

Enabled by default. Each rendered entry's start segment receives `id="entry-<entryId>"` on the DOM, so server-side components (e.g. `Popover`) can anchor via `document.getElementById`. See [Release notes 6.5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-6.5-wip#client-side-entry-ids-provided-automatically-202) for details.

No code changes required to benefit. To opt out:

```java
calendar.setAutoProvideEntryIdOnClient(false);
```

**If you already set `id` in a custom `eventDidMount` callback in 6.4:** your callback now runs AFTER the default id-assignment, so reassigning `info.el.id` inside your callback still wins. No change required. If your callback used to check `if (!info.el.id)` before assigning, that condition will now be false — remove the guard or call `setAutoProvideEntryIdOnClient(false)`.

## New: Auto-revert for unapplied entry changes (#225)

Enabled by default. Entries dragged or resized on the client now revert to their original position if `event.applyChangesOnEntry()` is not called on the server. See [Release notes 6.5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-6.5-wip#auto-revert-for-unapplied-entry-changes-225) for details.

**Upgrade impact — check your drop/resize listeners.** In 6.4 a listener that did *not* call `applyChangesOnEntry()` left the client showing the new position while the server kept the old `start`/`end` — visually the drop/resize appeared accepted, but server state diverged. In 6.5 that same listener will instead animate the entry back to its original position. If your 6.4 code relied on the client keeping the new position without calling `applyChangesOnEntry()`, pick one of:

- add `event.applyChangesOnEntry();` in the listener so the server-side entry matches what the client shows, or
- keep the old divergence by calling `setAutoRevertUnappliedEntryChanges(false)` (not recommended — server and client will be out of sync).

No code changes required if your 6.4 listeners already call `applyChangesOnEntry()` on every accepted drop/resize. To opt out entirely:

```java
calendar.setAutoRevertUnappliedEntryChanges(false);
```

## Deprecated: `FullCalendarBuilder`

`FullCalendarBuilder` is deprecated since 6.5.0. **No removal is scheduled for 6.x** — the class will continue to work throughout the 6.x line and is only slated for removal in a future major version. `FullCalendar` and `FullCalendarScheduler` can be constructed directly and configured through `setOption(Option, value)`; the builder no longer provides value beyond syntactic sugar.

### Migration table

| Builder call | Replacement |
|---|---|
| `FullCalendarBuilder.create().build()` | `new FullCalendar()` |
| `.withScheduler().build()` | `new FullCalendarScheduler()` |
| `.withScheduler(key).build()` | `new FullCalendarScheduler()` + `setOption(Option.SCHEDULER_LICENSE_KEY, key)` |
| `.withInitialOptions(obj).build()` | `new FullCalendar(obj)` / `new FullCalendarScheduler(obj)` |
| `.withEntryLimit(n).build()` | `new FullCalendar()` + `setOption(Option.MAX_ENTRIES_PER_DAY, n)` |
| `.withEntryProvider(p).build()` | `new FullCalendar()` + `setEntryProvider(p)` |
| `.withInitialEntries(entries).build()` | `FullCalendar calendar = new FullCalendar();`<br>`((InMemoryEntryProvider<Entry>) calendar.getEntryProvider()).addEntries(entries);` — see caveat below |
| `.withInitialView(view).build()` | `new FullCalendar()` + `setOption(Option.INITIAL_VIEW, view.getClientSideValue())` |
| `.withLocale(l).build()` / `.withTimezone(t).build()` / `.withBusinessHours(h).build()` | `new FullCalendar()` + `setLocale(l)` / `setTimezone(t)` / `setBusinessHours(h)` |
| `.withDirection(d).build()` | `new FullCalendar()` + `setOption(Option.DIRECTION, d.getClientSideValue())` |
| `.withAutoBrowserTimezone().build()` | `new FullCalendar()` + `addBrowserTimezoneObtainedListener(e -> calendar.setTimezone(e.getTimezone()))` |
| `.withAutoBrowserLocale().build()` | `new FullCalendar()` + `setLocale(UI.getCurrent().getLocale())` (after UI is available) |
| `.withCustomCalendarViews(views).build()` | `new FullCalendar()` + `setCustomCalendarViews(views)` |
| `.withCustomType(Cls.class).build()` | `new Cls()` — the builder previously instantiated a user-provided `FullCalendar` subclass via reflection; direct construction is simpler |

**Caveats:**

- *`withInitialEntries` replacement assumes the default in-memory entry provider is still in place.* A fresh `new FullCalendar()` ships with an `InMemoryEntryProvider`, so the cast is safe. Only call this before switching to a different provider — otherwise the cast will fail at runtime.
- *`withInitialView` replacement uses the new `Option.INITIAL_VIEW` constant, added in 6.5 after verifying that FullCalendar 6.1.20 applies the `initialView` option correctly on first render (the pre-6.5 builder carried an attach-listener + `changeView()` workaround that is no longer needed). The option takes the FC view key as a String; pass `view.getClientSideValue()` on any `CalendarView` — typically a `CalendarViewImpl` enum constant like `TIME_GRID_WEEK`. Example:*
  ```java
  FullCalendar calendar = new FullCalendar();
  calendar.setOption(Option.INITIAL_VIEW, CalendarViewImpl.TIME_GRID_WEEK.getClientSideValue());
  ```

### Example

```java
// Old (6.4)
FullCalendarScheduler scheduler = (FullCalendarScheduler) FullCalendarBuilder.create()
    .withScheduler(licenseKey)
    .withEntryLimit(5)
    .withLocale(Locale.GERMAN)
    .build();
```

```java
// New (6.5)
FullCalendarScheduler scheduler = new FullCalendarScheduler();
scheduler.setOption(Option.SCHEDULER_LICENSE_KEY, licenseKey);
scheduler.setOption(Option.MAX_ENTRIES_PER_DAY, 5);
scheduler.setLocale(Locale.GERMAN);
```

Deprecated methods still work in 6.5.x. Migration is recommended but not urgent.

## Also deprecated in 6.5.0

- **`FullCalendar(int entryLimit)` and `FullCalendarScheduler(int entryLimit)` constructors** — replaced by `new FullCalendar()` + `setOption(Option.MAX_ENTRIES_PER_DAY, n)`.
- **`Delta.getYears()` and `Delta.getMonths()`** — deprecated (see #191). FullCalendar JS normalises any year/month span into `days` before emitting the delta, so both always return zero for drop/resize events. Use `delta.getDays()` plus the time components. No behaviour change.
- **`EntryDataEvent.createCopyBasedOnChanges()`** — renamed to `getChangesAsEntry()` for clarity. The old name still works and delegates to the new method; no behaviour change.
  ```java
  // 6.4
  Entry copy = event.createCopyBasedOnChanges();
  // 6.5
  Entry copy = event.getChangesAsEntry();
  ```
