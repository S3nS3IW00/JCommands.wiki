To create a command you need to create a new [`SlashCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/SlashCommand.html) object. The constructor expects a name and description as parameter.

## Example

Let's create a command with 'example' name:
```java
SlashCommand command = new SlashCommand("example", "This is the description");
```

After this command gets registered it can be executed with `/example`

![Example](https://imgur.com/r2KSOCs.png)