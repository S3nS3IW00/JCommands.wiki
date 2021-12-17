Almost all the pre-written arguments are based on [`InputArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html) including [`ValueArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html) that extends it with a regex based validation layer.

## Creating argument with regex based validation
For this you need to know how to use regular expression. The [`ValueArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html) class has two constructors:
- [`ValueArgument(String, String, SlashCommandOptionType)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html#%3Cinit%3E(java.lang.String,java.lang.String,org.javacord.api.interaction.SlashCommandOptionType)): First parameter is the argument's name, the second parameter is the description and the third parameter is the type of the input that the argument accepts. The result will be the the input exactly or the [`Matcher`](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html) if validator has been set to be able to work with regex groups.
- [`ValueArgument(String, String, SlashCommandOptionType, Class<?>)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html#%3Cinit%3E(java.lang.String,java.lang.String,org.javacord.api.interaction.SlashCommandOptionType,java.lang.Class)): The first three parameters are the same and the fourth parameter is the class of the result's type that the value will be converted to.

The validator can be set with [`ValueArgument#validate(String)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ValueArgument.html#validate(java.lang.String)) for the argument with the regex string as parameter.

For example create an argument that only accepts a string that is a fraction and its result will be a double:
```java
ValueArgument doubleArgument = new ValueArgument("double", "A double", SlashCommandOptionType.STRING, Double.class);
doubleArgument.validate("^[0-9]+(\.[0-9]+)?$");
```
If we want to get the result, we can do it by the following way inside the action listener:
```java
// Assume that this is the first argument of the command
double number = args[0].get();
```
> NOTE: Only some type has converter. The list of the default converters can be found [here](https://github.com/S3nS3IW00/JCommands/wiki/Converters#list-of-the-default-converters). For other types you need to register custom converter.