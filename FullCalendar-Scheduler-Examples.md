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

