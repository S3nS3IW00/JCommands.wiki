## Description
The command is a message starts with a unique character (named command character) and followed by an expression that is a short word in general that describes the command itself.

Commands usage can be limited by the following aspects:
- Places like servers or private message
- User who uses the command
- Role that had to have by the User
- Channel or the channel's category where the command can be used
- Arguments with patterns that must match user input

## Creating a command
To create a command you need to create a new [`Command`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html) object with a name and a [`type`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html) as parameter.

Let's create a command with 'example' name that only can be used on the registered servers:
```java
Command command = new Command("example", CommandType.SERVER)
```
### Adding limitations to command

### Adding action listener to the command

### Using the builder

### Registering the command
The command need to be registered otherwise the handler will not know that this command is exist. You can do it by two ways:
1. `MessageCommandHandler#registerCommand(Command, Server...)`
2. `MessageCommandHandler#registerCommand(CommandBuilder, Server...)`

They are only different at the first argument. You need to specify server(s) where you want to the commands get registered if your command's type is NOT [`PM`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#PM) and you want to register the command on one server at least.