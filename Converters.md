If an argument's input type is different then its result type, it needs to be converted to the result type. There are a few conversion that supported by default by JCommands, but for other conversions, a custom converter needs to be registered.

## Creating converter
To create a converter you need to create an [`ArgumentResultConverter`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/converter/ArgumentResultConverter.html) object or a class that implements this interface.
1. Lambda expression
```java
ArgumentResultConverter numberConverter = value -> Integer.parseInt(value);
```
2. Class
```java
public class NumberConverter implements ArgumentResultConverter {

    @Override
    public Object convertTo(String value) {
        return Integer.parseInt(String.valueOf(value));
    }
}
```

## Registering converter
Just like the commands, the converters also need to be registered. This can be done with the [`CommandHandler#registerArgumentConverter(Class<?>, ArgumentResultConverter)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandHandler.html#registerArgumentConverter-java.lang.Class-me.s3ns3iw00.jcommands.argument.converter.ArgumentResultConverter-) method with the class of the type the value will be converted to and the converter itself as parameter.

## List of the default converters
- Default converters which converts with parsing String value
  - Boolean, Byte, Short, Integer, Long, Float, Double, Matcher
- Other types:
  - URL ([`URLConverter`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/converter/type/URLConverter.html))