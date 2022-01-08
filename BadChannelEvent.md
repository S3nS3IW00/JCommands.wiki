This [event](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/type/BadChannelEvent.html) gets triggered when a command has been used in a channel where it is not allowed.

It contains the following information in addition to the base event:
- the channel where the command has been used

## Register event
This event belongs to [`ChannelLimitable`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/ChannelLimitable.html), and it can be registered with [`ChannelLimitable#setOnBadChannel(BadChannelEventListener)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/ChannelLimitable.html#setOnBadChannel(me.s3ns3iw00.jcommands.event.listener.BadChannelEventListener)) with a [`BadChannelEventListener`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/listener/BadChannelEventListener.html) as parameter.

This can be done by the following way:
```java
// assume that the command is ChannelLimitable
command.setOnBadChannel(event -> {
    //...
});
```