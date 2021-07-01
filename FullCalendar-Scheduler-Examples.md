# Activating the scheduler

**withScheduler**
```java
FullCalendar calendar = FullCalendarBuilder.create().withScheduler("My-License").build();
```

**setSchedulerLicenseKey**
```java
FullCalendar calendar = FullCalendarBuilder.create().withScheduler().build();
((FullCalendarScheduler) calendar).setSchedulerLicenseKey("My-License");
```

# Adding a resource to a calendar and link it with entries

```java
LocalDate start = LocalDate.now();

Resource resource = new Resource(null, "My Resource", "red");
((FullCalendarScheduler) calendar).addResource(resource);

// When we want to link an entry with a resource, we need to use ResourceEntry (a subclass of Entry)
ResourceEntry entry = new ResourceEntry(null);

entry.setTitle("Dentist");
entry.setStart(start.atStartOfDay());
entry.setEnd(start.plusDays(1).atStartOfDay());
entry.setEditable(true);
entry.setAllDay(true);
entry.setColor("red");
entry.setDescription("Some description...");
entry.assignResource(resource);

calendar.addEntry(entry);
```