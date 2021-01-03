Each commands have their own builder such as [`PrivateCommandBuilder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/builder/PrivateCommandBuilder.html), [`ServerCommandBuilder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/builder/ServerCommandBuilder.html) and [`GlobalCommandBuilder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/builder/GlobalCommandBuilder.html). Builders chain all the methods together, so you can create the command as one statement with avoided variable name repetition and every semicolon at the end of the lines.

- Without it:
```java
PrivateCommand testCommand = new PrivateCommand("test");
testCommand.addArguments(new StringArgument("write something here"));
testCommand.setAction((sender, raw, args, msg, source) -> {
    String something = args[0].get();
    source.sendMessage(something);
});
CommandHandler.registerPrivateCommand(testCommand);
```
- With builder:
```java
PrivateCommandBuilder testCommandBuilder = new PrivateCommandBuilder("test")
    .arguments(new StringArgument("write something here"))
    .action((sender, raw, args, msg, source) -> {
        String something = args[0].get();
        source.sendMessage(something);
    });
CommandHandler.registerPrivateCommand(testCommandBuilder);
```