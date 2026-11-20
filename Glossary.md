The terms this documentation and the Java API use, and what they mean.

## Add-on and library

### Add-on

FullCalendar for Flow, the Vaadin Flow component this wiki documents. A version number on its own, such as 8.0 or 7.x, always means a version of the add-on.

### FullCalendar library

The FullCalendar JavaScript library the add-on wraps. This wiki also calls it "the library", or "the client" where it is set apart from the server side. A version of the library always carries the word library, for example "the FullCalendar library 7.1" or "the 7.x library".

The version numbers of the two overlap. The add-on 7.x wraps the FullCalendar library 6.1, and the add-on 8.0 wraps the FullCalendar library 7.1.

## Calendar content

### Entry

A single item shown on the calendar, such as a meeting, a booking or a holiday. The FullCalendar library calls it an "event". The add-on says entry, because "event" in Vaadin means a component event. Classes and methods follow this, for example `Entry`, `EntryClickedEvent` and `setEntryOverlap`. `setEntryOverlap` sets the library option `eventOverlap`.

### Entry provider

The server-side source of a calendar's entries, an `EntryProvider`. The calendar asks it for the entries of the shown period.

### Entry source

A source of entries that the browser loads on its own, outside the entry provider, for example a JSON feed, a Google Calendar or an iCalendar URL. Where it is set apart from the entry provider it is called a remote entry source, and its classes are named that way, for example `RemoteEntrySource`. The FullCalendar library calls it an "event source".

### Resource

Something entries can be assigned to in the scheduler views, such as a room, a person or a machine.

### Extended prop

A value of your own that you attach to an entry or a resource with `setExtendedProp`, such as an id from your backend. The FullCalendar library does not use it. JavaScript callbacks read it as `extendedProps`.

## Configuration

### Option

A named setting of the FullCalendar library, set on a calendar through `options()`, which returns its `FullCalendarOptions`. Options are the main way to configure a calendar. See [Calendar configuration](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration).

### Raw option

An option set by its name in the library with `setRawOption`, bypassing the types of the add-on. Its value is passed to the library as JSON. It wins over the value set with the setter of the same option. An expert feature for options the add-on has no setter for, not the normal way to configure a calendar. See [Raw options](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Calendar-configuration#raw-options).

## Styling

### FullCalendar theme

A complete visual design for the calendar, chosen per calendar. The FullCalendar library brings five of them, and the add-on adds the FullCalendar Vaadin theme. See [Themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling).

### FullCalendar Vaadin theme

The add-on's own FullCalendar theme and the default, `FullCalendarTheme.VAADIN`. It takes its look from the Vaadin application theme.

### Vaadin application theme

The Vaadin theme of the surrounding application, Lumo or Aura. It is not part of the calendar.

### Palette

A color set of a FullCalendar theme. One theme can offer several palettes. See [Stock theme colors and palettes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stock-theme-colors-and-palettes).

### Color scheme

Light or dark rendering of a calendar's palette. See [Color scheme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#color-scheme).
