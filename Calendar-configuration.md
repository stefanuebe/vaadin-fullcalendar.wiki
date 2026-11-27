Most of what the calendar shows and how it behaves is set through the options of the FullCalendar library, such as the first day of the week, the shown time range or whether entries may overlap. `calendar.options()` returns a `FullCalendarOptions` object, the type-safe Java API for them.

Details of each option can be found in its respective Javadoc. For additional info on an option, we recommend also checking the official [library documentation](https://fullcalendar.io/docs).

The first sections explain how `FullCalendarOptions` works, including JavaScript callbacks. [Common options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#common-options) then shows some of the most often used options. [Advanced options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#advanced-options) at the end covers options for one view type, raw options, options passed to the constructor and the calendar size.

## Setting and reading options

To set an option, you simply call the respective setter on the `FullCalendarOptions` instance:

```java
FullCalendar calendar = new FullCalendar();
FullCalendarOptions options = calendar.options();

options.setFirstDay(DayOfWeek.MONDAY);
options.setWeekNumbers(true);
options.setSlotDuration(Duration.ofMinutes(15));
```

You can keep the `FullCalendarOptions` instance and change options later, for example in a listener. The calendar in the browser follows each change, with the exceptions in [When a change takes effect](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#when-a-change-takes-effect).

Each setter has a getter, which in most cases returns `null` when the option has not been set on the server. The client then uses its own default, named in the Javadoc of the getter.

Some options are already set by the add-on when the calendar is created, among them:

| Option | Initial value | Effect |
|---|---|---|
| `getLocale()` | `LocaleValue.of(CalendarLocale.getDefaultLocale())` | the default locale of the server JVM if the library supports it, otherwise the language of that locale, or English |
| `getTimeZone()` | `Timezone.UTC` | entries are shown in UTC, see [Time zone](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale#time-zone) |

## Value type options

Some options take values of different forms. For such an option, the add-on has a value type: a class with a constant or a factory method for each form.

An example is the overlapping of entries. It can be set to "allowed" or "forbidden" in general, or you can define a JavaScript callback that decides it for each pair of entries. The setter takes the value type `OverlapValue`, implemented by `Overlap` and `JsCallback`. [JavaScript callbacks](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#javascript-callbacks) shows the callback form.

Most of these options also have convenience setters that take a plain Java value, such as a `boolean` or a `Map`. Both lines of each pair do the same:

```java
options.setEntryOverlap(Overlap.FORBIDDEN);
options.setEntryOverlap(false);

options.setDayHeaderFormat(DateFormat.of(Map.of("weekday", "long")));
options.setDayHeaderFormat(Map.of("weekday", "long"));
```

## JavaScript callbacks

Many value types have a JavaScript function as one of their forms, such as `OverlapValue` above. `JsCallback` is that form and wraps the text of a JavaScript function. Other options take only a function, such as the one set with `setEntryDidMount`. Their setters also take a `JsCallback`.

Here a callback decides whether the entry the user drags or resizes may overlap a given entry:

```java
options.setEditable(true); // entries can be dragged and resized

// an entry may only overlap background entries
options.setEntryOverlap(JsCallback.of(
        "function(stillEntry, movingEntry) { return stillEntry.display === 'background'; }"));
```

The browser turns the text into a function and the library calls it there, without a round trip to the server. The library documentation of each option describes the arguments of its function.

Options that decide something while the user works with the calendar can take a callback, because the browser has to answer at once. Examples:

- `setEntryOverlap` decides whether a dragged or resized entry may overlap another entry, as in the sample above.
- `setEntryAllow` decides whether the user may drop an entry at a place, see [Drag and drop](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Drag-and-drop#custom-drop-checks).
- `setMoreLinkClick` decides what a click on the "+N more" link does, see [The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link).

**Attention:** Keep in mind when writing a callback:

- The add-on sends the text as it is and does not check it. A syntax error shows in the console of the browser.
- The function text must not contain unchecked user input.
- The browser creates the function from the text with `new Function()`. Under a Content Security Policy without `unsafe-eval`, use a snippet instead, see [Callbacks under a strict Content Security Policy](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#callbacks-under-a-strict-content-security-policy).

To remove a callback, pass `null` to the setter. `JsCallback.clearCallback()` returns `null` and makes the call easier to read.

### `this` in a callback

A callback sometimes needs the calendar object of the library, for example to read the current view. The arguments of a callback usually give access to it, such as `arg.view.calendar`.

A callback written as a regular function is called with `this` set to the calendar of the library. Callbacks that run while the calendar is being created can get a different `this`, and an arrow function has no `this` of its own. The Javadoc of `JsCallback` lists the cases where `this` is not the calendar.

Prefer the arguments over `this`.

### Callbacks under a strict Content Security Policy

Vaadin 25.4 has a strict mode for its Content Security Policy, set with `vaadin.content-security-policy=strict`. In production mode, Vaadin then sends a policy that lets the browser run only the JavaScript of the application bundle. A function built from text is refused, so a callback from `JsCallback.of(String)` is missing in the browser. The calendar itself renders without the callback. Features of the add-on that run in the browser, such as setting the element ids of the entries, need no setup.

In development mode, Vaadin sends no such policy, so a callback from text still runs there. Check the callbacks in a production build.

An application with the strict policy declares its callbacks as JavaScript snippets of Vaadin. A snippet is a method of an interface that extends `JsSnippets` and is annotated with `@JsDefinition`. Vaadin's build puts the JavaScript of these methods into the application bundle, so the browser runs it under the strict policy.

The method returns `JsFunction`. Its `@JsExpression` holds the same function text you would pass to `JsCallback.of(String)`, with `return` in front:

```java
import com.vaadin.flow.dom.JsFunction;
import com.vaadin.flow.js.JsDefinition;
import com.vaadin.flow.js.JsExpression;
import com.vaadin.flow.js.JsSnippets;
import org.vaadin.stefan.fullcalendar.option.JsCallback;

@JsDefinition
public interface MyCallbacks extends JsSnippets {

    @JsExpression("return function(info) { info.el.title = info.event.title; };")
    JsFunction entryDidMount();
}

calendar.options().setEntryDidMount(JsCallback.of(MyCallbacks.class));
```

`JsCallback.of(MyCallbacks.class)` finds the method by the name of the option or property it is set for, here `entryDidMount`. For a [raw option](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#raw-options), that is the name of the option in the library. For another setter, such as one of an entry source or a resource, it is the setter's name without `set` or `with`, for example `allow` for `withAllow`. For `addEntryNativeEventListener`, it is the name of the browser event. The method must not have parameters. If the interface has no such method, an `IllegalArgumentException` is thrown. For an option of `calendar.options()`, that happens when the option is sent to the browser. The other setters throw it right away.

The JavaScript of a snippet has to be complete when the application is built, so text joined at runtime, such as `"... " + color + " ..."`, cannot be a snippet. Values the server decides at runtime, such as a CSS class name, go in as parameters of the method. The expression reads them as `$0`, `$1` and so on, and `JsCallback.of(JsFunction)` takes the result of the call. Here the interface gets a second method:

```java
@JsDefinition
public interface MyCallbacks extends JsSnippets {

    // entryDidMount() as above

    @JsExpression("return function(arg) { return arg.isToday ? $0 : ''; };")
    JsFunction todayClass(String className);
}

MyCallbacks callbacks = JsSnippets.of(MyCallbacks.class);
calendar.options().setDayCellClass(JsCallback.of(callbacks.todayClass("my-today")));
```

The parameters can be strings, numbers, booleans, characters, enums and `null`. `JsCallback.of(JsFunction)` throws an `IllegalArgumentException` for other types.

Inside an option value, such as the `click` of a [button of your own](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Native-toolbar#buttons-of-your-own), there is no option name to find the method by. Use `JsCallback.of(JsFunction)` there.

## Removing an option

In most cases, setting `null` removes an option. The calendar then behaves as if the option had never been set, so the library default applies:

```java
options.setWeekends(false); // hides the weekends
options.setWeekends(null);  // shows them again
```

Some options can instead be switched off with a dedicated constant, like `NONE`:

```java
options.setDayMaxEntries(EntryLimitValue.NONE); // no entry limit
```

Where `null` fits several setters of an option, the call is ambiguous and does not compile. Cast `null` to the value type:

```java
options.setDayHeaderFormat((DateFormatValue) null);
```

### Options that cannot be removed

The time zone and the locale cannot be removed. `setTimeZone(null)` and `setLocale((Locale) null)` throw a `NullPointerException`. To return to the initial values, set `Timezone.UTC` or `CalendarLocale.getDefaultLocale()`.

## When a change takes effect

Most changes reach the shown calendar right away. These are the exceptions, due to technical limitations of the library itself:

- `setNow` sets the date the calendar treats as today. With a fixed date, not a `JsCallback`, it has no effect after the calendar is shown. The library reads the date only when it creates the calendar in the browser.
- `setInitialDate` and `setInitialView` have no effect after the calendar is shown. Use `calendar.gotoDate(…)` and `calendar.changeView(…)` instead.
- JavaScript callbacks that run when the library adds an element to the page, such as `setDayCellDidMount`, apply only to elements rendered after the change, for example after navigating to another period.
- A few options take effect only later. `setScrollTime`, the time of day a view with time slots scrolls to, for example, takes effect with the next change of the date range. The Javadoc of the getter says so for each of these options.

## Common options

Here you see some of the most often used options and examples of how to configure them.

### Locale and time zone

The locale sets the language of the texts and the date formats, and the time zone decides at which time of day the calendar shows an entry. [Time zones and locale](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Time-zones-and-locale) explains both.

### First day of the week

By default, the locale decides on which day a week starts, for example Sunday in English. `setFirstDay` sets it for any locale:

```java
options.setFirstDay(DayOfWeek.MONDAY);
```

### Week numbers

Week numbers are hidden by default. When switched on, they are shown next to each row of a month view and in the top-left corner of a view with time slots. Their calculation follows the locale, unless you set another one:

```java
options.setWeekNumbers(true);
options.setWeekNumberCalculation(WeekNumberCalculation.ISO);
```

`ISO` also makes Monday the first day of the week, unless `setFirstDay` sets another one.

### Valid range

The valid range limits the dates the user can navigate to. Dates outside of it are grayed out, and entries cannot be dragged or resized into them. One end of the range may stay open:

```java
// nothing before March 2025
options.setValidRange(DateRange.withOpenEnd(LocalDate.of(2025, 3, 1)));
```

[Restricting navigation](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Views-and-navigation#restricting-navigation) has more on the valid range.

### Business hours

Business hours mark the time span in which someone is available, for example the opening hours of a shop. The calendar grays out the time outside of them. `setBusinessHours` sets them:

```java
// Monday to Friday, 9:00 to 17:00
options.setBusinessHours(
        BusinessHours.businessWeek().start(LocalTime.of(9, 0)).end(LocalTime.of(17, 0)));

// different hours on Saturday
options.setBusinessHours(
        BusinessHours.businessWeek().start(9).end(17),
        BusinessHours.of(DayOfWeek.SATURDAY).start(10).end(14));
```

More on defining business hours:

- `BusinessHours.allDays()` covers every day of the week.
- `start(9)` and `end(17)` are short for full hours.
- Without a start, the hours begin at 0:00. Without an end, they last until midnight.
- `BusinessHoursValue.DEFAULT` stands for the default business hours of the library, Monday to Friday from 9:00 to 17:00.

### The "+N more" link

In a day grid view, such as the month view, a day with many entries may not fit all of them into its cell. A limit shows only the first entries and a "+N more" link instead of the rest. By default there is no limit, and the day shows all entries. The limit is set in one of these ways:

- `setDayMaxEntries(3)` limits the number of entries.
- `setDayMaxEntryRows(3)` limits the rows, the link included.

A click on the link opens a popover with the hidden entries. `setMoreLinkClick` replaces this action:

```java
options.setMoreLinkClick(MoreLinkClickValue.Action.DAY); // go to a day view
```

Other actions:

- `MoreLinkClickValue.Action.WEEK` goes to a week view.
- A `CalendarView`, such as `CalendarViewImpl.TIME_GRID_DAY`, goes to that view.
- A `JsCallback` decides the action per click.
- `MoreLinkClickValue.Action.NOTHING` opens no popover and keeps the view type. The library only moves the calendar to the date of the link.

`addMoreLinkClickedListener` receives every click on the link, whatever the action is. We recommend using `NOTHING` if you want to react to the click manually, for instance by showing a Vaadin dialog:

```java
options.setMoreLinkClick(MoreLinkClickValue.Action.NOTHING);
calendar.addMoreLinkClickedListener(event -> {
    // open your own dialog
});
```

Screen readers read a label for the link and for the close button of the popover. `options().setMoreLinkHint(…)` changes the label of the link, where `$0` stands for the number of hidden entries. `options().setCloseHint(…)` changes the label of the close button.

## Advanced options

The following topics are needed less often. They cover options for one view type, how to set options without the typed setters and the size of the calendar.

### Options for one view type

The calendar shows its entries in different view types, such as a month grid, a week with time slots or a list. Sometimes an option should only apply to one of them. The month view may need a tighter entry limit than the week view, for example, or the list view its own text for an empty period.

You can set view-specific options with `options().view(…)`. This method returns a `FullCalendarViewOptions` instance for the given view type. A value set there applies only while that view is shown and overrides the value for the whole calendar:

```java
options.setDayMaxEntryRows(5);

// the month view shows at most 3 rows per day, the "+N more" link included
options.view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntryRows(3);

// a text for the empty list week view
options.view(CalendarViewImpl.LIST_WEEK).setNoEntriesText("No entries this week");
```

The entry limit and its link are described in [The "+N more" link](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link).

`view(…)` takes any `CalendarView`, such as a constant of `CalendarViewImpl` or a custom view, which is a view type you define yourself. Note that not all options can be applied per view, so `FullCalendarViewOptions` does not offer them. `setFirstDay` is one example.

The getters of `FullCalendarViewOptions` follow the same rules as those of `FullCalendarOptions`. A getter returns `null` while its value has not been set for that view. The calendar then uses the value set for the whole calendar, or the library default.

`null` removes one value of the view, so the value for the whole calendar applies again. `NONE` switches an option off for this view only. `clear()` removes all values set for the view, raw options included:

```java
options.view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntryRows(null); // 5 rows again

// no limit in the month view, but the other views keep 5 rows
options.view(CalendarViewImpl.DAY_GRID_MONTH).setDayMaxEntryRows(EntryLimitValue.NONE);

options.view(CalendarViewImpl.LIST_WEEK).clear();
```

### Raw options

Sometimes you may want to set an option without the typed setters of the add-on. An option of a custom view, for example, has no setter. For these cases there are raw options.

You can set a raw option by using its option name in the library as the key:

```java
options.setRawOption("myCustomViewOption", 3);
Optional<JsonNode> value = options.getRawOption("myCustomViewOption");
```

Please note: the add-on converts the value to JSON without checking it. A `JsCallback` becomes a JavaScript function.

There is one technical exception for raw options: the option `timeZone` cannot be set as a raw option, as the entries need the time zone to convert their times. `setRawOption("timeZone", …)` throws an `IllegalArgumentException`. Use `setTimeZone` instead.

#### Overriding options

You can also override options that are normally set with the typed setters, for example the entry overlap. Its raw name is `eventOverlap`. If an option is set with its setter and as a raw option, the raw option always wins. Removing the raw option brings the value of the setter back:

```java
options.setEntryOverlap(false);
options.setRawOption("eventOverlap", true); // the library gets true
options.setRawOption("eventOverlap", null); // the library gets false again
```

`FullCalendarViewOptions` has raw options too, for example `options.view(myCustomView).setRawOption("myCustomViewOption", 5)`.

#### Options to be careful with

Raw options are a powerful tool and can break the add-on, so be careful not to accidentally do one of the following:

- **Overriding an option behind a listener of the add-on**, such as `eventClick` behind `addEntryClickedListener`. A raw callback replaces the handler of the add-on, so the listener no longer fires. The exception is `moreLinkClick`. Its listener always fires.
- **Setting `views`.** A raw `views` object replaces all options set with `options().view(…)` and all custom views.

If you choose to override these options, you do so at your own risk.

### Options in the constructor

Raw options can also be passed to the constructor as initial options. This helps when your configuration already exists as JSON, for example copied from the library documentation. The constructor `FullCalendar(ObjectNode)` takes the options with the names of the library as keys:

```java
import tools.jackson.databind.node.ObjectNode;
import org.vaadin.stefan.fullcalendar.JsonFactory;

// ...

ObjectNode initialOptions = JsonFactory.createObject();
initialOptions.put("weekNumbers", true);
initialOptions.put("navLinks", true);
initialOptions.put("selectable", true);

FullCalendar calendar = new FullCalendar(initialOptions);
```

Each key becomes a raw option. The typed getters, such as `getWeekNumbers()`, do not return it, and it wins over the setter of the same option. To change it later, use `setRawOption`, for example `calendar.options().setRawOption("weekNumbers", null)` to remove it.

The add-on handles some keys differently, so be careful when they are part of your JSON:

- `views` registers its views as custom views.
- `timeZone` sets the time zone, as `setTimeZone` does. `"local"` becomes `Timezone.LOCAL`.
- `plugins` and `locales` have no effect, because the add-on sets them in the browser. Leave them out.

JavaScript functions cannot be part of the JSON. Set them with a `JsCallback` instead, for example with `setRawOption`.

### Calendar size

The calendar is sized like any Vaadin component. By default, it fills the height of its parent, as after `setHeightFull()`. `setHeight` and `setSizeFull` change this.

The library also has sizing options of its own. `setContentHeight` sets the height of the view area, and `setAspectRatio` sets the ratio of width to height. Both need a calendar without a height, and `setAspectRatio` also needs `setContentHeight` to be unset:

```java
calendar.setHeight(null);
options.setAspectRatio(1.5);
```

`setContentHeight(HeightValue.AUTO)` also works when the calendar has a height. The view then takes the natural height of its content.

A raw option `height` wins over `setHeight`, see [Raw options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#raw-options). Removing it with `options.setRawOption("height", null)` brings the Vaadin height back. A raw `height` passed to the constructor replaces the default full height, so after removing it, call `setHeightFull()` or `setHeight`.

The [sizing documentation of the library](https://fullcalendar.io/docs/sizing) describes how these options work together.
