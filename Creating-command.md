To create a command you need to create a new [`ServerCommand`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/type/ServerCommand.html) object. The constructor expects a name and description as parameter.

For example, let's create a command with 'example' name:
```java
ServerCommand command = new ServerCommand("example", "This is the description");
```

After this command gets registered it can be executed with `/example`