Clicks on entries and other user actions fire Java events, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes. Some browser events have no Java event, such as a right click or a double click on an entry. For these, a native event listener attaches a JavaScript function to the element of each entry.

This page explains how to add such a listener and how to call server code from it, for example to open a context menu.

## Adding a listener

A listener needs the name of a browser event and a JavaScript function that handles it. `addEntryNativeEventListener` takes both and adds the listener. Here a double click on an entry shows its title in a browser dialog:

```java
calendar.addEntryNativeEventListener("dblclick", "e => alert(info.event.title)");
```

The function runs in the browser. `e` is the browser event. The function can also use `info`, which the library passes when it adds the element of an entry to the page. It holds the entry (`info.event`) and its element (`info.el`), as described in the library documentation of the [entry render hooks](https://fullcalendar.io/docs/event-render-hooks).

The calendar keeps one function per browser event name, so a second call with the same name replaces the earlier function.

`addEntryNativeEventListener` returns a `Registration`, whose `remove()` removes the listener.

The listeners are attached when the library adds the element of an entry to the page. A callback of your own set with [`options().setEntryDidMount(…)`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) keeps working. It runs before the listeners are attached.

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

In the listener, `info.el.closest('vaadin-full-calendar')` is the element of the calendar. When the calendar is added to the view directly, its `parentElement` is the element of the view.

When the calendar sits inside another layout, `parentElement` is the element of that layout. In that case the `@ClientCallable` method goes into the class of that layout, so the layout must be a class of your own, not a plain `VerticalLayout`.

## Opening a context menu

A Vaadin `ContextMenu` needs a component as its target, but an entry is only an element in the browser. A `Popover` can target an element by its id, so a popover opened at the element of an entry serves as the context menu.

The add-on gives the element of an entry the id `entry-` followed by the id of the entry. This is the id to pass to `setFor`.

The following code adds a popover to the view and replaces the empty `onEntryRightClick` method of the previous sample:

```java
// field
private final Popover menu = new Popover();

// constructor: replaces add(calendar)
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

The element ids are on by default. `setAutoProvideEntryIdOnClient(false)` turns them off, and the popover then has no element to open next to.

An entry that spans several days is drawn in several pieces. Only the piece where the entry starts gets the element id, so the menu opens there. When the entry starts before the shown dates, no piece has the id and the menu cannot open. The Javadoc of `setAutoProvideEntryIdOnClient` has the details.
