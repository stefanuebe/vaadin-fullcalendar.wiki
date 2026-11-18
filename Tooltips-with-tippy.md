The calendar shows no tooltips for entries by default. This page explains how to show the browser's own tooltip and how to show richer tooltips with the JavaScript library [tippy.js](https://atomiks.github.io/tippyjs/) in a subclass of the calendar.

## The browser's tooltip

The simplest tooltip is the `title` attribute of an entry's HTML element. A [callback](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) that runs when the element is added to the page sets it. In the callbacks of the FullCalendar library, the entry is `info.event` and its HTML element is `info.el`:

```java
calendar.options().setEntryDidMount(JsCallback.of("""
        function(info) {
            info.el.title = info.event.title;
        }"""));
```

For background entries, set the same callback with `options().setBackgroundEntryDidMount(…)`.

## Tooltips with tippy.js

tippy.js shows styled tooltips. It comes as an npm package with its own CSS. A callback set on the server is function text and cannot import the package, so a [subclass](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Subclassing-FullCalendar) of the calendar loads the package and its CSS.

After `super.initCalendar()`, the TypeScript class sets two callbacks of the FullCalendar library. `eventDidMount`, the callback behind `setEntryDidMount`, creates a tooltip when an entry's HTML element is added to the page. `eventWillUnmount` removes the tooltip when the element is removed:

```ts
// frontend/full-calendar-with-tooltip.ts
import {FullCalendar} from 'Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar';
import tippy from 'tippy.js';

export class FullCalendarWithTooltip extends FullCalendar {

    override initCalendar() {
        super.initCalendar();

        this.calendar.setOption('eventDidMount', (info: any) => {
            if (!info.isMirror) {
                tippy(info.el, {
                    content: info.event.extendedProps.description ?? info.event.title,
                    theme: 'light'
                });
            }
        });
        this.calendar.setOption('eventWillUnmount', (info: any) => info.el._tippy?.destroy());
    }
}

customElements.define('full-calendar-with-tooltip', FullCalendarWithTooltip);
```

The tooltip shows the extended prop `description` of the entry, or its title when the entry has no description. Set the description on the server with `entry.setExtendedProp("description", "Room 101")`.

`info.isMirror` is true for the copy of an entry that follows the mouse while the user drags the entry. It gets no tooltip.

The subclass replaces the `eventDidMount` callback that the add-on sets, and any `eventWillUnmount` callback. As a result, callbacks set with `options().setEntryDidMount(…)` or `options().setEntryWillUnmount(…)` and listeners for [native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events) no longer run. Entry elements also no longer get the `id` that lets a component such as a `Popover` anchor to an entry. So do not combine this subclass with these features. Using one of them later would in turn replace the tooltip callback.

The Java class loads the TypeScript file, the npm package, the CSS of tippy.js and the CSS of its `light` theme, which the TypeScript class selects with `theme: 'light'`:

```java
@Tag("full-calendar-with-tooltip")
@JsModule("./full-calendar-with-tooltip.ts")
@NpmPackage(value = "tippy.js", version = "6.3.7")
@CssImport("tippy.js/dist/tippy.css")
@CssImport("tippy.js/themes/light.css")
public class FullCalendarWithTooltip extends FullCalendar {
}
```

Use `FullCalendarWithTooltip` in place of `FullCalendar`.

The [tippy.js documentation](https://atomiks.github.io/tippyjs/v6/all-props/) describes the other settings, such as the placement or a delay.

For the [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler), extend `FullCalendarScheduler` in both the TypeScript class and the Java class, as [Subclassing FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Subclassing-FullCalendar#creating-a-subclass) explains.
