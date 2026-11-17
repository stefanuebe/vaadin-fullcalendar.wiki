The FullCalendar library renders class names that are generated at build time and can change with any library update. The add-on adds the stable class names on this page to the elements the library renders. They are public API and stay stable across library upgrades within a major version of the add-on.

The classes are joined with the classes of the FullCalendar theme and with your own class name options, so the add-on's classes never replace them.

> **Note:** The library calls entries "events", so the class names of entries contain `event`, such as `fc-event` or `fc-daygrid-event`.

## Class names, not structure

Only the class names on this page are stable, not the DOM structure around them. Select an element by its class, not by where it sits in the DOM or by its tag:

```css
/* depends on the structure, can break with a library update */
.fc-daygrid-day > div { }
.fc-daygrid-day-top > div { }

/* stable */
.fc-daygrid-day { }
.fc-daygrid-day-number { }
```

## Calendar and views

| Class | Element |
|---|---|
| `fc` | calendar root (the `vaadin-full-calendar` element) |
| `fc-view` | view container |
| `fc-<viewType>-view` | view container such as `fc-dayGridMonth-view`, `fc-timeGridWeek-view` |
| `fc-daygrid`, `fc-timegrid`, `fc-list`, `fc-multimonth` | view container of a view of that type |
| `fc-vaadin` | calendar root, "+N more" popover and entries, only with the [FullCalendar Vaadin theme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#fullcalendar-vaadin-theme) |

## Toolbar

| Class | Element |
|---|---|
| `fc-toolbar` | header and footer toolbar |
| `fc-header-toolbar`, `fc-footer-toolbar` | the respective toolbar |
| `fc-toolbar-title` | title |
| `fc-button` | every toolbar button |
| `fc-<name>-button` | button by name such as `fc-prev-button`, `fc-today-button`, `fc-dayGridMonth-button` |
| `fc-button-active` | selected view button |

## Entries

| Class | Element |
|---|---|
| `fc-event` | every foreground entry |
| `fc-event-start`, `fc-event-end` | segment that holds the entry's start / end |
| `fc-event-past`, `fc-event-today`, `fc-event-future` | entry relative to today |
| `fc-event-selected` | selected entry |
| `fc-event-draggable`, `fc-event-dragging` | draggable entry / entry being dragged (also the element that follows the pointer) |
| `fc-event-resizable`, `fc-event-resizing` | resizable entry / entry being resized |
| `fc-event-mirror` | copy of the entry rendered while resizing |
| `fc-event-main` | inner content |
| `fc-event-time`, `fc-event-title` | time and title |
| `fc-event-resizer`, `fc-event-resizer-start`, `fc-event-resizer-end` | resize handles |
| `fc-bg-event` | background entry |
| `fc-h-event` | horizontal entry (day grid, timeline) |
| `fc-v-event`, `fc-timegrid-event` | entry in the time grid |
| `fc-daygrid-event` | entry in the day grid |
| `fc-daygrid-block-event`, `fc-daygrid-dot-event`, `fc-daygrid-event-dot` | block entry / dot entry and its dot in the day grid |
| `fc-list-event`, `fc-list-event-dot`, `fc-list-event-time`, `fc-list-event-title` | entry in the list view |

## Days

| Class | Element |
|---|---|
| `fc-day` | day header cell, day cell, time grid column |
| `fc-day-today`, `fc-day-past`, `fc-day-future`, `fc-day-other` | day relative to today, day outside the current month |
| `fc-day-sun` … `fc-day-sat` | weekday |
| `fc-col-header-cell`, `fc-col-header-cell-cushion` | day header cell and its content |
| `fc-daygrid-day` | day cell in the day grid |
| `fc-daygrid-day-top`, `fc-daygrid-day-number` | top area of the day cell and the day number |
| `fc-daygrid-day-events` | entry area of the day cell |
| `fc-daygrid-week-number` | week number in the day grid |

## Time grid

| Class | Element |
|---|---|
| `fc-timegrid-axis` | time axis cells |
| `fc-timegrid-slot` | slot label and slot lane |
| `fc-timegrid-slot-label`, `fc-timegrid-slot-lane` | slot label / slot lane |
| `fc-timegrid-slot-minor` | slot without a label |
| `fc-timegrid-col` | day column |
| `fc-timegrid-now-indicator-line`, `fc-timegrid-now-indicator-arrow` | now indicator |

## More-links and popover

| Class | Element |
|---|---|
| `fc-more-link` | every "+N more" link |
| `fc-daygrid-more-link`, `fc-timegrid-more-link` | the link in the day grid / time grid |
| `fc-popover`, `fc-more-popover` | popover |
| `fc-popover-header`, `fc-popover-title`, `fc-popover-close`, `fc-popover-body` | parts of the popover |

## List view

| Class | Element |
|---|---|
| `fc-list-day` | day heading |
| `fc-list-day-cushion`, `fc-list-day-text`, `fc-list-day-side-text` | texts of the day heading |
| `fc-list-empty` | "no entries" message |

## Multi-month view

| Class | Element |
|---|---|
| `fc-multimonth-month` | one month |
| `fc-multimonth-title` | month title |

## Selection and business hours

| Class | Element |
|---|---|
| `fc-highlight` | selected date range |
| `fc-non-business` | non-business hours |

## Scheduler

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

## Browser tests

For browser tests, use the stable classes together with the `data-date`, `data-time` and `data-resource-id` attributes and the ARIA roles the library renders.
