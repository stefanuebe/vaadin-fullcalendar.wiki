The FullCalendar Scheduler library has a different license model then the basic FullCalendar.

For more details please visit https://fullcalendar.io/license and https://fullcalendar.io/docs/plugin-index

**This addon does not provide any commercial license for the Scheduler. The license model of MIT does only affect the additional files of this addon, not the used original files.**

## License keys

Set the key with `SchedulerOption.LICENSE_KEY` (`schedulerLicenseKey`).

| Case | Key |
|---|---|
| Open source project (frontend and backend under the AGPLv3), FullCalendar 7 | `Scheduler.AGPL_V3_LICENSE_KEY` |
| Non-commercial use under the Creative Commons license, development | `Scheduler.NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` or `Scheduler.DEVELOPER_LICENSE_KEY` |
| Commercial use | The key you bought from FullCalendar. It works only if its free upgrade period covers the FullCalendar 7 release, see [schedulerLicenseKey](https://fullcalendar.io/docs/schedulerLicenseKey#outdated). |

FullCalendar 7 no longer accepts the GPL key (`Scheduler.GPL_V3_LICENSE_KEY`, deprecated). It treats it as invalid and shows its license warning.

## Activating the Scheduler - [Example](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Samples#activating-the-scheduler)

A `FullCalendar` has no scheduler features. To use them, add the `fullcalendar2-scheduler` dependency and create a `FullCalendarScheduler` instead.

To link a resource with entries, use the Entry subclass `ResourceEntry`.