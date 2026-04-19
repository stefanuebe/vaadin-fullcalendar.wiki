This guide is for users jumping directly from v6.3 (Vaadin 14) to v7.1 (Vaadin 25). It combines the feature
changes introduced in v6.4 with the technical platform changes required for v7.

**Prerequisite:** Vaadin 25

## Feature changes (6.3 → 6.4, carried into 7.1)

The following changes were introduced in v6.4 and are therefore also part of any direct 6.3→7.1 migration.
For full detail and code examples, see the [standalone 6.3 → 6.4 guide](Migration-guide-6.3-to-6.4).

**Breaking change — `Entry.overlap` type:**

The `overlap` field changed from a primitive `boolean` (default `true`) to a boxed `Boolean` (default `null`).
The getter name also changed: `isOverlap()` is deprecated, use `getOverlap()`.

```java
// Old (6.3)
boolean overlap = entry.isOverlap();

// New (7.1)
Boolean overlap = entry.getOverlap();
// Or for safe primitive conversion:
boolean value = Boolean.TRUE.equals(entry.getOverlap());
```

`null` now means "inherit the calendar-level setting" rather than always sending `true` to the client.

**Deprecated option setters — use `setOption` instead:**

About 30 individual setter/getter methods are deprecated in favour of the unified `setOption(Option, value)` API.
Examples:

| Deprecated method | Replacement |
|---|---|
| `setFirstDay(DayOfWeek)` | `setOption(Option.FIRST_DAY, DayOfWeek.MONDAY)` |
| `setWeekends(boolean)` | `setOption(Option.WEEKENDS, ...)` |
| `setBusinessHours(BusinessHours...)` | `setOption(Option.BUSINESS_HOURS, ...)` |
| `setSlotMinTime(LocalTime)` | `setOption(Option.SLOT_MIN_TIME, LocalTime.of(9, 0))` |
| `setSlotMaxTime(LocalTime)` | `setOption(Option.SLOT_MAX_TIME, LocalTime.of(17, 0))` |

See the [6.3 → 6.4 guide](Migration-guide-6.3-to-6.4) for the complete list.

**New: `JsCallback` for function-valued options:**

Calendar options that accept JavaScript functions are now set via `JsCallback.of(...)`:

```java
calendar.setOption(Option.ENTRY_OVERLAP,
    JsCallback.of("function(stillEvent, movingEvent) { return stillEvent.display === 'background'; }"));
```

Deprecated callback setters (`setEntryDidMountCallback`, `setEntryContentCallback`, etc.) are replaced by
`setOption(Option.ENTRY_DID_MOUNT, JsCallback.of(...))` and equivalent calls.

**New features available from 6.4:**

- RRule-based recurring entries (`entry.setRRule(...)`)
- External event sources (Google Calendar, iCal, JSON feed via `ClientSideEventSource`)
- `ComponentResourceAreaColumn` for the scheduler extension
- 11 new server-side events (e.g. `EntryDragStartEvent`, `ExternalEntryDroppedEvent`)
- New `Entry` fields: `url`, `interactive`

## Technical changes (6.4 → 7.1)

These changes are required when moving from Vaadin 24.10 to Vaadin 25.

### JSON framework: elemental.json → Jackson 3

v7 replaces elemental.json with Jackson 3 (`com.fasterxml.jackson`). This only affects you if you use these
types directly — for example, in custom converters implementing `JsonItemPropertyConverter`.

| Old (elemental.json) | New (Jackson 3) |
|---|---|
| `JsonObject` | `ObjectNode` |
| `JsonArray` | `ArrayNode` |
| `JsonValue` | `JsonNode` |
| `json.hasKey(key)` | `json.has(key)` / `json.hasNonNull(key)` |
| `json.put(key, value)` | `json.set(key, value)` (for `JsonNode` children) |
| `json.keys()` | `json.propertyNames()` |
| `array.set(array.length(), value)` | `array.add(value)` — Elemental appends via `set(length(), ...)`. Jackson's `add()` appends directly. |
| `JsonUtils.toJsonValue()` | `JsonUtils.toJsonNode()` |
| `JsonUtils.ofJsonValue()` | `JsonUtils.ofJsonNode()` |

**Note:** `CustomCalendarView.getViewSettings()` returns `ObjectNode` (Jackson) instead of `JsonObject` (elemental).
Update any custom view implementations accordingly.

### BusinessHours API

The `BusinessHours` constructors were removed. Use the fluent static factory API instead:

```java
// Old (6.3) — constructor-based
new BusinessHours(LocalTime.of(9, 0), LocalTime.of(17, 0), DayOfWeek.MONDAY, DayOfWeek.FRIDAY);

// New (7.1) — fluent API
BusinessHours.builder()
    .start(LocalTime.of(9, 0))
    .end(LocalTime.of(17, 0))
    .dayOfWeeks(DayOfWeek.MONDAY, DayOfWeek.FRIDAY)
    .build();
// Or for a standard business week:
BusinessHours.businessWeek().start(LocalTime.of(9, 0)).end(LocalTime.of(17, 0));
```

### Theme variant rename

The `FullCalendarVariant.LUMO` constant has been renamed to `FullCalendarVariant.VAADIN`. Update any
references in your code.

### CSS design tokens

If you override the addon's CSS theme variables, update from Lumo tokens to Vaadin unified tokens:

| Old (Lumo) | New (Vaadin unified) |
|---|---|
| `--lumo-base-color` | `--vaadin-background-color` |
| `--lumo-body-text-color` | `--vaadin-text-color` |
| `--lumo-contrast-10pct` | `--vaadin-border-color-secondary` |
| `--lumo-contrast-20pct` | `--vaadin-border-color` |
| `--lumo-space-xs` | `--vaadin-padding-xs` |
| `--lumo-border-radius-s` | `--vaadin-radius-s` |

This only applies if you have custom CSS that references these addon theme variables directly.

### Aura theme support

v7.1 supports the Aura theme (Vaadin 25). The addon's CSS automatically includes Aura fallbacks — no
action required.
