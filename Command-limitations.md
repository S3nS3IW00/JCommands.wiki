Limitations are like white and blacklists. Every limitation can be specified as allowing or disallowing. If a limitation is not specified every case is allowed by default. Each limitation is an interface, so a command only can be limited when it implements the limitation.

### User limitation
Command usage can be limited directly for users. That this limitation is an allowing or disallowing depends on the first argument.
- Usage: [`UserLimitable#setUsers(boolean, User...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/UserLimitable.html#setUsers-boolean-org.javacord.api.entity.user.User...-)

### Role limitation
If this limitation is specified the command sending depends on that the sender has the role or not. In the first argument it can be specified if the sender needs to has all the roles that the command contains or just enough to has one of them.
- Usage: [`RoleLimitable#setRoles(boolean, Role...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/RoleLimitable.html#setRoles-boolean-org.javacord.api.entity.permission.Role...-)

### Channel and category limitation
If the command is should to work only in some channels or categories, then can be limited with this. That this limitation is an allowing or disallowing depends on the first argument.
- Category limitation: [`CategoryLimitable#setCategories(boolean, Category...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/CategoryLimitable.html#setCategories-boolean-org.javacord.api.entity.channel.ChannelCategory...-)
- Channel limitation: [`ChannelLimitable#setChannels(boolean, TextChannel...)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/ChannelLimitable.html#setChannels-boolean-org.javacord.api.entity.channel.TextChannel...-)

## Command types and its possible limitations
<table>
    <thead>
        <tr>
            <th align="center"></th>
            <th align="center">PrivateCommand</th>
            <th align="center">ServerCommand</th>
            <th align="center">GlobalCommand</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th align="center">UserLimitable</th>
            <td align="center">:heavy_check_mark:</td>
            <td align="center">:heavy_check_mark:</td>
            <td align="center">:heavy_check_mark:</td>
        </tr>
        <tr>
            <th align="center">RoleLimitable</th>
            <td align="center">:white_check_mark:<sup>1</sup></td>
            <td align="center">:heavy_check_mark:</td>
            <td align="center">:white_check_mark:<sup>2</sup></td>
        </tr>
        <tr>
            <th align="center">CategoryLimitable</th>
            <td align="center">:x:</td>
            <td align="center">:heavy_check_mark:</td>
            <td align="center">:white_check_mark:<sup>3</sup></td>
        </tr>
        <tr>
            <th align="center">ChannelLimitable</th>
            <td align="center">:x:</td>
            <td align="center">:heavy_check_mark:</td>
            <td align="center">:white_check_mark:<sup>4</sup></td>
        </tr>
    </tbody>
</table>

<sup>1</sup>: This limitation needs a server as a source where the roles will be fetched from. To make the limitation works the role source needs to be set with the [`PrivateCommand#setRoleSource(Server)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/PrivateCommand.html#setRoleSource-org.javacord.api.entity.server.Server-) method.

<sup>2</sup>: To make this limitation works also in private the role source needs to be set as the first explanation describes. Since [`GlobalCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/GlobalCommand.html) is an extended version of [`PrivateCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/PrivateCommand.html) the same method can be found in both class.

<sup>3-4</sup>: The limitation will be ignored in private message.