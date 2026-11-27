This page gives you an overview of the changes that came with the release of
[FullCalendar for Flow, version 8.1](https://vaadin.com/directory/component/full-calendar-flow).

This page describes the changes from 8.0.

8.1 requires Vaadin 25.4, so update your application to Vaadin 25.4 before you update the add-on. Java 21 and the FullCalendar library 7.1 stay the same as in 8.0.

## Strict Content Security Policy ([#479](https://github.com/stefanuebe/vaadin-fullcalendar/issues/479))

Vaadin 25.4 has a strict mode for its Content Security Policy, set with `vaadin.content-security-policy=strict`. In production mode, Vaadin then sends a policy that lets the browser run only the JavaScript of the application bundle. With 8.0, no calendar rendered under it, because the add-on built a part of its own JavaScript from text.

With 8.1, the calendar itself, including resource columns with components, works under that policy without setup.

Without the strict policy, a callback of `JsCallback.of(String)` keeps working. Under it, the browser refuses the callback, and the calendar renders without it. Vaadin sends the policy only in production mode, so check your callbacks in a production build.

Your own callbacks and native event listeners can now be JavaScript snippets of Vaadin, whose JavaScript Vaadin's build puts into the bundle:

```java
@JsDefinition
public interface MyCallbacks extends JsSnippets {

    @JsExpression("return function(info) { info.el.title = info.event.title; };")
    JsFunction entryDidMount();
}

calendar.options().setEntryDidMount(JsCallback.of(MyCallbacks.class));
```

- `JsCallback.of(MyCallbacks.class)` takes the method named like the option or property it is set for, or for a native event listener like the browser event. `JsCallback.of(JsFunction)` takes a snippet with parameters, and a snippet used inside an option value, such as the `click` of a button of your own.
- `addEntryNativeEventListener` now also takes a `JsCallback`. A snippet gets `info` only through `@JsFunctionParameterNames("info")`, see [Native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events#adding-a-listener). The form with a string stays.

If your application uses the strict policy, declare your callbacks, including those of entry sources and resources, and your native event listeners as snippets. [Callbacks under a strict Content Security Policy](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#callbacks-under-a-strict-content-security-policy) shows how. If you added `'unsafe-eval'` to your own Content Security Policy only for the calendar, you can remove it once all your callbacks and native event listeners are snippets. If your application does not use the strict policy, your code needs no change.
