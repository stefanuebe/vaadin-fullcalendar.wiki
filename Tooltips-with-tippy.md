This page explains how to show the browser's own tooltip and how to show richer tooltips with the JavaScript library [tippy.js](https://atomiks.github.io/tippyjs/).

## The browser's tooltip

The calendar shows no tooltip for entries by default. The simplest tooltip is the `title` attribute of an entry's HTML element.

A [callback](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) that runs when the element is added to the page sets this attribute. In the callbacks of the FullCalendar library, the entry is `info.event` and its HTML element is `info.el`:

```java
calendar.options().setEntryDidMount(JsCallback.of("""
        function(info) {
            info.el.title = info.event.title;
        }"""));
```

For background entries, set the same callback with `options().setBackgroundEntryDidMount(…)`.

## Tooltips with tippy.js

The browser's tooltip shows plain text and cannot be styled. tippy.js shows tooltips that can be styled and can hold more than plain text. It comes as an npm package with its own CSS.

A callback set on the server is the text of a JavaScript function and cannot import a package. A small TypeScript module of your own therefore imports tippy.js and makes it available as the global function `tippy`:

```ts
// src/main/frontend/tippy-global.ts
import tippy from 'tippy.js';

(window as any).tippy = tippy;
```

The Vaadin view that shows the calendar declares the npm package of tippy.js and loads both the module and the tippy.js CSS. Its callbacks create a tooltip when an entry's HTML element is added to the page and remove it when the element is removed:

```java
@Route("calendar")
@JsModule("./tippy-global.ts")
@NpmPackage(value = "tippy.js", version = "6.3.7")
@CssImport("tippy.js/dist/tippy.css")
public class CalendarView extends VerticalLayout {

    public CalendarView() {
        FullCalendar calendar = new FullCalendar();
        calendar.options().setEntryDidMount(JsCallback.of("""
                function(info) {
                    if (!info.isMirror) {
                        tippy(info.el, {
                            content: info.event.extendedProps.description ?? info.event.title
                        });
                    }
                }"""));
        calendar.options().setEntryWillUnmount(JsCallback.of("""
                function(info) {
                    info.el._tippy?.destroy();
                }"""));
        add(calendar);
    }
}
```

The tooltip shows the extended prop `description` of the entry, or its title when the entry has no description. Set the description on the server with `entry.setExtendedProp("description", "Room 101")`.

`info.isMirror` is true for the copy of an entry that follows the mouse while the user drags the entry. The callback gives this copy no tooltip, so no tooltip follows the mouse during a drag.

For background entries, set the same callbacks with `options().setBackgroundEntryDidMount(…)` and `options().setBackgroundEntryWillUnmount(…)`.

### Themes and other settings

Besides its default theme, tippy.js comes with themes such as `light`.

To use one, load its CSS with `@CssImport("tippy.js/themes/light.css")` and add `theme: 'light'` to the settings passed to `tippy(…)`.

The [tippy.js documentation](https://atomiks.github.io/tippyjs/v6/all-props/) describes the other settings, such as placement and delay.
