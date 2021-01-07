Almost all the prewritten arguments based on [`RegexArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/RegexArgument.html).

## Creating regex based argument
For this you need to know how to use regular expression. The [`RegexArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/RegexArgument.html) class has two constructors:
- [`RegexArgument(String, String)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/RegexArgument.html#RegexArgument-java.lang.String-java.lang.String-): First parameter is the argument's name and the second parameter is the pattern. The result will be the [`Matcher`](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html).
- [`RegexArgument(String, String, Class<?>)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/RegexArgument.html#RegexArgument-java.lang.String-java.lang.String-java.lang.Class-): The first two parameter are the same and the third parameter is the class of the result's that type the value will be converted to.

For example create an argument that only accepts number and its result will be an integer:
```java
RegexArgument numberArgument = new RegexArgument("number", "\\d+", Integer.class);
```
If we want to get the result, we can do it by the following way inside the action listener:
```java
// Assume that this is the first argument of the command
int number = args[0].get();
```
> NOTE: Only some type has converter. The list of the default converters can be found [here](https://github.com/S3nS3IW00/JCommands/wiki/Converters/_edit#list-of-the-default-converters). For other types you need to register custom converter.