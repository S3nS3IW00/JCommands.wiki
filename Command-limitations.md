## Adding limitations to command
The first limitation that we adding to the command is the place limitation that is specified by the command's type.
- [`SERVER`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#SERVER): The command will only be available on the servers where the command have been registered.
- [`PM`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#PM): The command will only be available in private.
- [`BOTH`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#BOTH): The command will be available in private and also on the servers where the command have been registered.

Limitations are like white and blacklists. Every limitation can be specified as allowing or disallowing. Disallowing is more powerful than allowing, so if both are specified, the disallowed limitation will be applicated.

### User limitation
Command usage can be limited directly for users.
- Allowing: [`Command#setAllowedUsers(User...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAllowedUsers-org.javacord.api.entity.user.User...-)
- Disallowing: [`Command#setNotAllowedUsers(User...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setNotAllowedUsers-org.javacord.api.entity.user.User...-)

### Role limitation
If this limitation is specified the command sending depends on that the sender has the role or not. In the first argument it can be specified if the sender needs to has all the roles that the command contains or just enough has one of them.
- Setting roles: [`Command#setRoles(boolean, Role...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setRoles-boolean-org.javacord.api.entity.permission.Role...-)

### Channel and category limitation
If the command is should to work only in some channels or categories, then can be limited with this.
- Allowing categories: [`Command#setAllowedCategories(Category...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAllowedCategories-org.javacord.api.entity.channel.ChannelCategory...-)
- Disallowing categories: [`Command#setNotAllowedCategories(Category...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setNotAllowedCategories-org.javacord.api.entity.channel.ChannelCategory...-)
- Allowing channels: [`Command#setAllowedChannels(TextChannel...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setAllowedChannels-org.javacord.api.entity.channel.TextChannel...-)
- Disallowing channels: [`Command#setNotAllowedChannels(TextChannel...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html#setNotAllowedChannels-org.javacord.api.entity.channel.TextChannel...-)