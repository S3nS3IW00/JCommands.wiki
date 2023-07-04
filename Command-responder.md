A [class](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandResponder.html) that takes out the necessary methods from Javacord's implementation to be able to send a response to the command. An instance of this can be found in every event.

## Responding
There are three types of responses:
- immediately response
- late response
- modal response

### Immediately response
This can be used when the response does not take more than `3 seconds`. So basically for responding to errors this could be a good choice.

Responding immediately:
```java
event.getResponder().respondNow()
    .setContent("This is a response")
    .respond();
```
> Reponse can be sent only for the user by setting the [`MessageFlag.EPHEMERAL`](https://javadoc.io/static/org.javacord/javacord-api/3.7.0/org/javacord/api/entity/message/MessageFlag.html#EPHEMERAL) flag on the response with [`InteractionImmediateResponseBuilder#setFlags(MessageFlag...)`](https://javadoc.io/static/org.javacord/javacord-api/3.7.0/org/javacord/api/interaction/callback/InteractionMessageBuilderBase.html#setFlags(org.javacord.api.entity.message.MessageFlag...))

### Late response
This must be used when the response takes more then `3 seconds`. It is a good practice to use this when the response depends on a proccess. In this case the - actual - response has to be sent within `15 minutes`, otherwise response to the command cannot be sent.

To be able to respond lately, it has to be indicated within `3 seconds` that this response takes more time to proceed. After the process a follow-up message has to be sent that will be the actual response. This can be done by the following way:
```java
event.getResponder().respondLater().thenAccept(updater -> {
    updater.setContent("The response takes more time to proceed.").update();

    // do the process that does not take more time than 15 minutes

    event.getResponder().followUp()
      .setContent("This is the actual response.")
      .send();
});
```
> Late response also can be sent for only the user with [`CommandResponder#respondLaterEphemeral()`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/CommandResponder.html#respondLaterEphemeral()) method.

### Modal response
A modal can be opened in a response to the command usage. Since this resource does not have any specific about modals, more info can be found [here](https://javacord.org/wiki/basic-tutorials/interactions/responding.html#responding-with-a-modal).

For example:
```java
event.getResponder().respondWithModal("modalId","Modal Title",
    ActionRow.of(TextInput.create(TextInputStyle.SHORT, "text_input_id", "This is a Text Input Field")));
```
<img width="455" alt="Képernyőfotó 2023-06-29 - 9 42 22" src="https://github.com/S3nS3IW00/JCommands/assets/22691959/78b18689-6ba8-497e-b86b-6d824d6e61e2">
