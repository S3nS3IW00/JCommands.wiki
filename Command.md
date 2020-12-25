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
The first limitation that we adding to the command is the place limitation that is specified by the command's type.
- [`SERVER`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#SERVER): The command will only be available on the servers where the command have been registered.
- [`PM`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#PM): The command will only be available in private.
- [`BOTH`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#BOTH): The command will be available in private and also on the servers where the command have been registered.

Limitations are like white and blacklists. Every limitation can be specified as allowing or disallowing. Disallowing is more powerful than allowing, so if both are specified, the disallowed limitation will be applicated.

**User limitation**<br>
Command usage can be limited directly for users.
- Allowing: [`Command#setAllowedUsers(User...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAllowedUsers-org.javacord.api.entity.user.User...-)
- Disallowing: [`Command#setNotAllowedUsers(User...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setNotAllowedUsers-org.javacord.api.entity.user.User...-)

**Role limitation**<br>
If this limitation is specified the command sending depends on that the sender has the role or not. In the first argument it can be specified if the sender needs to has all the roles that the command contains or just enough has one of them.
- Setting roles: [`Command#setRoles(boolean, Role...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setRoles-boolean-org.javacord.api.entity.permission.Role...-)

**Channel and category limitation**<br>
If the command is should to work only in some channels or categories, then can be limited with this.
- Allowing categories: [`Command#setAllowedCategories(Category...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAllowedCategories-org.javacord.api.entity.channel.ChannelCategory...-)
- Disallowing categories: [`Command#setNotAllowedCategories(Category...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setNotAllowedCategories-org.javacord.api.entity.channel.ChannelCategory...-)
- Allowing channels: [`Command#setAllowedChannels(TextChannel...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAllowedChannels-org.javacord.api.entity.channel.TextChannel...-)
- Disallowing channels: [`Command#setNotAllowedChannels(TextChannel...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setNotAllowedChannels-org.javacord.api.entity.channel.TextChannel...-)

### Adding arguments to the command 

### Adding action listener to the command

### Using the builder

### Registering the command
The command need to be registered otherwise the handler will not know that this command is exist. You can do it by two ways:
1. [`MessageCommandHandler#registerCommand(Command, Server...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/MessageCommandHandler.html#registerCommand-me.s3ns3iw00.jcommands.Command-org.javacord.api.entity.server.Server...-)
2. `MessageCommandHandler#registerCommand(CommandBuilder, Server...)`

They are only different at the first argument. You need to specify server(s) where you want to the commands get registered if your command's type is NOT [`PM`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#PM) and you want to register the command on one server at least.