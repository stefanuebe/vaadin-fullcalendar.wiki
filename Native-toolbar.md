The FullCalendar library has a toolbar of its own above the calendar, with the title of the current interval, buttons to navigate and buttons to switch the view. The add-on hides it, so that you can build these controls with Vaadin components, as [Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation) explains. This page explains how to:

- show the toolbar of the library instead
- change its buttons
- add buttons and content of your own
- set the labels that screen readers read for its buttons

## Showing the toolbar

The toolbar has three sections: one at the start, one in the center and one at the end. `options().setHeaderToolbar(…)` shows it above the calendar, and `ToolbarValue.ofStartEnd(…)` takes the content of the start, center and end sections, in this order:

```java
calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd(
        "prev,next today", "title", "dayGridMonth,timeGridWeek"));
```

Each section is a list of names:

- `title` is the title of the current interval.
- `prev`, `next`, `prevYear`, `nextYear` and `today` are the navigation buttons.
- A view name, such as `dayGridMonth`, is a button that switches to that view.
- A name of your own stands for a button or other content of your own.

Names separated by a comma are shown next to each other. Names separated by a space are shown with a small gap between them. An empty string leaves a section empty. `NativeToolbarParts` has constants for the built-in names, such as `NativeToolbarParts.TODAY`. The library documentation of [headerToolbar](https://fullcalendar.io/docs/headerToolbar) describes the sections in detail.

The buttons of the toolbar change the interval in the browser, without a round trip to the server. The server learns of the new interval only through events such as the `DatesRenderedEvent`, which [Event listeners](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Event-listeners#rendering-and-navigation) describes.

`options().setFooterToolbar(…)` shows a second toolbar below the calendar, in the same way. `ToolbarValue.NONE` hides a toolbar again.

In a right-to-left calendar, the start section is on the right. With `ToolbarValue.ofLeftRight(…)`, the first section stays on the left and the last on the right, even in a right-to-left calendar.

## Changing the buttons

The locale sets the texts of the buttons. Options such as `options().setTodayText(…)` for the "today" button or `options().setMonthText(…)` for the month view button change them.

A button's `display` decides whether it shows an icon, its text or both. `options().setButtonDisplay(…)` sets it for all buttons. The text of a button that shows an icon by default, such as `prev`, appears only when `display` is set to show the text.

`options().setButtons(…)` sets `display` and other settings for individual buttons, with a map from the button name to its settings:

```java
calendar.options().setButtons(Map.of(
        NativeToolbarParts.PREV, Map.of("display", NativeToolbarButtonDisplay.TEXT)));
```

A second call of `setButtons(…)` replaces the whole map, so put all buttons into one call. The library documentation of [buttons](https://fullcalendar.io/docs/buttons) lists all settings.

## Buttons and content of your own

Buttons of your own go into the same map as the settings of the built-in buttons. A button shows up once its name is in a section of a toolbar. Its `click` setting is a JavaScript callback:

```java
calendar.options().setButtons(Map.of(
        NativeToolbarParts.PREV, Map.of("display", NativeToolbarButtonDisplay.TEXT),
        "export", Map.of(
                "text", "Export",
                "hint", "Export the entries",
                "click", JsCallback.of("function(ev) { console.log('export clicked'); }"))));

calendar.options().setHeaderToolbar(ToolbarValue.ofStartEnd("prev,next today", "title", "export"));
```

The callback runs in the browser and does not call server code. For a button that runs server code, build the controls with Vaadin components, as [Views and navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation) explains. [Callbacks and render hooks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Callbacks-and-render-hooks) explains how callbacks work.

Content that is not a button, for example a piece of text, goes into `options().setToolbarElements(…)`. It takes a map from a name to the content, as plain text (`TextContent.of(…)`), as HTML (`ContentValue.ofHtml(…)`) or as a callback. These names go into the sections of a toolbar in the same way as button names. The library documentation of [toolbarElements](https://fullcalendar.io/docs/toolbarElements) describes the option.

## Labels for screen readers

Screen readers read a label (`aria-label`) for each button of the toolbar. The locale sets these labels, and options change them:

```java
calendar.options().setPrevHint("Go to previous $0");
calendar.options().setNextHint("Go to next $0");
calendar.options().setTodayHint("Jump to today");
calendar.options().setViewHint("Switch to the $0 view");
```

`$0` stands for the unit of the current view, such as "Month". In the view hint, it stands for the text of the view button. The library documentation of [hints](https://fullcalendar.io/docs/hints) describes the labels. A button of your own gets its label from the `hint` setting in `setButtons(…)`.

Each of the four options above also takes a JavaScript callback that returns the label.
