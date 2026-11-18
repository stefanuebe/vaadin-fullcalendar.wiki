FullCalendar can be styled with themes. Each theme brings its own set of colors and other styles.

The add-on ships the stock themes of the FullCalendar library and a Vaadin theme, which makes the calendar match your current Lumo or Aura theme. Besides that, you can also register your own theme.

Alternatively, you can also style the calendar directly with CSS. See [Style without themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes) for details.

## Selecting a theme

Each calendar selects its theme with `setTheme(…)`, either with a `FullCalendarTheme` constant or with the name of a registered theme:

```java
FullCalendar calendar = new FullCalendar();       // FullCalendar Vaadin theme
calendar.setTheme(FullCalendarTheme.MONARCH);
String theme = calendar.getTheme();               // "monarch"
```

The table lists the themes that ship with the add-on. Each stock theme takes its colors from a palette, a stylesheet of color variables. The table names the palette it starts with:

| Constant | Theme | Default palette |
|---|---|---|
| `FullCalendarTheme.VAADIN` | The FullCalendar Vaadin theme, the add-on's own. The default. | follows the Vaadin application theme |
| `FullCalendarTheme.CLASSIC` | The look of the FullCalendar library 6 | its only palette |
| `FullCalendarTheme.MONARCH` | Inspired by Material Design 3 | purple |
| `FullCalendarTheme.BREEZY` | Inspired by Tailwind Plus | indigo |
| `FullCalendarTheme.FORMA` | Inspired by Fluent UI | blue |
| `FullCalendarTheme.PULSE` | A minimal Apple-like design | red |

See all stock themes in every palette on the [FullCalendar demos page](https://fullcalendar.io/demos).

The theme can be changed at any time, even while the calendar is shown. View, date and entries stay. Calendars with different themes can share a page, and each keeps its own colors.

A theme change re-renders the calendar. Like other option changes, it fires no `DatesRenderedEvent` unless you call `allowDatesRenderEventOnOptionChange(true)`.

## FullCalendar Vaadin theme

The FullCalendar Vaadin theme is colored and sized by the Vaadin application theme.

The calendar inherits the font size and line height of your application and takes its colors and its small font size from the Vaadin CSS custom properties. Day headers, day numbers, time slot labels and week numbers use that small font size. Today's day number and day header are shown as a badge in the accent color.

Entries take the accent color, unless an entry or its resource has a color of its own. A day cell shows a "+N more" link when the day has more entries than fit. Hovering a dot entry (an entry shown as a dot in a day grid view, such as the month view), a "+N more" link or an entry of the list view shows a light accent.

### Theme variables

The theme reads CSS variables, listed in the tables further down this section. Set them in your application stylesheet:

```css
/* application stylesheet */
html {
    --vaadin-fc-accent-color: #2e7d32;
}
```

By default, these variables take their values from the Vaadin CSS custom properties. If you override, for instance, the Lumo variables in your styles, the calendar picks them up automatically.

Depending on where you define the variables, they affect one or multiple calendars. When you define them on `html` or `body`, they apply to all calendars. To narrow the scope, define them in a CSS class and apply that class to a calendar or a container:

```java
calendar.addClassName("team-calendar");
```

```css
.team-calendar {
    --vaadin-fc-entry-color: #6a1b9a;
}
```

The "+N more" popover and a dragged entry are rendered outside the calendar element, so they do not get variables set on that class.

Four of the variables are base colors: background, text, accent and accent text. The defaults of the other color variables, except the text on entries, are derived from them. A changed accent color, for example, also changes the entries, the selection and the today badge.

| Variable | Purpose | Default |
|---|---|---|
| `--vaadin-fc-bg-color` | Calendar background | `--lumo-base-color` / `--aura-surface-color-solid` |
| `--vaadin-fc-text-color` | Text, and the base of the neutral tones | `--lumo-body-text-color` / `--aura-neutral` |
| `--vaadin-fc-accent-color` | Accent | `--lumo-primary-color` / `--aura-accent-color` |
| `--vaadin-fc-accent-text-color` | Accent as a text color | `--lumo-primary-text-color` / `--aura-accent-text-color` |

The other variables each set one part of the calendar. In the table, "accent at 20%" means the accent color at 20% opacity, and "text at 12%" the text color at 12% opacity.

| Variable | Purpose | Default |
|---|---|---|
| `--vaadin-fc-entry-color` | Entries | accent |
| `--vaadin-fc-entry-text-color` | Text on entries | `--lumo-primary-contrast-color` / `--aura-accent-contrast-color` |
| `--vaadin-fc-background-entry-color` | Background entries, shown at 15% opacity | accent |
| `--vaadin-fc-selection-color` | Selected dates and time slots | accent at 20% |
| `--vaadin-fc-today-color` | Background of the today badge | accent at 10% |
| `--vaadin-fc-today-text-color` | Text of the today badge | accent text |
| `--vaadin-fc-now-indicator-color` | Now indicator | text at 50% |
| `--vaadin-fc-hover-color` | Hovered dot entries, "+N more" links in day cells and list view entries | accent at 10% |
| `--vaadin-fc-focus-color` | The same elements when focused with the keyboard | text at 8%, in the list view 4% |
| `--vaadin-fc-active-color` | The same elements while pressed | text at 14%, in the list view 8% |
| `--vaadin-fc-border-color` | Grid lines | text at 12% |
| `--vaadin-fc-non-business-color` | Non-business hours | text at 4% |
| `--vaadin-fc-font-size-s` | Small text, such as day headers, day numbers and time slot labels | `--lumo-font-size-s` / `--aura-font-size-s` |

If your application uses neither Lumo nor Aura, the theme falls back to the `--vaadin-*` variables that all Vaadin components share, and to fixed values:

- background, text and accent come from `--vaadin-background-color`, `--vaadin-text-color` and `--vaadin-focus-ring-color`
- the accent text is the accent color
- the text on entries is white
- the small font size is `0.875rem`

Some parts have no variable of their own, such as the neutral backgrounds of the day headers in the list view, or the opacity of background entries. Change them with your own CSS on their [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names), in CSS that is not in a cascade layer. Where a theme variable exists, use it instead, in line with the recommendation in [Style without themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes).

For the neutral backgrounds, set `background`, not `background-color`, because the theme paints them as a gradient, which is a background image. The second rule shows background entries at 30% instead of 15%:

```css
/* application stylesheet */
.fc-vaadin .fc-list-day {
    background: #f1f8e9;
}

.fc-vaadin .fc-bg-event {
    background-color: color-mix(in srgb, var(--fc-event-color) 30%, transparent);
}
```

`--fc-event-color` is the color of the entry, which the library sets on the element of the entry. [Colors and class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#colors-and-class-names) explains it.

### Color scheme

With this theme, the calendar follows the color scheme of your application (`Page.setColorScheme(…)`).

One calendar can use its own color scheme (`options().setColorScheme(…)`). The option also changes the "+N more" popover and a dragged entry:

```java
calendar.options().setColorScheme("dark");   // dark calendar in a light application
calendar.options().setColorScheme(null);     // follows the application again
```

With Lumo, the option cannot make a calendar light while the application is dark. Lumo's dark mode sets fixed dark colors on the page, and the calendar inherits them. A dark calendar in a light Lumo application works, and with Aura both directions work.

## Stock theme colors and palettes

Most stock themes come with several palettes. To use a palette other than the default, import its stylesheet with `@CssImport`:

```java
@CssImport("fullcalendar/themes/monarch/palettes/green.css")
public class MyView extends VerticalLayout {
    // ...
}
```

A palette sets the light colors of its theme as variables (`--fc-<theme>-*`) on `:root`.

To change single colors, set these variables in your application stylesheet:

```css
/* application stylesheet */
:root {
    --fc-monarch-primary: #0b57d0;
    --fc-monarch-background: #f8f9fa;
}
```

The add-on loads the default palette of each stock theme inside the CSS cascade layer `fc-palette`. Color variables you set in CSS that is not in a cascade layer win over it, whatever the load order and without extra specificity. Inside a cascade layer of your own, they lose to it if your layer is declared before `fc-palette`, so keep color overrides outside any layer.

A palette you import with `@CssImport` is not in that layer. Between it and your own color variables, the one that loads later wins.

Palettes act page-wide, not per calendar, so two calendars with the same stock theme share its colors. As with the theme variables, a variable set on one calendar (`.team-calendar { --fc-monarch-primary: … }`) does not reach its "+N more" popover or a dragged entry.

Unlike the FullCalendar Vaadin theme, a stock theme does not follow the color scheme of the application. To show it in its dark colors, call `options().setColorScheme("dark")` or set `data-color-scheme="dark"` on an element that contains the calendar, such as `<html>`. If you set the attribute on an element inside `<body>`, the "+N more" popover and a dragged entry keep their light colors, because the library renders them directly into `<body>`.

A palette sets its dark colors on the element that carries `data-color-scheme="dark"`. A variable you set on `:root` therefore does not change a dark calendar. To change a dark color, set the variable on `[data-color-scheme="dark"]`:

```css
/* application stylesheet */
[data-color-scheme="dark"] {
    --fc-monarch-primary: #a8c7fa;
}
```

`FullCalendarPalette.availablePalettesFor(themeName)` returns the names of the palettes of a stock theme, the default palette first. For the FullCalendar Vaadin theme, for custom themes and for classic (its only palette has no name), it returns an empty list.

For the palette files and the variables of each theme, see [Color palettes](https://fullcalendar.io/docs/color-palettes) in the FullCalendar docs.

## Custom themes

A custom theme is a FullCalendar theme plugin plus your CSS. The plugin tells the library which CSS classes to put on each part of the calendar. See [Custom themes](https://fullcalendar.io/docs/custom-themes) in the FullCalendar docs for how to build one.

Register it in the browser with `FullCalendar.registerTheme(name, loader)`, in a frontend module your application loads with `@JsModule`:

```ts
// frontend/corporate-theme/register.ts
import {FullCalendar} from 'Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar';

FullCalendar.registerTheme('corporate', () => import('./corporate-theme'));
```

```ts
// frontend/corporate-theme/corporate-theme.ts
import {PluginInput} from 'fullcalendar';
import './corporate-theme.css';

const corporateTheme: PluginInput = {
    name: 'corporate-theme',
    optionDefaults: {
        eventClass: 'corporate-entry',
        // … one class name option per element. See the FullCalendar docs
    },
};

export default corporateTheme;
```

```java
@JsModule("./corporate-theme/register.ts")
public class MyView extends VerticalLayout {
    public MyView() {
        FullCalendar calendar = new FullCalendar();
        calendar.setTheme("corporate");
        add(calendar);
    }
}
```

The loader returns the plugin, or a module whose default export is the plugin. The add-on loads no CSS for a custom theme, so the module imports it, as `corporate-theme.ts` does.

Register before a calendar selects the theme.

Registering a name that is already registered replaces that theme. This also works for the stock themes. Calendars that already show the replaced theme keep it until they select a theme again.

A name that is not registered logs an error to the browser console, for example `FullCalendar: unknown theme "corprate"`. The calendar keeps the theme it had, or shows without a theme if it had none yet.

## Loading themes

The FullCalendar Vaadin theme ships with the add-on. A calendar with the default theme is shown at once.

The stock themes and your own themes load on demand. The browser loads them the first time a calendar on the page selects them, and only then. An application that uses the default theme only does not download the others.

Until its first theme has loaded, a calendar with a stock or custom theme is rendered but invisible (`visibility: hidden`), so it never shows unstyled. When you change the theme later, the calendar keeps the previous theme until the new one has loaded.

Do not set `visibility` on the calendar element yourself, because the add-on removes that style once the theme is there.

If a theme fails to load, for example because its file cannot be fetched, the browser console shows `FullCalendar: could not load theme "<name>"` and the calendar keeps the theme it had, or shows without a theme if it had none yet.

## Style without themes

Your own CSS can restyle single parts of the calendar, for example to give the day numbers more space or a hover effect. However, we recommend using themes to style the overall look and changing only small parts with your own CSS that a theme does not cover.

Put the rules into the stylesheet of your application and select the parts by the class names listed in this section. The following rules give the day numbers of the month view a button-like look when hovered:

```css
/* application stylesheet */
.fc .fc-daygrid-day-number {
    border-radius: 3px;
    padding-inline: 6px;
    transition: background 200ms;
}

.fc .fc-daygrid-day-number:hover {
    background: color-mix(in srgb, currentColor 10%, transparent);
}
```

### Stable class names

The FullCalendar library renders class names that are generated at build time and can change with any library update. Only the class names listed in the tables below are stable. The add-on adds them to the elements the library renders. They are public API and stay stable across library upgrades within a major version of the add-on. They stand beside the classes the library renders and the class names you set yourself, and never replace them.

They are on the elements with every theme, your own included. The class names of the scheduler views are on the [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#stable-class-names) page.

The DOM structure around these class names is not stable. Select an element by its class, not by where it sits in the DOM or by its tag:

```css
/* depends on the structure, can break with a library update */
.fc-daygrid-day > div { }
.fc-daygrid-day-top > div { }

/* stable */
.fc-daygrid-day { }
.fc-daygrid-day-number { }
```

### Calendar and views

| Class | Element |
|---|---|
| `fc` | calendar root (the `vaadin-full-calendar` element) |
| `fc-view` | view container |
| `fc-<viewType>-view` | view container such as `fc-dayGridMonth-view`, `fc-timeGridWeek-view` |
| `fc-daygrid`, `fc-timegrid`, `fc-list`, `fc-multimonth` | view container of a view of that type |
| `fc-vaadin` | calendar root, entries and the popover of a "+N more" link, only with the [FullCalendar Vaadin theme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#fullcalendar-vaadin-theme) |

### Toolbar

| Class | Element |
|---|---|
| `fc-toolbar` | header and footer toolbar |
| `fc-header-toolbar`, `fc-footer-toolbar` | the respective toolbar |
| `fc-toolbar-title` | title |
| `fc-button` | every toolbar button |
| `fc-<name>-button` | button by name such as `fc-prev-button`, `fc-today-button`, `fc-dayGridMonth-button` |
| `fc-button-active` | selected view button |

### Days

| Class | Element |
|---|---|
| `fc-day` | day header cell, day cell, time grid column |
| `fc-day-today`, `fc-day-past`, `fc-day-future` | day relative to today |
| `fc-day-other` | day of the previous or next month that a month view shows |
| `fc-day-sun` … `fc-day-sat` | weekday |
| `fc-col-header-cell`, `fc-col-header-cell-cushion` | day header cell and its content |
| `fc-daygrid-day` | day cell in the day grid |
| `fc-daygrid-day-top`, `fc-daygrid-day-number` | top area of the day cell and the day number |
| `fc-daygrid-day-events` | entry area of the day cell |
| `fc-daygrid-week-number` | week number in the day grid |

### Time grid

The time grid divides each day into slots, rows that each cover a fixed time span such as 30 minutes. A slot has a label on the time axis and a lane, the row across the day columns.

| Class | Element |
|---|---|
| `fc-timegrid-axis` | cells of the time axis column |
| `fc-timegrid-slot` | slot label and slot lane |
| `fc-timegrid-slot-label`, `fc-timegrid-slot-lane` | slot label / slot lane |
| `fc-timegrid-slot-minor` | slot without a label |
| `fc-timegrid-col` | day column |
| `fc-timegrid-now-indicator-line`, `fc-timegrid-now-indicator-arrow` | line and arrow that mark the current time |

### Selection and business hours

| Class | Element |
|---|---|
| `fc-highlight` | selected date range |
| `fc-non-business` | non-business hours |

### Entries

Class names of entries contain `event`, the library's word for an entry.

An entry that spans several weeks or day columns is drawn as several pieces, called segments, and each segment carries the classes below.

| Class | Element |
|---|---|
| `fc-event` | every entry except background entries |
| `fc-event-start`, `fc-event-end` | segment that holds the entry's start / end |
| `fc-event-past`, `fc-event-today`, `fc-event-future` | entry relative to today |
| `fc-event-selected` | selected entry |
| `fc-event-mirror` | copy of the entry rendered while the user drags or resizes it |
| `fc-event-draggable`, `fc-event-dragging` | draggable entry / entry being dragged, the latter also on its copy |
| `fc-event-resizable`, `fc-event-resizing` | resizable entry / entry being resized |
| `fc-event-main` | inner content of the entry |
| `fc-event-time`, `fc-event-title` | time and title |
| `fc-event-resizer`, `fc-event-resizer-start`, `fc-event-resizer-end` | resize handles |
| `fc-bg-event` | background entry |
| `fc-h-event` | entry drawn as a bar in the day grid, the all-day row of the time grid and the timeline |
| `fc-v-event`, `fc-timegrid-event` | entry in the time slots of the time grid |
| `fc-daygrid-event` | entry in the day grid and in the all-day row of the time grid |
| `fc-daygrid-block-event` | entry drawn as a bar in the day grid and in the all-day row of the time grid |
| `fc-daygrid-dot-event` | entry drawn as a dot followed by its time and title in the day grid |
| `fc-daygrid-event-dot` | the dot of such an entry |
| `fc-list-event`, `fc-list-event-dot`, `fc-list-event-time`, `fc-list-event-title` | entry row in the list view, and its dot, time and title |

### More-links and popover

A "+N more" link opens a popover with all entries of its day.

| Class | Element |
|---|---|
| `fc-more-link` | every "+N more" link |
| `fc-daygrid-more-link` | the link in the day grid and in the all-day row of the time grid |
| `fc-timegrid-more-link` | the link in the time slots of the time grid |
| `fc-popover`, `fc-more-popover` | any popover / the popover of a "+N more" link |
| `fc-popover-header`, `fc-popover-title`, `fc-popover-close`, `fc-popover-body` | parts of the popover |

### List view

The classes of the entries in the list view are listed in the [entries table](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#entries) above.

| Class | Element |
|---|---|
| `fc-list-day` | day heading |
| `fc-list-day-cushion`, `fc-list-day-text`, `fc-list-day-side-text` | texts of the day heading |
| `fc-list-empty` | "no entries" message |

### Multi-month view

| Class | Element |
|---|---|
| `fc-multimonth-month` | one month |
| `fc-multimonth-title` | month title |

The months are day grids. Their days, entries and "+N more" links carry the same classes as in the day grid view, such as `fc-daygrid-day` and `fc-daygrid-event`. The view itself carries `fc-multimonth`, not `fc-daygrid`.
