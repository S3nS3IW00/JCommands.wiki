Arguments are like words in a sentence. After the command every space is the beginning of an argument.

For example:
```
/command argument1 argument2 argument3
```

## Adding arguments to command
JCommands allows you to specify multiple opportunities for one argument. This is useful when the command has multiple functionality. Multiple arguments can be specified for each index that the user can choose from.

To add arguments: [`Command#addArguments(Argument...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#addArguments-me.s3ns3iw00.jcommands.argument.Argument...-)

### Example
In the following example there is a command that has two different arguments. In the second argument the user can choose between the two different values.
```java
command.addArguments(new ConstantArgument("which"));
command.addArguments(new ConstantArgument("this"), new ConstantArgument("that")); // OR new MultipleArgument("this", "that")
```

Valid usage of the command with the arguments: `/command which this` and `/command which that`