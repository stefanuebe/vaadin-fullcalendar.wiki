The calendar is a Vaadin component with a web component on the client side, called the client part on this page. A subclass of the calendar extends the Java class and the client part. Its client part changes what the add-on does in the browser, for example to add a plugin of the FullCalendar library or JavaScript methods of your own. This page explains how to create such a subclass and which methods of the client part to override.

Check first whether [options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration), [callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) or [native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events) cover your need.

A subclass relies on internals of the add-on:

- The methods of the client part can change in any version of the add-on. Check your subclass after each update.
- Mark the methods you override with `override`. In a TypeScript file, the type check then reports a method that the add-on has renamed or removed.
- Support for subclasses is limited, and you extend the client part at your own risk.

## Creating a subclass

The client part of a subclass is a TypeScript or JavaScript file in the frontend folder of your application. It extends the client part of the calendar and registers itself under a tag name of your own:

```ts
// frontend/my-full-calendar.ts
import {FullCalendar} from 'Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar';

export class MyFullCalendar extends FullCalendar {

    override initCalendar() {
        super.initCalendar();
        // ... use this.calendar
    }
}

customElements.define('my-full-calendar', MyFullCalendar);
```

The Java class extends `FullCalendar`, uses the tag name and loads the file:

```java
@Tag("my-full-calendar")
@JsModule("./my-full-calendar.ts")
public class MyFullCalendar extends FullCalendar {
}
```

Use `MyFullCalendar` in place of `FullCalendar`. For the [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler), extend `FullCalendarScheduler` in both parts. Its client part is imported from `Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar-scheduler`.

With Vaadin 25.3 or newer, the type check of the frontend can report errors in a generated file once your own TypeScript imports the client part. [Known issues](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Known-Issues#typescript-errors-in-jsx-dev-runtimets-with-vaadin-253-custom-client-side-subclasses) describes the workaround.

## Methods to override

The first four of these methods run in this order when the element is first added to the page:

- `connectedCallback()` runs each time the element is added to the page. The first time, it calls `initCalendar()`. It also reports the time zone of the browser to the server.
- `initCalendar()` creates the calendar object of the library, `this.calendar`. It runs once per element, even when the element is removed from the page and added again.
- `createEventHandlers()` returns the functions that turn the callbacks of the library into the events the server receives. It can be called more than once, so keep no state in it.
- `createInitOptions(initialOptions)` returns the options the calendar object is created with.
- `disconnectedCallback()` runs when the element is removed from the page.

Use `this.calendar` only after `super.initCalendar()`. While `createEventHandlers` or `createInitOptions` runs, the calendar object is still being created, and reading `this.calendar` there calls `initCalendar()` again. The functions these methods return run later and can use it.

If you add resources of your own, such as a `ResizeObserver`, create them in `connectedCallback()` and release them in `disconnectedCallback()`. Call the method of the superclass in both.

### Adding a plugin

Options the server can pass are set in Java with `options()`. Use `createInitOptions` only for what the server cannot pass, such as a plugin of the library that the add-on does not include. Call the method of the superclass and change its result:

```ts
import myPlugin from 'my-fullcalendar-plugin';

// in the class
override createInitOptions(initialOptions: any) {
    const options = super.createInitOptions(initialOptions);
    options.plugins.push(myPlugin);
    return options;
}
```

Add the npm package with `@NpmPackage` to the Java class.

### Adding code to a callback

`createEventHandlers` returns an object with one function per callback of the library, such as `dateClick`. Each function returns the data the server receives. To add code of your own, wrap the function of the superclass and return its result. Without the result, the server receives no event:

```ts
override createEventHandlers() {
    const handlers: any = super.createEventHandlers();
    const dateClick = handlers.dateClick;
    handlers.dateClick = (info: any) => {
        // ... your code
        return dateClick(info);
    };
    return handlers;
}
```

## Calling your own methods from the server

A method you add to the client part can be called from Java with `callJsFunction`. Wrap the call in a method of the Java class to give it a typed API:

```ts
// in the class
myMethod(text: string) {
    // ... use this.calendar
}
```

```java
public void myMethod(String text) {
    getElement().callJsFunction("myMethod", text);
}
```
