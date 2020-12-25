## Action listener
Action listener stands for to manage user inputs from each command. The listener give you a lot of information about the event to be able to handle it properly:
- The instance of the user who sent the command,
- An array that contains the unmodified input separated by spaces,
- An array that contains the converted results from the separated inputs corresponding to the arguments,
- The message that contains the command itself,
- And the messageable source where the message is from. It can be used to send a respond.

### Creating action listener
To create a listener you need to create a new [`CommandAction`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandAction.html) object. It can be done with two different ways:
1. Lambda expression
```java
CommandAction exampleAction = (sender, raw, args, msg, source) -> {
    // do something
};
```
2. Different class that implements the [`CommandAction`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandAction.html) interface
```java
public class ExampleAction implements CommandAction {

    @Override
    public void onCommand(User sender, String[] raw, ArgumentResult[] args, Message msg, Messageable source) {
        // do something
    }
}
```

### Adding listener to command
You just need to call the [`Command#setAction(CommandAction)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAction-me.s3ns3iw00.jcommands.CommandAction-) method with an action listener as parameter.