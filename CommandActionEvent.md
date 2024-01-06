This [event](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/type/CommandActionEvent.html) gets triggered on a valid command usage.

It contains the following information in addition to the base event:
- the channel where the command has been used and
- a list of [`ArgumentResult`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/ArgumentResult.html) that contains the result of the arguments that the user specified

## Register event
This event belongs to command and argument aswell, and it can be registered with [`Command#setOnAction(CommandActionEventListener)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setOnAction(me.s3ns3iw00.jcommands.event.listener.CommandActionEventListener)) or [`SubArgument#setOnAction(CommandEventListener)`](https://javadoc.io/static/io.github.s3ns3iw00/jcommands/8.0.0/me/s3ns3iw00/jcommands/argument/SubArgument.html#setOnAction(me.s3ns3iw00.jcommands.event.listener.CommandActionEventListener)) with a [`CommandActionEventListener`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/listener/CommandActionEventListener.html) as parameter.

This can be done by the following way:
```java
commandOrSubArgument.setOnAction(event -> {
    //...
});
```

## Good to know
- When a listener registered in an argument only results after the argument included in the event
- All of the registered listeners in the same scope get triggered, command's listener is the last
- The first triggered listener that has a response will respond to the command, all other responders will be ignored