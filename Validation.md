[`InputArgument<I, O>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html)'s input can be validated, and response can be set to every validation.

## Set validation on argument
Validations in an argument stored in an [`ArgumentValidator<I>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentValidator.html) that has a generic value `I` that is the input type of the arugment. It can be accessed with [`InputArgument#getArgumentValidatior()`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/InputArgument.html#getArgumentValidator()) method. To add new validator [`ArgumentValidator#when(Predicate<T>)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentValidator.html#when(java.util.function.Predicate)) or [`ArgumentValidator#when(ArugmentPredicate<T>)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentValidator.html#when(me.s3ns3iw00.jcommands.argument.validator.ArgumentPredicate)) has to be called. The difference between the methods is that the first one excpects a java [`Predicate<T>`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/function/Predicate.html), the second one expects an [`ArgumentPrediate<T>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentPredicate.html) that has various types. Both of the methods return an [`ArgumentValidation<T>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentValidation.html) that stores the validation and provides the [`ArgumentValidation#thenRespond(ArgumentMismatchEventListener)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentValidation.html#thenRespond(me.s3ns3iw00.jcommands.event.listener.ArgumentMismatchEventListener)) method that handle the response to the validation when the predicate is `true`. Listener must be specified for every validation!

For example this validation limits the length of a `String` input type argument, and triggers when the length is not between 8 and 16 (exclusively):
```java
argument.getArgumentValidator().when(value -> value.length() < 8 || value.length() > 16)
    .thenRespond(event -> {
        event.getResponder().respondNow()
            .setContent("Length must between 8 and 16!")
            .respond();
    });
```

## Argument predicates
Custom predicates that can be used to create more complex validations. Custom predicate can be created with implementing the [`ArgumentPredicate<T>`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/ArgumentPredicate.html) functional interface with the input type as generic parameter.

### RegexPredicate
As its name shows [`this`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/type/RegexPredicate.html) can be used to validate a `String` input type argument by a regex pattern.

For example this argument accepts only numbers:
```java
argument.getArgumentValidator().when(RegexPredicate.notValidFor("\\d+"))
    .thenRespond(event -> {
        event.getResponder().respondNow()
            .setContent("Input is not a number!")
            .respond();
    });
```

### StringLengthPredicate
This [`predicate`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/type/StringLengthPredicate.html) contains methods to validate a `String` input type argument by its length.

### NumberPredicate
This [`predicate`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/argument/validator/type/NumberPredicate.html) contains methods to validate a `Long` input type argument.