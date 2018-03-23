BitLang is a simple and easy-to-use "language" to help create custom commands and keywords within Qubit. Most important administrative actions are available through the language. It aims to help users build robust custom features for their server without the need of programming experience.

# Composition
BitLang strings are formed very simply. They are formed through two types of blocks: variable blocks, and command blocks. Everything not in a block will be sent when the action is called.

## Blocks
Regardless of type, all blocks are structured the same. Typically, blocks are formatted like `{command args}`. The type of brace on the block will change with type.

### Variable blocks
Variable blocks are blocks that are formatted like `<var args>`. They replace parts of the BitLang string with dynamically queried information, like name, mention, server name, arguments, etc.

### Command blocks
Command blocks are blocks that are formatted like `{command args}`. They are removed from the BitLang string and commit actions based on their command, given the args if necessary.

***

# List of blocks
Below is a list of the currently implemented blocks of both types.

## Variable blocks
- `<args>`: The arguments of the command. Blank if none were specified.
- `<content>`: The content of the sent message.
- `<group num>`: The Regex capture group of the specified number, if the matching command/keyword used Regex.
- `<random a;b;c>`: Chooses a random between a, b, and c. Not restricted to 3; just make each choice delimited by a semicolon. No space necessary.
- `<username>`: The username of the user who triggered the keyword/command.
- `<mention>`: The mention of the user who triggered the keyword/command.

## Command blocks
- `{delete}`: Deletes the message that triggered the command/keyword.
- `{ban}`: Bans the user that triggered the command/keyword.
- `{kick}`: Kicks the user that triggered the command/keyword.
- `{dm content}`: Direct messages the user who triggered the command/keyword with the given content.
- `{give role}`: Gives the user who triggered the command/keyword the role specified. Do not mention; simply specify the role name. Case insensitive.
- `{take role}`: Takes a role from the user who triggered the command/keyword. Do not mention the role; simply specify the role name. Case insensitive.

### Development
More BitLang blocks are being added as the time comes. If you have an important block you'd like to see added, join the [support server](https://discord.io/qubit) and let us know.

***

# Examples
- `{delete}{dm Please don't use that word again.}Hey! Don't say that.`: deletes the message, DMs some informative content and returns with a user-set message.
- `<mention>, you asked "<args>". The magic 8-ball says: <random Yes!;No.;Maybe?;Probably.;Probably not.>`: ![Showcases the script.](https://i.imgur.com/DrvGovy.png)
- `{kick}I've kicked <username> because they made me frustrated. Ugh!`: kicks the user who triggered the script and informs the server of their wrongdoings.
- `{delete}{give Agreed with rules}{dm You have agreed with the rules, so you have been given permission to speak in the server.}`: deletes, gives the user the `Agreed with rules` role, and lets them know they have it.