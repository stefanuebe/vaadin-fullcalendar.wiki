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
- `JsCallback.of(null)` no longer compiles, as `of` now takes a string, a class or a snippet. To clear a callback, pass `null` to the setter or use `JsCallback.clearCallback()`.

If your application uses the strict policy, declare your callbacks, including those of entry sources and resources, and your native event listeners as snippets. [Callbacks under a strict Content Security Policy](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#callbacks-under-a-strict-content-security-policy) shows how. If you added `'unsafe-eval'` to your own Content Security Policy only for the calendar, you can remove it once all your callbacks and native event listeners are snippets. If your application does not use the strict policy, your code needs no change, apart from a call of `JsCallback.of(null)`.

## Prefetch in week views and after view switches ([#442](https://github.com/stefanuebe/vaadin-fullcalendar/issues/442))

The prefetch mode is on by default. It widens each entry fetch on both sides, so the calendar shows the entries of the next or previous period at once instead of an empty period while they load. Up to 8.0, it did so for day, month and year views only.

With 8.1, week views also fetch the entries of one week before and one week after the shown period. This applies to the built-in week views and to custom views whose duration is set in weeks. A built-in week view now fetches three weeks of entries instead of one. Your code needs no change. If the extra entries are a problem, for example with slow connections or many entries, switch the prefetch mode off with `calendar.setPrefetchEnabled(false)`. See [Prefetch mode](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#prefetch-mode).

8.1 also fixes how far the first fetch after a view switch is widened. Previously, the first fetch after a view switch was widened by the unit of the previous view, for example by one month after a switch from a month view to a week or day view. Now each fetch is widened by the unit of the view it is for, whatever view came before.

## Components in resource columns ([#490](https://github.com/stefanuebe/vaadin-fullcalendar/issues/490))

8.1 fixes how the components of a `ComponentResourceColumn` show on the page and when `refresh(resource)` and `refreshAll()` take effect. `getComponents()` now returns a copy. Your code needs no change, unless it keeps that map to see later changes or marks a component column with `withGroup(true)`.

- The components of a removed resource are now removed from the page. Previously, they stayed on the page, and a resource added again with the same id showed the old component instead of its new one.
- After `refresh(resource)`, `refreshAll()` or a new call of `setResourceColumns(...)`, the cells show the new components. Previously, the cells stayed empty after `refresh(resource)` and `refreshAll()`, and kept showing the old components after a new call of `setResourceColumns(...)`.
- After the resource columns are set again in a different order, each component shows under its own column header. Previously, a component could show under the header of another component column.
- `refresh(resource)` and `refreshAll()` now take effect right away ([#491](https://github.com/stefanuebe/vaadin-fullcalendar/issues/491)). Previously, they did their work only just before the response to the browser. A resource removed after `refresh(resource)` in the same request could then get a new component, and the `IllegalStateException` that `refresh(resource)` and `refreshAll()` throw when a callback returns null or an already attached component did not reach your code.
- `getComponents()` now returns a copy instead of a live view, because `refresh(resource)` now changes the components right away. You can call `refresh(resource)` while you iterate over the map. If your code kept the map to see later changes, call `getComponents()` again instead.
- A `ComponentResourceColumn` marked with `withGroup(true)` is now rejected ([#492](https://github.com/stefanuebe/vaadin-fullcalendar/issues/492)). `setResourceColumns(...)` throws an `IllegalArgumentException`. Previously, such a column caused a script error in the browser. Remove `withGroup(true)` from component columns.

## Calendar after a page reload

A calendar in a view with `@PreserveOnRefresh` now keeps its view, its date, its remote entry sources and, for a scheduler, its resources after the browser page is reloaded. Your code needs no change.

- The view, the date and the entries of the remote entry sources are back ([#503](https://github.com/stefanuebe/vaadin-fullcalendar/issues/503)). Previously, the calendar showed the initial view and the initial date again, and the entries of its remote entry sources were missing.
- A scheduler shows its resources ([#499](https://github.com/stefanuebe/vaadin-fullcalendar/issues/499)). Previously, it showed no resources, so the components of a `ComponentResourceColumn` did not show either.
