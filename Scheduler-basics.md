The scheduler is a calendar that shows entries per resource, such as a room or a person.

This page explains the license of the Scheduler library, how to add the Scheduler extension, how to create a scheduler, which views it brings, how to style and print it, and how to subclass it.

## License

The used Scheduler library (FullCalendar Premium Plugins) is a commercial part of the FullCalendar library. You may need to purchase a separate license to use it depending on your project. See the FullCalendar library's [license page](https://fullcalendar.io/license) for details.

**The add-on does not give you a commercial license for the Scheduler library.** The MIT license of the add-on covers only the add-on's own files, not the files of the FullCalendar libraries.

### License keys

The Scheduler library needs a license key. Without a valid key, the library shows a warning on the calendar.

To set the license key, call `options().setSchedulerLicenseKey(…)`. Which key you use depends on how you use the library:

| Case | Key |
|---|---|
| Open source project, frontend and backend under the AGPLv3 | `Scheduler.AGPL_V3_LICENSE_KEY` |
| Non-commercial use under the Creative Commons license, and evaluation | `Scheduler.NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` or `Scheduler.DEVELOPER_LICENSE_KEY` |
| Commercial use | The key you bought from FullCalendar. See [An Outdated License Key](https://fullcalendar.io/docs/schedulerLicenseKey#outdated). |

This table reflects the documentation of the FullCalendar library at the time of writing and may be outdated. See the [license page](https://fullcalendar.io/license) and [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey) for the current state.

The Scheduler library 7 does not accept the GPL key (`Scheduler.GPL_V3_LICENSE_KEY`, deprecated). It treats it as invalid and shows its license warning.

## Adding the dependency

The Scheduler extension is a Maven dependency of its own:

```xml
<dependency>
    <groupId>org.vaadin.stefan</groupId>
    <artifactId>fullcalendar2-scheduler</artifactId>
    <version>8.0.1</version>
</dependency>
```

## Creating a scheduler

To create a scheduler, use `FullCalendarScheduler` instead of `FullCalendar`. `FullCalendarScheduler` extends `FullCalendar` and thus inherits its API and features.

The following sample shows a scheduler with two rooms as rows and a meeting in the first room. It uses `Scheduler.DEVELOPER_LICENSE_KEY` from the table above:

```java
FullCalendarScheduler calendar = new FullCalendarScheduler();
calendar.options().setSchedulerLicenseKey(Scheduler.DEVELOPER_LICENSE_KEY);
calendar.options().setInitialView(SchedulerView.RESOURCE_TIMELINE_WEEK);
calendar.options().setInitialDate(LocalDate.of(2025, 1, 15)); // the week of the meeting

Resource roomA = new Resource("room-a", "Room A", null);
Resource roomB = new Resource("room-b", "Room B", null);
calendar.addResources(roomA, roomB);

ResourceEntry meeting = new ResourceEntry();
meeting.setTitle("Team meeting");
meeting.setStart(LocalDateTime.of(2025, 1, 15, 9, 0));
meeting.setEnd(LocalDateTime.of(2025, 1, 15, 10, 0));
meeting.addResources(roomA);

calendar.getEntryProvider().asInMemory().setItems(meeting);
```

[Scheduler resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources) explains resources and their settings. [Scheduler resource entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-entries) explains how entries are linked to resources.

## Scheduler views

The scheduler brings its own set of views. The timelines are view types that only the scheduler has. They come with or without resources. The resource time grid adds resources to the time grid views of `FullCalendar`. `SchedulerView` lists them:

| Views | Layout |
|---|---|
| `RESOURCE_TIMELINE_DAY`, `_WEEK`, `_MONTH`, `_YEAR` | A timeline with the resources as rows and the time on a horizontal axis. |
| `RESOURCE_TIME_GRID_DAY`, `_WEEK` | A time grid with a column for each resource. |
| `TIMELINE_DAY`, `_WEEK`, `_MONTH`, `_YEAR` | A timeline without resources. All entries share one lane below the time axis. |

The library documentation describes the views in detail: [Timeline view](https://fullcalendar.io/docs/timeline-view) and [Vertical resource view](https://fullcalendar.io/docs/vertical-resource-view).

### Resource time grid

By default, the resource time grid shows the resources above the dates. To show the dates above the resources instead, call `options().setDatesAboveResources(true)`.

### Resource area of the timeline

A resource timeline shows the resource titles in an area beside the time axis. By default, this area takes 30% of the width of the timeline. `options().setResourceColumnsWidth(…)` sets a different width, in pixels (an `int`) or as a percentage (`WidthValue.ofPercent(…)`).

Besides the title column, the area can show more columns, for example a role or a Vaadin component for each resource. [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources#resource-columns) explains how.

## Stable class names

The FullCalendar library styles its elements with generated class names that can change with every build. The add-on adds stable class names to the elements of the scheduler views, as it does for all other views, so your CSS can use selectors that stay the same.

The following rule makes the text in the resource area bold:

```css
/* application stylesheet */
.fc .fc-datagrid-cell.fc-resource {
    font-weight: bold;
}
```

The scheduler views have these stable class names:

| Class | Element |
|---|---|
| `fc-timeline`, `fc-resource-timeline` | view container of a timeline / resource timeline view |
| `fc-timeline-slot`, `fc-timeline-slot-label`, `fc-timeline-slot-lane`, `fc-timeline-slot-minor` | timeline slots |
| `fc-timeline-header-row` | row of slot labels |
| `fc-timeline-event` | entry in the timeline |
| `fc-timeline-lane` | resource lane and resource group lane |
| `fc-timeline-more-link` | "+N more" link in the timeline |
| `fc-timeline-now-indicator-line`, `fc-timeline-now-indicator-arrow` | now indicator |
| `fc-datagrid-cell`, `fc-datagrid-cell-cushion` | resource area cells and their content |
| `fc-resource` | resource cell, resource lane, resource day header, and the day cells and columns of a resource |
| `fc-resource-group` | resource group header and group lane |
| `fc-resource-timeline-divider` | divider between resource area and timeline |

[Stable class names](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#stable-class-names) explains why a selector should name the class and not the element's place in the DOM.

## Printing

When the browser prints the calendar, the scheduler switches to a layout for printing. In the time grid views, the entries are then either stacked one below the other or kept in the grid. By default (`EntryPrintLayout.AUTO`), they are stacked in Firefox and kept in the grid in other browsers.

A printed timeline has at most 1000 rows.

The following sample always stacks the entries and allows up to 2000 rows:

```java
calendar.options().setEntryPrintLayout(EntryPrintLayout.STACK);
calendar.options().setPrintMaxRows(2000);
```

## Subclassing the scheduler

To change the client part of the scheduler, subclass it as [Subclassing FullCalendar](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Subclassing-FullCalendar) describes, but extend `FullCalendarScheduler` instead of `FullCalendar` in the Java class and in the client part. The client part imports `FullCalendarScheduler` from the module `full-calendar-scheduler`:

```ts
// frontend/my-full-calendar-scheduler.ts
import {FullCalendarScheduler} from 'Frontend/generated/jar-resources/vaadin-full-calendar/full-calendar-scheduler';

export class MyFullCalendarScheduler extends FullCalendarScheduler {
}

customElements.define('my-full-calendar-scheduler', MyFullCalendarScheduler);
```

```java
@Tag("my-full-calendar-scheduler")
@JsModule("./my-full-calendar-scheduler.ts")
public class MyFullCalendarScheduler extends FullCalendarScheduler {
}
```
