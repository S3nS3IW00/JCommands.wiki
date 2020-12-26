You can use the [`CommandBuilder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandBuilder.html) class to create commands more stylish.

- Without it:
```java
Command testCommand = new Command("test", CommandType.PM);
testCommand.addArguments(new StringArgument("write something here"));
testCommand.setAction((sender, raw, args, msg, source) -> {
    String something = args[0].get();
    source.sendMessage(something);
});
MessageCommandHandler.registerCommand(testCommand);
```
- With builder:
```java
CommandBuilder testCommandBuilder = new CommandBuilder("test", CommandType.PM)
    .arguments(new StringArgument("write something here"))
    .action((sender, raw, args, msg, source) -> {
        String something = args[0].get();
        source.sendMessage(something);
    });
MessageCommandHandler.registerCommand(testCommandBuilder);
```