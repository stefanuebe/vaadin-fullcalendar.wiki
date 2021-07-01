# Activating the scheduler

**withScheduler**
```java
FullCalendar calendar = FullCalendarBuilder.create().withScheduler("My-License").build();
```

**setSchedulerLicenseKey**
```java
FullCalendar calendar = FullCalendarBuilder.create().withScheduler().build();
((Scheduler) calendar).setSchedulerLicenseKey("My-License");
```

# Adding a resource to a calendar and link it with entries

```java
LocalDate start = LocalDate.now();

Resource resource = new Resource(null, s, color);
calendar.addResource(resource);

// When we want to link an entry with a resource, we need to use ResourceEntry (a subclass of Entry)
ResourceEntry entry = new ResourceEntry(null, title, start.atStartOfDay(), start.plusDays(days).atStartOfDay(), true, true, color, "Some description...");
entry.assignResource(resource);
calendar.addEntry(entry);
```