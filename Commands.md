# Full command reference

## Bot Management
Bot Management commands are native commands independent from the plugin API.

### General
- `reload`: Reloads the bot configuration from file. Can only be used by mod and botmaster role.
- `version`: Prints the current running bot version. Can only be used by mod and botmaster role.

### Blacklist
Users on Blacklist can't use any bot provided features.
- `blacklist list`: Lists all users on the bot blacklist.
- `blacklist add <user>`: Adds the given user to the blacklist. Can only be used by mod and botmaster role.
- `blacklist del <user>`: Removes the given user from the blacklist.  Can only be used by mod and botmaster role.

### Greylist
Users on Greylist can't use the setted commands or bot provided games.
- `greylist list`: Lists all users and their games on the bot greylist.
- `greylist add`: Adds a user or games to the greylist. If no game is given, all supported games will be added on the greylist for the user.
  - `greylist add <user> [game]`: Adds the given game or all games to users greylist. Can only be used by mod and botmaster role.
  - `greylist add [game]`: Adds the given game or all games to the greylist of the user who used the command.
- `greylist del`: Removes a user or games from the greylist. If no game is given, all supported games will be removed from the greylist for the user.
  - `greylist del <user> [game]`: Removes the given game or all games from users greylist. Can only be used by mod and botmaster role.
  - `greylist del [game]`: Removes the given game or all games from the greylist of the user who used the command.
