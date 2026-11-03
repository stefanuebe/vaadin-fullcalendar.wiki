This page contains some samples to get you started with the FullCalendar addon. The samples are always based on the
latest version of the addon.

Some samples use an in-memory entry provider when modifying the calendar data to keep things simple. You may
need to adapt those parts, if you use a different entry provider.

Also we tried to keep things short. So you may see variables like `calendar`, `entry` or `entryProvider`
without any declaration. In those cases these represent the basic types `FullCalendar`, `Entry` or `EntryProvider`.

If you find an outdated sample, please create an issue for that.

## Creating a basic calendar instance and add an entry

The FullCalendar is a normal Vaadin component, that can be added to your view as any other component. By default it uses
an eager loading in memory entry provider, with which you simply can add, update or remove calendar entries.

```java
// Create a new calendar instance and attach it to our layout
FullCalendar calendar = new FullCalendar();
calendar.setSizeFull();
container.add(calendar);

// Create an initial sample entry
Entry entry = new Entry();
entry.setTitle("Some event");
entry.setColor("#ff3333");

// the given times will be interpreted as utc based - useful when the times are fetched from your database
entry.setStart(LocalDate.now().withDayOfMonth(3).atTime(10, 0));
entry.setEnd(entry.getStart().plusHours(2));

// FC uses a data provider concept similar to the Vaadin default's one, with some differences
// By default the FC uses a in-memory data provider, which is sufficient for most basic use cases.
calendar.getEntryProvider().asInMemory().addEntry(entry); // use addEntries(e1, e2, ...) to add multiple at once
```

## Using timezones
You can set a timezone to the calendar, so that your UTC-based entries are automatically shown with the respective
timezone's offset at the client. 

Please note, that this only affects the FullCalendar. Vaadin date pickers, that are for instance there to edit
calendar entries in a form have to be configured respectively. 

```java
// FC allows to show entries in a specifc timezone. Setting a timezone only affects the client side
// and might be interesting, when editing those entries in some kind of edit form

Timezone tzBerlinGermany = new Timezone(ZoneId.of("Europe/Berlin"));
calendar.setOption(Option.TIMEZONE, tzBerlinGermany); // will rerender the client side and show all times 1-2 hours "later".

// A time zone id works as well. The calendar stores it as Timezone.
calendar.setOption(Option.TIMEZONE, "Europe/Berlin");

// We can also reset the timezone to default.
calendar.setOption(Option.TIMEZONE, Timezone.UTC);

// We can also read the browsers timezone, after the component has been attached to the client side.
// There are other ways to obtain the browser's timezone, so you are not obliged to use the listener.
calendar.addBrowserTimezoneObtainedListener(event -> calendar.setOption(Option.TIMEZONE, event.getTimezone()));

// If you want to let the calendar follow the browser time zone, enable it in one line.
// As soon as the client has reported its time zone, the calendar sets it as its time zone option.
calendar.withAutoBrowserTimezone();

// Entries use UTC internally. The LocalDateTime and Instant methods setStart/End have the same effect.
entry.setStart(Instant.now()); // UTC
entry.setEnd(LocalDateTime.now()); // treated as UTC — LocalDateTime carries no timezone info in this API

// Entry provides some additional convenience methods to handle a time zone's offset, e.g. to allow easy
// integration into edit forms. Pass the calendar's time zone to work with the times as the calendar shows them.
calendar.setOption(Option.TIMEZONE, tzBerlinGermany); // times are now 1-2 hours "ahead" (depending on daylight saving)
Timezone timezone = calendar.options().getTimeZone();
entry.setStart(LocalDate.of(2000, 1, 1).atStartOfDay());

LocalDateTime utcStart = entry.getStart(); // will be 2000-01-01, 00:00 UTC
LocalDateTime offsetStart = entry.getStartWithOffset(timezone); // will be 2000-01-01, 01:00

// ... modify the offset start, for instance in a date picker
// e.g. modifiedOffsetStart = offsetStart.plusHours(5);
LocalDateTime modifiedOffsetStart = offsetStart.plusHours(5);

entry.setStartWithOffset(modifiedOffsetStart, timezone); // converts back to UTC
utcStart = entry.getStart(); // will be 2000-01-01, 04:00
offsetStart = entry.getStartWithOffset(timezone); // will be 2000-01-01, 05:00
```

## Style the calendar

### FullCalendar Vaadin theme
The calendar uses the FullCalendar Vaadin theme by default. It takes its colors and sizes from Lumo or Aura and follows
the application's light or dark color scheme. To use another FullCalendar theme, select it with `setTheme`:

```java
calendar.setTheme(FullCalendarTheme.CLASSIC);
```

See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes) for all themes and how to change colors.

### Global / custom styles

The FullCalendar client element is part of the light DOM and thus can be styled via plain CSS. The class names
you can rely on are listed on [Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names).
For CSS properties and FullCalendar's own class name options, refer to the FullCalendar docs.

The styles can be defined as you are used to using the Vaadin theme mechanism.

Sample styles.css. The first rule sets a color variable of the FullCalendar Vaadin theme. The others restyle the week and day numbers through their stable class names. See [Theme variables](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#theme-variables) for the variables.

```css
/* change the border color of the FullCalendar Vaadin theme. light-dark() follows the color scheme */
html {
    --vaadin-fc-border-color: light-dark(#ddd, #333);
}

/* change the appearance of the week and day number to a more button like style when hovering */
.fc :is(.fc-daygrid-week-number, .fc-daygrid-day-number) {
    background: transparent;
    font-size: 12px;
    transition: background 200ms ;
    border-radius: 3px;
}

.fc :is(.fc-daygrid-week-number, .fc-daygrid-day-number):hover {
    background: var(--lumo-primary-color-10pct);
    text-decoration: none;
}

.fc .fc-daygrid-day-number {
    padding-left: 6px;
    padding-right: 6px;
}
```

## Using the Scheduler
The scheduler is a commercial plugin of the FullCalendar library, that provides some additional features like
resource related calendar entries and additional views.  

### Activating the Scheduler

```java
FullCalendarScheduler calendar = new FullCalendarScheduler();
calendar.setOption(SchedulerOption.LICENSE_KEY, "YourFullCalendarSchedulerKey");
```

### Adding a resource to a calendar and link it with entries
```java
Scheduler scheduler = (Scheduler) calendar;

// null as first argument means: let FullCalendar auto-generate an ID
Resource resource = new Resource(null, "Room A", color);
scheduler.addResource(resource);

// When we want to link an entry with a resource, we need to use ResourceEntry
// (a subclass of Entry)
ResourceEntry entry = new ResourceEntry();
entry.setTitle(title);
entry.setStart(start.atStartOfDay());
entry.setEnd(start.plusDays(days).atStartOfDay());
entry.setAllDay(true);
entry.setColor(color);
entry.setExtendedProp("description", "Some description...");
entry.addResources(resource);
calendar.getEntryProvider().asInMemory().addEntry(entry);
```

### Handling change of an entry's assigned resource by drag and drop
```java
calendar.addEntryDroppedListener(event -> {
    event.applyChangesOnEntry();

    Entry entry = event.getEntry();

    if(entry instanceof ResourceEntry) {
        Set<Resource> resources = ((ResourceEntry) entry).getResources();
        if(!resources.isEmpty()) {
            // do something with the resource info
        }
    }
});
```

### Switching to a timeline view
```java
calendar.changeView(SchedulerView.TIMELINE_DAY);
```

### Activate vertical resource view
```java
calendar.changeView(SchedulerView.RESOURCE_TIME_GRID_DAY);
```

### Creating a resource based background entry
```java
ResourceEntry entry = new ResourceEntry();
// ... setup entry details, including addResource()

entry.setDisplayMode(DisplayMode.BACKGROUND);
calendar.getEntryProvider().asInMemory().addEntry(entry);
```

### Creating hierarchical resources
```java
// Create a parent resource. When adding the sub resources first before adding the parent to the calendar,
// the sub resources are registered automatically on client side and server side.

Scheduler scheduler = (Scheduler) calendar;

Resource parent = new Resource();
parent.addChildren(new Resource(), new Resource(), new Resource());

scheduler.addResource(parent); // will add the resource and also its children to server and client

// add new resources to already registered parents
Resource child = new Resource();
parent.addChild(child);
scheduler.addResource(child); // this will update the client side

// or remove them from already registered ones
scheduler.removeResource(child);
parent.removeChild(child);
```

### Making a resource entry draggable between resources
```java
// activate globally — allows all entries to be dragged between resources
calendar.setOption(SchedulerOption.ENTRY_RESOURCE_EDITABLE, true);
```

### Using component resource columns

Component resource columns can display interactive Vaadin components (such as DatePicker, TextField, ComboBox, etc.), one component per resource. This is useful for inline editing or displaying resource-related metadata. Components are created by a callback and support type-safe runtime access.

#### Basic component column

```java
FullCalendarScheduler scheduler = new FullCalendarScheduler();
scheduler.setOption(SchedulerOption.LICENSE_KEY, Scheduler.AGPL_V3_LICENSE_KEY);

// Create a DatePicker column that receives a Resource and returns a component
ComponentResourceColumn<DatePicker> deadlineCol = new ComponentResourceColumn<>(
    "deadline",  // unique field key
    "Deadline",  // column header
    resource -> {
        DatePicker picker = new DatePicker();
        picker.setWidth("130px");
        picker.addValueChangeListener(e -> {
            if (e.isFromClient()) {
                // Handle user interaction — e.g., update entry or resource data
                System.out.println("Deadline for " + resource.getTitle() + " → " + e.getValue());
            }
        });
        return picker;
    }
);

// Combine with regular text columns
scheduler.setResourceColumns(
    new ResourceColumn("title", "Name").withWidth(200),
    deadlineCol.withWidth(160)
);
```

#### Accessing and updating components

```java
// Type-safe access to a component at any time
deadlineCol.getComponent(resource).ifPresent(picker ->
    picker.setValue(LocalDate.now())
);

// Iterate all resource-component mappings (unmodifiable, keyed by resource ID)
deadlineCol.getComponents().forEach((resourceId, picker) -> {
    // Read or update — picker is already typed as DatePicker
});

// Force re-creation of all components (state is lost)
deadlineCol.refreshAll();

// Re-create a single resource's component
deadlineCol.refresh(resource);
```

#### Syncing with entry drag/resize

Components and entries can be kept in sync — for example, a DatePicker showing entry start/end dates that updates when the entry is dragged or resized:

```java
ComponentResourceColumn<DatePicker> startCol = new ComponentResourceColumn<>(
    "start", "Start",
    resource -> new DatePicker()
);

scheduler.addEntryResizedListener(event -> {
    event.applyChangesOnEntry();

    // Update component(s) with new entry time
    if (event.getEntry() instanceof ResourceEntry re) {
        for (Resource resource : re.getResources()) {
            startCol.getComponent(resource).ifPresent(picker ->
                picker.setValue(event.getEntry().getStart().toLocalDate())
            );
        }
    }
});
```

## Using tippy.js for description tooltips
By default the calendar does not provide tooltips for entries. However, you can easily integrate any type of
tooltip mechanism or library, for instance by simply applying an html title or using a matured tooltip library
like tippy.js.

This sample shows how to easy integrate tippy.js into a custom subclass of FullCalendar to show an entry's description
as a tooltip when hovering the entry inside the FC. Please customize the example as needed.

1. Create a new TypeScript file inside the frontend folder of your project. It needs to extend either FullCalendar or
   FullCalendarScheduler. This example utilizes FullCalendarScheduler. If you want to use the normal FC, simply remove
   all the -Scheduler parts. You may also use plain JavaScript instead of TypeScript — in that case remove the type
   annotations and rename the file to `.js`.

   > **Note:** The `@JsModule` annotation in the Java class references `full-calendar-with-tooltip.js` (without the
   > `s` at the end, and `.js` extension). Vaadin's frontend build (Vite) compiles the `.ts` file to `.js` automatically,
   > so the annotation must point to the compiled output name.

full-calendar-with-tooltip.ts

```typescript
import {FullCalendarScheduler} from 'Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar-scheduler';
import tippy from 'tippy.js';


export class FullCalendarWithTooltip extends FullCalendarScheduler {
    private _tooltipInitialized: boolean = false;

    initCalendar() {
        super.initCalendar();

        // Prevent duplicate event handler registration on re-initialization
        if (this._tooltipInitialized) {
            return;
        }
        this._tooltipInitialized = true;

        this.calendar!.setOption("eventDidMount", e => {
            this.initTooltip(e);
        });
    }

    initTooltip(e: any) {
        if (e.event.title && !e.isMirror) {
            e.el.addEventListener("mouseenter", () => {
                let tooltip = e.event.extendedProps.description ?? e.event.title;

                e.el._tippy = tippy(e.el, {
                    theme: 'light',
                    content: tooltip,
                    trigger: 'manual'
                });

                e.el._tippy.show();
            })

            e.el.addEventListener("mouseleave", () => {
                if (e.el._tippy) {
                    e.el._tippy.destroy();
                }
            })
        }
    }
}

customElements.define("full-calendar-with-tooltip", FullCalendarWithTooltip);

```

2. Now create a simple JavaClass, that utilizes your js file. This Java class also imports the needed CSS files.

```java
@Tag("full-calendar-with-tooltip")
@JsModule("./full-calendar-with-tooltip.js")
@CssImport("tippy.js/dist/tippy.css")
@CssImport("tippy.js/themes/light.css")
public class FullCalendarWithTooltip extends FullCalendarScheduler {

    public FullCalendarWithTooltip() {
    }
}
```

## Customize entry rendering (render hooks)

FC allows you to hook into the rendering of entries using `setOption` with a `JsCallback` value
and an `Option` constant (see [FullCalendar render hook docs](https://fullcalendar.io/docs/event-render-hooks)
for callback arguments). The function string is evaluated in the browser — no server round-trip occurs.

**`Option.ENTRY_DID_MOUNT`** — called after an entry element is added to the DOM. Use it for setup, e.g.
setting element attributes:

```java
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of("""
        function(info) {
            info.el.id = "entry-" + info.event.id;
        }
        """));
```

**`Option.ENTRY_CONTENT`** — customize the HTML content rendered inside the entry element. See
[content injection](https://fullcalendar.io/docs/content-injection) for the return value format:

```java
calendar.setOption(Option.ENTRY_CONTENT,
        JsCallback.of("function(info) { return { html: '<b>' + info.event.title + '</b>' }; }"));
```

Inside entry callbacks you may access the entry's default properties or extended props set via
`entry.setExtendedProp(String, Object)`. They are FullCalendar's `extendedProps` of the event object:

```java
// set the extended prop beforehand
entry.setExtendedProp("description", "some description");

// access it inside the callback
calendar.setOption(Option.ENTRY_CONTENT, JsCallback.of(
        "function(info) {" +
        "   let desc = info.event.extendedProps.description ?? '';" +
        "   return { html: '<b>' + info.event.title + '</b><br>' + desc };" +
        "}"));
```

Callbacks can be set before or after the calendar is attached.

Also make sure that your callback function does not contain any harmful code or allow cross-site scripting.

## Use native javascript events for entries
Sometimes the available events are not enough. For that purpose, we added native event listeners for calendar entries. 
These allow you to setup JavaScript events for each entry, e.g. a mouse over event handler. Inside these event handlers 
you may also access the created entry dom element.

Custom native event handlers are added to the FullCalender object. They will then be applied to each created
entry object (using the entryDidMount callback).

To add an event handler, simply call the method `addEntryNativeEventListener` on the calendar. The first parameter
is the JavaScript event name (e.g. "mouseover"), the second parameter is the callback, that shall be used for
that event. Please be aware, that we do NOT check or sanitize the given JavaScript. It is up to you to prevent
malicious code from being sent to your users.

Inside the event callback, you may access the entryDidMount argument object, that contains additional information
about the current entry. See the official docs (https://fullcalendar.io/docs/event-render-hooks)
for more details about which details it provide.

```java
FullCalendar calendar = new FullCalendar();

// ... other configurations

// write the js event, the current entry info and the current entry's element to the browser console.
calendar.addEntryNativeEventListener("mouseover", "e => console.warn(e, info.event, info.el)");

add(calendar);
```

This sample will change the element style, when the mouse moves over it and changes back, when leaving the element.

```java
calendar.addEntryNativeEventListener("mouseover", "e => info.el.style.opacity = '0.5'");
calendar.addEntryNativeEventListener("mouseout", "e => info.el.style.opacity = ''");
```

You can also access the client side dom to utilize other elements, like the parents. With this you may for instance
call a server side method.

The following sample shows, how a client callable method in the current view, containing the FullCalendar object, can
be called, when right clicking the entry. With this info you can for instance open a custom popup as a context menu.

```java
@Route(...)
public class MyCalendarView extends VerticalLayout {
    public MyCalendarView() {

        FullCalendar calendar = new FullCalendar();
        // adds a contextmenu / right client event listener, that calls our openContextMenu.
        // "this" is the fc object, "this.el" is the Flow element and "this.el.parentElement" is our current view.
        // This hierarchy access may change, when you nest the FC into other containers.

        calendar.addEntryNativeEventListener("contextmenu",
                "e => this.el.parentElement.$server.openContextMenu(info.event, e.clientX, e.clientY)");

        add(calendar);
    }

    @ClientCallable
    public void openContextMenu(JsonObject e, int pointerX, int pointerY) {
        System.out.println(e);
        System.out.println(pointerX);
        System.out.println(pointerY);
    }
} 
```

You can combine the event handlers with a custom entryDidMount callback, if you want additional customizations
of the entries. The FC will take care of combining the event handlers and your EDM callback
```java
calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of("""
       function(info) {
           console.warn("my custom callback");
       }"""));

calendar.addEntryNativeEventListener("mouseover", "e => info.el.style.opacity = '0.5'");
calendar.addEntryNativeEventListener("mouseout", "e => info.el.style.opacity = ''");
```

The following sample shows how to utilize the entryDidMount callback, the native event handlers and the
[Popup addon](https://vaadin.com/directory/component/popup) to show a context menu. In this sample, the context
menu is based on a ListBox.

```java
@Route(...)
public class MyCalendarView extends VerticalLayout {

    private Popup popup;

    public MyCalendarView() {

        FullCalendar calendar = new FullCalendar();
        // adds a contextmenu / right client event listener, that calls our openContextMenu.
        // "this" is the fc object, "this.el" is the Flow element and "this.el.parentElement" is our current view.
        // This hierarchy access may change, when you nest the FC into other containers.

        calendar.addEntryNativeEventListener("contextmenu",
                "e => {" +
                        "   e.preventDefault(); " +
                        "   this.el.parentElement.$server.openContextMenu(info.event.id);" +
                        "}");

        // by default, the entry element has no id attribute. Therefore we have to add it ourselves, using the
        // entry id, that is by default an auto generated UUID
        calendar.setOption(Option.ENTRY_DID_MOUNT, JsCallback.of("""
                function(info) {
                    info.el.id = "entry-" + info.event.id;
                }"""));

    }

    @ClientCallable
    public void openContextMenu (String id){
        initPopup(); // init the popup

        popup.removeAll(); // remove old content


        // setup the context menu
        // (side note: the list box shows a checkmark, when selecting an item, therefore you may want to use a different 
        // component for a real application or hide the checkmark with CSS)
        ListBox<String> listBox = new ListBox<>();
        listBox.setItems("Option A", "Option B", "Option C");
        listBox.addValueChangeListener(event -> {
            Notification.show("Selected " + event.getValue());
            popup.hide();
        });

        popup.add(listBox);
        popup.setFor("entry-" + id);

        popup.show();
    }

    private void initPopup () {
        if (popup == null) {
            popup = new Popup();
            popup.setFocusTrap(true);
            add(popup);
        }
    }
} 
```

## Creating a subclass of FullCalendar for custom mods
The FullCalendar itself is just a simple Vaadin component on the server and client side, that can be extended
and customized beyond the default behavior - be aware, that anything you do here is on your own risk and that
support for this use case is limited. 

The client side has the following methods, that you can override / extend to customize the behavior. There are
others, but they should normally not be overridden - except for you know what you do ;) 

* connectedCallback() - called when the component is attached to the dom
* initCalendar() - called when the calendar is initialized - only called once
* createInitOptions(initialOptions) - called when the calendar is initialized. You can modify the initial options here.
* createEventHandlers() - called when the calendar is initialized. You can modify the event handlers here.

Be aware, that during `connectedCallback()` and before calling `initCalendar()` no internal calendar
object is available. Calling `this.calendar` will automatically infer `initCalendar()` and thus can lead
to unwanted side effects. Therefore, if you want to set options, add entries or do other things with the
calendar object, do it after `super.initCalendar()` has been called.

If you want to modifiy options, that are passed into the calendar object, you can extend the method
`createInitOptions(initialOptions)` and return a modified options object.

If you want to modify or extend the event handlers, you can override the method `createEventHandlers()`-

We recommend to use the `override` modifier on overridden methods to make sure, that the method is
always up-to-date.

1. Create a custom web component
   Create a custom component, that extends FullCalendar or FullCalendarScheduler.


```typescript
import {FullCalendar} from 'Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar';

export class MyFullCalendar extends FullCalendar {
    connectedCallback() {
        super.connectedCallback();

        // do something with this.calendar
        // ...
    }

    initCalendar() {
        super.initCalendar();

        // do something with this.calendar
        // ...
    }

    createInitOptions(initialOptions) {
        let options = super.createInitOptions(initialOptions);
        // modify the initial options
        // attention: this.calendar is not available here!
        // ...

        return options;
    }

    createEventHandlers() {
        // modify the event handlers
        // attention: this.calendar is not available here!
        // ...

        return super.createEventHandlers();
    }
}

customElements.define("my-full-calendar", MyFullCalendar);
```

2. Create a subclass of FullCalendar

```java
import com.vaadin.flow.component.Tag;
import com.vaadin.flow.component.dependency.JsModule;
import org.vaadin.stefan.fullcalendar.FullCalendar;

@Tag("my-full-calendar")
@JsModule("./my-full-calendar.js")
public class MyFullCalendar extends FullCalendar {

    public MyFullCalendar() {
    }
}
```

3. Use this class in your code

```java
calendar = new MyFullCalendar();
```

## RRule — RFC 5545 recurrence rules

Use `RRule` for recurrence patterns that the built-in recurrence (`recurringDaysOfWeek`, recurring start and end date and time) cannot express.
The `@fullcalendar/rrule` plugin is bundled automatically; no extra dependency is needed.

```java
// Weekly on Monday, Wednesday, Friday — all of 2025.
// dtstart uses LocalDate, so occurrences are all-day.
Entry standup = new Entry();
standup.setTitle("Weekly Standup");
standup.setRRule(RRule.weekly()
    .byWeekday(DayOfWeek.MONDAY, DayOfWeek.WEDNESDAY, DayOfWeek.FRIDAY)
    .dtstart(LocalDate.of(2025, 1, 1))
    .until(LocalDate.of(2025, 12, 31)));

// Last Friday of each month
// byWeekday("-1fr") uses RFC 5545 notation: sign + ordinal + 2-letter day code.
// "-1fr" = last Friday; "1mo" = first Monday; "-2tu" = second-to-last Tuesday.
// Positive numbers count from the start of the period; negative from the end.
Entry review = new Entry();
review.setTitle("Monthly Review");
review.setRRule(RRule.monthly().byWeekday("-1fr"));

// Every two weeks on Tuesday (bi-weekly)
Entry planning = new Entry();
planning.setTitle("Bi-weekly Planning");
planning.setRRule(RRule.weekly().byWeekday(DayOfWeek.TUESDAY).interval(2)
    .dtstart(LocalDate.of(2025, 1, 7))
    .excludeDates(LocalDate.of(2025, 7, 22), LocalDate.of(2025, 12, 30)));

// Raw RFC 5545 string for unsupported patterns.
// Note: raw strings use uppercase RFC 5545 syntax (e.g. BYDAY=1MO), not
// the fluent API's lowercase notation (e.g. byWeekday("1mo")).
Entry custom = new Entry();
custom.setRRule(RRule.ofRaw("FREQ=MONTHLY;BYDAY=1MO,3MO;COUNT=12"));

calendar.getEntryProvider().asInMemory().addEntries(standup, review, planning, custom);
```

## Entry overlap control

Control whether entries may visually overlap. The `overlap` field is nullable: `null` means
"inherit the global `eventOverlap` setting".

```java
// This entry cannot be overlapped by other entries
Entry blocked = new Entry();
blocked.setTitle("Blocked Time");
blocked.setStart(LocalDateTime.of(2025, 3, 5, 9, 0));
blocked.setEnd(LocalDateTime.of(2025, 3, 5, 11, 0));
blocked.setOverlap(false);

// Explicitly allow overlap (overrides a global eventOverlap=false if set)
Entry flexible = new Entry();
flexible.setTitle("Flexible Slot");
flexible.setOverlap(true);

// null means "use whatever the calendar-level eventOverlap says" (the default)
Entry normal = new Entry();
normal.setOverlap(null);  // same as not calling setOverlap at all
```

## Accessibility hints for toolbar buttons

Set `aria-label` values on the prev/next/today toolbar buttons for screen-reader users.

```java
// $0 is replaced with the unit text of the current view, e.g. "Month"
calendar.setOption(Option.TODAY_HINT, "Jump to today");
calendar.setOption(Option.PREV_HINT, "Go to previous $0");
calendar.setOption(Option.NEXT_HINT, "Go to next $0");

// Accessible label for the "+N more" overflow link (e.g., "+ 3 more")
// $0 is replaced with the hidden-event count at runtime
calendar.setOption(Option.MORE_LINK_HINT, "$0 more events — click to expand");

// Accessible label for day-number navigation links
calendar.setOption(Option.NAV_LINK_HINT, "Go to $0");  // $0 = full date text
```

## Remote entry sources

Remote entry sources let the **browser** fetch entries directly from an external URL, bypassing the Vaadin server.
This is useful when entries come from third-party services (Google Calendar, iCal feeds, REST APIs).

Remote entry sources coexist with the server-side `EntryProvider`. Entries from both appear on the same calendar.

### JSON feed

```java
// The browser will GET this URL whenever the visible date range changes.
JsonFeedEntrySource jsonFeed = new JsonFeedEntrySource("https://example.com/api/events");
jsonFeed.withId("company-events");
jsonFeed.withColor("#3788d8");
jsonFeed.withExtraParams(Map.of("department", "engineering"));  // appended as query params

calendar.addRemoteEntrySource(jsonFeed);
```

### Google Calendar

```java
// Set the API key globally (applies to all Google sources on this calendar)
calendar.setOption(Option.ENTRY_SOURCE_GOOGLE_CALENDAR_API_KEY, "YOUR_GOOGLE_API_KEY");

GoogleCalendarEntrySource holidays = new GoogleCalendarEntrySource("en.german#holiday@group.v.calendar.google.com");
holidays.withId("holidays");
holidays.withColor("#4caf50");

calendar.addRemoteEntrySource(holidays);
```

### iCalendar (ICS)

```java
ICalendarEntrySource ical = new ICalendarEntrySource("https://example.com/calendar.ics");
ical.withId("team-calendar");
ical.withColor("#ff9800");

calendar.addRemoteEntrySource(ical);
```

### Error handling and per-source refresh

```java
// React to fetch failures on the server side
calendar.addRemoteEntrySourceFailureListener(event -> {
    Notification.show("Failed to load source '" + event.getSourceId() + "': " + event.getMessage(),
            3000, Notification.Position.BOTTOM_START);
});

// Refresh only a specific source (e.g. after the user changed a filter)
calendar.refetchRemoteEntrySource("company-events");

// Or refresh all sources at once
calendar.refetchEvents();
```

### Per-source options

```java
// Event sources support the same display options as entries
JsonFeedEntrySource feed = new JsonFeedEntrySource("https://example.com/api/events");
feed.withId("external");
feed.withEditable(false);          // entries from this source are read-only
feed.withColor("#888");
feed.withDisplay("background");    // render as background events
feed.withDefaultAllDay(true);

// Transform incoming event data before FC processes it
feed.withEventDataTransform(JsCallback.of("""
    function(eventData) {
        eventData.title = '[EXT] ' + eventData.title;
        return eventData;
    }"""));

calendar.addRemoteEntrySource(feed);
```

## External drag and drop

Make external Vaadin components draggable onto the calendar using the `Draggable` API.

### Simple draggable with entry data

```java
// 1. Enable external drops on the calendar
calendar.setOption(Option.DROPPABLE, true);

// 2. Create a Vaadin component and an Entry with the data for the drop
Div meetingItem = new Div("New Meeting");
meetingItem.getStyle().set("cursor", "grab");

Entry meetingData = new Entry();
meetingData.setTitle("New Meeting");
meetingData.setColor("#4CAF50");

// 3. Register the draggable on the calendar
calendar.addDraggable(new Draggable(meetingItem, meetingData));

// 4. Listen for entry creation — fires when FC creates an entry from the drop
//    The entry is transient — add it to your provider to persist it
calendar.addEntryReceiveListener(event -> {
    Entry created = event.getEntry();
    calendar.getEntryProvider().asInMemory().addEntry(created);
    calendar.getEntryProvider().asInMemory().refreshAll();

    // Access the original Draggable if needed
    event.getDraggable().ifPresent(d -> {
        System.out.println("Dropped component: " + d.getComponent());
    });
});
```

The `DropEvent` (via `addDropListener`) fires for all external drops, including elements without
entry data. Use it when you need to react to any drop regardless of whether an entry was created.

### Container draggable with itemSelector

Make children of a container draggable using a CSS selector. A `JsCallback` dynamically
creates entry data from the dragged child element.

```java
// A container with multiple draggable children
Div taskList = new Div();
taskList.add(createTask("Write report"), createTask("Fix bug #42"), createTask("Review PR"));

// Only children matching ".task-item" are draggable.
// The JS callback reads the element's text to create the entry title.
calendar.addDraggable(new Draggable(taskList)
        .withItemSelector(".task-item")
        .withEventDataCallback(JsCallback.of(
                "function(el) { return { title: el.innerText, duration: '01:00' }; }")));

// Helper
private Div createTask(String name) {
    Div item = new Div(name);
    item.addClassName("task-item");
    item.getStyle().set("cursor", "grab");
    return item;
}
```

### Multi-calendar: entry leave listener

When entries can be dragged between calendars, listen on the source calendar for entries leaving:

```java
calendar.addEntryLeaveListener(event -> {
    Entry leaving = event.getEntry();
    calendar.getEntryProvider().asInMemory().removeEntry(leaving);
    calendar.getEntryProvider().asInMemory().refreshAll();
});
```

## Resource columns (Scheduler)

Define multiple columns in the resource area of timeline views. Each column can display a different
resource property.

```java
Scheduler scheduler = (Scheduler) calendar;

// Define columns — the field name must match a key in Resource.extendedProps or a standard property
ResourceColumn nameCol = new ResourceColumn("title", "Name");
nameCol.withWidth(150);

ResourceColumn roleCol = new ResourceColumn("role", "Role");
roleCol.withWidth(100);

ResourceColumn deptCol = new ResourceColumn("department", "Dept");
deptCol.withWidth(80);
deptCol.withGroup(true);  // group resources by this column's values

scheduler.setResourceColumns(List.of(nameCol, roleCol, deptCol));

// IMPORTANT: grouping requires both withGroup(true) on the column AND setOption(SchedulerOption.RESOURCE_GROUP_FIELD, ...)
scheduler.setOption(SchedulerOption.RESOURCE_GROUP_FIELD, "department");

// Create resources with matching extendedProps
Resource dev1 = new Resource("1", "Alice", null);
dev1.setExtendedProp("role", "Developer");
dev1.setExtendedProp("department", "Engineering");

Resource dev2 = new Resource("2", "Bob", null);
dev2.setExtendedProp("role", "Designer");
dev2.setExtendedProp("department", "Design");

scheduler.addResources(dev1, dev2);
```

In the timeline view, nested resources are indented in one column, which also shows their expander. The library picks the first column without `withGroup(true)` for this. The add-on has no setting to choose another column. To move the indent and the expander, put that column first among the columns without `withGroup(true)`. If the resources in the example above had children, the name column would carry the indent. With the order department, role, name, the role column would, because the department column has `withGroup(true)`.

### Column render hooks

```java
// Customize how cells in a column are rendered — pass JsCallback for function values
ResourceColumn statusCol = new ResourceColumn("status", "Status");
statusCol.withCellContent(JsCallback.of("""
    function(arg) {
        var val = arg.resource.extendedProps.status || 'unknown';
        return { html: '<span class="status-' + val + '">' + val + '</span>' };
    }"""));
statusCol.withCellClass(JsCallback.of("""
    function(arg) {
        return arg.resource.extendedProps.status === 'active' ? 'active-cell' : '';
    }"""));

// Static content is also supported — pass a plain String instead
statusCol.withCellContent("n/a");  // displayed as-is in every cell
```

## Entry constraints with BusinessHours

Restrict where a specific entry can be dragged or resized — independently of the calendar's
global business hours display.

```java
// This entry can only be placed during custom hours (Mon–Fri, 9–17)
Entry meeting = new Entry();
meeting.setTitle("Client Meeting");
meeting.setStart(LocalDateTime.of(2025, 3, 10, 10, 0));
meeting.setEnd(LocalDateTime.of(2025, 3, 10, 11, 0));
meeting.setConstraint(BusinessHours.businessWeek().start(9).end(17));

// This entry defers to the calendar's defined business hours
Entry standup = new Entry();
standup.setTitle("Standup");
standup.setConstraintToBusinessHours();

// This entry can only overlap with entries in the same group
Entry teamEvent = new Entry();
teamEvent.setGroupId("team-a");
teamEvent.setConstraint("team-a");  // only droppable where other "team-a" entries are
```

## Global event overlap control

Control whether events may overlap when dragged or resized. Per-entry `setOverlap()` overrides
the global setting.

```java
// Prevent all entries from overlapping each other
calendar.setOption(Option.ENTRY_OVERLAP, false);

// Individual entries can still opt in
Entry flexible = new Entry();
flexible.setTitle("Flexible");
flexible.setOverlap(true);  // overrides the global false

// For more complex logic, use a JS callback
calendar.setOption(Option.ENTRY_OVERLAP, JsCallback.of("""
    function(stillEvent, movingEvent) {
        // Allow overlap only with background events
        return stillEvent.display === 'background';
    }"""));
```

## Render hook callbacks

FullCalendar provides render hooks for almost every visual element: day cells, time grid day lanes, day headers,
list day headers, slot headers, slot lanes, inline week numbers, week number headers, now indicator header and
line, more-link, no-events, all-day header, and view. All follow the same pattern: `*_CLASS` / `*_CONTENT` /
`*_DID_MOUNT` / `*_WILL_UNMOUNT`.

A class hook takes a string of space-separated class names, or a callback that
returns one. FullCalendar 7 drops arrays.

Use `setOption(Option, JsCallback.of(...))` with the appropriate `Option` constant to set these callbacks.
This is the recommended approach for all render hook callbacks.

### Highlight weekends in the day grid

```java
calendar.setOption(Option.DAY_CELL_CLASS, JsCallback.of("""
    function(arg) {
        return (arg.dow === 0 || arg.dow === 6) ? 'weekend-cell' : '';
    }"""));
```

Then in your CSS:
```css
.weekend-cell {
    background-color: rgba(255, 200, 200, 0.15);
}
```

### Custom slot headers in the time grid

```java
calendar.setOption(Option.SLOT_HEADER_CONTENT, JsCallback.of("""
    function(arg) {
        var h = arg.date.getUTCHours();
        if (h < 9 || h >= 17) return { html: '<span style="color:#999">' + arg.text + '</span>' };
        return arg.text;
    }"""));
```

### Custom day header with extra info

```java
calendar.setOption(Option.DAY_HEADER_CONTENT, JsCallback.of("""
    function(arg) {
        var d = arg.date;
        var dayName = d.toLocaleDateString('en', { weekday: 'short' });
        var dayNum = d.getDate();
        return { html: '<div>' + dayName + '<br><b>' + dayNum + '</b></div>' };
    }"""));
```

### Other render hooks

The same pattern applies to all other hooks. A few examples:

```java
// Week numbers in the day grid — e.g. prefix with "CW "
calendar.setOption(Option.INLINE_WEEK_NUMBER_CONTENT, JsCallback.of(
    "function(arg) { return { html: 'CW ' + arg.num }; }"));

// Now indicator line — custom styling, a plain class name needs no callback
calendar.setOption(Option.NOW_INDICATOR_LINE_CLASS, "my-now-line");

// More-link — custom text
calendar.setOption(Option.MORE_LINK_CONTENT, JsCallback.of(
    "function(arg) { return { html: arg.num + ' more...' }; }"));

// No-events message in list view
calendar.setOption(Option.NO_ENTRIES_CONTENT, JsCallback.of(
    "function() { return { html: '<em>Nothing scheduled</em>' }; }"));
```

## Resource-level display overrides (Scheduler)

Resources can define default display properties for all entries assigned to them. The cascade is:
**Calendar defaults → Resource overrides → Entry overrides** (most specific wins).

```java
// Room A: all its entries are green by default
Resource roomA = new Resource("room-a", "Room A", null);
roomA.setColor("#4caf50");  // one entry color, the theme's styles read it from the CSS variable --fc-event-color
roomA.setEntryContrastColor("#ffffff");  // text on the entry color

// Room B: entries cannot overlap each other on this resource
Resource roomB = new Resource("room-b", "Room B", null);
roomB.setEntryOverlap(false);
roomB.setColor("#2196f3");

// Room C: restrict entries to business hours on this resource
Resource roomC = new Resource("room-c", "Room C", null);
roomC.setEntryConstraint("businessHours");

// Add CSS classes to all entries on this resource
roomA.setEntryClassNames(Set.of("room-a-entry", "highlight"));

Scheduler scheduler = (Scheduler) calendar;
scheduler.addResources(roomA, roomB, roomC);
```

## JsCallback usage

`JsCallback` wraps a JavaScript function string so that FullCalendar evaluates it in the browser.
Pass a `JsCallback` value to `setOption` with any `Option` constant that accepts a function.
This works for render hooks, interaction guards, and any other FC option that expects a JS function.

### Render hook example — custom entry content with an icon

```java
// Use a render hook to prepend an icon based on an extended prop
entry.setExtendedProp("category", "meeting");

calendar.setOption(Option.ENTRY_CONTENT, JsCallback.of("""
    function(info) {
        var cat = info.event.extendedProps.category ?? '';
        var icon = cat === 'meeting' ? '\u{1F4C5} ' : '';
        return { html: icon + '<b>' + info.event.title + '</b>' };
    }"""));
```

### Interaction guard example — conditional overlap via callback

```java
// Use a JsCallback to allow overlap only with background entries
calendar.setOption(Option.ENTRY_OVERLAP, JsCallback.of("""
    function(stillEvent, movingEvent) {
        return stillEvent.display === 'background';
    }"""));
```

### Clearing a callback

Use `JsCallback.clearCallback()` to explicitly clear a previously set callback:

```java
// Clear the entry-content callback
calendar.setOption(Option.ENTRY_CONTENT, JsCallback.clearCallback());
```

Alternatively, passing `null` directly or `JsCallback.of(null)` has the same effect — useful when
you have a nullable string variable:

```java
String userFn = ...; // may be null
calendar.setOption(Option.ENTRY_CONTENT, JsCallback.of(userFn));  // clears if userFn is null
```

## moreLinkClick callback

When the number of visible entries exceeds the row limit, FullCalendar shows a "+N more" link.

[Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#the-n-more-link) shows the fixed actions.

Use `Option.MORE_LINK_CLICK` with a `JsCallback` when you need custom logic, for instance logging or
conditionally choosing the action.

```java
calendar.setOption(Option.MORE_LINK_CLICK, JsCallback.of("""
    function(info) {
        console.log('More link clicked on ' + info.date);
        return 'day';
    }"""));
```
