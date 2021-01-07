There are so many useful prewritten argument types that can be used while creating a command. Every argument has a result that can be optained inside the action listener. The result depends on the type that is specified in the argument.

## Simple arguments
The default argument is the [`ConstantArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/ConstantArgument.html)  that expects a string as name and only accepts the value that equals with its name. Another simple argument is the [`MultiArgument`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/type/MultiArgument.html) that expects a listing of strings as possible names and only accepts the value that equals with one of that names.

These arguments result is a string that is the given input from the user.

## Regex based arguments
This arguments only accepts values that are valid for its regular expression and its result is a [`Matcher`](https://docs.oracle.com/javase/8/docs/api/java/util/regex/Matcher.html) by default.

The following table shows all the prewritten arguments and its result that can be found in this resource by default.