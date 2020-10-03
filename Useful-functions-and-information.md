## Logging
For logging, you gan use the Python built-in logger, which logs all to command line and daily log files per default. If you want to use logging or debug outputs to discord, you can use the logging functions in the `botutils.utils` module to log data to admin, debug (bot admin) or mod channels:

- `write_XXX_channel(bot, message: Union[str, discord.Embed])`: Writes the given message or embed directly to the channel.
- `log_to_XXX_channel_without_ctx(bot, **kwargs)`: Converts the given key-value-arguments into embed fields and writes it to the channel.
- `log_to_XXX_channel(context)`: Writes author name, timestamp, channel name and the message of the given command context as embed to the channel.

All data which will be sended using these functions will also be logged to command line and log file. The channel IDs will be setted in the [geckarbot.json](Plugin-and-Data-API#bot-system-configuration) config file. Note that the message or embeds will be sended to the discord channels only if `bot.DEBUG_MODE` is `False` and the channel IDs are a valid ID for the server!

