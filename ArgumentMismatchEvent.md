This [event](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/type/ArgumentMismatchEvent.html) gets triggered when then input was invalid for the argument. For example the pattern does not match the user input.

It contains the following information in addition to the base event:
- the argument for which the input was invalid

## Register event
This event belongs to argument, and it can be registered with [`Argument#setOnMismatch(ArgumentMismatchEventListener)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/Argument.html#setOnMismatch(me.s3ns3iw00.jcommands.event.listener.ArgumentMismatchEventListener)) with an [`ArgumentMismatchEventListener`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/listener/ArgumentMismatchEventListener.html) as parameter.

This can be done by the following way:
```java
argument.setOnMismatch(event -> {
    //...
});
```