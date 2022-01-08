There are different type of events to be able to listen and respond to user actions. Events can triggered due to an error, or just to a valid command usage. Some event belong to command, some other to arguments, but there are a few of them that can be attached to a [limitation](https://github.com/S3nS3IW00/JCommands/wiki/Command-limitations).

Every event is a [`CommandEvent`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/event/CommandEvent.html) that contains the default information about the case:
- the command itself,
- the sender who has sent the command and
- the [responder]() to be able to respond to the event

## Events
Every event has its own listener that gets triggered with an instance of the event that contains the information of the current case.

### Command events
- [`CommandActionEvent`](https://github.com/S3nS3IW00/JCommands/wiki/CommandActionEvent) - triggered on a valid command usage

### Argument events
- [`ArgumentMismatchEvent`](https://github.com/S3nS3IW00/JCommands/wiki/ArgumentMismatchEvent) - triggered when an argument hasn't specified correctly

### Limitation events
- [`CategoryLimitable`](https://github.com/S3nS3IW00/JCommands/wiki/Command-limitations#channel-and-category-limitation)
  - [`BadCategoryEvent`](https://github.com/S3nS3IW00/JCommands/wiki/BadCategoryEvent) - triggered when the command has been used in a category where it is not allowed
- [`ChannelLimitable`](https://github.com/S3nS3IW00/JCommands/wiki/Command-limitations#channel-and-category-limitation)
  - [`BadChannelEvent`](https://github.com/S3nS3IW00/JCommands/wiki/BadChannelEvent) - triggered when the command has been used in a channel where it is not allowed