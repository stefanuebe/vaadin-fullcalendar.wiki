Before you start reading: this page targets subclassing the client part of the calendar. If you just want to subclass the Java class, you can skip this page. The Java side of the calendar can be subclassed like any other Vaadin component.

The calendar is a Vaadin component with a web component on the client side, the client part. A subclass of the calendar can extend the client part as well as the Java class. The client part of the subclass changes what the add-on does in the browser, for example to add a plugin of the FullCalendar library or JavaScript methods of your own.

This page explains how to create such a subclass, which methods of the client part to override and how to call your own methods from the server.

Before you extend the client part, check whether [options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration), [callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#javascript-callbacks), [render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Render-hooks) or [native JS events](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-JS-events) cover your need.

A subclass that extends the client part relies on internals of the add-on. The methods of the client part can change in any version of the add-on, so check your subclass after each update. Support for subclasses is limited, and you extend the client part at your own risk.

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

Mark the methods you override with `override`, as above. In TypeScript, the type check then reports a method that the add-on has renamed or removed.

With Vaadin 25.3 or newer, the type check of the frontend can report errors in a generated file once your own TypeScript imports the client part. [Known issues](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Known-Issues#typescript-errors-in-jsx-dev-runtimets-with-vaadin-253-custom-client-side-subclasses) describes the workaround.

## Methods to override

The client part runs a fixed set of methods when it is added to and removed from the page, and a subclass changes its behavior by overriding them:

- `connectedCallback()` runs each time the element is added to the page. The first time, it calls `initCalendar()`. Call `super.connectedCallback()` in an override. Without it, the calendar object is not created when the element is first added, and the server does not get the time zone of the browser.
- `initCalendar()` creates the calendar object of the library, `this.calendar`, and calls the next two methods to get its event handlers and options. It runs once per element, even when the element is removed from the page and added again.
- `createEventHandlers()` returns the functions that turn the callbacks of the library into the events the server receives. It can be called more than once, so keep no state in it.
- `createInitOptions(initialOptions)` returns the options the calendar object is created with.
- `disconnectedCallback()` runs each time the element is removed from the page. Call `super.disconnectedCallback()` in an override, so the add-on releases its own resources.

Use `this.calendar` only after `super.initCalendar()`. While `createEventHandlers` or `createInitOptions` runs, the calendar object is still being created, and reading `this.calendar` there starts `initCalendar()` again and ends in an endless recursion. The functions these methods return run later and can use `this.calendar`.

### Adding a plugin

The FullCalendar library adds features, such as extra views, through plugins. To use a plugin that the add-on does not include, add it in `createInitOptions`. Call the method of the superclass and change its result:

```ts
import myPlugin from 'my-fullcalendar-plugin';

// in the class
override createInitOptions(initialOptions: any) {
    const options = super.createInitOptions(initialOptions);
    options.plugins.push(myPlugin);
    return options;
}
```

The Java class loads the npm package of the plugin:

```java
@Tag("my-full-calendar")
@JsModule("./my-full-calendar.ts")
@NpmPackage(value = "my-fullcalendar-plugin", version = "1.0.0")
public class MyFullCalendar extends FullCalendar {
}
```

Set the options of the plugin in Java with `options().setRawOption(…)`, or with a setter of `options()` where the add-on has one.

### Adding code to a callback

`createEventHandlers` returns an object with one function per callback of the library, such as `dateClick`. Each function returns the data the server receives.

To add code of your own, wrap the function of the superclass:

```ts
// in the class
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

Return the result of the function of the superclass. Without it, the server receives no event.

### Releasing your own resources

Resources of your own, such as a `ResizeObserver`, must be released when the element is removed from the page. Create them in `connectedCallback()` and release them in `disconnectedCallback()`, not in `initCalendar()`, which runs only once:

```ts
// in the class
private resizeObserver?: ResizeObserver;

override connectedCallback() {
    super.connectedCallback();
    this.resizeObserver = new ResizeObserver(() => {
        // ... react to the new size of the calendar
    });
    this.resizeObserver.observe(this);
}

override disconnectedCallback() {
    super.disconnectedCallback();
    this.resizeObserver?.disconnect();
}
```

## Calling your own methods from the server

A method you add to the client part can be called from Java with `callJsFunction`.

Wrap the call in a method of the Java class, so the rest of your code calls a typed Java method:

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
