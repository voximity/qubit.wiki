# RULESET

## Description
A ruleset is a set of rules that the bot has to follow in terms of responding to commands in different channels. Rulesets are used to either restrict the bot from responding to certain commands in certain channels or permitting certain commands to be used in these channels. 

## Usage

### Adding rulesets
Adding a ruleset can be a little finicky because of its specific input but easy enough to learn.
The bot expects some information when you type `\rs add`. It expects to know what kind of commands you're talking about, if you want to permit or deny usage of those commands and lastly which channel you want this rule to count for.

Example 1: `\rs add [$fun:!#general` 
This setup will deny every command that is tagged "fun" to be used in the chat #general. It will deny usage because of the exclamation mark placed before the channel name.

