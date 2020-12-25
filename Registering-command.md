## Registering the command
The command need to be registered otherwise the handler will not know that this command is exist. You can do it by two ways:
1. [`MessageCommandHandler#registerCommand(Command, Server...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/MessageCommandHandler.html#registerCommand-me.s3ns3iw00.jcommands.Command-org.javacord.api.entity.server.Server...-)
2. `MessageCommandHandler#registerCommand(CommandBuilder, Server...)`

They are only different at the first argument. You need to specify server(s) where you want to the commands get registered if your command's type is NOT [`PM`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#PM) and you want to register the command on one server at least.