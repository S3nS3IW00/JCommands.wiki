There are a lot of useful pre-written argument types that can be used while creating a command. Every argument has a result that can be optained inside the action listener. The result depends on the type that is specified in the argument.

The base of the arguments is the [`Argument<O>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/Argument.html) class that is a generic abstract class. The class has a generic parameter that is the type of the argument's result.

There are two main type of arguments: [`SubArgument<T, R>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/SubArgument.html) and [`InputArgument<I, O>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html)

## Sub argument
Argument that can contains more arguments. Accepts exactly the same input as its name and returns it as String value. The argument is described [here](https://github.com/S3nS3IW00/JCommands/wiki/Argument#sub-arguments) in detail.

## Input argument
Argument that accepts a specific type of input. The [`InputArgument<I, O>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html) has two generic types. The `I` is the input type, the `O` is the output type. The possible types of the input can be found [here](https://docs.javacord.org/api/v/3.4.0/org/javacord/api/interaction/SlashCommandOptionType.html). The return value can be literally anything, but for types that do not supported by default by JCommands require a custom [converter](https://github.com/S3nS3IW00/JCommands/wiki/Converters). The types supported by default can be found [here](https://github.com/S3nS3IW00/JCommands/wiki/Converters#list-of-the-default-converters).

It can be marked as optional with [`InputArgument#setOptional()`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html#setOptional()) method. Optional arguments must be the last in the list of arguments, so non-optional argument cannot be added after an optional argument. Optional arguments return as an empty [`Optional<T>`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Optional.html) when they haven't been specified or with the value in it in the action event.

Getting optional argument in action listener:
```java
Optional<Attachment> attachment = event.getArguments()[0];
```

There is one special type of this argument: [`ComboArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ComboArgument.html)

### Combo argument
It contains a list of key-value pairs. The argument accepts one of the value as input and returns it. The value's type can be only `STRING` or `LONG` from [`SlashCommandOptionType`](https://docs.javacord.org/api/v/3.4.0/org/javacord/api/interaction/SlashCommandOptionType.html).

For example create a combo argument that contains a few color that the user can choose from:
```java
ComboArgument comboArgument = new ComboArgument("color", "Pick a color", SlashCommandOptionType.LONG);
comboArgument.addChoice("red", 0);
comboArgument.addChoice("green", 1);
comboArgument.addChoice("blue", 2);
```

![Example](https://imgur.com/5ORWLyE.png)

### Other arguments

The following table shows all the pre-written arguments and its result that can be found in this resource by default. The most of these arguments also expects a generic type, that is the type of the result. If the result type is different than the input type, a converter has to be specified, that converts value from the input type to the result type.
<table>
    <thead>
        <tr>
            <th align="center">Argument</th>
            <th align="center">Valid values</th>
            <th align="center">Result</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/StringArgument.html">StringArgument&lt;O></a></th>
            <td align="center">Anything<br>The length can be limited with <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/type/StringLengthPredicate.html">StringLengthPredicate</a> validation</td>
            <td align="center">The exact value as string</td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/NumberArgument.html">NumberArgument&lt;O></a></th>
            <td align="center">Long<br>The value can be limited with <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/type/NumberPredicate.html">NumberPredicate</a> validation.</td>
            <td align="center">The exact value as long</td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/URLArgument.html">URLArgument</a></th>
            <td align="center">A valid URL</td>
            <td align="center">The <a href="https://docs.oracle.com/javase/8/docs/api/java/net/URL.html">URL</a> of the value</td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/MentionArgument.html">MentionArgument&lt;O></a></th>
            <td align="center">A user mention</td>
            <td align="center">The mentioned <a href="https://docs.javacord.org/api/v/3.1.1/index.html?org/javacord/api/entity/user/User.html">User</a></td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ChannelArgument.html">ChannelArgument&lt;O></a></th>
            <td align="center">A channel mention</td>
            <td align="center">The mentioned <a href="https://docs.javacord.org/api/v/3.1.1/org/javacord/api/entity/channel/ServerChannel.html">ServerChannel</a></td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/RoleArgument.html">RoleArgument&lt;O></a></th>
            <td align="center">A role mention</td>
            <td align="center">The mentioned <a href="https://docs.javacord.org/api/v/3.3.2/org/javacord/api/entity/permission/Role.html">Role</a></td>
        </tr>
        <tr>
            <th align="center"><a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/AttachmentArgument.html">AttachmentArgument&lt;O></a></th>
            <td align="center">An attachment<br>The file's size can be limited with <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/AttachmentArgument.html#whenAboveMaxSize(int)">whenAboveMaxSize(int)</a> and <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/AttachmentArgument.html#whenAboveMaxSizeInMB(double)">whenAboveMaxSizeInMb(double)</a><br>The valid file extensions can be limited with <a href="https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/AttachmentArgument.html#whenInvalidExtension(java.util.Set)">whenInvalidExtension(Set&lt;String>)</a></td>
            <td align="center">The uploaded <a href="https://javadoc.io/static/org.javacord/javacord-api/3.7.0/org/javacord/api/entity/Attachment.html">Attachment</a></td>
        </tr>
    </tbody>
</table>