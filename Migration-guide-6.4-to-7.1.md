This guide is for users already on v6.4 (Vaadin 24.10) upgrading to v7.1 (Vaadin 25). There are no new
addon features to adopt — this migration is purely technical.

**Prerequisite:** Vaadin 25

## JSON framework: elemental.json → Jackson 3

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

## CSS design tokens

The addon's built-in CSS uses these Lumo tokens internally. If you have **custom CSS** that references Lumo tokens alongside the addon, be aware that Vaadin 25 introduces unified `--vaadin-*` tokens that work across both Lumo and Aura themes:

| Old (Lumo) | New (Vaadin unified) |
|---|---|
| `--lumo-base-color` | `--vaadin-background-color` |
| `--lumo-body-text-color` | `--vaadin-text-color` |
| `--lumo-contrast-10pct` | `--vaadin-border-color-secondary` |
| `--lumo-contrast-20pct` | `--vaadin-border-color` |
| `--lumo-space-xs` | `--vaadin-padding-xs` |
| `--lumo-border-radius-s` | `--vaadin-radius-s` |

This only applies if you have custom CSS that references these addon theme variables directly.

## BusinessHours API

The `BusinessHours` constructors have been replaced with a fluent builder API:

```java
// Old (6.4)
new BusinessHours(DayOfWeek.MONDAY, DayOfWeek.FRIDAY)

// New (7.1)
BusinessHours.businessWeek().start(LocalTime.of(9, 0)).end(LocalTime.of(17, 0))
```

## Theme Variant Rename

`FullCalendarVariant.LUMO` has been renamed to `FullCalendarVariant.VAADIN`. Update any references.

## Aura theme support

v7.1 supports the Aura theme (Vaadin 25). The addon's CSS automatically includes Aura fallbacks — no
action required.
