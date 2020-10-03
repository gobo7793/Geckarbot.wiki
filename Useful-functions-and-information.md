## Logging
For logging, you gan use the Python built-in logger, which logs all to command line and daily log files per default. If you want to use logging or debug outputs to discord, you can use the logging functions in the `botutils.utils` module to log data to admin, debug (bot admin) or mod channels:

- `write_XXX_channel(bot, message: Union[str, discord.Embed])`: Writes the given message or embed directly to the channel.
- `log_to_XXX_channel_without_ctx(bot, **kwargs)`: Converts the given key-value-arguments into embed fields and writes it to the channel.
- `log_to_XXX_channel(context)`: Writes author name, timestamp, channel name and the message of the given command context as embed to the channel.

All data which will be sended using these functions will also be logged to command line and log file. The channel IDs will be setted in the [geckarbot.json](Plugin-and-Data-API#bot-system-configuration) config file. Note that the message or embeds will be sended to the discord channels only if `bot.DEBUG_MODE` is `False` and the channel IDs are a valid ID for the server!

## General and misc information
### Register discord.py events
Always use `@commands.Cog.listener()` in plugins to register event listener!
If you use `@bot.listen()` it will cause trouble on managing plugins like on errors during loading a plugin.
If you use `@bot.event()` it will overwrites the bot events which can cause problems that commands are prevented from being executed.

### [Current embed limits](https://discordjs.guide/popular-topics/embeds.html#notes)
- Embed titles are limited to 256 characters
- Embed descriptions are limited to 2048 characters
- There can be up to 25 fields
- A field's name is limited to 256 characters and its value to 1024 characters
- The footer text is limited to 2048 characters
- The author name is limited to 256 characters
- In addition, the sum of all characters in an embed structure must not exceed 6000 characters
- A bot can have 1 embed per message
- A webhook can have 10 embeds per message

### [Mention and custom emoji format](https://www.reddit.com/r/discordapp/comments/bqmw4k/how_to_mention_voice_channel/)
- User: `<!@ID>` or `<@ID>`
- Channel: `<#ID>`
- Roles: `<@&ID>`
- Custom emojis: `<:name:ID>`
- Animated custom emojis: `<a:name:ID>`
The emoji ID can also be get using `!getemojiid <emoji>` command from debugger plugin (in format `:name:ID`)

## Howtos
### Change version tag commit
1. `git push origin :refs/tags/TAGNAME` deletes the remote tag
2. `git tag TAGNAME -f` overwrites the local tag
3. `git push origin refs/tags/TAGNAME` pushing the new tag
4. Republish the GitHub release, which was resetted to draft

### Create a Google service account
Short:
1. Go to [Googles Dev Console](https://console.developers.google.com/apis/credentials)
2. Create a project
3. Activate Drive and Sheets API
4. Go to credentials
5. Create Service Account
6. Download and save credential json file as `config/google_service_account.json`

Full: https://medium.com/@denisluiz/python-with-google-sheets-service-account-step-by-step-8f74c26ed28e