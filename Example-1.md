There is an example in test files that covers nearly all opportunities of this resource by creating a complex command. It uses [converter](https://github.com/S3nS3IW00/JCommands/wiki/Converters) for [custom, validated argument](https://github.com/S3nS3IW00/JCommands/wiki/Creating-custom-argument) and [type concatenator](https://github.com/S3nS3IW00/JCommands/wiki/Concatenation#type-concatenator) to contatenates all arguments into and instance of the class of the model.

To run the example, copy the code inside [this](https://github.com/S3nS3IW00/JCommands/tree/master/src/test/java/me/s3ns3iw00/jcommands/person) directory and register the converter and the command by the following way:
```java
CommandHandler.registerArgumentConverter(Date.class, new DateConverter());
CommandHandler.registerCommand(new PersonCommand(), YOUR_SERVER);
```

![example](https://imgur.com/Q1HAWoX.png)