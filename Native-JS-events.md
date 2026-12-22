Clicks on entries and other user actions fire Java events, as [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners) describes. Some browser events have no Java event, such as a right click or a double click on an entry. For these, a native event listener attaches a JavaScript function to the element of each entry. The function can then notify the server.

This page explains how to add such a listener and how to call server code from it, for example to open a context menu.

## Adding a listener

A listener needs the name of a browser event and a JavaScript function that handles it. `addEntryNativeEventListener` takes both and adds the listener. Here a double click on an entry shows its title in a browser dialog:

```java
calendar.addEntryNativeEventListener("dblclick", "e => alert(info.event.title)");
```

The function runs in the browser. `e` is the browser event. The function can also use `info`, which the library passes when it adds the element of an entry to the page. It holds the entry (`info.event`) and its element (`info.el`), as described in the library documentation of the [entry render hooks](https://fullcalendar.io/docs/event-render-hooks).

The calendar keeps one function per browser event name, so a second call with the same name replaces the earlier function.

`addEntryNativeEventListener` returns a `Registration`, whose `remove()` removes the listener.

The listeners are attached when the library adds the element of an entry to the page. A callback of your own set with [`options().setEntryDidMount(…)`](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Render-hooks) keeps working. It runs before the listeners are attached.

The add-on does not check or sanitize the JavaScript. Never build it from user input.

Under a strict Content Security Policy, the browser refuses a function given as text, and the listener is missing. For such an application, `addEntryNativeEventListener` also takes a `JsCallback` with a snippet, see [Callbacks under a strict Content Security Policy](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#callbacks-under-a-strict-content-security-policy). `JsCallback.of(MyCallbacks.class)` finds the method by the name of the browser event, `dblclick` in the following sample.

A snippet does not see `info` on its own. `@JsFunctionParameterNames("info")` passes it to the expression under that name. The imports are those of the sample on Calendar configuration, plus `com.vaadin.flow.js.JsFunctionParameterNames`:

```java
@JsDefinition
public interface MyCallbacks extends JsSnippets {

    @JsExpression("return function(e) { alert(info.event.title); };")
    @JsFunctionParameterNames("info")
    JsFunction dblclick();
}

calendar.addEntryNativeEventListener("dblclick", JsCallback.of(MyCallbacks.class));
```

## Calling server code

A listener can call server code in two ways: through a method of the view marked with `@ClientCallable`, or through a `CustomEvent` that an element listener of the calendar receives on the server. With a `CustomEvent`, the view needs no method of its own.

### Using @ClientCallable

A listener can call a method of the view to which the calendar is added. Mark the method with `@ClientCallable` and call it the usual Vaadin way, through `$server` on the element of the view:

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

`e.preventDefault()` keeps the browser from opening its own context menu. In the listener, `info.el.closest('vaadin-full-calendar')` is the element of the calendar.

How `@ClientCallable` works is described in the Vaadin documentation of [Remote Procedure Calls](https://vaadin.com/docs/latest/flow/component-internals/client-server-rpc#calling-server-side-methods-from-the-client).

### Using a CustomEvent

The listener can also dispatch a `CustomEvent` on the element of the calendar. On the server, `calendar.getElement().addEventListener(…)` listens to it, and `addEventData(…)` names the data that the browser sends along:

```java
calendar.addEntryNativeEventListener("contextmenu", """
        e => {
            e.preventDefault();
            info.el.closest('vaadin-full-calendar').dispatchEvent(
                    new CustomEvent('entry-right-click', {detail: {id: info.event.id}}));
        }""");

calendar.getElement().addEventListener("entry-right-click", event -> {
    String entryId = event.getEventData().get("event.detail.id").asString();
    // ... react to the right click on the entry with this id
}).addEventData("event.detail.id");
```

The Vaadin documentation of [Listening to Element Events](https://vaadin.com/docs/latest/flow/create-ui/element-api/event-listener) describes such listeners.

## Opening a context menu

A Vaadin `ContextMenu` needs a component as its target, but an entry is only an element in the browser. A `Popover` can target an element by its id, so a popover opened at the element of an entry serves as the context menu.

The add-on gives the element of an entry the id `entry-` followed by the id of the entry. This is the id to pass to `setFor`.

The following code adds a popover to the view and replaces the empty `onEntryRightClick` method of the `@ClientCallable` sample. It uses the `@ClientCallable` approach, but can be implemented using a `CustomEvent` in a similar way:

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
