The look of a calendar comes from its FullCalendar theme. Every calendar has one, chosen per calendar. The addon ships the Vaadin FullCalendar theme, which is the default, and FullCalendar's five stock themes, the themes that come with FullCalendar itself. You can register your own. Stock themes take their colors from a palette, see [Colors and palettes](#colors-and-palettes).

A FullCalendar theme is FullCalendar's own theme mechanism and styles the calendar only: its grid, its entries and its toolbar. It is separate from the Vaadin application theme (Lumo or Aura), which styles the page and the Vaadin components. The calendar has no theme variants.

The Vaadin FullCalendar theme is a FullCalendar theme, not a Lumo or Aura variant. It takes its look from the Vaadin application theme, so with it the calendar matches the other Vaadin components.

## Selecting a theme

```java
FullCalendar calendar = new FullCalendar();       // Vaadin FullCalendar theme
calendar.setTheme(FullCalendarTheme.MONARCH);
String theme = calendar.getTheme();               // "monarch"
```

The theme can be changed at any time, also while the calendar is shown. View, date and entries stay. Calendars with different themes can share a page.

| Constant | Theme | Default palette |
|---|---|---|
| `FullCalendarTheme.VAADIN` | The addon's own theme, which follows the Vaadin application theme (Lumo or Aura). The default. | follows the Vaadin application theme |
| `FullCalendarTheme.CLASSIC` | The look of FullCalendar 6 | its only palette |
| `FullCalendarTheme.MONARCH` | Inspired by Material Design 3 | purple |
| `FullCalendarTheme.BREEZY` | Inspired by Tailwind Plus | indigo |
| `FullCalendarTheme.FORMA` | Inspired by Fluent UI | blue |
| `FullCalendarTheme.PULSE` | A minimal Apple-like design | red |

See all stock themes in every palette on the [FullCalendar demos page](https://fullcalendar.io/demos).

## Loading

The browser loads a theme the first time a calendar on the page selects it, and only then. An application that uses one theme does not download the others.

Until its first theme has loaded, the calendar is rendered but invisible (`visibility: hidden`), so it never shows unstyled. When you change the theme later, the calendar keeps the previous theme until the new one has loaded. Do not set `visibility` on the calendar element yourself, because the addon removes that style once the theme is there.

If a theme fails to load, for example because its file cannot be fetched, the browser console shows `FullCalendar: could not load theme "<name>"` and a calendar that was waiting for it shows without a theme. Selecting the theme again tries again.

Each theme change re-renders the calendar. Like other option changes it fires no `DatesRenderedEvent`, unless you call `allowDatesRenderEventOnOptionChange(true)`.

## Colors and palettes

Each stock theme comes with its default palette, a stylesheet that sets the theme's color variables (`--fc-<theme>-*`) on `:root`. The addon loads it inside the CSS cascade layer `fc-palette`. Any CSS of yours that is not in a cascade layer wins over it, whatever the load order, so overriding a color needs no extra specificity. A cascade layer of your own ranks against `fc-palette` by the order in which the layers are declared, so keep color overrides unlayered:

```css
/* application stylesheet */
:root {
    --fc-monarch-primary: #0b57d0;
    --fc-monarch-background: #f8f9fa;
}
```

To use another palette of a stock theme, import its stylesheet with `@CssImport`:

```java
@CssImport("fullcalendar/themes/monarch/palettes/green.css")
public class MyView extends VerticalLayout {
    // ...
}
```

Palettes act page-wide, not per calendar. The variables sit on `:root`, and FullCalendar renders the more-link popover and the dragged entry outside the calendar element. Two calendars with the same theme therefore always share its colors.

Overriding a variable on one calendar element (`#my-calendar { --fc-monarch-primary: … }`) reaches the calendar, but not its popover or dragged entries.

For the palette files and the variables of each theme see [Color palettes](https://fullcalendar.io/docs/color-palettes) in the FullCalendar docs.

## Custom themes

A custom theme is a FullCalendar theme plugin: a plugin that sets FullCalendar's class name options, plus your CSS. See [Custom themes](https://fullcalendar.io/docs/custom-themes) in the FullCalendar docs for how to build one.

Register it in the browser under a name, in a frontend module your application loads with `@JsModule`. The loader runs when a calendar first selects the theme. It returns the plugin, or a module whose default export is the plugin, and loads the theme's CSS itself:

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
        // … one class name option per element, see the FullCalendar docs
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

The [stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names) are on the elements with every theme, your own included.
