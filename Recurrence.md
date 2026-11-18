An entry can repeat, for example every Monday or on the last Friday of each month. You create one entry, and the calendar shows the following entries automatically, based on the rules you define. These repetitions are called occurrences.

There are two ways to define a recurrence:

- The basic recurrence repeats an entry every day or on certain days of the week, as an all-day entry or at the same time of day, optionally within a date range. You set it with a few setters on the entry.
- A recurrence rule (`RRule`) covers every other pattern, such as monthly, every second week, the last Friday of a month or a fixed number of occurrences. It can also skip single dates or dates that follow a pattern.

Start with the basic recurrence. Switch to a rule when your pattern needs more, or when you exchange recurrences with other calendar systems, which use the iCalendar rule format.

[Entries](https://github.com/stefanuebe/vaadin-fullcalendar/wiki/Entries) explains how to create entries and add them to the calendar.

## Basic recurrence

The basic recurrence repeats an entry every day or on the days of the week you choose, at the same time of day. The following entry takes place every Monday and Wednesday from 10:00 to 11:00 in the first quarter of 2025:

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

Recurrence rules follow the iCalendar standard (RFC 5545), which iCalendar files (`.ics`) also use. The add-on includes the [RRule plugin](https://fullcalendar.io/docs/rrule-plugin) of the FullCalendar library, so you need no extra dependency.

Create a rule with a factory method for its frequency, such as `RRule.weekly()`, add its parts, such as the weekdays and the end date, and set it on the entry:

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

Some entries repeat on a position within the month, such as the first Monday or the last Friday. For these, `byWeekday` also takes the day codes of the standard, `"mo"` to `"su"`, with a number before the code. A positive number counts from the start of the month, a negative one from the end:

```java
Entry monthlyReview = new Entry("Monthly review");
monthlyReview.setAllDay(true);
monthlyReview.setRRule(RRule.monthly()
        .byWeekday("-1fr")
        .dtstart(LocalDate.of(2025, 1, 1)));
```

`"-1fr"` is the last Friday of each month, `"1mo"` the first Monday, and `"-2tu"` the second-to-last Tuesday.

### Excluding occurrences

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

The excluding rule needs a `dtstart(…)` of its own. Unlike the rule of the entry, it does not fall back to the entry start.

### Rules as text

A rule that comes as text, for example from an imported calendar file, can be created with `RRule.ofRaw(…)`. The text follows the standard, with its parts in upper case:

```java
Entry imported = new Entry("Imported");
imported.setAllDay(true);
imported.setRRule(RRule.ofRaw("FREQ=MONTHLY;BYDAY=1MO,3MO;COUNT=12;DTSTART=20250106"));
```

- A rule as text ignores the start of its entry, so write `DTSTART` into the text.
- `excludeDates(…)` and `excludeRules(…)` also work with a rule as text. The rule you pass to `excludeRules(…)` cannot be a rule as text itself, so build it with the factory methods.

To store a rule built with the factory methods, for example in a database, turn it into the text form shown above with `toRRuleString()`. The text does not contain the exclusions.

## Duration of an occurrence

An occurrence of the basic recurrence lasts from its start time to its end time. An occurrence of a rule, or of the basic recurrence without an end time, lasts the default duration the calendar sets for entries. By default, that is one hour, or one day for an all-day entry. The end set with `setEnd(…)` is ignored for a recurring entry.

To change the default for all entries, use `options().setDefaultTimedEntryDuration(…)` and `options().setDefaultAllDayEntryDuration(…)`.

To give the occurrences of one entry another length, for example several days, set a duration with `setRecurringDuration(…)`. It applies to both the basic recurrence and a rule. The following entry starts every Friday and lasts over the weekend:

```java
Entry weekend = new Entry("On call");
weekend.setAllDay(true);
weekend.setRecurringDaysOfWeek(DayOfWeek.FRIDAY);
weekend.setRecurringDuration(Duration.ofDays(3));
```

## Switching between the basic recurrence and a rule

An entry has either the basic recurrence or a rule, never both. Setting a rule with `setRRule(…)` removes the values of the basic recurrence: the days of the week, the start and end date and the start and end time. Setting a value for one of these removes the rule, including its exclusions. The duration stays in both cases.

To check whether an entry repeats, call `isRecurring()`. It returns `true` when a rule or one of the values of the basic recurrence is set. The duration alone does not count.
