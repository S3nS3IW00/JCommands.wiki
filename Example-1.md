There is an example in test files that covers nearly all opportunities of this resource by creating a complex command. It uses [converter](https://github.com/S3nS3IW00/JCommands/wiki/Converters) for [validated argument](https://github.com/S3nS3IW00/JCommands/wiki/Validation) and [type concatenator](https://github.com/S3nS3IW00/JCommands/wiki/Concatenation#type-concatenator) to contatenates all arguments into a [`Person`](https://github.com/S3nS3IW00/JCommands/blob/master/src/test/java/me/s3ns3iw00/jcommands/person/model/Person.java).

To run the example, copy the code inside [this](https://github.com/S3nS3IW00/JCommands/tree/master/src/test/java/me/s3ns3iw00/jcommands/person) directory and register the command by the following way:
```java
CommandHandler.registerCommand(new PersonCommand(), YOUR_SERVER);
```

![example](https://imgur.com/Q1HAWoX.png)