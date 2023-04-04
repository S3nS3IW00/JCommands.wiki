JCommands using the built-in command system of Discord called Application Commands with Javacord's implementation.

Commands usage can be limited by the following aspects:
- Places like servers or private message
- Various permissions
- Arguments with various validations

## First step
Events has to be attached to the [`DiscordApi`](https://javadoc.io/doc/org.javacord/javacord-api/latest/org/javacord/api/DiscordApi.html) that is provided by Javacord. To attach listeners to the API [`CommandHandler#setApi(DiscordApi)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandHandler.html#setApi(org.javacord.api.DiscordApi)) static method has to be called.

For example:
```java
DiscordApi api = new DiscordApiBuilder()
                .setToken("TOKEN_HERE")
                .setAllIntents()
                .login()
                .join();
CommandHandler.setApi(api);
```