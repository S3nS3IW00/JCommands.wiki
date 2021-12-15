Error listener allows you to create custom functions for every error type that can be triggered by the users. Just like the action listener the error listener also provides a lot of information that makes error handling easy.

- Type of the error (See [`CommandErrorType`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandErrorType.html) for more information),
- A responder to be able to respond to errors (See [`CommandResponder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandResponder.html) for more information)

### Creating error listener
1. Lambda expression
```java  
CommandError errorListener = (type, responder) -> {  
    // do something
};  
```

2. Different class
```java
public class ErrorListener implements CommandError {

    @Override
    public void onError(CommandErrorType type, CommandResponder responder) {
        // do something
    }
}
```

### Registering error listener
You just need to call [`CommandHandler#setOnError(CommandError)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandHandler.html#setOnError-me.s3ns3iw00.jcommands.CommandError-) method with a listener as parameter.