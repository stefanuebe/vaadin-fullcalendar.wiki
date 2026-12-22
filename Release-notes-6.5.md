This page gives you an overview of the major changes that came with the release of
[FullCalendar for Flow, version 6.5](https://vaadin.com/directory/component/full-calendar-flow).

**Platform:** FullCalendar JS 6.1.20, Vaadin 24.9.x, Java 17, elemental JSON. 6.5 is a source-compatible minor release **backporting the 7.2 feature set** to the v6 line — designed for teams that want the 7.2 features without the Vaadin 25 / Java 21 upgrade. See the [migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.4-to-6.5) for the single binary-compat caveat and migration notes, or the [7.2 release notes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Release-notes-7.2) for the original v7-line release.

## 6.5 or 7.x?

- **Stay on 6.5** if you need to keep running on Vaadin 24 / Java 17 (e.g. your Vaadin licence, CI infrastructure, or dependent modules aren't ready to jump). 6.5 gives you the complete 7.2 feature set on that stack.
- **Upgrade to 7.1/7.2** if you can move to Vaadin 25 / Java 21. That's the forward line; 6.x is maintenance-track.
- 6.5 and 7.2 share the same feature set; the choice is about platform, not functionality.

## 6.5.3

### All-day entry end on the DST day ([#274](https://github.com/stefanuebe/vaadin-fullcalendar/issues/274))

- **An all-day entry without end gets the next day as end, also on the DST day.** The client added 24 hours to the start. On the 25-hour day at the end of daylight saving time that stays on the same date, so the server received an end equal to the start. The end is now the start date plus one calendar day. This is the backport of the fix in 7.3.0.

### Components in resource columns ([#490](https://github.com/stefanuebe/vaadin-fullcalendar/issues/490), [#491](https://github.com/stefanuebe/vaadin-fullcalendar/issues/491), [#492](https://github.com/stefanuebe/vaadin-fullcalendar/issues/492))

- **The components a `ComponentResourceAreaColumn` shows for a removed resource are removed from the page.** Before, they stayed on the page, and a resource added again with the same id showed the old component instead of its new one.
- **After `refresh(resource)`, `refreshAll()` or a new call of `setResourceAreaColumns(...)`, the cells of a `ComponentResourceAreaColumn` show the new components.** Before, the cells stayed empty after `refresh(resource)` and `refreshAll()`, and kept showing the old components after a new call of `setResourceAreaColumns(...)`.
- **After the resource columns are set again in a different order, each component shows under its own column header.** Before, a component could show under the header of another component column.
- **`refresh(resource)` and `refreshAll()` take effect right away.** Before, they did their work only just before the response to the browser. A resource removed after `refresh(resource)` in the same request could then get a new component, and the `IllegalStateException` that `refresh(resource)` and `refreshAll()` throw when a callback returns null or an already attached component did not reach your code.
- **`getComponents()` returns a copy instead of a live view, because `refresh(resource)` now changes the components right away.** You can call `refresh(resource)` while you iterate over the map. If your code kept the map to see later changes, call `getComponents()` again instead.
- **A `ComponentResourceAreaColumn` marked with `withGroup(true)` is rejected.** `setResourceAreaColumns(...)` throws an `IllegalArgumentException`. Before, such a column caused a script error in the browser. Remove `withGroup(true)` from component columns.

Your code needs no change, unless it keeps the map of `getComponents()` to see later changes or marks a component column with `withGroup(true)`.

### Options set while the calendar is detached ([#498](https://github.com/stefanuebe/vaadin-fullcalendar/issues/498))

- **An option set while the calendar is detached keeps its value when the calendar is attached again.** Before, if the option was also set while the calendar was attached, that older value came back on the attach.

Your code needs no change.

### Calendar after a page reload ([#499](https://github.com/stefanuebe/vaadin-fullcalendar/issues/499), [#503](https://github.com/stefanuebe/vaadin-fullcalendar/issues/503))

A calendar in a view with `@PreserveOnRefresh` now keeps its view, its date, the options set after the first attach, its client-side event sources and, for a scheduler, its resources after the browser page is reloaded. Your code needs no change.

- **The view, the date, the options and the entries of the client-side event sources are back.** Before, the calendar showed the initial view and the initial date again, options set after the first attach were lost, and the entries of its client-side event sources were missing.
- **A scheduler shows its resources.** Before, it showed no resources, so the components of a `ComponentResourceAreaColumn` did not show either.

## 6.5.2 — FullCalendar and its model are Java-serializable ([#239](https://github.com/stefanuebe/vaadin-fullcalendar/issues/239))

- **Views with a `FullCalendar` survive session passivation and cluster replication.** Since 6.5.0 the component held a lock object that is not serializable, so the servlet container could not write the session out and failed with a `NotSerializableException`. The lock is removed: all access to a Vaadin component already runs under the `VaadinSession` lock. These types now implement `Serializable`: `EntryProvider`, `ClientSideValue` (which covers all views, enums and time zones), `Entry`, `RRule`, `RecurringTime`, `Resource`, `BusinessHours`, `ResourceAreaColumn`, `ClientSideEventSource` (`JsonFeed`, `ICalendar`, `GoogleCalendar`) and `Draggable`. If you subclass `Entry` or `Resource`, or write your own `EntryProvider`, your own fields must be serializable or `transient`. This is the backport of the fixes in 7.2.2 and 7.2.3.

## 6.5.1 — RRule exclusion and serialization fixes ([#237](https://github.com/stefanuebe/vaadin-fullcalendar/issues/237))

Two defects in the JSON representation of `RRule` were masking each other. Both are fixed in 6.5.1; no source changes are required for typical use. If you call `RRule#toJson()` directly (e.g. for persistence or logging), read the [return-type change note](#rruletojson-now-returns-a-jsonobject-for-structured-rules) at the bottom of this section before upgrading.

### `exrule` aborted all event rendering

With 6.5.0, adding an `exrule` to an entry made **no events render on the calendar at all** — not just the one carrying the exrule. The browser console showed `Error: Invalid options: 0, 1, ..., N`, and the calendar stayed empty.

Root cause: FullCalendar's rrule plugin only accepts `exrule` as a structured object (or array of objects); 6.5.0 serialized it as an iCalendar string. The plugin tried to parse the string as an options object, iterating its char indices as property keys and crashing. The crash aborted parsing of every event on the calendar.

From 6.5.1 the structured form of `RRule` serializes to a JSON object, so `exrule` works as documented.

Two patterns keep the string form (nothing to do on your side — just good to know):

- Raw RRules (`RRule.ofRaw(...)`) — there is nothing to serialize structurally.
- Patterns with positional BYDAY tokens (e.g. `"-1fr"`, `"2mo"`). FullCalendar's object-form parser resolves weekday strings via `rruleLib.RRule[day.toUpperCase()]` and only knows plain `MO..SU`; a positional token would resolve to `undefined` and crash the plugin. The string parser handles positional tokens natively, so we fall back to it automatically for these rules.

### RRule without explicit DTSTART rendered zero occurrences

`RRule.weekly().byWeekday(DayOfWeek.MONDAY).excludeDates(...)` without an explicit `dtstart(...)` produced **no occurrences**, even when the entry had `setStart(...)`. rrule-js requires an anchor and FullCalendar does not fall back to the entry's start on its own.

From 6.5.1 the `RRule`-to-JSON converter injects the entry's start as `dtstart` when the structured RRule has none. All-day entries emit a date-only value (`"2025-03-03"`), timed entries emit a local datetime (`"2025-03-03T10:30:00"`). An explicit `RRule#dtstart(...)` continues to win.

### `excludeRules(RRule.ofRaw(...))` now fails fast

The previous silent-failure path (raw exrule → string form → FC plugin crash) is now caught at the API boundary. Passing an `ofRaw(...)` rule to `excludeRules(...)` throws `IllegalArgumentException` with a clear message.

Translate the raw RRULE string into a structured RRule via the fluent API before excluding it:

```java
// Before 6.5.1 — silently broke the whole calendar:
rule.excludeRules(RRule.ofRaw("FREQ=WEEKLY;BYDAY=MO"));

// 6.5.1 and later — supply a structured rule instead:
rule.excludeRules(RRule.weekly().byWeekday(DayOfWeek.MONDAY));
```

### `RRule#toJson()` now returns a JsonObject for structured rules

`RRule#toJson()` is `public` and documented, though primarily intended for internal use by the addon's JSON converters. The returned `JsonValue` subtype is now:

- **JsonObject** (`getType() == JsonType.OBJECT`) for structured RRules without positional BYDAY (the common case).
- **string value** (`getType() == JsonType.STRING`) for raw RRules and for patterns with positional BYDAY tokens.

Prior to 6.5.1 it was always a string value. Code that consumed the return value as text (e.g. `rrule.toJson().asString()` for persistence or logging) will no longer receive an iCalendar string for the common case — guard with `if (json.getType() == JsonType.STRING)` or switch to `rrule.toRRuleString()` for a stable iCalendar string representation.

## 6.5.0 — Initial 6.5 release

### Highlights

- **[Client-side entry IDs](#client-side-entry-ids-provided-automatically-202)** — default on, no configuration needed.
- **[Auto-revert for unapplied entry changes](#auto-revert-for-unapplied-entry-changes-225)** — default on; prevents server/client drift when a drop/resize listener rejects the change.
- **[`FullCalendarBuilder` deprecated](#deprecated-fullcalendarbuilder-232)** — direct construction + `setOption(...)` is the forward path. No removal scheduled for 6.x.
- Bug fixes for scheduler extended-prop updates ([#230](#schedulerupdateresource-now-propagates-extended-props-230)), scheduler timeline sizing ([#231](#scheduler-timeline-sizing-in-dense-resource-layouts-231)) and per-entry editable ([#212](#per-entry-editable-default-no-longer-overrides-calendar-level-editable-false-212)).

### Client-Side Entry IDs Provided Automatically (#202)

Server-side components such as `Popover` anchor to target elements via `document.getElementById`. Before 6.5, rendered calendar entries had no DOM `id`, so anchoring required a custom `eventDidMount` callback with JavaScript-side id generation.

Starting with 6.5, `FullCalendar` assigns `id="entry-<entryId>"` to the **start segment** of each rendered entry by default. The feature is controlled by `setAutoProvideEntryIdOnClient(boolean)`, which defaults to `true`.

#### Usage

```java
// Default on — nothing to configure.
Entry meeting = new Entry("m-1");
meeting.setTitle("Quarterly review");
// ...

// Anchor a Popover to the rendered entry:
Popover popover = new Popover();
popover.setFor("entry-m-1");
```

Opt-out:

```java
calendar.setAutoProvideEntryIdOnClient(false);
```

#### ID schema and uniqueness

- **Single-day entry**, any view → `id="entry-<entryId>"` on the single segment.
- **Multi-day entry** (month/week view) → `id="entry-<entryId>"` on the **start segment only**; continuation segments stay id-free so HTML id uniqueness is preserved.
- **Scheduler, entry assigned to multiple resources** → to keep ids unique across the resource rows, the id is suffixed with the row's resource id: `id="entry-<entryId>-<resourceId>"`. Entries that live in a single resource row get the plain `entry-<entryId>` schema.
- **Drag-preview ("mirror") elements** during an ongoing drag are not tagged — the id stays on the real element.

#### Overriding the default

If you set your own `eventDidMount` callback via `setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(...))`, the default snippet runs first and your callback runs afterwards, so reassigning `info.el.id` in your callback wins.

```java
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(
    "function(info) { info.el.id = 'my-' + info.event.id; }"));
// Result: id='my-<entryId>' (your value, the default was overwritten)
```

#### Notes

- For anchoring to the exact segment a user clicked, prefer the element from the click event rather than `getElementById` — the click element always points at the clicked segment, even for multi-day entries whose id lives only on the start.
- The feature relies on the `eventDidMount` render hook. If you replace that hook with a brace-less arrow expression (e.g. `"info => info.el.title = info.event.title"`), the default snippet is skipped to keep the output syntactically valid. Use a braced function body to keep the default id-assignment alongside your callback.

### Auto-Revert for Unapplied Entry Changes (#225)

When a user drags or resizes an entry, FullCalendar JS immediately moves the entry to its new position on the client. The server receives an `EntryDroppedEvent` or `EntryResizedEvent`. Previously, if the developer chose not to call `event.applyChangesOnEntry()` (e.g., after a validation failure), the client would keep showing the entry at the new position while the server still had the old data — an inconsistent state.

Starting with 6.5, the calendar **automatically reverts** the client-side entry to its original position when `applyChangesOnEntry()` is not called. This is controlled by `setAutoRevertUnappliedEntryChanges(boolean)`, which defaults to `true`.

#### Usage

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

#### How It Works

1. When a drop or resize occurs, the FullCalendar JS `revert()` function is captured on the client side.
2. On the server, after all event listeners have been executed, a `beforeClientResponse` callback checks whether `applyChangesOnEntry()` was called.
3. If not called (and auto-revert is enabled), the server sends a `revertEntry` command to the client, which triggers FullCalendar's native revert animation.
4. If `applyChangesOnEntry()` was called, the pending revert is cleared — the entry stays at the new position.

#### Notes

- Auto-revert works for `EntryDroppedEvent`, `EntryResizedEvent`, and `EntryDroppedSchedulerEvent`.
- `ExternalEntryDroppedEvent` / `ExternalEntryResizedEvent` (from client-side event sources or draggable external DOM) do **not** participate in auto-revert — those flows create new entries on drop, so the server-side handler typically owns the accept/reject decision explicitly.
- The revert uses FullCalendar's native revert mechanism, which provides a smooth animation back to the original position.
- If you need to inspect the state from another listener or a downstream component, `EntryDataEvent#isChangesApplied()` returns whether `applyChangesOnEntry()` was called on this event — useful when multiple listeners are chained and a later one needs to know whether the earlier ones already accepted the change.

### Deprecated: `FullCalendarBuilder` (#232)

`FullCalendarBuilder` and all its `with...` methods are now `@Deprecated`. `FullCalendar` and `FullCalendarScheduler` can be constructed directly and configured through `setOption(Option, value)`; the builder no longer provides value beyond syntactic sugar. No removal is scheduled for 6.x — the class is slated for removal in a future major version.

#### Example

```java
// 6.4 — builder
FullCalendarScheduler scheduler = (FullCalendarScheduler) FullCalendarBuilder.create()
    .withScheduler(licenseKey)
    .withEntryLimit(5)
    .build();
```

```java
// 6.5 — direct construction
FullCalendarScheduler scheduler = new FullCalendarScheduler();
scheduler.setOption(SchedulerOption.LICENSE_KEY, licenseKey);
scheduler.setOption(Option.MAX_ENTRIES_PER_DAY, 5);
```

See the [6.4 → 6.5 migration guide](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.4-to-6.5#deprecated-fullcalendarbuilder) for the full mapping table.

**New `Option.INITIAL_VIEW`:** verified that FullCalendar 6.1.20 applies the `initialView` option correctly on first render, so the `withInitialView(view)` replacement is a clean `setOption(Option.INITIAL_VIEW, view.getClientSideValue())` rather than the attach-listener + `changeView()` workaround the builder used to carry. The builder's `build()` method now uses the option directly as well.

Also deprecated: the single-argument constructors `FullCalendar(int entryLimit)` and `FullCalendarScheduler(int entryLimit)`. Replace with the no-arg constructor plus `setOption(Option.MAX_ENTRIES_PER_DAY, n)`.

### Demo: DemoDialog now supports resource assignment (#164)

The bundled `DemoDialog` (used by the full demo and entry-provider demos) now shows a "Resources" multi-select field when the edited entry is a `ResourceEntry` on a Scheduler-capable calendar. Available resources are read from `Scheduler.getResources()`. When creating an entry via timeslot selection in a resource view, the resource the user clicked on is pre-selected.

Demo-only change — no addon API surface.

### Deprecated: `Delta.getYears()` and `Delta.getMonths()` (#191)

FullCalendar JS normalises year/month portions of a drop/resize delta into `days` before sending it to the server — dragging an entry from e.g. 31 March to 29 February produces `days: -31`, not `months: -1`. The `Delta.years` and `Delta.months` fields therefore stay zero for every FC-originated drag/drop event.

The two getters are now `@Deprecated` to document this. Handlers that react to drag/drop should read `Delta.getDays()` and the time components; the year/month fields remain only for manually-constructed `Delta` instances.

No removal scheduled; deprecated methods continue to work throughout 6.x.

### Renamed: `EntryDataEvent.createCopyBasedOnChanges()` → `getChangesAsEntry()`

The old name was verbose and did not describe what the method actually returns. From 6.5 the method is called `getChangesAsEntry()`. The old name remains as a `@Deprecated` delegate — existing code keeps working.

### Bug Fixes

#### `Scheduler.updateResource` now propagates extended props (#230)

Previously, calling `scheduler.updateResource(resource)` only applied changes to known built-in properties (title, color, eventOverlap, …) on the client side. Any changes to extended props were silently dropped.

```java
Resource room = new Resource("room-1", "Room 1", null);
room.addExtendedProps("department", "Engineering");
scheduler.addResource(room);

// Later — update the extended prop
room.addExtendedProps("department", "Marketing");
scheduler.updateResource(room);
// Before 6.5: client still shows "Engineering"
// From 6.5:  client reflects "Marketing"
```

Resource properties that are not part of FC's built-in resource object (anything except `title`, `eventColor`, `eventBackgroundColor`, `eventBorderColor`, `eventTextColor`, `eventConstraint`, `eventOverlap`, `eventAllow`, `eventClassNames`) now route through FC's `Resource.setExtendedProp(name, value)` on update, matching the initial-creation behavior.

#### Scheduler timeline sizing in dense resource layouts (#231)

Previously, code that registered many resources one at a time — e.g. a `for`-loop calling `scheduler.addResource(...)` per entry — could leave the scrollgrid chunk tables stuck at `style="width: 0px; min-width: 930px"`, rendering at min-width instead of filling the container. Users saw a large empty dead-zone to the right of the timeline.

**Root cause:** every `addResource` / `removeResource` / `updateResource` call on the server fired an immediate `callJsFunction`. N calls → N JS round-trips → N inner FC updates, which pushed FC's internal Preact tree past its double-rAF settling window; `computeScrollerDims()` then wrote `width: 0` and nothing re-measured afterwards.

**Fix:** resource writes on the scheduler now accumulate in a per-request pending state and flush once in a `beforeClientResponse` callback. A request that calls `addResource` 100 times fires exactly one `callJsFunction("addResources", [...100], ...)` at the end of the request. FC sees one inner update and settles correctly.

Collapse rules within a single request:
- `addResource(R)` followed by `removeResource(R)` → no client op (R was never sent).
- `removeResource(R)` followed by `addResource(R')` (same id) → remove + re-add, in that order.
- `updateResource(R)` after `addResource(R)` → collapses into the add (the add payload carries the latest state).
- `removeAllResources()` → supersedes any earlier piecewise ops in the same request.

No API change: `addResource`, `addResources(Iterable)`, `removeResource`, `removeResources(Iterable)`, `updateResource`, and `removeAllResources` keep their existing signatures. The difference is purely in _when_ the client is notified — at the end of the current request, not immediately.

#### Per-entry `editable` default no longer overrides calendar-level `editable: false` (#212)

Calling `calendar.setOption(Option.EDITABLE, false)` to disable drag'n'drop globally used to have no effect — entries still responded to drag. Reason: each `Entry` carried an implicit `editable: true` default that was serialized to the client, overriding the calendar-level setting.

Starting with 6.5, `Entry.editable` defaults to "not set" (internally `null`). An unset value is no longer sent to the client, so the calendar-level option takes effect. Explicit `entry.setEditable(true)` or `setEditable(false)` continue to work as before — they remain per-entry overrides.

```java
// 6.5 — actually works
calendar.setOption(Option.EDITABLE, false);
calendar.setEntryProvider(EntryProvider.inMemoryFrom(someEntries));
// None of the entries are draggable.
```

**Source-level compatibility:** `entry.isEditable()` still returns `boolean` with the same default (true), and `entry.setEditable(true/false)` still works (auto-boxing). `setEditable(null)` is newly allowed — it clears the explicit override and lets the entry inherit the calendar-level setting again.

**Addon-default change:** FullCalendar JS itself defaults the calendar-level `editable` option to `false`. With the per-entry override gone, that would have flipped the out-of-the-box UX to "nothing draggable or resizable". To preserve the pre-6.5 experience (entries are draggable by default unless the dev opts out), the addon now sets `editable: true` as a calendar-level default in every `FullCalendar` constructor. An explicit `setOption(Option.EDITABLE, false)` or a user-supplied `initialOptions` with `editable: false` continues to win.

**Binary compatibility note:** the `setEditable` method descriptor changed from `(Z)V` (primitive boolean) to `(Ljava/lang/Boolean;)V` (boxed). Pre-compiled dependents calling `setEditable(...)` must be recompiled against 6.5 before use. Source recompilation is the normal path when upgrading the addon, so this rarely matters in practice.
