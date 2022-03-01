Builders chain all the methods together, so you can create the command as one statement with avoided variable name repetition and semicolon at the end of every line. To create a command with builder just make an instance of [`SlashCommandBuilder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/builder/SlashCommandBuilder.html).

- Without it:
```java
SlashCommand testCommand = new SlashCommand("test", "This is a test");
testCommand.addArgument(new StringArgument("text", "write something here"));
testCommand.setOnAction(event -> {
    String something = event.getArguments()[0].get();
    event.getResponder().respondNow()
            .setContent(something)
            .respond();
});
```
- With builder:
```java
SlashCommandBuilder testCommandBuilder = new SlashCommandBuilder("test", "This is a test")
    .arguments(new StringArgument("text", "write something here"))
    .onAction(event -> {
        String something = event.getArguments()[0].get();
        event.getResponder().respondNow()
                .setContent(something)
                .respond();
    });
```