The Scheduler extension shows entries per resource. A resource is anything entries can be booked on, such as a room, a person or a machine.

This page explains the license of the FullCalendar Scheduler library, how to create a scheduler and choose its views, and how to style and print it.

[Scheduler resources](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources) explains how to add and arrange resources and what they show. [Scheduler resource entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resource-entries) explains how to link entries with resources and how the user moves them between resources.

## License

The Scheduler extension builds on the FullCalendar Scheduler library, which has its own license model, separate from that of the FullCalendar library. The [FullCalendar license page](https://fullcalendar.io/license) explains it, and the [plugin index](https://fullcalendar.io/docs/plugin-index) shows which plugins belong to the Scheduler library.

**The add-on does not give you a commercial license for the Scheduler library.** The MIT license of the add-on covers only the add-on's own files, not the files of the FullCalendar libraries.

### License keys

The Scheduler library needs a license key. Set it with `options().setSchedulerLicenseKey(…)`. Without a valid key, the library shows a warning on the calendar. Which key you use depends on how you use the library:

| Case | Key |
|---|---|
| Open source project, frontend and backend under the AGPLv3 | `Scheduler.AGPL_V3_LICENSE_KEY` |
| Non-commercial use under the Creative Commons license, and development | `Scheduler.NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` or `Scheduler.DEVELOPER_LICENSE_KEY` |
| Commercial use | The key you bought from FullCalendar. It works only if its free upgrade period covers the release of the FullCalendar Scheduler library 7. See [An Outdated License Key](https://fullcalendar.io/docs/schedulerLicenseKey#outdated). |

The FullCalendar Scheduler library 7 does not accept the GPL key (`Scheduler.GPL_V3_LICENSE_KEY`, deprecated). It treats it as invalid and shows its license warning.

## Creating a scheduler

The scheduler is a calendar with resources.

To use it, add the `fullcalendar2-scheduler` dependency as [Getting Started](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Getting-Started#scheduler-extension-optional) shows. Then create a `FullCalendarScheduler` instead of a `FullCalendar`.

`FullCalendarScheduler` has all features of `FullCalendar`, so the other pages of this wiki apply to it too. It uses the same entry providers as `FullCalendar` to hold its entries. [Entry providers](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entry-providers) explains them.

The following scheduler shows two rooms as rows and a meeting in the first room. It uses `Scheduler.DEVELOPER_LICENSE_KEY` from the table above:

```java
FullCalendarScheduler calendar = new FullCalendarScheduler();
calendar.options().setSchedulerLicenseKey(Scheduler.DEVELOPER_LICENSE_KEY);
calendar.options().setInitialView(SchedulerView.RESOURCE_TIMELINE_WEEK);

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

## Scheduler views

Most views of the scheduler show the resources beside the dates. `changeView` and `options().setInitialView(…)` take the scheduler views like any other view. `SchedulerView` lists the views of the scheduler:

| Views | Layout |
|---|---|
| `RESOURCE_TIMELINE_DAY`, `_WEEK`, `_MONTH`, `_YEAR` | A timeline with the resources as rows and the time on a horizontal axis. |
| `RESOURCE_TIME_GRID_DAY`, `_WEEK` | A time grid with a column for each resource. |
| `TIMELINE_DAY`, `_WEEK`, `_MONTH`, `_YEAR` | A timeline without resources. All entries share the rows below the time axis. |

In the resource time grid, the resources are shown above the dates. To show the dates above the resources instead, set `options().setDatesAboveResources(true)`.

By default, the area with the resource titles takes 30% of the width of a resource timeline. `options().setResourceColumnsWidth(…)` sets another width, in pixels or as a percentage (`WidthValue.ofPercent(…)`).

The area can show more columns than the title, for example a role or a Vaadin component for each resource. [Resource columns](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler-resources#resource-columns) explains how.

The library documentation describes the views in detail: [Timeline view](https://fullcalendar.io/docs/timeline-view) and [Vertical resource view](https://fullcalendar.io/docs/vertical-resource-view).

## Stable class names

The add-on adds stable class names to the elements of the scheduler views too, beside those that [Style without themes](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes-and-Styling#style-without-themes) lists for all views. That section explains what they are for and how to use them.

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
| `fc-resource` | resource cell, resource lane, resource day header, and day cells and columns of a resource |
| `fc-resource-group` | resource group header and group lane |
| `fc-resource-timeline-divider` | divider between resource area and timeline |

## Printing

When the browser prints the calendar, the scheduler switches to a layout for printing.

- `options().setEntryPrintLayout(…)` sets how the time grid views lay out entries on paper. `EntryPrintLayout.STACK` lists them one below the other. `GRID` keeps the grid. The default, `AUTO`, stacks them in Firefox and keeps the grid in other browsers.
- A printed timeline has at most 1000 rows. `options().setPrintMaxRows(…)` sets another limit.
