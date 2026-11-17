The look of a calendar comes from its FullCalendar theme. Every calendar has one, chosen per calendar. The add-on ships the FullCalendar Vaadin theme, which is the default, and the stock themes of the FullCalendar library. You can register your own.

A FullCalendar theme is the theme mechanism of the library and styles the calendar only: its grid, its entries and its toolbar. It is separate from the Vaadin application theme (Lumo or Aura), which styles the page and the Vaadin components. Unlike Vaadin components, the calendar has no theme variants.

The FullCalendar Vaadin theme is a FullCalendar theme, not a Lumo or Aura variant. It takes its look from the Vaadin application theme, so with it the calendar matches the other Vaadin components.

## Selecting a theme

Select a theme with `setTheme(…)`:

```java
FullCalendar calendar = new FullCalendar();       // FullCalendar Vaadin theme
calendar.setTheme(FullCalendarTheme.MONARCH);
String theme = calendar.getTheme();               // "monarch"
```

The table lists the themes that ship with the add-on. Each stock theme takes its colors from a palette, a stylesheet of color variables, and the table names the palette it starts with:

| Constant | Theme | Default palette |
|---|---|---|
| `FullCalendarTheme.VAADIN` | The add-on's own theme. The default. | follows the Vaadin application theme |
| `FullCalendarTheme.CLASSIC` | The look of the FullCalendar library 6 | its only palette |
| `FullCalendarTheme.MONARCH` | Inspired by Material Design 3 | purple |
| `FullCalendarTheme.BREEZY` | Inspired by Tailwind Plus | indigo |
| `FullCalendarTheme.FORMA` | Inspired by Fluent UI | blue |
| `FullCalendarTheme.PULSE` | A minimal Apple-like design | red |

See all stock themes in every palette on the [FullCalendar demos page](https://fullcalendar.io/demos).

The theme can be changed at any time, even while the calendar is shown. View, date and entries stay.

A theme change re-renders the calendar. Like other option changes, it fires no `DatesRenderedEvent` unless you call `allowDatesRenderEventOnOptionChange(true)`.

Calendars with different themes can share a page, and each keeps its own colors.

## FullCalendar Vaadin theme

The FullCalendar Vaadin theme is the classic theme of the library, colored and sized by the Vaadin application theme. It puts the class `fc-vaadin` on the calendar element, on its "+N more" popover and on its entries, also on the entry shown while dragging.

The calendar inherits the font size and line height of your application. Day headers, day numbers, time slot labels and week numbers use the application theme's small font size. Today's day number and day header are shown as a badge in the accent color.

Entries take the accent color. The color of an entry or a resource still wins. Hovering a dot entry, a "+N more" link in a day cell or an entry of the list view shows a light accent.

### Theme variables

The theme reads the CSS variables below. Set them in your application stylesheet, on `html` for all calendars or on a class for one calendar. The theme only reads them, with a fallback to Lumo or Aura, so a value of yours wins without extra specificity.

```css
/* application stylesheet */
html {
    --vaadin-fc-accent-color: #2e7d32;
}
```

The four base colors feed the defaults of the other variables. A changed accent color, for example, also changes the entries, the selection and the today badge.

| Variable | Purpose | Default |
|---|---|---|
| `--vaadin-fc-bg-color` | Calendar background | `--lumo-base-color` / `--aura-surface-color-solid` |
| `--vaadin-fc-text-color` | Text, and the base of the neutral tones | `--lumo-body-text-color` / `--aura-neutral` |
| `--vaadin-fc-accent-color` | Accent | `--lumo-primary-color` / `--aura-accent-color` |
| `--vaadin-fc-accent-text-color` | Accent as a text color | `--lumo-primary-text-color` / `--aura-accent-text-color` |

The other variables each color one part of the calendar:

| Variable | Purpose | Default |
|---|---|---|
| `--vaadin-fc-entry-color` | Entries | accent |
| `--vaadin-fc-entry-text-color` | Text on entries | `--lumo-primary-contrast-color` / `--aura-accent-contrast-color` |
| `--vaadin-fc-background-entry-color` | Background entries | accent |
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

"Accent at 20%" means the accent color mixed with 80% transparency.

Without Lumo and Aura, the theme takes the background, text and accent colors from the `--vaadin-*` variables. It uses the accent as the accent text color, white as the entry text color and `0.875rem` as the small font size.

For one calendar, give it a class name and set the variables on that class:

```java
calendar.addClassName("team-calendar");
```

```css
.team-calendar {
    --vaadin-fc-entry-color: #6a1b9a;
}
```

The "+N more" popover and a dragged entry are rendered outside the calendar element, so they do not get the variables of such a class.

Buttons and the finer neutral tones have no variable of their own. For them, set the color variables of the classic theme (`--fc-classic-*`) on `.fc-vaadin`. The theme sets these variables inside the CSS cascade layer `fc-palette`, so CSS of yours that is not in a cascade layer wins:

```css
.fc-vaadin {
    --fc-classic-button: #e8f5e9;
}
```

To change the colors of the whole application, change the Lumo or Aura variables instead. This also changes the other Vaadin components.

### Color scheme

With this theme, the calendar follows the color scheme of your application:

```java
UI.getCurrent().getPage().setColorScheme(ColorScheme.Value.DARK);
```

One calendar can use its own color scheme (`options().setColorScheme(…)`). The option also changes the "+N more" popover and a dragged entry:

```java
calendar.options().setColorScheme("dark");   // dark calendar in a light application
calendar.options().setColorScheme(null);     // follows the application again
```

With Lumo, the option cannot make a calendar light while the application is dark. Lumo's dark mode sets fixed dark colors on the page, and the calendar inherits them. A dark calendar in a light Lumo application works, and with Aura both directions work.

## Colors and palettes

The palette of a stock theme sets the theme's color variables (`--fc-<theme>-*`) on `:root`.

The add-on loads the palette inside the cascade layer `fc-palette`, the same layer as the classic variables (`--fc-classic-*`) of the FullCalendar Vaadin theme. CSS of yours that is not in a cascade layer wins over it, whatever the load order and without extra specificity. A cascade layer of your own ranks against `fc-palette` by the order in which the layers are declared, so keep color overrides unlayered:

```css
/* application stylesheet */
:root {
    --fc-monarch-primary: #0b57d0;
    --fc-monarch-background: #f8f9fa;
}
```

Palettes act page-wide, not per calendar. The variables sit on `:root`, so two calendars with the same stock theme share its colors. A variable set on one calendar element (`#my-calendar { --fc-monarch-primary: … }`) reaches only that calendar, not its "+N more" popover or a dragged entry, as with the theme variables of the FullCalendar Vaadin theme.

To use another palette of a stock theme, import its stylesheet with `@CssImport`:

```java
@CssImport("fullcalendar/themes/monarch/palettes/green.css")
public class MyView extends VerticalLayout {
    // ...
}
```

To list the palettes of a stock theme, for example for a menu, call `FullCalendarPalette.availablePalettesFor(themeName)`. The default palette comes first. It returns an empty list for the FullCalendar Vaadin theme, for custom themes and for classic (its only palette has no name).

Unlike the FullCalendar Vaadin theme, a stock theme does not follow the color scheme of the application. To show it in its dark colors, call `options().setColorScheme("dark")` or set `data-color-scheme="dark"` on an element that contains the calendar.

For the palette files and the variables of each theme, see [Color palettes](https://fullcalendar.io/docs/color-palettes) in the FullCalendar docs.

## Styling single elements

Your own CSS can restyle single parts of the calendar, for example to give the day numbers more space or a hover effect.

Put the rules into the stylesheet of your application, and select the parts by the class names listed on [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).

The following rules give the day numbers of the month view a button-like look when hovered:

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

To change colors, set the [theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#theme-variables) of the FullCalendar Vaadin theme or change the [palette](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#colors-and-palettes) of a stock theme instead of writing your own rules.

## Custom themes

A custom theme is a FullCalendar theme plugin plus your CSS. The plugin sets the class name options of the library. See [Custom themes](https://fullcalendar.io/docs/custom-themes) in the FullCalendar docs for how to build one.

Register it in the browser with `FullCalendar.registerTheme(name, loader)`, in a frontend module your application loads with `@JsModule`. The loader runs when a calendar first selects the theme. It returns the plugin, or a module whose default export is the plugin, and loads the theme's CSS itself:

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

Register before a calendar selects the theme. Registering a name that is already registered replaces it, also a stock theme's. Calendars that already show the replaced theme keep it until they select a theme again.

A name that is not registered logs an error to the browser console, for example `FullCalendar: unknown theme "corprate"`. The calendar keeps the theme it had, or shows without a theme if it had none yet.

The [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names) are on the elements with every theme, your own included. The exception is `fc-vaadin`, which only the FullCalendar Vaadin theme sets.

## Loading themes

The FullCalendar Vaadin theme ships with the add-on. A calendar with the default theme is shown at once, without loading a theme and without being invisible first.

The stock themes and your own themes load on demand. The browser loads them the first time a calendar on the page selects them, and only then. An application that uses the default theme only does not download the others.

Until its first theme has loaded, a calendar with any other theme is rendered but invisible (`visibility: hidden`), so it never shows unstyled. When you change the theme later, the calendar keeps the previous theme until the new one has loaded.

Do not set `visibility` on the calendar element yourself, because the add-on removes that style once the theme is there.

If a theme fails to load, for example because its file cannot be fetched, the browser console shows `FullCalendar: could not load theme "<name>"` and a calendar that was waiting for it shows without a theme. Selecting the theme again tries again.
