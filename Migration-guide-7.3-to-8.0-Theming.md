This page is part of the [Migration guide 7.3 to 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0), which lists the upgrade steps.

## Theming and CSS

The FullCalendar library 7.1 ships its styling as themes, and the add-on styles the calendar with its own FullCalendar Vaadin theme. Check the following sections if your application styles the calendar with CSS or uses theme variants (`FullCalendarVariant`, `addThemeName`). Otherwise your code needs no change.

On this page, "the previous version" means 7.3.

### Class names and DOM structure

The library 7.1 renders different elements and class names from the library 6.1. If your CSS targets `fc-*` class names, check your selectors against [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names). The add-on adds the class names listed there to the elements the library renders, including the popover and the dragged entry. CSS that targets these classes keeps matching.

CSS that targets any other `fc-*` class, or that depends on the former DOM structure (`td`, `.fc-daygrid-day-frame`, `> a`), has to move to the stable class names or to the [class name options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#class-name-options-take-a-string):

```java
calendar.options().setDayCellClass("my-day");
```

```css
/* was: .fc-daygrid-day-frame { background: #eee; } */
.my-day {
    background: #eee;
}
```

### Removed theme variants

`FullCalendarVariant` is removed, and `FullCalendar` no longer implements `HasTheme`, because FullCalendar themes replace theme variants. The table names replacements for the removed methods.

| Previous version | 8.0 |
|---|---|
| `addThemeVariants(FullCalendarVariant.VAADIN)` | Remove the call. The FullCalendar Vaadin theme is the default. |
| `removeThemeVariants(FullCalendarVariant.VAADIN)` | `setTheme(FullCalendarTheme.CLASSIC)`, the classic theme of the library, or any other FullCalendar theme |
| `hasThemeVariant(FullCalendarVariant.VAADIN)` | `FullCalendarTheme.VAADIN.equals(getTheme())` |
| `addThemeName("my-look")` and CSS on `[theme~="my-look"]` | `addClassName("my-look")` and CSS on `.my-look` |

The calendar element has no `theme` attribute anymore. Rewrite selectors such as `vaadin-full-calendar[theme~="vaadin"]` to one of these:

- the element name `vaadin-full-calendar`
- the class `vaadin-full-calendar`, which the add-on still sets
- a class you add with `addClassName`
- the [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names)

```css
/* was: vaadin-full-calendar[theme~="vaadin"] { … } */
vaadin-full-calendar { … }
```

### Library 6.1 variables

If your CSS sets the variables of the library 6.1, such as `--fc-border-color` or `--fc-event-bg-color`, these variables have no effect anymore. The themes of the library 7.1 use their own variables. Restyle the FullCalendar Vaadin theme with its `--vaadin-fc-*` variables, listed in [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#theme-variables):

```css
/* was: .vaadin-full-calendar.fc[theme~="vaadin"] { --fc-event-bg-color: #2e7d32; } */
html {
    --vaadin-fc-entry-color: #2e7d32;
}
```

The table names the successors of common variables of the library 6.1:

| Library 6.1 | 8.0 |
|---|---|
| `--fc-border-color` | `--vaadin-fc-border-color` |
| `--fc-page-bg-color` | `--vaadin-fc-bg-color` |
| `--fc-small-font-size` | `--vaadin-fc-font-size-s` |
| `--fc-event-bg-color` | `--vaadin-fc-entry-color` |
| `--fc-event-border-color` | none. The border takes the entry color. For a border in another color, see [Entry colors in CSS](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-colors-in-css). |
| `--fc-event-text-color` | `--vaadin-fc-entry-text-color` |
| `--fc-bg-event-color` | `--vaadin-fc-background-entry-color` |
| `--fc-bg-event-opacity` | none. The theme shows background entries at 15% opacity. |
| `--fc-highlight-color` | `--vaadin-fc-selection-color` |
| `--fc-today-bg-color` | none. The theme marks today with a badge (`--vaadin-fc-today-color`). |
| `--fc-now-indicator-color` | `--vaadin-fc-now-indicator-color` |
| `--fc-non-business-color` | `--vaadin-fc-non-business-color` |
| `--fc-neutral-bg-color` | none |
| `--fc-list-event-hover-bg-color` | `--vaadin-fc-hover-color` |

A variable set on a class of one calendar does not reach the "+N more" popover or a dragged entry, because they are rendered outside the calendar element. Set the variable on `html` if the popover and dragged entries need it too.

The `--vaadin-fc-*` variables work only in the FullCalendar Vaadin theme. If your calendar uses another theme, such as classic (`setTheme(FullCalendarTheme.CLASSIC)`), set the variables of that theme. The classic theme reads `--fc-classic-*` variables, described in [Stock theme colors and palettes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stock-theme-colors-and-palettes):

```css
/* was: .fc { --fc-event-bg-color: #2e7d32; } */
html {
    --fc-classic-event: #2e7d32;
}
```

### Renamed Vaadin theme variables

If your CSS sets a `--vaadin-fc-*` variable of the previous version, rename it as the table shows. The theme does not read the old names. Variables that keep their name need no change. A variable without a successor has no effect anymore, so remove it.

| Previous version | 8.0 |
|---|---|
| `--vaadin-fc-bg-color` | `--vaadin-fc-bg-color` |
| `--vaadin-fc-highlight-color` | `--vaadin-fc-accent-color` |
| `--vaadin-fc-highlight-color-100` | `--vaadin-fc-today-color` for the today badge, `--vaadin-fc-hover-color` for the hover |
| `--vaadin-fc-highlight-color-200` | `--vaadin-fc-selection-color` |
| `--vaadin-fc-highlight-color-500` | none. The library 7.1 has no separate entry border color, so the border takes the entry color. |
| `--vaadin-fc-highlight-color-800` | `--vaadin-fc-background-entry-color` |
| `--vaadin-fc-highlight-text-color` | `--vaadin-fc-today-text-color` |
| `--vaadin-fc-contrast-color` | `--vaadin-fc-now-indicator-color` (it was used only for the now indicator) |
| `--vaadin-fc-contrast-color-500` | `--vaadin-fc-now-indicator-color` |
| `--vaadin-fc-neutral-color` | `--vaadin-fc-non-business-color` for non-business hours |
| `--vaadin-fc-hover-color` | `--vaadin-fc-hover-color` |
| `--vaadin-fc-font-size-s` | `--vaadin-fc-font-size-s` |

```css
/* was: html { --vaadin-fc-highlight-color: #2e7d32; --vaadin-fc-highlight-color-200: #c8e6c9; } */
html {
    --vaadin-fc-accent-color: #2e7d32;
    --vaadin-fc-selection-color: #c8e6c9;
}
```

`--vaadin-fc-highlight-color-100` also colored the overlay on a selected entry. This overlay has no successor, because the library 7.1 marks a selected entry in its own way. Remove the variable if you set it only for this overlay.

`--vaadin-fc-neutral-color` also colored other neutral backgrounds, such as the list view's day headers. They have no variable of their own. Style them with your own CSS on their [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names). Set `background`, not `background-color`, because the theme paints these backgrounds as an image. The class `fc-vaadin` marks a calendar with the FullCalendar Vaadin theme, its entries and its popover:

```css
.fc-vaadin .fc-list-day {
    background: #f5f5f5;
}
```

If you set `--vaadin-fc-highlight-color-800` for background entries, check their look. The previous version showed this color at 30% opacity. The theme shows `--vaadin-fc-background-entry-color` at 15%. To keep 30%, color the background entries with your own CSS. `--fc-event-color` is the entry's color, which the library sets on each entry:

```css
/* was: html { --vaadin-fc-highlight-color-800: #2e7d32; } */
html {
    --vaadin-fc-background-entry-color: #2e7d32;
}

.fc-vaadin .fc-bg-event {
    background-color: color-mix(in srgb, var(--fc-event-color) 30%, transparent);
}
```

The previous version also took colors from some Vaadin variables. If you changed the calendar through one of them, set the theme variable instead:

| Vaadin variable the previous version read | Set instead |
|---|---|
| `--vaadin-background-color` | `--vaadin-fc-bg-color` |
| `--vaadin-border-color-secondary` (grid lines) | `--vaadin-fc-border-color` |
| `--vaadin-border-color` (outer border) | `--vaadin-fc-border-color` |
| `--vaadin-text-color-disabled` (neutral backgrounds) | `--vaadin-fc-non-business-color` for non-business hours, your own CSS for the other neutral backgrounds as shown above |
| `--vaadin-text-color-secondary` (neutral text) | `--vaadin-fc-text-color`, from which the theme derives the neutral text |

With Lumo or Aura, the theme takes its defaults from their variables directly. It reads `--vaadin-background-color` only in an application without Lumo and Aura, and the other Vaadin variables in the table not at all.

The previous version defined the following variables but did not use them. Remove them if your CSS sets them:

- `--vaadin-fc-contrast-color-50`
- `--vaadin-fc-contrast-color-100`
- `--vaadin-fc-contrast-color-200`
- `--vaadin-fc-contrast-color-800`
- `--vaadin-fc-line-height-xs`
