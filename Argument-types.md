There are a lot of useful prewritten argument types that can be used while creating a command. Every argument has a result that can be optained inside the action listener. The result depends on the type that is specified in the argument.

## Simple arguments
The default argument is the [`ConstantArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ConstantArgument.html)  that expects a string as name and only accepts the value that equals with its name. Another simple argument is the [`MultiArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/MultiArgument.html) that expects a listing of strings as possible names and only accepts the value that equals with one of that names.

These arguments result is a string that is the given input from the user.

## Regex based arguments
This arguments only accepts values that are valid for its regular expression and its result is a [`Matcher`](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html) by default.

The following table shows all the prewritten arguments and its result that can be found in this resource by default.
<table>
    <thead>
        <tr>
            <th align="center"></th>
            <th align="center">Valid values</th>
            <th align="center">Result</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/StringArgument.html">StringArgument</a></th>
            <td align="center">Anything</td>
            <td align="center">The exact value as string</td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/NumberArgument.html">NumberArgument</a></th>
            <td align="center">Integer<br>The range can be specified with the <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/NumberArgument.html#setRange-int-int-">setRange(int, int)</a> method.</td>
            <td align="center">The exact value as integer</td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/URLArgument.html">URLArgument</a></th>
            <td align="center">A valid URL</td>
            <td align="center">The <a href="https://docs.oracle.com/javase/8/docs/api/java/net/URL.html">URL</a> of the value</td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/MentionArgument.html">MentionArgument</a></th>
            <td align="center">A user mention</td>
            <td align="center">The mentioned <a href="https://docs.javacord.org/api/v/3.1.1/index.html?org/javacord/api/entity/user/User.html">User</a></td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ChannelArgument.html">ChannelArgument</a></th>
            <td align="center">A channel mention</td>
            <td align="center">The mentioned <a href="https://docs.javacord.org/api/v/3.1.1/org/javacord/api/entity/channel/ServerChannel.html">ServerChannel</a></td>
        </tr>
    </tbody>
</table>