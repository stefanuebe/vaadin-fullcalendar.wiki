Render hooks change how the parts of the calendar look, with a fixed value or with a JavaScript function, for example to add a class to a day cell or to build the content of an entry.

This page explains how to use the render hooks and how to pass your own entry data to them.

[JavaScript callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#javascript-callbacks) explains how to pass a JavaScript function.

## Using render hooks

Render hooks exist for the parts of a view, such as the entries, the day cells, the headers or the time slots. They are named after the part they belong to, such as `setDayCellClass` or `setEntryContent`. Most parts have the same kinds of hooks:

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

A `…DidMount` hook runs code for each element once it is on the page. Here it sets the tooltip of each entry:

```java
calendar.options().setEntryDidMount(JsCallback.of("""
        function(info) {
            info.el.title = info.event.title;
        }"""));
```

In the callback, `info.event` is the entry, because the library calls entries "events". A `…DidMount` hook runs only for elements that are rendered after it is set. [When a change takes effect](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#when-a-change-takes-effect) explains this for all options.

Background entries have hooks of their own, such as `setBackgroundEntryClass`. [Background entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries#background-entries) describes them.

### Entry content and extended props

Extended props are custom properties, stored on the entry under a key of your choice. The library does not use them itself. Your callbacks read the extended props as `info.event.extendedProps`. Extended prop values reach the browser as JSON, so objects of your own classes must be serializable with Jackson.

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
