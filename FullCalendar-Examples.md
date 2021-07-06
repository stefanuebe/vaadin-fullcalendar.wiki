# Creating a basic instance and add an entry

```java
// Create a new calendar instance and attach it to our layout
FullCalendar calendar = FullCalendarBuilder.create().build();

// Create a initial sample entry
Entry entry = new Entry();
entry.setTitle("Some event");
entry.setStart(LocalDate.now().withDayOfMonth(3).atTime(10, 0), calendar.getTimezone());
entry.setEnd(entry.getStart().plusHours(2), calendar.getTimezone());
entry.setColor("#ff3333");

calendar.addEntry(entry);
```

# Show a dialog to create new entries or modify existing ones

```java
/*
 * Triggered when a date/time selection is made. 
 */
calendar.addTimeslotsSelectedListener((event) -> {
	// react on the selected timeslot, for instance create a new instance and let the user edit it 
	Entry entry = new Entry();

	entry.setStart(calendar.getTimezone().convertToUTC(event.getStartDateTime()));
	entry.setEnd(calendar.getTimezone().convertToUTC(event.getEndDateTime()));
	entry.setAllDay(event.isAllDay());

	entry.setColor("dodgerblue");

	// ... show and editor
});

/*
 * Triggered when the user clicks on a date or a time.
 * The dateClick trigger is not fired when the user clicks a day heading in list view.
 * 
 * For resource views, this callback will receive an additional Resource Object parameter. 
 * See {@link org.vaadin.stefan.fullcalendar.FullCalendarScheduler#addTimeslotClickedSchedulerListener(...)}
 */
calendar.addTimeslotClickedListener((event) -> {
	// react on the selected timeslot, for instance create a new instance and let the user edit it 
	Entry entry = new Entry();

	entry.setStart(calendar.getTimezone().convertToUTC(event.getDateTime()));
	entry.setEnd(calendar.getTimezone().convertToUTC(event.getDateTime().plusDays(1)));
	entry.setAllDay(event.isAllDay());

	entry.setColor("dodgerblue");

	// ... show and editor
});

/*
 * The entry click event listener is called when the user clicks on an existing entry. 
 * The event provides the clicked event which might be then opened in a dialog.
 */
calendar.addEntryClickedListener(event -> {
	// ... show and editor
});
```

# Add, update or remove an entry

```java
// ... create a form and binder to provide editable components to the user

HorizontalLayout buttons = new HorizontalLayout();
Button buttonSave;
if (newInstance) {
    buttonSave = new Button("Create", e -> {
        if (binder.validate().isOk()) {
            // add the entry to the calendar instance
            calendar.addEntry(entry);
        }
    });
} else {
    buttonSave = new Button("Save", e -> {
        if (binder.validate().isOk()) {
             // update an existing entry in the client side
             calendar.updateEntry(entry);
        }
    });
}       
buttons.add(buttonSave);

if (!newInstance) {
    Button buttonRemove = new Button("Remove", e -> calendar.removeEntry(entry));
    buttons.add(buttonRemove);
}
```

# Show the current shown time interval (e. g. month) with Vaadin components 

```java
private void init() {
    // The element that should show the current interval. 
    HasText intervalLabel = new Span();

    // combo box to select a view for the calendar, like "monthly", "weekly", ...
    ComboBox<CalendarView> viewBox = new ComboBox<>("", CalendarViewImpl.values());
    viewBox.addValueChangeListener(e -> {
        CalendarView value = e.getValue();
        calendar.changeView(value == null ? CalendarViewImpl.MONTH : value);
    });
    viewBox.setValue(CalendarViewImpl.MONTH);

    /*
      * The view rendered listener is called when the view has been rendererd on client side 
      * and FC is aware of the current shown interval. Might be accessible more directly in 
      * future.
      */ 
    calendar.addDatesRenderedListener(event -> 
        LocalDate intervalStart = event.getIntervalStart();
        CalendarView cView = viewBox.getValue();

        String formattedInterval = ... // format the intervalStart based on cView 

        intervalLabel.setText(formattedInterval);
    });
}
```

# Example combinations of parent and calendar height settings.

```java
// #1 setting a fixed height
calendar.setHeight(500);

// #2 setting a auto height - this is calculated by the w-h-ratio of the calendar
calendar.setHeightAuto();

// #3 calculate height by parent. parent is a block container.
calendar.setHeightByParent();
calendar.setSizeFull();

// #4 calculate height by parent + usage of css calc(). parent is a block container.
calendar.setHeightByParent();
calendar.getElement().getStyle().set("height", "calc(100vh - 450px)");

// #5 calculate height by parent. parent is a flex container.
calendar.setHeightByParent();
calendar.getElement().getStyle().set("flex-grow", "1");
```

# Modify FCs appearance by using css variables

1. Copy the styles.css from the GitHub demo or create your own css file and place it in your
 applications frontend folder (e. g. frontend/styles/my-custom-full-calendar-styles.css)

An example file can be found from here:
https://github.com/stefanuebe/vaadin_fullcalendar/blob/master/demo/frontend/styles.css

(Please be aware, that these custom properties are generated from the original styles. Since some dom elements
have classes, which are not used in the css files, there are no generated custom attributes for these class
combinations. In that case you'll have to subclass the Polymer class.) 


2. Modify the styles as needed.
```
html{
    /* light blue to be used instead of default light yellow*/
    --fc-unthemed_tdfc-today-background: #81DAF5 !important;
    
    /* and some fancy border */
    --fc_td-border-style: dotted !important;
    --fc_td-border-width: 2px !important;
}
```

3. Use the styles file in your application.
```java
@CssImport("./styles/my-custom-full-calendar-styles.css")
public class FullCalendarApplication extends ... {
    // ...
}
```

# Modifiy FC's appearance by using a custom class.

Create a custom component, that extends FullCalendar or FullCalendarScheduler. 
Override the static template method and reuse the parent's methods to create the basic styles.

The following example shows how a custom class extends the basic fc class and adds it's own styles. It will 
set the background of the "today" cell to red. 

Please note, that you also need a Java class using this Polymer class on the server side. The Scheduler is
working the same way, please have a look at its implementation for further details.

```javascript
import {html} from '@polymer/polymer/polymer-element.js';
import {FullCalendar} from 'full-calendar';

export class MyFullCalendar extends FullCalendar {
    static get template() {
        return html`
            ${this.templateCalendarCss}
            
            ${this.templateCustomCalendarCss}
        
            ${this.templateElementCss}
            ${this.templateContainer}
        `;
    }

    static get templateCustomCalendarCss() {
        return html`
        <style>
             .fc-unthemed td.fc-today {
               background: red;
             }
        </style>
        `;
    }
}

customElements.define('my-full-calendar', MyFullCalendar);
```

# Creating a subclass of FullCalendar for custom mods

1. Create a custom Polymer component
Create a custom component, that extends FullCalendar or FullCalendarScheduler. 

For changes on the appeareance, override the static template method and reuse the parent's methods 
to create the basic styles and layout (see example for modifying FC's appearance for details).

For changes on the initial options see the following example. 

```javascript
import {html} from '@polymer/polymer/polymer-element.js';
import {FullCalendar} from 'full-calendar';

export class MyFullCalendar extends FullCalendar {
    _createInitOptions() {
        var options = super._createInitOptions();
        options.eventRender = function (event, element) {
            element.css('color', 'red');
            return element;
        };
        return options;
    }
}

customElements.define('my-full-calendar', MyFullCalendar);
```

2. Create a subclass of FullCalendar 

```java
import com.vaadin.flow.component.Tag;
import com.vaadin.flow.component.dependency.JsModule;
import org.vaadin.stefan.fullcalendar.FullCalendar;

@Tag("my-full-calendar")
@JsModule("./my-full-calendar.js")
public class MyFullCalendar extends FullCalendar {
    MyFullCalendar(int entryLimit) {
        super(entryLimit);
    }
}
```

3. Use this class in your code

```java
calendar = new MyFullCalendar(5);
```

# Creating a background event

```java
Entry entry = new Entry();
// ... setup entry details

entry.setRenderingMode(Entry.RenderingMode.BACKGROUND);
calendar.addEntry(entry);
```

### Adding business hours

```java
// Single instance for "normal" business week (mo-fr)
calendar.setBusinessHours(new BusinessHours(LocalTime.of(9, 0), LocalTime.of(17, 0),BusinessHours.DEFAULT_BUSINESS_WEEK));

// Multiple instances
calendar.setBusinessHours(
                new BusinessHours(LocalTime.of(9, 0), LocalTime.of(17, 0),BusinessHours.DEFAULT_BUSINESS_WEEK),
                new BusinessHours(LocalTime.of(12, 0), LocalTime.of(15, 0), DayOfWeek.SATURDAY)
        );
        
// Single instance for "each day from 9am to midnight"
calendar.setBusinessHours(new BusinessHours(LocalTime.of(9, 0)));
```

# Using timezones

```java
// Per default, our FC works with UTC. You can set a custom timezone to be shown for the user. 
// This will automatically update all entries on the client side.
Timezone tzBerlinGermany = new Timezone(ZoneId.of("Europe/Berlin"));
calendar.setTimezone(tzBerlinGermany);

// We can also reset the timezone to default.
calendar.setTimezone(Timezone.UTC);

// We can also read the browsers timezone, after the component has been attached to the client side.
// There are other ways to obtain the browser's timezone, so you are not obliged to use the listener.
calendar.addBrowserTimezoneObtainedListener(event -> calendar.setTimezone(event.getTimezone()));

// If you want to let the calendar obtain the browser time zone automatically, you may simply use the builder.
// In that case as soon as the client connected, it will set it's timezone in the server side instance. 
FullCalendarBuilder.create().withAutoBrowserTimezone().build();

// When using timezones, entries can calculate their start and end in different ways.
Entry entry = new Entry();
entry.setStart(Instant.now()); // UTC 
entry.setStart(LocalDateTime.now(), tzBerlinGermany); // timezone is used to calculate the UTC value
entry.setStart(LocalDateTime.now()); // Uses the calendars timezone (or UTC as fallback)

calendar.addEntry(entry);

// Timezone provides some convenient methods to work with the two different temporal types
tzBerlinGermany.convertToUTC(LocalDateTime.of(2018, 10, 1, 10, 0, 0)); // Standard time, returns Instant for 9:00 UTC this day.
tzBerlinGermany.convertToUTC(LocalDateTime.of(2018, 8, 1, 10, 0, 0)); // Summer time, returns Instant for 8:00 UTC this day.
tzBerlinGermany.convertToLocalDateTime(Instant.now()); // returns a date time with +1/+2 hours (depending on summer time).
```

# Passing custom initial options in Java

You can fully customize the client side options in Java by passing a JsonObject when creating the FullCalendar.
Please be aware, that some options are always set, regardless of the values you set. Please check the
ApiDocs of the withInitialOptions method (or respective constructors) for details

The following example shows the default initial options as they are set internally by the web component.

```java
JsonObject initialOptions = Json.createObject();
JsonObject initialOptions = Json.createObject();
initialOptions.put("height", "100%");
initialOptions.put("timeZone", "UTC");
initialOptions.put("headerToolbar", false);
initialOptions.put("weekNumbers", true);
initialOptions.put("dayMaxEventRows", false); // A value of false (the default) will display all events as-is
initialOptions.put("navLinks", true); 
initialOptions.put("selectable", true);
calendar = FullCalendarBuilder.create().withScheduler().withInitialOptions(initialOptions).build();
```

# Using tippy.js for description tooltips

This sample shows how to easy integrate tippy.js into a custom subclass of FullCalendar to show an entry's description 
as a tooltip when hovering the entry inside the FC. Please customize the example as needed.

1. Create a new javascript file inside the frontend folder of your project. It needs to extend either FullCalendar or 
FullCalendarScheduler. This example utilized FullCalendarScheduler. If you want to use the normal FC, simply remove 
all the -Scheduler parts. 

full-calendar-with-tooltips.js

```javascript
import {FullCalendarScheduler} from '@vaadin/flow-frontend/full-calendar-scheduler.js';
import tippy from 'tippy.js';

export class FullCalendarWithTooltip extends FullCalendarScheduler {
    static get is() {
        return 'full-calendar-with-tooltip';
    }

    _initCalendar() {
        super._initCalendar();
        this.getCalendar().setOption("eventRender", this.callTooltip);
    }

    callTooltip(info) {
        if (info.event.extendedProps && info.event.extendedProps.description) {
            tippy(info.el, {
                // content: info.event.extendedProps.description
                theme: 'light',
                content: info.event.extendedProps.description
            });
        }
    }
}

customElements.define(FullCalendarWithTooltip.is, FullCalendarWithTooltip);
```

2. Now create a simple JavaClass, that utilizes your js file. This Java class also imports the needed CSS files.

```java
@Tag("full-calendar-with-tooltip")
@JsModule("./full-calendar-with-tooltip.js")
@CssImport("tippy.js/dist/tippy.css")
@CssImport("tippy.js/themes/light.css")
public class FullCalendarWithTooltip extends FullCalendarScheduler {

    public FullCalendarWithTooltip() {
        super(3);
    }
}
```