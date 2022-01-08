This [event](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/type/BadCategoryEvent.html) gets triggered when a command has been used in a category where it is not allowed.

It contains the following information in addition to the base event:
- the category where the command has been used

## Register event
This event belongs to [`CategoryLimitable`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/CategoryLimitable.html), and it can be registered with [`CategoryLimitable#setOnBadCategory(BadCategoryEventListener)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/CategoryLimitable.html#setOnBadCategory(me.s3ns3iw00.jcommands.event.listener.BadCategoryEventListener)) with a [`BadCategoryEventListener`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/listener/BadCategoryEventListener.html) as parameter.

This can be done by the following way:
```java
// assume that the command is CategoryLimitable
command.setOnBadCategory(event -> {
    //...
});
```