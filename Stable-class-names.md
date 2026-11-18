The FullCalendar library renders class names that are generated at build time and can change with any library update. The add-on adds the stable class names on this page to the elements the library renders. They are public API and stay stable across library upgrades within a major version of the add-on. They stand beside the classes the library renders and the class names you set yourself, and never replace them.

Use these classes as selectors in your application stylesheet, to restyle parts of the calendar as [Styling single elements](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#styling-single-elements) shows, and in browser tests.

The class names of the scheduler views are on the [Scheduler](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Scheduler#stable-class-names) page.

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
| `fc-vaadin` | calendar root, entries and the popover of a "+N more" link, only with the [FullCalendar Vaadin theme](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Themes#fullcalendar-vaadin-theme) |

## Toolbar

| Class | Element |
|---|---|
| `fc-toolbar` | header and footer toolbar |
| `fc-header-toolbar`, `fc-footer-toolbar` | the respective toolbar |
| `fc-toolbar-title` | title |
| `fc-button` | every toolbar button |
| `fc-<name>-button` | button by name such as `fc-prev-button`, `fc-today-button`, `fc-dayGridMonth-button` |
| `fc-button-active` | selected view button |

## Days

| Class | Element |
|---|---|
| `fc-day` | day header cell, day cell, time grid column |
| `fc-day-today`, `fc-day-past`, `fc-day-future` | day relative to today |
| `fc-day-other` | day of the previous or next month that a month view shows |
| `fc-day-sun` … `fc-day-sat` | weekday |
| `fc-col-header-cell`, `fc-col-header-cell-cushion` | day header cell and its content |
| `fc-daygrid-day` | day cell in the day grid |
| `fc-daygrid-day-top`, `fc-daygrid-day-number` | top area of the day cell and the day number |
| `fc-daygrid-day-events` | entry area of the day cell |
| `fc-daygrid-week-number` | week number in the day grid |

## Time grid

The time grid divides each day into slots, rows that each cover a fixed time span such as 30 minutes. A slot has a label on the time axis and a lane, the row across the day columns.

| Class | Element |
|---|---|
| `fc-timegrid-axis` | cells of the time axis column |
| `fc-timegrid-slot` | slot label and slot lane |
| `fc-timegrid-slot-label`, `fc-timegrid-slot-lane` | slot label / slot lane |
| `fc-timegrid-slot-minor` | slot without a label |
| `fc-timegrid-col` | day column |
| `fc-timegrid-now-indicator-line`, `fc-timegrid-now-indicator-arrow` | line and arrow that mark the current time |

## Selection and business hours

| Class | Element |
|---|---|
| `fc-highlight` | selected date range |
| `fc-non-business` | non-business hours |

## Entries

Class names of entries contain `event`, the library's word for an entry.

An entry that spans several weeks or day columns is drawn as several pieces, called segments, and each segment carries the classes below.

| Class | Element |
|---|---|
| `fc-event` | every entry except background entries |
| `fc-event-start`, `fc-event-end` | segment that holds the entry's start / end |
| `fc-event-past`, `fc-event-today`, `fc-event-future` | entry relative to today |
| `fc-event-selected` | selected entry |
| `fc-event-mirror` | copy of the entry rendered while the user drags or resizes it |
| `fc-event-draggable`, `fc-event-dragging` | draggable entry / entry being dragged, the latter also on its copy |
| `fc-event-resizable`, `fc-event-resizing` | resizable entry / entry being resized |
| `fc-event-main` | inner content of the entry |
| `fc-event-time`, `fc-event-title` | time and title |
| `fc-event-resizer`, `fc-event-resizer-start`, `fc-event-resizer-end` | resize handles |
| `fc-bg-event` | background entry |
| `fc-h-event` | entry drawn as a bar in the day grid, the all-day row of the time grid and the timeline |
| `fc-v-event`, `fc-timegrid-event` | entry in the time slots of the time grid |
| `fc-daygrid-event` | entry in the day grid and in the all-day row of the time grid |
| `fc-daygrid-block-event` | entry drawn as a bar in the day grid and in the all-day row of the time grid |
| `fc-daygrid-dot-event` | entry drawn as a dot followed by its time and title in the day grid |
| `fc-daygrid-event-dot` | the dot of such an entry |
| `fc-list-event`, `fc-list-event-dot`, `fc-list-event-time`, `fc-list-event-title` | entry row in the list view, and its dot, time and title |

## More-links and popover

When a day has more entries than fit, the library shows a "+N more" link that opens a popover with all of them.

| Class | Element |
|---|---|
| `fc-more-link` | every "+N more" link |
| `fc-daygrid-more-link` | the link in the day grid and in the all-day row of the time grid |
| `fc-timegrid-more-link` | the link in the time slots of the time grid |
| `fc-popover`, `fc-more-popover` | any popover / the popover of a "+N more" link |
| `fc-popover-header`, `fc-popover-title`, `fc-popover-close`, `fc-popover-body` | parts of the popover |

## List view

The classes of the entries in the list view are listed under [Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Stable-class-names#entries).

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

The months are day grids. Their days, entries and "+N more" links carry the same classes as in the day grid view, such as `fc-daygrid-day` and `fc-daygrid-event`. The view itself carries `fc-multimonth`, not `fc-daygrid`.

## Browser tests

A class names a kind of element, such as a day cell. To find one specific element in a browser test, combine a class with the `data-date` or `data-time` attribute the library renders, or in the scheduler with `data-resource-id`:

```js
page.locator('.fc-daygrid-day[data-date="2025-03-10"] .fc-event')
```

These attributes are not part of the add-on's stable API. They come from the library and can change with a library update.
