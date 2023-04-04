This example shows you how to work with concatenators and why they are useful. It makes a command with a year, month and a day [input argument](https://github.com/S3nS3IW00/JCommands/wiki/Argument-types#input-argument) with number type and [concatenates](https://github.com/S3nS3IW00/JCommands/wiki/Concatenation) them with a custom concatenator into a date with a [converter](https://github.com/S3nS3IW00/JCommands/wiki/Converters). It uses [this](https://github.com/S3nS3IW00/JCommands/blob/master/src/test/java/me/s3ns3iw00/jcommands/person/converter/DateConverter.java) converter, so it needs to be [registered](https://github.com/S3nS3IW00/JCommands/wiki/Converters#registering-converter) before using the command.

## Code
```java
// Create the command and arguments without any limitation for now
ServerCommand dateCommand = new ServerCommand("date", "Constructs a date");
NumberArgument<Long> yearArgument = new NumberArgument<>("year", "Year of the date", Long.class);
NumberArgument<Long> monthArgument = new NumberArgument<>("month", "Month of the date", Long.class);
NumberArgument<Long> dayArgument = new NumberArgument<»("day", "Day of the date", Long.class);

// Make a concatenator that result's type is a Date and returns the arguments as a String
// formatted to be able to get parsed by date format in the converter
Concatenator dateConcatenator = new Concatenator(Date.class) {
    @Override
    public Object concatenate(ArgumentResult... results) {
        return Arrays.stream(results).map(result -> result.get().toString()).collect(Collectors.joining("-"));
    }
};

// Add arguments and concatenator and set action listener
dateCommand.addArgument(yearArgument, monthArgument, dayArgument);
dateCommand.addConcatenator(dateConcatenator, yearArgument, monthArgument, dayArgument);
dateCommand.setOnAction(event -> {
    // The argument's result is now a date
    Date date = event.getArguments()[0].get();

    event.getResponder().respondNow()
            .setContent(DateConverter.DATE_FORMAT.format(date))
            .respond();
});

CommandHandler.registerCommand(dateCommand, server);
```

## Test
![example](https://imgur.com/diVNodP.png)