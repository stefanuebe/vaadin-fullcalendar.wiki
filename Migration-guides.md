We know that migrations suck. Not only developers fear the appearance of a new major version but also every
product or project manager of an application, that uses 3rd party software, knows, that it can be a stressful and time consuming horror to
integrate a new major version.

Unfortunately this applies also for this addon. There will be breaking changes here and there, that requires you to get back
into your code and review everything. Nevertheless, we hope, that this migration guide helps you as good as possible
to get a detailed insight of what has changed and what needs to be done to get you back on track.

If we missed something or anything is unclear, please ping us on GitHub. We hope, that your upgrade goes through
as smoothly as possible.

## Upgrading within 7.x

- [7.1 → 7.2](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-7.1-to-7.2-wip) — auto-revert, `FullCalendarBuilder` deprecation *(work in progress)*

## Upgrading within 6.x

- [6.4 → 6.5](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.4-to-6.5-wip) — backport of the 7.2 feature set to Vaadin 24 / Java 17 / elemental JSON *(work in progress)*

## Upgrading to Vaadin 25 (v7.x)

- [6.4 → 7.1](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.4-to-7.1) — Vaadin 24.10 to Vaadin 25 (technical only)
- [6.3 → 7.1](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.3-to-7.1) — direct Vaadin 14 → 25 (combines 6.3→6.4 and 6.4→7.1 in one page)
- [6.3 → 6.4](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-6.3-to-6.4) — step one only: Vaadin 14 to 24.10 plus v7 feature backports

## Older upgrades

- [4.1 → 6.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-4.1-to-6.0) — Polymer removal, light DOM, TypeScript
- [4.0 → 4.1](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-4.0-to-4.1) — introduction of `EntryProvider`
- [3.x → 4.0](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Migration-guide-3.x-to-4.0) — UTC-based times, `JsonItem`, timezone handling
