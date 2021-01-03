To create a command you need to create a new [`PrivateCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/PrivateCommand.html), [`ServerCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/ServerCommand.html) or [`GlobalCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/GlobalCommand.html) object depends on where you want to make the command available. Each command expects a name as parameter.

For example, let's create a command with 'example' name that only can be used on the registered servers:
```java
ServerCommand command = new ServerCommand ("example")
```

The first limitation that we adding to the command is the place limitation that is specified by the command's type.
- [`ServerCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/ServerCommand.html): The command will only be available on the servers where the command has been registered.
- [`PrivateCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/PrivateCommand.html): The command will only be available in private.
- [`GlobalCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/GlobalCommand.html): The command will be available in private and also on the servers where the command has been registered.