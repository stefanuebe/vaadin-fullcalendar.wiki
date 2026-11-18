Clicks on entries and other user actions fire Java events, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes. Some browser events have no Java event, such as a right click on an entry. Some feedback should not wait for the server, such as a hover effect. For both, a native event listener attaches a JavaScript function to the element of each entry. This page explains how to add such a listener and how to call server code from it, for example to open a context menu.

## Adding a listener

A listener needs the name of a browser event and a JavaScript function that handles it. `addEntryNativeEventListener` takes both and adds the listener. Here an entry fades while the mouse is over it:

```java
calendar.addEntryNativeEventListener("mouseover", "e => info.el.style.opacity = '0.5'");
calendar.addEntryNativeEventListener("mouseout", "e => info.el.style.opacity = ''");
```

The function runs in the browser. `e` is the browser event, and `info` holds the entry (`info.event`) and its element (`info.el`), as described in the library documentation of the [entry render hooks](https://fullcalendar.io/docs/event-render-hooks). The library calls entries "events", hence `info.event`.

The calendar keeps one function per browser event name, so a second call with the same name replaces the first function. `addEntryNativeEventListener` returns a `Registration`, whose `remove()` removes the listener.

The listeners are attached when the library adds the element of an entry to the page. The listeners do not replace your own callback for that moment, `options().setEntryDidMount(…)`. Both run. [Callbacks and render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) explains such callbacks.

The add-on does not check or sanitize the JavaScript. Never build it from user input.

## Calling server code

A listener can call a method of the view that holds the calendar. Mark the method with `@ClientCallable` and call it the usual Vaadin way, through `$server` on the element of the view:

```java
@Route("calendar")
public class CalendarView extends VerticalLayout {

    public CalendarView() {
        FullCalendar calendar = new FullCalendar();
        calendar.addEntryNativeEventListener("contextmenu", """
                e => {
                    e.preventDefault();
                    const view = info.el.closest('vaadin-full-calendar').parentElement;
                    view.$server.onEntryRightClick(info.event.id);
                }""");
        add(calendar);
    }

    @ClientCallable
    public void onEntryRightClick(String entryId) {
        // ... react to the right click on the entry with this id
    }
}
```

`e.preventDefault()` keeps the browser from opening its own context menu.

In the listener, `info.el.closest('vaadin-full-calendar')` is the element of the calendar. When the calendar is added to the view directly, its `parentElement` is the element of the view. When the calendar sits inside another layout, `parentElement` is the element of that layout. The `@ClientCallable` method then goes into that layout, so the layout must be a class of your own.

## Opening a context menu

A Vaadin `ContextMenu` needs a component as its target, but an entry is only an element in the browser. A `Popover` can target an element by its id, so a popover opened at the element of an entry serves as the context menu.

The add-on gives the element of an entry the id `entry-` followed by the id of the entry. This is the id to pass to `setFor`.

The following code adds a popover to the view and replaces the empty method of the sample above:

```java
private final Popover menu = new Popover();

// in the constructor, instead of add(calendar)
menu.setOpenOnClick(false); // only the listener opens the menu, not a left click on the entry
add(calendar, menu);

@ClientCallable
public void onEntryRightClick(String entryId) {
    ListBox<String> actions = new ListBox<>();
    actions.setItems("Edit", "Delete");
    actions.addValueChangeListener(event -> {
        Notification.show(event.getValue() + " " + entryId);
        menu.close();
    });

    menu.removeAll();
    menu.add(actions);
    menu.setFor("entry-" + entryId);
    menu.open();
}
```

`setAutoProvideEntryIdOnClient(false)` turns the element ids off, and a popover can then no longer find the element of an entry.

The Javadoc of `setAutoProvideEntryIdOnClient` describes the element ids of an entry that spans several days or resources.
