# Release notes for 6.1

With 6.1, the (for now experimental) Lumo theme has been added to the addon. This theme slightly changes
the appearance of the calendar to align more with other Vaadin components' Lumo styles.

To use it, simply apply the respective theme variant to your calendar instance. It also works with custom
subclasses of the calendar. Please be aware, that changing Lumo variables or overriding FC styles also affect
this theme.

```java
calendar.addThemeVariant(FullCalendarVariant.LUMO);
```