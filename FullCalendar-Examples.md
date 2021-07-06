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

