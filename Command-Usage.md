Commands are intended to be very easy for any user to use in Qubit. They take little knowledge to use and understand.

## Getting help
You can view help on a command using `\help command`, where `command` is the name of the command, an alias of the command, or an invocation of the command, like `\help Cat`, `\help cat`, or `\help \cat`.

## Invocation methods

### Inline mode
All commands can be run inline in one message. It may get long, but it is the fastest way, given you know the usage pattern described in the help command (see above).

### Interactive mode
The most user-friendly command invocation method would be the interactive mode. To enter interactive mode, simply run the command given no arguments, like `\announce`. Qubit will ask you localized questions, and you can respond in a certain time, and they will be entered in as if you used the inline mode.

***

# Examples
Below are a list of some examples of commands, ran both ways.

### `\announce`
![Announce command help](https://i.imgur.com/Q59Hu4z.png)
#### Inline
`\announce "Title of announcement" This is the body of the announcement.`
#### Interactive
![Announce command interactive mode demonstration](https://i.imgur.com/qCsJjHK.png)

### `\keyword add`
#### Inline
`\keyword add no-fuck "fuck you" {delete}don't say that, <mention>`
#### Interactive
![Keyword add command interactive mode demonstration](https://i.imgur.com/n3e4dOy.png)

***

# Argument types

## String
A string argument is a string of any length. It can be denoted inline with no quotations as a single word, or if you wish to specify a string with multiple spaces, use quotations, like `"this is my string"`.

## Short string
A short string argument is a string argument that can have no spaces, so don't use quotations unless you intentionally want them.

## Number
A number argument is quite literally a number. Specify any number, decimal or not, and Qubit will process the rest.

## Remaining
A remaining argument is a string argument that is placed at the end of a command's arguments, so no quotations are required regardless of spaces.

## User
A user argument is an argument that can be specified with a mention or a user's name. Qubit will find the user itself.