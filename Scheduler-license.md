The FullCalendar Scheduler library has a different license model then the basic FullCalendar.

For more details please visit https://fullcalendar.io/license and https://fullcalendar.io/docs/plugin-index

**This addon does not provide any commercial license for the Scheduler. The license model of MIT does only affect the additional files of this addon, not the used original files.**

## Activating the Scheduler - [Example](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/FullCalendar-Scheduler-Examples#activating-the-scheduler)

A plain `FullCalendar` has no scheduler features. To use them, create a `FullCalendarScheduler` from the scheduler extension and set the license key with `setOption(SchedulerOption.LICENSE_KEY, ...)`.

To link a resource with entries, use the Entry subclass `ResourceEntry`.