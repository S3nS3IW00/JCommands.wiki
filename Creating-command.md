## Creating a command
To create a command you need to create a new [`Command`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html) object with a name and a [`type`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html) as parameter.

Let's create a command with 'example' name that only can be used on the registered servers:
```java
Command command = new Command("example", CommandType.SERVER)
```

The first limitation that we adding to the command is the place limitation that is specified by the command's type.
- [`SERVER`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#SERVER): The command will only be available on the servers where the command have been registered.
- [`PM`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#PM): The command will only be available in private.
- [`BOTH`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html#BOTH): The command will be available in private and also on the servers where the command have been registered.