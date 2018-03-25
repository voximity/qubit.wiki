## Usage
You can set the join/leave message with `\notify join-message <message>` or `\notify leave-message <message>`.

## Keys
The join/leave message is replaced by specified keys. Each key looks like `<key>`, where `key` is the name of the key.

- `<name>`: The username of the joining user.
- `<mention>`: The mention of the joining user.
- `<server>`: The name of the server.
- `<members>`: The member count of the server, after join.