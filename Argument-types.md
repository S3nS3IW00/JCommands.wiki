There are a lot of useful pre-written argument types that can be used while creating a command. Every argument has a result that can be optained inside the action listener. The result depends on the type that is specified in the argument.

There are two main type of arguments: [`SubArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/SubArgument.html) and [`InputArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html)

## Sub argument
Argument that can contains more arguments. Accepts exactly the same input as its name and returns it as String value. The argument is described [here](https://github.com/S3nS3IW00/JCommands/wiki/Argument#sub-arguments) in detail.

## Input argument
Argument that accepts a specific type of input. The possible types of the input can be found [here](https://docs.javacord.org/api/v/3.3.2/org/javacord/api/interaction/SlashCommandOptionType.html). The return value can be literally anything, but for types that do not supported by default by JCommands require a custom [converter](https://github.com/S3nS3IW00/JCommands/wiki/Converters). The types supported by default can be found [here](https://github.com/S3nS3IW00/JCommands/wiki/Converters#list-of-the-default-converters).

Input argument can be marked as optional with [`InputArgument#setOptional()`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html#setOptional()) method. Optional arguments must be the last in the list of arguments, so non-optional argument cannot be added after an optional argument.
> Arguments array in action listener contains null at the index of optional argument that has not been specified.

There are two main type of input arguments: [`ComboArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ComboArgument.html) and [`ValueArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html)

### Combo argument
It contains a list of key-value pairs. The argument accepts one of the value as input and returns it. The value's type can be only `STRING` or `INTEGER` from [`SlashCommandOptionType`](https://docs.javacord.org/api/v/3.3.2/org/javacord/api/interaction/SlashCommandOptionType.html).

For example create a combo argument that contains a few color that the user can choose from:
```java
ComboArgument comboArgument = new ComboArgument("color", "Pick a color", SlashCommandOptionType.INTEGER);
comboArgument.addChoice("red", 0);
comboArgument.addChoice("green", 1);
comboArgument.addChoice("blue", 2);
```

![Example](https://imgur.com/5ORWLyE.png)

### Value argument
An input argument that has a validation layer based on regex. Validator can be set with [`ValueArgument#validate(String)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html#validate(java.lang.String)) with a regex string as parameter. If a validator is set, the result will be the [`Matcher`](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html) when the result type is default, otherwise it will be converted into the requested type.

The following table shows all the pre-written arguments and its result that can be found in this resource by default.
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
            <td align="center">Anything<br>The maximum length can be specified with <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/StringArgument.html#setMaxLength(int)">setMaxLength(int)</a></td>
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
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/RoleArgument.html">RoleArgument</a></th>
            <td align="center">A role mention</td>
            <td align="center">The mentioned <a href="https://docs.javacord.org/api/v/3.3.2/org/javacord/api/entity/permission/Role.html">Role</a></td>
        </tr>
    </tbody>
</table>