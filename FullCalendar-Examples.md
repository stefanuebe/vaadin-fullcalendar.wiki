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
