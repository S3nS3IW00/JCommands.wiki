## Creating a command
To create a command you need to create a new [`Command`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/Command.html) object with a name and a [`type`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandType.html) as parameter.

Let's create a command with 'example' name that only can be used on the registered servers:
```java
Command command = new Command("example", CommandType.SERVER)
```