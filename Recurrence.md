An entry can repeat, for example every Monday or on the last Friday of each month. You create one entry, and the calendar shows each repetition. A repetition is called an occurrence. This page explains the two ways to define a recurrence:

- the built-in recurrence, for entries that repeat daily or on certain days of the week
- a recurrence rule (`RRule`), for any other pattern, such as monthly or every second week

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) explains how to create entries and add them to the calendar.

## Repeating on days of the week

The built-in recurrence repeats an entry on the days of the week you choose, at the same time of day. The following entry takes place every Monday and Wednesday from 10:00 to 11:00 in the first quarter of 2025:

```java
Entry meeting = new Entry("Team meeting");
meeting.setRecurringDaysOfWeek(DayOfWeek.MONDAY, DayOfWeek.WEDNESDAY);
meeting.setRecurringStartTime(LocalTime.of(10, 0));
meeting.setRecurringEndTime(LocalTime.of(11, 0));
meeting.setRecurringStartDate(LocalDate.of(2025, 1, 1));
meeting.setRecurringEndDate(LocalDate.of(2025, 4, 1));

calendar.getEntryProvider().asInMemory().setItems(meeting);
```

- Without days of the week, the entry repeats every day.
- The start and end time are times of day in the time zone of the calendar, not UTC. If you change the time zone of the calendar, the meeting still shows at 10:00.
- The start date is the first day of the recurrence. The end date is exclusive, so the recurrence above ends on March 31. Without a start or end date, the entry repeats without limit in that direction.

To repeat an all-day entry, call `setAllDay(true)` and leave out the start and end time.

## Recurrence rules

A recurrence rule describes patterns the built-in recurrence cannot, such as every second week, the last Friday of a month, or ten occurrences in a row. The rules follow the iCalendar standard (RFC 5545), which iCalendar files (`.ics`) also use. The add-on includes the [RRule plugin](https://fullcalendar.io/docs/rrule-plugin) of the FullCalendar library, so you need no extra dependency.

Create a rule with a factory method for its frequency, such as `RRule.weekly()`, add its parts and set it on the entry:

```java
Entry standup = new Entry("Standup");
standup.setAllDay(true);
standup.setRRule(RRule.weekly()
        .byWeekday(DayOfWeek.MONDAY, DayOfWeek.WEDNESDAY, DayOfWeek.FRIDAY)
        .dtstart(LocalDate.of(2025, 1, 6))
        .until(LocalDate.of(2025, 12, 31)));
```

- `dtstart(…)` sets the start of the recurrence. For all-day occurrences, pass a `LocalDate` and call `setAllDay(true)` on the entry, as above. A `LocalDateTime` gives the occurrences a time of day in the time zone of the calendar.
- `until(…)` sets the last date an occurrence can fall on. `count(…)` limits the number of occurrences instead.
- `interval(2)` repeats the entry only every second period, for example every second week.

Further parts, such as `byMonth` and `byMonthday`, are described in the Javadoc of `RRule`.

### Start of the recurrence

A rule without `dtstart(…)` starts at the start of its entry. The occurrences then take the time of day of the entry start, or are all-day for an all-day entry:

```java
Entry review = new Entry("Review");
review.setStart(LocalDateTime.of(2025, 1, 6, 14, 0));
review.setRRule(RRule.weekly().interval(2));
```

The entry takes place every second Monday at 14:00, starting January 6. A rule with neither `dtstart(…)` nor an entry start shows no occurrences.

### Positions within a month

`byWeekday` also takes the day codes of the standard, `"mo"` to `"su"`. A number before the code picks one weekday of that kind within the month. A positive number counts from the start, a negative one from the end:

```java
Entry monthlyReview = new Entry("Monthly review");
monthlyReview.setAllDay(true);
monthlyReview.setRRule(RRule.monthly()
        .byWeekday("-1fr")
        .dtstart(LocalDate.of(2025, 1, 1)));
```

`"-1fr"` is the last Friday of each month, `"1mo"` the first Monday, and `"-2tu"` the second-to-last Tuesday.

### Excluding dates

To leave out single occurrences, for example on a holiday, pass their dates to `excludeDates(…)`:

```java
Entry planning = new Entry("Planning");
planning.setAllDay(true);
planning.setRRule(RRule.weekly()
        .byWeekday(DayOfWeek.TUESDAY)
        .dtstart(LocalDate.of(2025, 1, 7))
        .excludeDates(LocalDate.of(2025, 12, 23), LocalDate.of(2025, 12, 30)));
```

To leave out occurrences that follow a pattern of their own, pass a second rule to `excludeRules(…)`. The following entry repeats every Friday except on the last Friday of each month:

```java
Entry sync = new Entry("Team sync");
sync.setAllDay(true);
sync.setRRule(RRule.weekly()
        .byWeekday(DayOfWeek.FRIDAY)
        .dtstart(LocalDate.of(2025, 1, 3))
        .excludeRules(RRule.monthly()
                .byWeekday("-1fr")
                .dtstart(LocalDate.of(2025, 1, 3))));
```

### Rules as text

A rule that comes as text, for example from an imported calendar file, can be created with `RRule.ofRaw(…)`. The text follows the standard, with its parts in upper case:

```java
Entry imported = new Entry("Imported");
imported.setAllDay(true);
imported.setRRule(RRule.ofRaw("FREQ=MONTHLY;BYDAY=1MO,3MO;COUNT=12;DTSTART=20250106"));
```

- A rule as text ignores the start of its entry. Write `DTSTART` into the text.
- Exclusions go into the text too. `excludeRules(…)` does not accept a rule created with `ofRaw`.

`toRRuleString()` turns a rule built with the factory methods into this text, for example to store it. The text does not contain the exclusions.

## Duration of an occurrence

An occurrence of the built-in recurrence lasts from its start time to its end time. An occurrence of a rule lasts the default duration of the calendar. By default, that is one hour, or one day for an all-day entry. In both cases, the end set with `setEnd(…)` is ignored.

To give the occurrences another length, for example several days, set a duration. It applies to both the built-in recurrence and a rule. The following entry starts every Friday and lasts over the weekend:

```java
Entry weekend = new Entry("On call");
weekend.setAllDay(true);
weekend.setRecurringDaysOfWeek(DayOfWeek.FRIDAY);
weekend.setRecurringDuration(Duration.ofDays(3));
```

## Built-in recurrence or rule

An entry has either the built-in recurrence or a rule, never both. Setting a rule with `setRRule(…)` removes the values of the built-in recurrence: the days of the week, the start and end date and the start and end time. Setting a value for one of these removes the rule, including its exclusions. The duration stays in both cases.

`isRecurring()` returns `true` as soon as a rule or one of the values of the built-in recurrence is set. The duration alone does not count.
