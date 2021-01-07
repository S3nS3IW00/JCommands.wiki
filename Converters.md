Converters are used when an argument's value need to be converted to a custom type. Almost all the regex based arguments use converter.

## Creating converter
To create a converter you need to create an [`ArgumentResultConverter`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/converter/ArgumentResultConverter.html) object or a class that implements this interface.
1. Lambda expression
```java
ArgumentResultConverter numberConverter = value -> Integer.parseInt(value);
```
2. Different class
```java
public class NumberConverter implements ArgumentResultConverter {

    @Override
    public Object convertTo(String value) {
        return Integer.parseInt(value);
    }
}
```

## Registering converter
Just like the commands the converters also need to be registered. This can be done with the [`CommandHandler#registerArgumentConverter(Class<?>, ArgumentResultConverter)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandHandler.html#registerArgumentConverter-java.lang.Class-me.s3ns3iw00.jcommands.argument.converter.ArgumentResultConverter-) method with the class of the type the value will be converted to and the converter itself as parameter.

## List of the default converters
- Default types
  - String, Boolean, Byte, Short, Integer, Long, Float, Double, Matcher
- Other types:
  - User ([`MentionConverter`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/converter/type/MentionConverter.html))
  - ServerChannel ([`ChannelConverter`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/converter/type/ChannelConverter.html))
  - URL ([`URLConverter`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/converter/type/URLConverter.html))