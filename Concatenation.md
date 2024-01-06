This is for to concatenate arguments' value into a single value with a concatenation process. Concatenator belongs to command and it can be registered with [`Command#addConcatenator(Concatenator<C, R>, InputArgument...)`](https://javadoc.io/static/io.github.s3ns3iw00/jcommands/8.0.0/me/s3ns3iw00/jcommands/Command.html#addConcatenator(me.s3ns3iw00.jcommands.argument.concatenation.Concatenator,me.s3ns3iw00.jcommands.argument.InputArgument...)) with a type of [`Concatenator<C, R>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/concatenation/Concatenator.html) and a list of arguments that values have to be concatenated as parameter. The [`Concatenator<C, R>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/concatenation/Concatenator.html) class has two generic values, `C` is the type of the concatenation's result, the `R` is the type of argument's result. If `C` and `R` are not identical, then a converter has to be set from `C` to `R` on the concatenator. Multiple concatenators can be specified, but the order is matter! If there is a concatenator that uses the same arguments that has been concatenated before by another concatenator, the concatenated value will be passed to the second concatenator instead of the single values. That means for example if there is a concatenator that concatenates two string values into one, and there is another concatenator that uses the same two arguments, the second concatenator will get just one string value, that is the result of the first concatenator.

Optional arguments do not get concatenated when they are not set. Values that gets concatenated gets replaced in the action listener with the result of the concatenation process.

Concatenator's result also can be converted with [`Concatenator#convertResult(ArgumentResultConverter<C, R>)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/concatenation/Concatenator.html#convertResult(me.s3ns3iw00.jcommands.argument.converter.ArgumentResultConverter)) method. More info about converters can be found [here](https://github.com/S3nS3IW00/JCommands/wiki/Converters).

There are two types of concatenators in this resource by default:
- [`StringConcatenator<R>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/concatenation/type/StringConcatenator.html)
- [`TypeConcatenator<C, R>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/concatenation/type/TypeConcatenator.html)

## String concatenator
Concatenates the values into a String separated with a delimiter. It takes just the delimiter as parameter that is a string value.

Adding concatenator to command:
```java
// In this case every value will be separated by a space
command.addConcatenator(new StringConcatenator<>(" "), argument1, argument2);
```

In the action listener the two string values gets replaced with concatenated string value:
```java
String concatenated = event.getArguments()[0].get();
```

## Type concatenator
Concatenates the values into a specified type. It uses reflection to create an instance of the type by calling its constructor that matches the parameters' count, order and type. It takes a `Class<?>` as parameter that is the class of the type the values have to be concatenated to.

Adding concatenator to command (the parameter's order matters, they have to match with one of the constructor in that class!):
```java
// This returns an instance of the Command class with the name and description specified in the arguments
command.addConcatenator(new TypeConcatenator<>(Command.class), stringNameArgument, stringDescArgument);
```

In the action listener the two string values gets replaced with the instance of the type:
```java
Command command = event.getArguments()[0].get();
```