Some options of the calendar take a JavaScript function that runs in the browser. Render hooks change how the parts of the calendar look, with a fixed value or with such a function, for example to add a class to a day cell or to build the content of an entry. Other options use such a function to decide something, for example whether an entry may be dropped at a place.

This page explains how to pass such a function, how to use the render hooks, how to pass your own entry data to them, which options decide something with a callback and what `this` is in a callback.

## JavaScript callbacks

A `JsCallback` wraps the text of a JavaScript function. Every setter of an option that takes a function accepts a `JsCallback`. Here a callback runs for each entry once the entry is on the page, and sets its tooltip:

```java
calendar.options().setEntryDidMount(JsCallback.of("""
        function(info) {
            info.el.title = info.event.title;
        }"""));
```

In the callback, `info.event` is the entry, because the library calls entries "events".

The browser turns the text into a function and the library calls it there, without a round trip to the server. The library documentation of each option describes the arguments of its function.

**Attention:** Keep in mind when writing a callback:

- The add-on sends the text as it is and does not check it. A syntax error shows in the console of the browser.
- The function text must not contain unchecked user input.
- The browser creates the function with `new Function()`. This needs `unsafe-eval` in the Content Security Policy, which the default setup of Vaadin allows. Callbacks do not work with the experimental strict CSP mode of Vaadin.

To remove a callback, pass `null` to the setter. `JsCallback.clearCallback()` returns `null` and makes the call easier to read.

## Render hooks

Render hooks change the elements the library renders for the parts of a view, such as the entries, the day cells, the headers or the time slots. The hooks are named after the part they belong to, such as `setDayCellClass` or `setEntryContent`. Most parts have the same kinds of hooks:

| Hook | What it does |
|---|---|
| `…Class` | CSS class names for the element, as a string or a callback that returns them |
| `…Content` | The content of the element, as a string, as HTML (`ContentValue.ofHtml(…)`) or as a callback |
| `…DidMount` | A callback that runs after the element has been added to the page |
| `…WillUnmount` | A callback that runs before the element is removed |

The library documentation lists all parts in its [render hook index](https://fullcalendar.io/docs/render-hook-index).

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

A `…DidMount` hook, such as `setEntryDidMount` above, runs only for elements that are rendered after it is set. [When a change takes effect](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#when-a-change-takes-effect) explains this for all options.

Background entries have hooks of their own, such as `setBackgroundEntryClass`. [Background entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries) describes them.

### Entry content and extended props

Extended props are custom properties, stored on the entry under a key of your choice. The library does not use them itself, but your callbacks read them as `info.event.extendedProps`. Extended prop values reach the browser as JSON, so objects of your own classes must be serializable with Jackson.

To show data of your own in an entry, store it as an extended prop and read it in a content hook. Here, a callback for `setEntryContent` builds the content of each entry, its title in bold and a description below it:

```java
entry.setExtendedProp("description", "Room 101");

calendar.options().setEntryContent(JsCallback.of("""
        function(info) {
            var title = document.createElement('b');
            title.textContent = info.event.title;
            var description = document.createElement('div');
            description.textContent = info.event.extendedProps.description ?? '';
            return { domNodes: [title, description] };
        }"""));
```

The callback returns the DOM nodes of the content. It can also return a string or an object with an `html` property, as [Content injection](https://fullcalendar.io/docs/content-injection) describes.

The library inserts HTML content without escaping it, whether it comes from the `html` property or from `ContentValue.ofHtml(…)`. Values from titles or extended props must not contain unchecked user input.

After changing the extended props of an entry that is already shown, refresh the entry, as [Changing an entry](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#changing-an-entry) explains. The Javadoc of `Entry` lists the methods for extended props.

## Callbacks that decide

Some options decide something while the user works with the calendar, for example whether a dragged entry may overlap another entry. The browser has to answer at once, so these options take a callback. Here entries may overlap only when both are all-day entries:

```java
calendar.options().setEditable(true); // entries can be dragged and resized
calendar.options().setEntryOverlap(JsCallback.of(
        "function(stillEntry, movingEntry) { return stillEntry.allDay && movingEntry.allDay; }"));
```

These options take a callback:

- `setEntryOverlap` decides whether a dragged or resized entry may overlap another entry, see [Options with several forms](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#options-with-several-forms).
- `setEntryAllow` decides whether the user may drop an entry at a place, see [Drag and drop](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Drag-and-drop#custom-drop-checks).
- `setMoreLinkClick` decides what a click on the "+N more" link does, see [The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link).

The setters of each option show the forms it takes, for example `setEntryOverlap(boolean)` and `setEntryOverlap(OverlapValue)`.

## `this` in a callback

A callback sometimes needs the calendar object of the library, for example to read the current view. The arguments of a callback usually give access to it, such as `arg.view.calendar`.

A callback written as a regular function is called with `this` set to the calendar of the library. Callbacks that run while the calendar is being created can get a different `this`, and an arrow function has no `this` of its own. The Javadoc of `JsCallback` lists the cases where `this` is not the calendar.

Prefer the arguments over `this`.
