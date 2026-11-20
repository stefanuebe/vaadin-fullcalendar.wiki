This page is part of the [Migration guide 7.3 to 8.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0), which lists the upgrade steps. Where this page says "the previous version", it means 7.3.

## Theming and CSS

The FullCalendar library 7.1 ships its styling as themes, and the add-on styles the calendar with its own FullCalendar Vaadin theme. Check the following sections if your application styles the calendar with CSS or uses theme variants (`FullCalendarVariant`, `addThemeName`). Otherwise your code needs no change.

### Class names and DOM structure

The library 7.1 renders different elements and class names from the library 6.1. If your CSS targets `fc-*` class names, check your selectors against [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names). The add-on adds the class names listed there to the elements the library renders, including the popover and the dragged entry. CSS that targets these classes keeps matching.

CSS that targets any other `fc-*` class, or that depends on the former DOM structure (`td`, `.fc-daygrid-day-frame`, `> a`), has to move to the stable class names:

```css
/* was: .fc-daygrid-day-frame { background: #eee; } */
.fc-daygrid-day {
    background: #eee;
}
```

If no stable class name fits, set your own class with a [class name option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-FullCalendar-and-options#class-name-options-take-a-string). The [CSS migration guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-css) names the option for each former class name, or says that it has none.

The "+N more" popover is now rendered outside the calendar element. A selector that scopes it with a class of the calendar, such as `.my-calendar .fc-popover`, no longer matches it. Give the popover its own class with `calendar.options().setPopoverClass("my-popover")`, or select `.fc-popover` directly.

### Removed theme variants

`FullCalendarVariant` is removed, and `FullCalendar` no longer implements `HasTheme`, because FullCalendar themes replace theme variants. The table names replacements for the removed methods.

| Previous version | 8.0 |
|---|---|
| `addThemeVariants(FullCalendarVariant.VAADIN)` | Remove the call. The FullCalendar Vaadin theme is the default. |
| `removeThemeVariants(FullCalendarVariant.VAADIN)` | `setTheme(FullCalendarTheme.CLASSIC)`, the classic theme of the library, or any other FullCalendar theme |
| `hasThemeVariant(FullCalendarVariant.VAADIN)` | `FullCalendarTheme.VAADIN.equals(getTheme())` |
| `addThemeName("my-look")` and CSS on `[theme~="my-look"]` | `addClassName("my-look")` and CSS on `.my-look` |
| Other methods of `HasTheme`, such as `setThemeName`, `removeThemeName` or `hasThemeName` | The matching `…ClassName` method of `HasStyle`, such as `removeClassName`. Replace `setThemeName` with `addClassName`. `setClassName` also removes the class `vaadin-full-calendar` that the add-on sets. |

The calendar element has no `theme` attribute anymore. Rewrite selectors such as `vaadin-full-calendar[theme~="vaadin"]` to one of these:

- the element name `vaadin-full-calendar`
- the class `vaadin-full-calendar`, which the add-on still sets
- a class you add with `addClassName`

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
| `--fc-outer-border-color` | `--vaadin-fc-border-color` |
| `--fc-page-bg-color` | `--vaadin-fc-bg-color` |
| `--fc-small-font-size` | none. Entries use the theme's own font sizes. `--vaadin-fc-font-size-s` sizes the day headers, day numbers, time slot labels and week numbers. |
| `--fc-event-bg-color` | `--vaadin-fc-entry-color` |
| `--fc-event-border-color` | none. The border takes the entry color. For a border in another color, see [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors). |
| `--fc-event-text-color` | `--vaadin-fc-entry-text-color` |
| `--fc-bg-event-color` | `--vaadin-fc-background-entry-color` |
| `--fc-bg-event-opacity` | none. See [Looks without a variable](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#looks-without-a-variable) to set the opacity. |
| `--fc-highlight-color` | `--vaadin-fc-selection-color` |
| `--fc-today-bg-color` | none. The theme marks today with a badge (`--vaadin-fc-today-color`). To tint today's cell, use your own CSS on `.fc-daygrid-day.fc-day-today, .fc-timegrid-col.fc-day-today`. |
| `--fc-now-indicator-color` | `--vaadin-fc-now-indicator-color` |
| `--fc-non-business-color` | `--vaadin-fc-non-business-color` |
| `--fc-neutral-bg-color` | none. See [Looks without a variable](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#looks-without-a-variable) to style the neutral backgrounds. |
| `--fc-neutral-text-color` | none. The theme derives the neutral text from `--vaadin-fc-text-color`. |
| `--fc-list-event-hover-bg-color` | `--vaadin-fc-hover-color` |

The `--vaadin-fc-*` variables work only in the FullCalendar Vaadin theme. If your calendar uses another theme, such as classic (`setTheme(FullCalendarTheme.CLASSIC)`), set the variables of that theme. The classic theme reads `--fc-classic-*` variables, described in [Stock theme colors and palettes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stock-theme-colors-and-palettes). The [CSS migration guide of the library](https://fullcalendar.io/docs/upgrading-from-v6-css) names the classic successor of each library 6.1 variable, or says that it has none:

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
| `--vaadin-fc-highlight-color` | `--vaadin-fc-accent-color` |
| `--vaadin-fc-highlight-color-100` | `--vaadin-fc-today-color` for the today badge, `--vaadin-fc-hover-color` for the hover background |
| `--vaadin-fc-highlight-color-200` | `--vaadin-fc-selection-color` |
| `--vaadin-fc-highlight-color-500` | none. The border takes the entry color. For a border in another color, see [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors). |
| `--vaadin-fc-highlight-color-800` | `--vaadin-fc-background-entry-color`. For the opacity, see [Looks without a variable](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#looks-without-a-variable). |
| `--vaadin-fc-highlight-text-color` | `--vaadin-fc-today-text-color` |
| `--vaadin-fc-contrast-color` | `--vaadin-fc-now-indicator-color`. The previous version used the old variable only for the now indicator, at 50% opacity. Set the new variable with the opacity you want, such as `color-mix(in srgb, <color> 50%, transparent)`. |
| `--vaadin-fc-contrast-color-500` | `--vaadin-fc-now-indicator-color` |
| `--vaadin-fc-neutral-color` | `--vaadin-fc-non-business-color` for non-business hours, your own CSS for the other neutral backgrounds. See [Looks without a variable](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#looks-without-a-variable) |

```css
/* was: html { --vaadin-fc-highlight-color: #2e7d32; --vaadin-fc-highlight-color-200: #c8e6c9; } */
html {
    --vaadin-fc-accent-color: #2e7d32;
    --vaadin-fc-selection-color: #c8e6c9;
}
```

`--vaadin-fc-highlight-color-100` also colored the overlay on a selected entry. This overlay has no successor, because the library 7.1 marks a selected entry in its own way. Remove the variable if you set it only for this overlay.

The previous version defined the following variables but did not use them. Remove them if your CSS sets them:

- `--vaadin-fc-contrast-color-50`
- `--vaadin-fc-contrast-color-100`
- `--vaadin-fc-contrast-color-200`
- `--vaadin-fc-contrast-color-800`
- `--vaadin-fc-line-height-xs`

### Vaadin variables the theme no longer reads

The previous version took some colors from Vaadin variables. If you changed the calendar through one of them, set the theme variable instead:

| Vaadin variable the previous version read | Set instead |
|---|---|
| `--vaadin-background-color` (with Lumo or Aura) | `--vaadin-fc-bg-color` |
| `--vaadin-border-color-secondary` (grid lines) | `--vaadin-fc-border-color` |
| `--vaadin-border-color` (outer border) | `--vaadin-fc-border-color` |
| `--vaadin-text-color-disabled` (neutral backgrounds) | `--vaadin-fc-non-business-color` for non-business hours, your own CSS for the other neutral backgrounds. See [Looks without a variable](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#looks-without-a-variable) |
| `--vaadin-text-color-secondary` (neutral text) | none of its own. `--vaadin-fc-text-color` sets all text, and the theme derives the neutral text from it. |

With Lumo or Aura, the theme takes its default colors from the Lumo or Aura variables, so a change to those variables also changes the calendar. Set the `--vaadin-fc-*` variables if the calendar should look different from the rest of the application.

### Where the theme variables take effect

If your CSS sets theme variables on a class, check that the class reaches the elements you want to style.

The entry color variables (`--vaadin-fc-entry-color`, `--vaadin-fc-entry-text-color`, `--vaadin-fc-background-entry-color`) color all entries of a calendar. Setting them on the class of a single entry has no effect. To color single entries, use `entry.setColor(…)`. See [Entry and entry source colors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Entries#entry-and-entry-source-colors).

A variable set on a class of one calendar does not reach the "+N more" popover or a dragged entry. Set the variable on `html` if they need it too. For the popover of one calendar, you can instead give the popover a class with `setPopoverClass`, as in [Class names and DOM structure](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.3-to-8.0-Theming#class-names-and-dom-structure), and set the variable on that class as well.

### Looks without a variable

Some looks have no variable: the opacity of background entries and neutral backgrounds such as the list view's day headers.

Background entries show their color at 15% opacity. The previous version showed `--vaadin-fc-highlight-color-800` at 30%. If you set this variable for background entries, check their look. To keep 30%, color the background entries with your own CSS. Use `--fc-event-color`, the color the library sets on each entry:

```css
/* was: html { --vaadin-fc-highlight-color-800: #2e7d32; } */
html {
    --vaadin-fc-background-entry-color: #2e7d32;
}

.fc-vaadin .fc-bg-event {
    background-color: color-mix(in srgb, var(--fc-event-color) 30%, transparent);
}
```

To style neutral backgrounds other than non-business hours, such as the list view's day headers, use your own CSS on their [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names). Set `background`, not `background-color`, because the theme paints these backgrounds as an image. Scope the rule with the class `fc-vaadin`. The FullCalendar Vaadin theme sets it on the calendar, its entries and its popover:

```css
.fc-vaadin .fc-list-day {
    background: #f5f5f5;
}
```
