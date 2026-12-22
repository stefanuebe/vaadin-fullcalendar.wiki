This page lists problems with a known cause or workaround. [FAQ](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FAQ) answers questions that come up often.

## Build problems / JS (client side) errors

The calendar needs its npm dependencies in the frontend bundle. In Spring Boot, Vaadin finds them by scanning the class path, and a scan that skips the add-on's package misses them.

If you set `vaadin.allowed-packages`, add the package of the add-on, `org.vaadin.stefan` (or simply `org.vaadin`).

If you set `vaadin.blocked-packages`, make sure it does not list `org.vaadin.stefan` or a package that contains it, such as `org.vaadin`.

If you set no allowed or blocked packages and still have the problem, check whether your Spring application class has the `@EnableVaadin` annotation:

- If the annotation lists packages, add `org.vaadin.stefan` to them.
- If the annotation is missing or lists no packages, add it with `org.vaadin.stefan` and the other packages that Vaadin has to scan.

With another dependency injection framework, make its scan include `org.vaadin.stefan` in the same way.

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

## JavaScript callbacks from text need `unsafe-eval`

The browser turns a callback given as text into a function with `new Function()`. This covers `JsCallback.of(String)` and the methods that take the JavaScript as a string, such as `addEntryNativeEventListener(String, String)` or `withAllow(String)` of an entry source. A Content Security Policy without `unsafe-eval`, such as the policy of Vaadin's strict mode, refuses it, and the callback is missing.

Declare such callbacks as snippets, which work under that policy. [Callbacks under a strict Content Security Policy](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#callbacks-under-a-strict-content-security-policy) shows how. If your application sets its own policy, you can also add `'unsafe-eval'` to its `script-src`.

## Single-month mount hooks in multi-month views

The FullCalendar library 7.1.5 never calls `singleMonthDidMount` (`options().setSingleMonthDidMount(…)`), and `singleMonthWillUnmount` (`options().setSingleMonthWillUnmount(…)`) receives no element. The multi-month view of the library does not pass the month element to these hooks.

`options().setSingleMonthClass(…)` works and can mark the month elements instead.
