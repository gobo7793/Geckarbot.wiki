# Full command reference
- [Bot Management](#Bot-Management)
- [Feedback Plugin](#Feedback)
- [DSC Plugin](#DSC)
- [Kwiss Plugin](#Kwis)
- [Misc Plugin](#Misc)
- [Number Guessing Plugin](#Number-Guessing)
- [Timer Plugin](#Timer)
- [Future releases](#Future-Releases)

## Bot Management
Commands provided from the bot management core plugin.

### General
- `about`: Prints the credits.
- `plugins`: List all current loaded plugins.
- `reload [plugin_name]`: Reloads the configuration of the given plugin, or if no plugin given, from all plugins. Can only be used by admin and botmaster role.

### Blacklist
Users on Blacklist can't use any bot provided features.
- `blacklist list`: Lists all users on the bot blacklist.
- `blacklist add <user>`: Adds the given user to the blacklist. Can only be used by admin and botmaster role.
- `blacklist del <user>`: Removes the given user from the blacklist.  Can only be used by admin and botmaster role.

### Disabling Commands
- `dislist`: List all disabled commands.
- `disable <command> [hours]`: Disables the given command in the channel in which the `!disable` cmd is used. If a positive amount of hours is given, the command will be automated reenabled after that time. Admins and botmasters only.
- `enable <command>`: Enables the given command in the channel in which the `!enable` cmd is used. Admins and botmasters only.

### Greylist
Users on Greylist can't use the setted commands or bot provided games.
- `greylist list`: Lists all users and their games on the bot greylist.
- `greylist add`: Adds a user or games to the greylist. If no game is given, all supported games will be added on the greylist for the user.
  - `greylist add <user> [game]`: Adds the given game or all games to users greylist. Can only be used by admin and botmaster role.
  - `greylist add [game]`: Adds the given game or all games to the greylist of the user who used the command.
- `greylist del`: Removes a user or games from the greylist. If no game is given, all supported games will be removed from the greylist for the user.
  - `greylist del <user> [game]`: Removes the given game or all games from users greylist. Can only be used by admin and botmaster role.
  - `greylist del [game]`: Removes the given game or all games from the greylist of the user who used the command.

### Version control
* `version` returns the current version the bot is running.
* `news` returns the latest release notes. This is not necessarily the version the bot is running.
* `update check` checks if there is a new version that the bot could be updated to.
* `update` updates the Bot to the newest version (if available). This includes a shutdown, so be careful. Admins and botmasters only.
* `replace` On !update, the bot asks for a confirmation. This is it.

## DSC
Provides management and information commands for DSC
- `dsc`: Base command, if no subcommand invoked, `dsc info` will be executed.
- `dsc info`: Returns base infos about current/next DSC. Displays host and registration file link, on voting phase also the Youtube playlist link. If phase ending date is in past, no date will be displayed.
- `dsc rules`: Returns the link to the DSC rules file.
- `dsc set host <user>`: Sets the host of current/next DSC to given user. Can only be used by songmaster, admin and botmaster role.
- `dsc set state <registration|voting>`: Sets the current DSC phase to registration or voting. Can only be used by songmaster, admin and botmaster role.
- `dsc set stateend <DD.MM.JJJJ> [HH:MM]`: Sets the end date for current phase. Must be a valid date and time. If no time is given, 23:59 will be used. Can only be used by songmaster, admin and botmaster role.
- `dsc set status [message]`: Sets a status message for additional informations. To remove give no message. Can only be used by songmaster, admin and botmaster role.
- `dsc set yt`: Sets the Youtube playlist link. Can only be used by songmaster, admin and botmaster role.

## Feedback
* `complain message` delivers a feedback `message`. The admins and botmasters can then read the accumulated feedback. The bot saves the feedback author, the message and a link to the message for context.
* `redact [del x]` returns the accumulated feedback. Use `del x` to delete feedback #x. Admins and Botmasters only.
## Bot Management
* `about`: Prints the credits.

## Kwiss
Starts a kwiss in the channel.
- `kwiss`: Starts a kwiss. Arguments (in any order) (omittable):
  - Method: What to do. Can be `start` (default), `stop`, `pause`, `resume`, `status` or `score`.
  - Amount of questions: Any integer (below the limit). Defines the length of the kwiss round.
  - Question database: Currently only `opentdb`.
  - Game mode: `race` or `points` (Currently only `race`). For explanations, see below.
  - Difficulty: `easy`, `medium` or `hard`
  - Category: Quiz category. Currently, only one category is supported. If omitted, depends on the channel in which the quiz takes place. Can be: `any`, `general`, `books`, `film`, `music`, `musical`/`theatre`, `tv`, `games`, `boardgames`, `science`/`nature`, `computers`, `math`, `mythology`, `sports`, `geography`, `history`, `politics`, `art`, `celebrities`, `animals`, `vehicles`, `comics`, `gadgets`, `anime`/`manga`, `cartoons`
- Examples: `!kwiss 20 start`, `!kwiss`, `!kwiss math`, `!kwiss 15 points hard`

### Rush mode
In `rush` (aka Winner takes it all), the first user who types in the correct answer wins the point of the round. At the end of the kwiss, the user who acquired the most points wins.

### Points mode
In `points`, the kwiss begins with a registration period where all participants have to register via `!kwiss register`.
In every round, every participant has to type his answer. In every round, every participant whose answer was correct gets a point.
At the end of the kwiss, the user who acquired the most points wins.

## Misc
Provides miscellaneous commands.
- `dice [NumberOfSides] [NumberOfDices]`: Rolls NumberOfDices dices with NumberOfSides sides and returns the result
- `geck`: Returns a picture of Treeckos
- `kicker`: Returns the kicker tables for Bundesliga, 2. Bundesliga, 3. Liga and Austrian Bundesliga.
- `liebe`: Returns a Youttube link to provide some love.
- `mimimi`: Provides a mp3 file that plays the sound of "mimimi"
- `mud`: Returns "kip!"
- `mudkip`: Returns a Youtube link to a Mudkip video.
- `nico`: Returns "***N I C O   A U F S   M A U L !***"
- `ping`: Returns "Pong!"

## Number Guessing
Starts a guessing game.
- `guess <number>`: Enters a guess.
- `guess start`: Starts a new single game with range from 1 to 100 if no channel game is active.
- `guess start [channel|single]`: Starts a new channel or single game with range from 1 to 100.
- `guess start [channel|single] [Range_From] [Range_To]`: Starts a new channel or single game with range from and to. Range needs to be all positive without 0.
- `guess stop`: Stops an active game.
- `guess status`: Shows the status of all currently active games.
- `guess status all`: Shows the status of all currently active games.
- `guess status channel`: Shows the status of a currently active channel game in that particular channel.
- `guess status channel all`: Shows the status of all currently active channel games.
- `guess status single`: Shows the status of a currently active single game of that particular user.
- `guess status single all`: Shows the status of all currently active single games.

Note: If a single game is active guesses will always count to that game, no matter if a channel game is active too. In order to participate in a channel game the single game needs to be finished first either through successfully finish guessing or stopping the game.

### Channel Games
For playing a round together it is possible to start a channel game in order to enable all members in that channel to enter a guess.

### Single Games
In this game mode guessing is only possible for one user.

## Timer
- `identify`: Get the name the bot is using to name you
- `remindme [x]`: Reminds the author in x seconds with a mention.


***


# Future Releases
Note: Commands listed here for future releases are not final. Subject to change.

## Role Management
- `!role <user> <add|del> <role>`: Adds or removes the role to or from users roles. Only usable for users with corresponding master role. Mods and Botmaster can add/remove all roles including roles which aren't in the role management.
- `!role add <role_name> [emoji_or_masterrole] [color]`: Creates a new role on the server with the given management data. If an emoji is given, the role will be self-assignable by the users via reaction in the role init message. If a master role is given, a user with the master role can add/remove the role via !role <user> add <role>. If the role already exists, it will be added to the role management with the given data. If role is already in the role management, the management data will be updated. As color a color name like 'blue' can be given or a hexcode like '#0000ff'. Mods and Botmaster only.
- `!role del <role>`: Deletes the role from the server and role management. Mods and Botmaster only.
- `!role request <role>`: Pings the roles corresponding master role, that the executing user requests the given role.
- `!role update [message_content]`: Updates the role management from server data and removes deleted roles from role management. If a message content is given, this message will be used for the role management init message text. Mods and Botmaster only.

## DSC
Updated commands:
- `dsc set date <DD.MM.JJJJ> [HH:MM]`: Sets the end date for current phase. Must be a valid date and time. If no time is given, 23:59 will be used. Can only be used by songmaster, admin and botmaster role.

## Timer
Updated commands:
- `remindme <x> [message]`: Reminds the author in x seconds. The duration can be set with trailing s for seconds, m for minutes or h for hours. Examples: 5s = 5 seconds, 5m = 5 minutes, 5h = 5 hours.