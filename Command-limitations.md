Limitations are like white and blacklists. Every limitation can be specified as allowing or disallowing. If a limitation is not specified every case is allowed by default. Each limitation is an interface, so a command can be limited only when it implements the limitation. Limitations have an `entity` and a `permit` property which determines that the limitation permits something about the entity or denies. If one of the limitation permits something about the entity, then every other case will be denied (E.g.: When a command's usage is permitted for a user, it will be denied for every other user).

### User limitation
Command usage can be limited directly for users.
- Usage: [`UserLimitable#addUserLimitation​(UserLimitation)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/UserLimitable.html#addUserLimitation(me.s3ns3iw00.jcommands.limitation.type.UserLimitation))

### Role limitation
If this limitation is specified the command sending depends on that the sender has the role or not.
- Usage: [`RoleLimitable#addRoleLimitation(RoleLimitation)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/RoleLimitable.html#addRoleLimitation(me.s3ns3iw00.jcommands.limitation.type.RoleLimitation))

> User and role limitations can disable the command in private. When any of these limitations' `permit` property is set to `true`, it will disable the command in private. Otherwise if that property is set to `false`, the command will work in private but the limitation won't affect anyone. (It's a little bit weird, but Discord will rework the permission system ASAP)
> These limitations are built-in so they do not report an error in error listener anymore. If a user does not permitted to use the command, Discord simply disables it.
> ![Example](https://imgur.com/iHNG6v0.png)

### Channel and category limitation
If the command is should not to work in every channels and categories, then that can be limited with this.
- Category limitation: [`CategoryLimitable#addCategoryLimitation(CategoryLimitation)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/CategoryLimitable.html#addCategoryLimitation(me.s3ns3iw00.jcommands.limitation.type.CategoryLimitation))
- Channel limitation: [`ChannelLimitable#addChannelLimitation(ChannelLimitation)`](https://s3ns3iw00.github.io/JCommands/javadoc/me/s3ns3iw00/jcommands/limitation/type/ChannelLimitable.html#addChannelLimitation(me.s3ns3iw00.jcommands.limitation.type.ChannelLimitation))

## Example

Limit the command for the following aspects:
- Users must have admin role
```java
command.addRoleLimitation(RoleLimitation.with(SERVER_ID, true, ADMIN_ROLE));
```
- Can use only in the specified category
```java
command.addCategoryLimitation(CategoryLimitation.with(SERVER_ID, true, CHANNEL_CATEGORY));
```
- Except one channel of the category
```java
command.addChannelLimitation(ChannelLimitation.with(SERVER_ID, false, TEXT_CHANNEL));
```