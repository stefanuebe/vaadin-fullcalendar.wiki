The scheduler of the add-on (`FullCalendarScheduler`) builds on the FullCalendar Scheduler library, which has its own license model, separate from that of the FullCalendar library. The [FullCalendar license page](https://fullcalendar.io/license) explains it, and the [plugin index](https://fullcalendar.io/docs/plugin-index) shows which plugins belong to the Scheduler library.

**The add-on does not give you a commercial license for the Scheduler library.** The MIT license of the add-on covers only the add-on's own files, not the files of the FullCalendar libraries.

## License keys

The Scheduler library needs a license key. Set it with `options().setSchedulerLicenseKey(…)`. Which key you use depends on how you use the library:

| Case | Key |
|---|---|
| Open source project, frontend and backend under the AGPLv3 | `Scheduler.AGPL_V3_LICENSE_KEY` |
| Non-commercial use under the Creative Commons license, and development | `Scheduler.NON_COMMERCIAL_CREATIVE_COMMONS_LICENSE_KEY` or `Scheduler.DEVELOPER_LICENSE_KEY` |
| Commercial use | The key you bought from FullCalendar. It works only if its free upgrade period covers the release of the FullCalendar Scheduler library 7. See [An Outdated License Key](https://fullcalendar.io/docs/schedulerLicenseKey#outdated). |

The FullCalendar Scheduler library 7 does not accept the GPL key (`Scheduler.GPL_V3_LICENSE_KEY`, deprecated). It treats it as invalid and shows its license warning.

## Using the scheduler

A `FullCalendar` has no scheduler features. To use them, add the `fullcalendar2-scheduler` dependency and create a `FullCalendarScheduler` instead. To link entries with a resource, use `ResourceEntry`, a subclass of `Entry`.

[Creating a scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#creating-a-scheduler) shows an example.
