Rulesets are comprehensive sets of rules that forbid or explicitly allow commands or entire categories to be ran depending on user, role, or channel. They can be used to disable commands in specific locations or can be used to forbid specific commands based on roles.

***

## Rules
A rule is one of many in a server's ruleset. It has two primary attributes: the effected command or category (mentioned later as the target), and the conditions. Rulesets are formatted as follows:

`[target:condition1,condition2,condition3,...]`

As you can see, they are surrounded by square brackets. Immediately inside them are two attributes split by a colon: the first being the target and the second being the comma-delimited list of conditions.

### The target
The target can be any of the following:

- A command name (like Cat)
- A command alias (like cat or kitty)
- A dollar sign followed by a category name (like $fun or $moderation)

### The conditions
Conditions are separated by commas. They can be any of the following:

- `rolename`: A role name, explicitly allows a role to use the target
- `!rolename`: A role name with an !, explicitly forbids a role from using the target
- `#channel`: A text channel, explicitly allows the target to be ran in the specified channel
- `!#channel`: A text channel with an !, explicitly forbids the target from being ran in the specified channel
- `!e`: An E with an !, represents not **!** **e**veryone, making it so that the target can't be ran unless the user has explicitly set permissions elsewhere in the condition list.
- `!#`: A # with an !, represents not **!** every channel **#**, making it so that the target can't be ran anywhere without explicit permission.

### Condition ordering
Conditions are ordered based on priority to give the best permissions for the target. They are as follows, from first checked to last checked (implying last checked has highest priority):

1. Is the target usable by everyone? (`!e`)
2. Is the target denied by any roles? (`!rolename`)
3. Is the target permitted for specific roles? (`rolename`)
4. Is the target usable in every channel? (`!#`)
5. Is the target denied by any channels? (`!#channel`)
6. Is the target allowed by any channels? (`#channel`)
7. Is the user running the target an administrator? Overrides all rulesets.

If no condition is matched when the user runs a command, the base command permissions are used. Otherwise, they are ignored.

***

## Examples
TODO lol