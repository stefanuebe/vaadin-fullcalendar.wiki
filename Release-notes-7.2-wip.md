> **Work in progress** — this page documents the in-development 7.2 release. On release, it will be renamed to `Release-notes-7.2`.

This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 7.2](https://vaadin.com/directory/component/full-calendar-flow).

## Auto-Revert for Unapplied Entry Changes (#225)

When a user drags or resizes an entry, FullCalendar JS immediately moves the entry to its new position on the client. The server receives an `EntryDroppedEvent` or `EntryResizedEvent`. Previously, if the developer chose not to call `event.applyChangesOnEntry()` (e.g., after a validation failure), the client would keep showing the entry at the new position while the server still had the old data — an inconsistent state.

Starting with 7.2, the calendar **automatically reverts** the client-side entry to its original position when `applyChangesOnEntry()` is not called. This is controlled by `setAutoRevertUnappliedEntryChanges(boolean)`, which defaults to `true`.

### Usage

```java
// Auto-revert is enabled by default — no configuration needed.
// Entries revert automatically when applyChangesOnEntry() is not called.

calendar.addEntryDroppedListener(event -> {
    if (isDropAllowed(event)) {
        event.applyChangesOnEntry();       // entry stays at new position
        entryProvider.refreshItem(event.getEntry());
    }
    // If not called: entry reverts to original position on the client
});
```

To restore the previous behavior (client keeps the new position regardless):

```java
calendar.setAutoRevertUnappliedEntryChanges(false);
```

### How It Works

1. When a drop or resize occurs, the FullCalendar JS `revert()` function is captured on the client side.
2. On the server, after all event listeners have been executed, a `beforeClientResponse` callback checks whether `applyChangesOnEntry()` was called.
3. If not called (and auto-revert is enabled), the server sends a `revertEntry` command to the client, which triggers FullCalendar's native revert animation.
4. If `applyChangesOnEntry()` was called, the pending revert is cleared — the entry stays at the new position.

### Notes

- Auto-revert works for `EntryDroppedEvent`, `EntryResizedEvent`, and `EntryDroppedSchedulerEvent`.
- The revert uses FullCalendar's native revert mechanism, which provides a smooth animation back to the original position.
- The `isChangesApplied()` method on `EntryDataEvent` indicates whether `applyChangesOnEntry()` was called.

## Deprecated: `FullCalendarBuilder` (#232)

`FullCalendarBuilder` and all its `with...` methods are now `@Deprecated`. `FullCalendar` and `FullCalendarScheduler` can be constructed directly and configured through `setOption(Option, value)`; the builder no longer provides value beyond syntactic sugar. No removal is scheduled for 7.x — the class is slated for removal in a future major version.

### Example

```java
// 7.1 — builder
FullCalendarScheduler scheduler = (FullCalendarScheduler) FullCalendarBuilder.create()
    .withScheduler(licenseKey)
    .withEntryLimit(5)
    .build();
```

```java
// 7.2 — direct construction
FullCalendarScheduler scheduler = new FullCalendarScheduler();
scheduler.setOption(Option.SCHEDULER_LICENSE_KEY, licenseKey);
scheduler.setOption(Option.MAX_ENTRIES_PER_DAY, 5);
```

See the [7.1 → 7.2 migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.1-to-7.2-wip#deprecated-fullcalendarbuilder) for the full mapping table.

Also deprecated: the single-argument constructors `FullCalendar(int entryLimit)` and `FullCalendarScheduler(int entryLimit)`. Replace with the no-arg constructor plus `setOption(Option.MAX_ENTRIES_PER_DAY, n)`.

## Bug Fixes

### `Scheduler.updateResource` now propagates extended props (#230)

Previously, calling `scheduler.updateResource(resource)` only applied changes to known built-in properties (title, color, eventOverlap, …) on the client side. Any changes to extended props were silently dropped.

```java
Resource room = new Resource(id, "Room 1", null);
room.addExtendedProps("department", "Engineering");
scheduler.addResource(room);

// Later — update the extended prop
room.addExtendedProps("department", "Marketing");
scheduler.updateResource(room);
// Before 7.2: client still shows "Engineering"
// From 7.2:  client reflects "Marketing"
```

Resource properties that are not part of FC's built-in resource object (anything except `title`, `eventColor`, `eventBackgroundColor`, `eventBorderColor`, `eventTextColor`, `eventConstraint`, `eventOverlap`, `eventAllow`, `eventClassNames`) now route through FC's `Resource.setExtendedProp(name, value)` on update, matching the initial-creation behavior.

### Scheduler timeline sizing in dense resource layouts (#231)

Previously, when a scheduler timeline was rendered with enough resources to push FC's inner Preact tree past its typical settling window (~2 animation frames), the scrollgrid chunk tables could get stuck at `style="width: 0px; min-width: 930px"` and render at min-width instead of filling the container. Users saw a large empty dead-zone to the right of the timeline.

Root cause: our wrapper's `updateSize()` fired before the scrollgrid layout had settled; `computeScrollerDims()` then wrote `width: 0px`, and nothing re-fired the measurement afterwards (no outer size change, no window resize, no FC-internal observer).

Fix: after the initial `updateSize()`, a bounded retry loop re-fires on wall-clock intervals (10 ms by default) until the scrollgrid stabilises or a cap of 500 ms is reached. On normal fast-settling timelines the retry stops immediately with zero overhead.

Both thresholds are overrideable for extreme edge cases (very large resource counts, very slow hardware) via element properties:

```java
calendar.getElement().setProperty("sizingRetryMaxWaitMs", 1000);
calendar.getElement().setProperty("sizingRetryIntervalMs", 20);
```

### Per-entry `editable` default no longer overrides calendar-level `editable: false` (#212)

Calling `calendar.setOption(Option.EDITABLE, false)` to disable drag'n'drop globally used to have no effect — entries still responded to drag. Reason: each `Entry` carried an implicit `editable: true` default that was serialized to the client, overriding the calendar-level setting.

Starting with 7.2, `Entry.editable` defaults to "not set" (internally `null`). An unset value is no longer sent to the client, so the calendar-level option takes effect. Explicit `entry.setEditable(true)` or `setEditable(false)` continue to work as before — they remain per-entry overrides.

```java
// 7.2 — actually works
calendar.setOption(Option.EDITABLE, false);
calendar.setEntryProvider(EntryProvider.inMemoryFrom(someEntries));
// None of the entries are draggable.
```

**Source-level compatibility:** `entry.isEditable()` still returns `boolean` with the same default (true), and `entry.setEditable(true/false)` still works (auto-boxing). `setEditable(null)` is newly allowed — it clears the explicit override and lets the entry inherit the calendar-level setting again.

**Binary compatibility note:** the `setEditable` method descriptor changed from `(Z)V` (primitive boolean) to `(Ljava/lang/Boolean;)V` (boxed). Pre-compiled dependents calling `setEditable(...)` must be recompiled against 7.2 before use. Source recompilation is the normal path when upgrading the addon, so this rarely matters in practice.
