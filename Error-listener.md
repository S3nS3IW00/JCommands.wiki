Error listener allows you to create custom functions for every error type that can be triggered by the users. Just like the action listener the error listener also provides a lot of information that makes error handling easy.

- Type of the error (See [`CommandErrorType`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandErrorType.html) for more information),
- A responder to be able to respond to errors (See [`CommandResponder`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandResponder.html) for more information)

### Creating error listener
1. Lambda expression
```java  
CommandErrorListener errorListener = (type, responder) -> {  
    // do something
};  
```

2. Class
```java
public class ErrorListener implements CommandErrorListener {

    @Override
    public void onError(CommandErrorType type, CommandResponder responder) {
        // do something
    }
}
```

### Registering error listener
You just need to call [`CommandHandler#setOnError(CommandErrorListener)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandHandler.html#setOnError(me.s3ns3iw00.jcommands.listener.CommandErrorListener)) method with a listener as parameter.