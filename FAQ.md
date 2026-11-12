This page answers questions that come up often. [Known issues](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Known-Issues) lists problems with a known cause or workaround.

## The calendar does not show, and the browser reports errors such as "setOption is not a function"

The client part of the calendar is missing in the frontend bundle. In a Spring Boot application, this happens when Vaadin does not scan the package of the add-on. If your `application.properties` sets `vaadin.allowed-packages`, add `org.vaadin.stefan` to it:

```properties
vaadin.allowed-packages=com.vaadin,org.vaadin.stefan
```

[Build problems / JS (client side) errors](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Known-Issues#build-problems--js-client-side-errors) describes the other cases, for example `@EnableVaadin` with a list of packages.

## I added an entry, but the calendar does not show it

The calendar learns about changes only when you tell its entry provider. After you add or remove entries, call `refreshAll()`. With the in-memory entry provider:

```java
calendar.getEntryProvider().asInMemory().getItems().add(entry);
calendar.getEntryProvider().refreshAll();
```

[Refreshing the calendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers#refreshing-the-calendar) explains when to use `refreshAll()` and when `refreshItem(…)`.

## The calendar marks the wrong day as today, or shows entries at the wrong time

A new calendar shows its entries and today's date in UTC. West of UTC, the calendar then marks the next day as today in the evening. East of UTC, it marks the previous day in the morning. Let the calendar follow the time zone of the user's browser:

```java
calendar.options().setTimeZone(Timezone.LOCAL);
```

To use a fixed time zone instead, pass `new Timezone(ZoneId.of(…))`.

Entries at the wrong time can also have another cause. An entry stores its start and end in UTC, even when your code means a local time. To set a time in the calendar's time zone, use `entry.setStartWithOffset(…)` and `entry.setEndWithOffset(…)` with that time zone. With `Timezone.LOCAL`, the calendar knows that zone only after the browser has reported it. Before that, the `…WithOffset` methods use UTC. [Times on the server](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale#times-on-the-server) and [Following the browser's time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale#following-the-browsers-time-zone) explain both.

## The `DatesRenderedEvent` does not fire when I change an option

An option can change the shown dates, for example `options().setFirstDay(…)` in a week view. By default, such a change fires no `DatesRenderedEvent`, because setting several options would otherwise fire one event each. `calendar.allowDatesRenderEventOnOptionChange(true)` turns the event on for option changes. [Rendering and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#rendering-and-navigation) describes the event.
