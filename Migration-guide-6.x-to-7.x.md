This guide covers the platform switch from the v6 line (Vaadin 24 / Java 17 / elemental JSON) to the v7 line (Vaadin 25 / Java 21 / Jackson 3). It is purely technical — no addon features are added or removed across the jump if you follow the version mapping below.

**Prerequisite:** you are ready to move your application to Vaadin 25 (Java 21, Jackson 3). The Vaadin platform upgrade itself is covered by [Vaadin's own migration docs](https://vaadin.com/docs/latest/upgrading); this guide covers the addon-facing changes you will need to make on top of that.

## Pick your v7 target

To avoid mixing a platform migration with a feature-delta migration, jump to the v7 release that ships the same addon feature set as your current v6:

| From (v6) | Target (v7) — feature parity | Notes |
|---|---|---|
| 6.5 | **7.2** | same addon feature set on a different platform |
| 6.4 | **7.1** | same addon feature set on a different platform |
| 6.3 or older | *go via 6.4 first* | follow [6.3 → 6.4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.3-to-6.4) first to absorb the 6.3→6.4 feature deltas, then continue here |

When new 6.x releases ship, this table gains matching entries (6.6 ↔ 7.3, etc.). You can also jump to a different v7.x than your paired target, but that combines a platform migration with a feature-delta migration at once — cleaner to do the feature-delta hop inside v6 first and then use this guide for the platform switch.

Once you're on the paired v7.x, use the [within-7.x migration guides](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guides) to move further forward.

## JSON framework: elemental.json → Jackson 3

v7 replaces elemental.json with Jackson 3 (`com.fasterxml.jackson`). This only affects you if you use these types directly — for example, in custom converters implementing `JsonItemPropertyConverter`, or when inspecting `EntryDataEvent#getJsonObject()`.

| Old (elemental.json) | New (Jackson 3) |
|---|---|
| `JsonObject` | `ObjectNode` |
| `JsonArray` | `ArrayNode` |
| `JsonValue` | `JsonNode` |
| `json.hasKey(key)` | `json.has(key)` / `json.hasNonNull(key)` |
| `json.put(key, value)` | `json.set(key, value)` (for `JsonNode` children) |
| `json.keys()` | `json.propertyNames()` |
| `array.set(array.length(), value)` | `array.add(value)` — elemental appends via `set(length(), ...)`; Jackson's `add()` appends directly. |
| `JsonUtils.toJsonValue()` | `JsonUtils.toJsonNode()` |
| `JsonUtils.ofJsonValue()` | `JsonUtils.ofJsonNode()` |

**Note:** `CustomCalendarView.getViewSettings()` returns `ObjectNode` (Jackson) instead of `JsonObject` (elemental). Update any custom view implementations accordingly.

## BusinessHours API

*Introduced in 7.0; documented here for readers coming from v6.* The `BusinessHours` constructors have been replaced with a fluent static factory API:

```java
// Old (v6)
new BusinessHours(LocalTime.of(9, 0), LocalTime.of(17, 0), DayOfWeek.MONDAY, DayOfWeek.FRIDAY);

// New (v7) — fluent builder
BusinessHours.builder()
    .start(LocalTime.of(9, 0))
    .end(LocalTime.of(17, 0))
    .dayOfWeeks(DayOfWeek.MONDAY, DayOfWeek.FRIDAY)
    .build();

// Or for a standard Mon–Fri business week:
BusinessHours.businessWeek().start(LocalTime.of(9, 0)).end(LocalTime.of(17, 0));
```

## Theme variant rename

*Introduced in 7.0; documented here for readers coming from v6.* `FullCalendarVariant.LUMO` has been renamed to `FullCalendarVariant.VAADIN`. Update any references.

## CSS design tokens

The addon's built-in CSS uses these Lumo tokens internally. If you have **custom CSS** that references the addon's theme variables directly, switch to Vaadin 25's unified `--vaadin-*` tokens, which work across both the Lumo and Aura themes:

| Old (Lumo) | New (Vaadin unified) |
|---|---|
| `--lumo-base-color` | `--vaadin-background-color` |
| `--lumo-body-text-color` | `--vaadin-text-color` |
| `--lumo-contrast-10pct` | `--vaadin-border-color-secondary` |
| `--lumo-contrast-20pct` | `--vaadin-border-color` |
| `--lumo-space-xs` | `--vaadin-padding-xs` |
| `--lumo-border-radius-s` | `--vaadin-radius-s` |

This only applies if your own CSS references those addon theme variables. Stock usage needs no changes.

## Aura theme support

v7 supports the Aura theme (Vaadin 25). The addon's CSS automatically includes Aura fallbacks — no action required.
