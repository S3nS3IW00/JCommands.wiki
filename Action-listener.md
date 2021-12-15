Action listener is to manage user inputs from each command. The listener give you a lot of information about the event to be able to handle it properly:
- The instance of the user who sent the command,
- An array that contains the converted results from the separated inputs corresponding to the arguments,
- A responder to be able to respond to event (See [`CommandResponder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandResponder.html) for more information)

### Creating action listener
To create a listener you need to create a new [`CommandAction`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandAction.html) object. It can be done with two different ways:
1. Lambda expression
```java
CommandAction exampleAction = (sender, args, responder) -> {
    // do something
};
```
2. Different class that implements the [`CommandAction`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandAction.html) interface
```java
public class ExampleAction implements CommandAction {

    @Override
    public void onCommand(User sender, ArgumentResult[] args, CommandResponder responder) {
        // do something
    }
}
```

### Adding listener to command
You just need to call the [`Command#setAction(CommandAction)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAction-me.s3ns3iw00.jcommands.CommandAction-) method with an action listener as parameter.