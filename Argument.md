Arguments are like words in a sentence. After the command every space is the beginning of an argument.

For example:
```
/command argument1 argument2 argument3
```

## Adding arguments to command
Discord allows you to specify multiple opportunities for one argument. This is useful when the command has multiple functionality. Multiple arguments can be specified for each index that the user can choose from.

To add argument to the command: [`Command#addArgument(Argument)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#addArgument(me.s3ns3iw00.jcommands.argument.Argument))

Command is like a tree. Every argument is a branch of the tree. Arguments with `SUB_COMMAND` and `SUB_COMMAND_GROUP` can have more branches (aka arguments), but not every type of arguments. Argument can be added to sub commands with [`SubArgument#addArgument(Argument)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/SubArgument.html#addArgument(T))

## Sub arguments

According to Discord's limitations, not every type of argument can hold any type of argument. In JCommands there are 2 types of argument that can hold other arguments:
<table>
<thead>
<tr>
<th align="center">Argument</th>
<th align="center">Description</th>
<th align="center">Accepted type of arguments</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/GroupArgument.html">GroupArgument</a></td>
<td align="center">Used to group SUB_COMMAND arguments,<br>since SUB_COMMAND arguments cannot be nested.</td>
<td align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ConstantArgument.html">ConstantArgument</a></td>
</tr>
<tr>
<td align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ConstantArgument.html">ConstantArgument</a></td>
<td align="center">Only these can contain arguments<br>that accepts some type of user input</td>
<td align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html">InputArgument</a></td>
</tr>
</tbody>
</table>

### Example
In the following example there is a command that has two different arguments. In the second argument the user can choose between the two different values.
```java
GroupArgument groupArgument = new GroupArgument("which", "Which one do you want?");
groupArgument.addArgument(new ConstantArgument("this", "This is this"));
groupArgument.addArgument(new ConstantArgument("that", "This is that"));
command.addArgument(groupArgument);
```

Valid usage of the command with the arguments: `/command which this` and `/command which that`

![Example](https://imgur.com/gLQgsyp.png)