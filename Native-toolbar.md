The FullCalendar library can show a toolbar of its own above the calendar, with the title of the current interval, buttons to navigate and buttons to switch the view. It is off by default. In place of it, you can build these controls with Vaadin components, as [Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation) explains.

This page explains how to:

- show the toolbar of the library
- change its buttons
- add buttons and content of your own
- set the labels that screen readers read for its buttons

## Showing the toolbar

`options().setHeaderToolbar(…)` shows the toolbar above the calendar. Passing `ToolbarValue.NONE` hides it again.

The toolbar has three sections: one at the start, one in the center and one at the end. `ToolbarValue.ofStartEnd(…)` takes the content of the start, center and end sections, in this order:

```java
calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd(
        "prev,next today", "title", "dayGridMonth,timeGridWeek"));
```

Each section is a list of names:

- `title` is the title of the current interval.
- `prev`, `next`, `prevYear`, `nextYear` and `today` are the navigation buttons.
- A view name, such as `dayGridMonth`, is a button that switches to that view.
- A name of your own stands for a button or other content of your own.

Names separated by a comma are shown next to each other, and names separated by a space are shown with a small gap between them. An empty string leaves a section empty.

`NativeToolbarParts` has constants for the built-in names, such as `NativeToolbarParts.TODAY`. The library documentation of [headerToolbar](https://fullcalendar.io/docs/headerToolbar) describes the sections in detail.

In a right-to-left calendar, the start section is on the right. With `ToolbarValue.ofLeftRight(…)`, the first section stays on the left and the last on the right, even in a right-to-left calendar.

The buttons of the toolbar change the shown interval or view in the browser, without a round trip to the server. The server learns of the new interval only through events such as the `DatesRenderedEvent`, which [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#rendering-and-navigation) describes.

### Footer toolbar

The calendar can show a second toolbar below it. Use `options().setFooterToolbar(…)` to configure it in the same way as the header toolbar.

## Changing the buttons

The built-in buttons show texts and icons. You can change the texts and choose whether a button shows an icon or its text.

### Button texts

The locale sets the texts of the built-in buttons. Options such as `options().setTodayText(…)` for the "today" button and `options().setMonthText(…)` for the month view button change them.

### Icon or text

Each button has a `display` setting that decides whether it shows an icon, its text or both. Buttons such as `prev` show an icon by default.

`options().setButtonDisplay(…)` sets `display` for all buttons. `options().setButtons(…)` sets it and other settings for individual buttons. It takes a map from the button name to its settings:

```java
calendar.options().setPrevText("Back");
calendar.options().setButtons(Map.of(
        NativeToolbarParts.PREV, Map.of("display", NativeToolbarButtonDisplay.TEXT)));
```

The `prev` button now shows "Back" instead of the arrow icon. Without the `display` setting, the button would keep its icon and not show "Back".

A second call of `setButtons(…)` replaces the whole map, so put all buttons into one call. The library documentation of [buttons](https://fullcalendar.io/docs/buttons) lists all settings.

## Buttons and content of your own

Besides the built-in buttons, the toolbar can show buttons and other content of your own.

### Buttons of your own

Buttons of your own go into the same map as the settings of the built-in buttons. A button shows up once its name is in a section of a toolbar. Its `click` setting is a JavaScript callback:

```java
calendar.options().setButtons(Map.of(
        "print", Map.of(
                "text", "Print",
                "hint", "Print the calendar",
                "click", JsCallback.of("function() { window.print(); }"))));

calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd("prev,next today", "title", "print"));
```

`text` is the text of the button, and `hint` is the label that screen readers read for it. Without a `hint`, they read the `text`.

The callback runs in the browser and does not call server code. [JavaScript callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#javascript-callbacks) explains how callbacks work. For a button that runs server code, use a Vaadin component outside the calendar.

### Other content

Content that is not a button, for example a piece of text, goes into `options().setToolbarElements(…)`. It takes a map from a name to the content, and the names go into the sections of a toolbar in the same way as button names:

```java
calendar.options().setToolbarElements(Map.of(
        "timezone", TextContent.of("Times in UTC")));

calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd("prev,next today", "title", "timezone"));
```

The content can be plain text (`TextContent.of(…)`), HTML (`ContentValue.ofHtml(…)`) or a JavaScript callback that returns the content (`JsCallback.of(…)`).

The library inserts the HTML without escaping it, so it must not contain unchecked user input.

The library documentation of [toolbarElements](https://fullcalendar.io/docs/toolbarElements) describes the option.

## Labels for screen readers

Screen readers read a label (`aria-label`) for each button of the toolbar. The locale sets these labels, and options change them:

```java
calendar.options().setPrevHint("Go to previous $0");
calendar.options().setNextHint("Go to next $0");
calendar.options().setTodayHint("Jump to today");
calendar.options().setViewHint("Switch to the $0 view");
```

`$0` stands for the localized name of the unit of the current view, such as "month". In the view hint, it stands for the text of the view button. `setPrevHint(…)` and `setNextHint(…)` also label the `prevYear` and `nextYear` buttons, where `$0` stands for the year.

Each of the four options above also takes a JavaScript callback that returns the label. The library documentation of [hints](https://fullcalendar.io/docs/hints) lists the arguments of the callback.
