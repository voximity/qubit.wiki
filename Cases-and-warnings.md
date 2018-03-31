# Cases
Cases are typical log messages with reasons.

A case is created for every ban, kick, or warn, despite of how it was executed. If Qubit cannot determine the user who created the case, then any user can specify the reason and moderator using a command.

## Case command
`\case [case] [reason]`

- **If no arguments are supplied...** the command will show how many cases exist on the server.
- **If the case ID is supplied...** the command will show the case embed in the channel the command was executed in.
- **If the case ID and reason is supplied...** the command will change the case's moderator and reason to the user who executed it.

# Warnings
Warnings are special cases that don't do anything but store an internal reminder that a user has done something wrong.

## Warn command
`\warn <user> [reason]`

- **If the user is specified but no reason is specified...** a new warning case will be created without a reason. You can set it using the above case command.
- **If the user and reason is specified...** a new warning case will be created with the reason passed.

TODO: Update this article showing how to get user warns