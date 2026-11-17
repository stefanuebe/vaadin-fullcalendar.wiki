This page lists problems with a known cause or workaround. [FAQ](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FAQ) answers questions that come up often.

## Scrollbar loses its position after dragging multi-line entries

The problem appears when you remove the entries and add them back. Without entries, the calendar is much shorter and resizes itself, so the scroll position changes.

[Issue #76](https://github.com/stefanuebe/vaadin-fullcalendar/issues/76) describes a workaround.

Another way to avoid it is to load the entries from a [remote entry source](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Remote-entry-sources) and refetch them, instead of removing them and adding them back.

## Build problems / JS (client side) errors

The calendar needs its npm dependencies in the frontend bundle. In Spring Boot, Vaadin finds them by scanning the class path, and a scan that skips the add-on's package misses them.

If you set `vaadin.allowed-packages`, add the package of the add-on, `org.vaadin.stefan` (or simply `org.vaadin`).

If you set no allowed or blocked packages and still have the problem, check whether your Spring application class has the `@EnableVaadin` annotation:

- If the annotation lists packages, add `org.vaadin.stefan` to them.
- If the annotation is missing or lists no packages, add it with `org.vaadin.stefan` and the other packages that Vaadin has to scan.

With another dependency injection framework, make its scan include `org.vaadin.stefan` in the same way.

## Server-defined JavaScript callbacks

The add-on uses `new Function()` to evaluate the JavaScript callbacks that the server defines, for example for the render hooks of entries. This is intentional and lets the server define behaviour in the browser. See [Event Render Hooks](https://fullcalendar.io/docs/event-render-hooks) for the underlying feature of the library.

## Single-month mount hooks in multi-month views

The FullCalendar library 7.1.3 never calls `singleMonthDidMount` (`options().setSingleMonthDidMount(…)`), and `singleMonthWillUnmount` (`options().setSingleMonthWillUnmount(…)`) receives no element. The multi-month view of the library does not pass the month element to these hooks.

`options().setSingleMonthClass(…)` works and can mark the month elements instead.

## TypeScript errors in `jsx-dev-runtime.ts` with Vaadin 25.3+ (custom client-side subclasses)

When running Vaadin 25.3 or newer in development mode, the frontend type check may report these errors:

```
ERROR(TypeScript) TS2694: Namespace 'React' has no exported member 'ElementType'.
ERROR(TypeScript) TS2694: Namespace 'React' has no exported member 'Key'.
ERROR(TypeScript) TS2724: 'React' has no exported member named 'ReactElement'. Did you mean 'createElement'?
```

They point at Vaadin's generated file `src/main/frontend/generated/jsx-dev-transform/jsx-dev-runtime.ts`. The application still works, because only the type check fails.

**Who is affected:** only projects that have their own TypeScript in `src/main/frontend` that imports the client-side code of the add-on, for example a custom subclass of the calendar web component (see [Subclassing FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Subclassing-FullCalendar)). A plain `new FullCalendar()` on the Java side is not affected.

**Cause:** the type definitions of the FullCalendar library pull in Preact (`preact/compat`), which declares a global `React` namespace of its own. Vaadin 25.3 ships TypeScript 7, which resolves the unimported `React` in Vaadin's generated file to Preact's namespace instead of `@types/react`. Earlier Vaadin versions use TypeScript 5.9 and are not affected.

**Workaround:** exclude the generated folders from the type check in your project's `tsconfig.json`:

```json
"exclude": [
  "src/main/frontend/generated/jsx-dev-transform/**",
  "src/main/frontend/generated/jar-resources/**"
]
```

Vaadin keeps a modified `tsconfig.json` and does not overwrite it. Commit the file, as Vaadin recommends.
