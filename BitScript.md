Qubit supports creating custom commands and keywords using BitScript, which is just Lua with some extra Discord features. Below is documentation on how to use it.

## Capabilities
BitScript is capable of high-level Discord API interaction, allowing for very comprehensive and extensive custom commands and additional functionality for your server. Here are just a few possibilities of what BitScript can do:

- Custom currency for your server
- Messaging system
- Warning-based automoderation
- Prompt and store information
- Give out roles
- Loop through data
- ...basically anything you want it to do that isn't completely outrageous

## Limitations

BitScript is heavily sandboxed. It does not allow metatables, any of the base libraries (besides math and table), or environment manipulation. If you see a need for one of these features, please contact me (voximity#9999).

BitScript also has an instruction limit to prevent infinite loops and tremendously complicated scripts. It is decently high for free and can be boosted even higher with Qubit Deluxe.

Almost every implemented method in BitScript interacts with some form of remote endpoint, be it Discord or Qubit's database. There is a limitation of 5 endpoint calls per execution. Some endpoints are worth more or less endpoint calls. If you need to send a lot of data in one call, use an embed or compact all of your data into one message.

Improper use of BitScript will have the feature permanently disabled for any servers you own.

***

# API Documentation
`boolean table.contains(table table, object obj)`: Checks if the table contains the object.

Objects are global and are read-only. Attempts to modify them will result in an error.

## Objects

### Custom variable object
#### Supported object types
- `string`
- `boolean`
- `number`
- `table`

Any other object types will error on attempt to serialize them in custom variables.

#### Methods
`object cvar.get(string name, string userId)`: Gets a custom variable based on its name and the parent user ID, like the ID of the user.

`void cvar.set(string name, object value, string userId)`: Sets a custom variable with supported object types as mentioned above.

`void cvar.unset(string name, string userId)`: Unsets a custom variable for this user, permanently removing it from the database.

`void cvar.unsetAll(string name)`: Unsets a custom variable from every user who has a value of it.

### Discord object
#### Methods
`void discord.reply(object obj)`: Sends a message to the script invoker channel.

`void discord.replyEmbed(string title, string description, table fields = {}, int color = nil)`: Sends a message containing an embed. The table of fields must be a table of field objects, that contain a `title` and `content` property each.

`string discord.prompt(string message)`: Prompts the user with the specified message. If the user does not respond, an error is thrown.

`void discord.send(object obj, string channel = nil)`: Sends a message with the specified content as `obj`. If no channel is specified, then the channel the invocation message was sent in will be used and serve the same purpose as `discord.reply`.

### Message object
#### Fields
`string discord.message.content`: The content of the message.

`string discord.message.args`: The arguments from the message invocation, if any. Usually blank.

#### Methods
`void discord.message.delete()`: Deletes the invoker's message.

`void discord.message.reply(object obj)`: Mirror of `discord.reply`.

`void discord.message.replyEmbed(string title, string description, table fields = {}, int color = nil)`: Mirror of `discord.replyEmbed`

### User object
#### Fields
`string discord.user.name`: The script invoker's username.

`string discord.user.nickname`: The script invoker's nickname, if any.

`string discord.user.discriminator`: The script invoker's 4-digit discriminator or DiscordTag.

`string discord.user.id`: The script invoker's ID.

`table discord.user.roles`: A table of role objects this user possesses.

`table discord.user.permissions`: A table of lowerCaseCamelCase permissions this user possesses, like `administrator` or `manageMessages`.

#### Methods
`void discord.user.kick()`: Kicks the script invoker from the server.

`void discord.user.giveRole(string role)`: Gives the user the specified role. Not case-sensitive and can be shortened name.

`void discord.user.takeRole(string role)`: Takes the specified role from the user.

`boolean discord.user.hasRole(string role)`: Whether or not the user has the specified role.

### Role object
#### Fields
`string name`: Name of the role.

`string id`: The role's snowflake ID.

`int position`: The position of the role. Can be used with `table.sort` like `table.sort(discord.user.roles, function(a, b) return a.position > b.position end)`