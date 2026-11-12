Some options of the calendar take a JavaScript function that runs in the browser. Render hooks use such functions to change how the parts of the calendar look, for example to add a class to a day cell or to build the content of an entry. Other options use them to decide something, for example whether an entry may be dropped at a place. This page explains how to pass such a function, how to use the render hooks, how to pass your own entry data to them and which options decide something with a callback.

> **Note:** The FullCalendar library calls entries "events". Its documentation uses that term, and in a JavaScript callback an entry is `info.event`.

## JavaScript callbacks

A `JsCallback` wraps the text of a JavaScript function. Every setter of an option that takes a function accepts a `JsCallback`:

```java
calendar.options().setEntryDidMount(JsCallback.of("""
        function(info) {
            info.el.title = info.event.title;
        }"""));
```

The browser turns the text into a function and the library calls it there, without a round trip to the server. The library documentation of each option describes the arguments of its function.

- The add-on sends the text as it is and does not check it. A syntax error shows in the console of the browser.
- The function text must not contain unchecked user input.
- The browser creates the function with `new Function()`. This needs `unsafe-eval` in the Content Security Policy, which the default setup of Vaadin allows. Callbacks do not work with the strict CSP mode of Vaadin.

To remove a callback, pass `null` to the setter. `JsCallback.clearCallback()` returns `null` and makes the call easier to read.

## Render hooks

Render hooks change the elements the library renders for the parts of a view, such as the entries, the day cells, the headers or the time slots. Most parts have the same kinds of hooks:

| Hook | What it does |
|---|---|
| `…Class` | CSS class names for the element, as a string or a callback that returns them |
| `…Content` | The content of the element, as a string, as HTML (`ContentValue.ofHtml(…)`) or as a callback |
| `…DidMount` | A callback that runs after the element has been added to the page |
| `…WillUnmount` | A callback that runs before the element is removed |

In the options of the calendar, the hooks are named after the part, such as `setDayCellClass` or `setEntryContent`. The library documentation lists all parts in its [render hook index](https://fullcalendar.io/docs/render-hook-index).

A `…DidMount` hook runs only for elements that are rendered after it is set. [When a change takes effect](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#when-a-change-takes-effect) explains this for all options.

A class hook with a callback picks the classes per element. Here it marks today's cell in a day grid:

```java
calendar.options().setDayCellClass(JsCallback.of(
        "function(arg) { return arg.isToday ? 'my-today' : ''; }"));
```

```css
/* application stylesheet */
.my-today {
    background-color: rgba(255, 200, 200, 0.15);
}
```

Background entries have hooks of their own, such as `setBackgroundEntryClass`. [Background entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries) describes them.

### Entry content and extended props

A content hook with a callback builds the content of the element. The callback returns, for example, a string or an object with `html`. [Content injection](https://fullcalendar.io/docs/content-injection) describes all forms.

The library inserts the HTML without escaping it, so it must not contain unchecked user input. The same applies to `ContentValue.ofHtml(…)`.

Extended props are custom properties, stored on the entry under a key of your choice. The library does not use them itself, but your callbacks read them as `info.event.extendedProps`.

To show data of your own in an entry, store it as an extended prop. Here, the content of each entry shows its title in bold and a description below it:

```java
entry.setExtendedProp("description", "Room 101");

calendar.options().setEntryContent(JsCallback.of("""
        function(info) {
            var description = info.event.extendedProps.description ?? '';
            return { html: '<b>' + info.event.title + '</b><br>' + description };
        }"""));
```

- After changing the extended props of an entry that is already shown, refresh the entry, as [Changing an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changing-an-entry) explains.
- `getExtendedProp(key, defaultValue)` returns the value on the server, or the default value for a key that is not set. `getExtendedProp(key)` returns `null` for such a key.
- `removeExtendedProp(key)` removes an extended prop. `setExtendedProps(Map)` replaces all of them.
- The values are sent as JSON. Objects of your own classes are serialized with Jackson.

## Callbacks that decide

Some options decide something in the browser and take a callback as one of their forms:

- `setEntryOverlap` decides whether a dragged or resized entry may overlap another entry, see [Options with several forms](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#options-with-several-forms).
- `setEntryAllow` decides whether the user may drop an entry at a place, see [Drag and drop](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Drag-and-drop#checks-of-your-own).
- `setMoreLinkClick` decides what a click on the "+N more" link does, see [The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link).

The Javadoc of each setter names the forms it takes.

## `this` in a callback

A callback sometimes needs the calendar object of the library, for example to read the current view. The arguments of a callback usually give access to it, for example as `arg.view.calendar`.

A callback written as a regular function is also called with `this` set to the calendar of the library, once the calendar exists. An arrow function has no `this` of its own. It takes `this` from where it was written, so in an arrow function `this` is not the calendar. While the calendar is being created, `this` can be something else. The Javadoc of `JsCallback` lists these cases.

Prefer the arguments over `this`.
