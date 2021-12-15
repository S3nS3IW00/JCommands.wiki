Arguments are like words in a sentence. After the command every space is the beginning of an argument.

For example:
```
/command argument1 argument2 argument3
```

## Adding arguments to command
Discord allows you to specify multiple opportunities for one argument. This is useful when the command has multiple functionality. Multiple arguments can be specified for each index that the user can choose from.

To add argument to the command: [`Command#addArgument(Argument)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#addArgument(me.s3ns3iw00.jcommands.argument.Argument))

Command is like a tree. Every argument is a branch of the tree. Arguments with `SUB_COMMAND` and `SUB_COMMAND_GROUP` can have more branches (aka arguments), but not every type of arguments. Argument can be added to sub commands with [`SubArgument#addArgument(Argument)`]()

## Sub arguments

According to Discord's limitations, not every type of argument can hold any type of argument. In JCommands there are 2 type of argument that can hold other arguments:
<table>
<tr>
<th>Argument</th>
<th>Accepted type of arguments</th>
</tr>
<tr>
<td>GroupArgument</td>
<td>ConstantArgument</td>
</tr>
<tr>
<td>ConstantArgument</td>
<td>InputArgument</td>
</tr>
</table>

### Example
In the following example there is a command that has two different arguments. In the second argument the user can choose between the two different values.
```java
command.addArguments(new ConstantArgument("which"));
command.addArguments(new ConstantArgument("this"), new ConstantArgument("that")); // OR new MultipleArgument("this", "that")
```

Valid usage of the command with the arguments: `/command which this` and `/command which that`