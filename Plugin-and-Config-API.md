The Geckarbot is a modular Bot. Each command and functionality is provided by plugins. Each plugin is loaded via the Plugin API. To manage configurations for plugins there's also a Config API to provide loading and saving different configurations for different plugins.

## Plugin API

We differ two types of plugins: Core plugins and regular plugins. Core plugins are allowed to provide functions for all plugins including the bot itself while regular plugins aren't. To do this, core plugins are loaded directly at program start while regular plugins are loaded after establishing the connection to the discord server.

### Provide and load a plugin

To provide a plugin, its module file has to be saved in the `plugins` directory. Inside the module, a class `Plugin` which inherits from `base.BasePlugin` must be defined with the following `__init__` function:

```python
from base import BasePlugin

class Plugin(BasePlugin, name="Testplugin"):

    def __init__(self, bot):
        super().__init__(bot)
        bot.register(self)
```

The `BasePlugin` class defines the Plugin class as a discord.py Cog which can define commands for the bot. It also inherits from `Configurable` which provides following attributes and functions:

- `self.bot`: The bot object which is needed for various discord.py functions.
- `self.can_reload`: Defines if the plugin config can be safely reloaded via the command `!reload <plugin>`. Defaults to false.
- `default_config(self)`: Provides a default configuration to the Config API if the plugins configuration can't be loaded. Returns an empty dictionary if not overwritten by the plugin.
- `get_lang(self)`: Can be used to provide a lang dictionary instead of a lang file, see [Language/Strings](#Languagestrings).

The `BasePlugin` class itself provides following function:

- `shutdown(self)`: It's called when the bot or the plugin is shutting down. If a plugin have cleanup things to do on shutdown, do it here. The function has to be a coroutine (async).

The Plugin API creates the neccessary instances and gives the bot instance to instantiate the Cog. The Plugin must register itself on the Plugin API, Config API and the bots Cog list via `bot.register(self)`. During registering, the Config API loads its configuration. The Plugins are loaded during the `on_ready()` event of the bot directly after connecting to the discord server.

If the Config API can't load the plugins config, the default configuration provided via `default_configuration()` will be used. It should return a dictionary with its default config, or if no default config should be provided, an empty dictionary.

More information about Cogs can be found at [discord.py Documentation](https://discordpy.readthedocs.io/en/latest/ext/commands/cogs.html#ext-commands-cogs).

### Core plugins

Core plugins are allowed to provide some extra features for other plugins and the bot itself. Other like normal plugins, core plugins will be loaded before the bot is connecting to the discord server. If some registration functions needs data which the bot can access after connecting to a server only, the registration can't be done directly in the `__init__()` function, but via the `on_ready()` event listeners:

```python
class Plugin(BasePlugin, name="Testplugin"):
    def __init__(self, bot):
        super().__init__(bot)
        bot.register(self)

        @bot.listen()
        async def on_ready():
            do_stuff()
```

## Subsystems

Subsystems are core features provided by the bot itself. To create a subsystem, the subsystem class must be inherit by `base.BaseSubsystem`, which also inherits all attributes and functions from `Configurable`:

```python
from base import BaseSubsystem

class Ignoring(BaseSubsystem):
    def __init__(self, bot):
        super().__init__(bot)
        Config().plugins.append(PluginSlot(self, True))
```

As shown, subsystems must append their `PluginSlot` instance byself to `Config().plugins` list to be managed via Config API. Note, that the `PluginSlot` instance for Subsystems must instantiated with `is_subsystems` is set to `True`.

Subsystems must also be added as attribute to the Geckarbot class like:
```python
class Geckarbot(commands.Bot):
    def __init__(self, *args, **kwargs):
        ...
        self.ignoring = ignoring.Ignoring(self)
```

## Config API

The Config API provides configuration, storage and language/string management for plugins, subsystems and every class which inherits from `base.Configurable` and is listed in `Config().plugins` list. To access the Config API the plugin has to be registered via the Plugin API. Like mentioned before, during registration on the Plugin API, a plugin will also be registered on the Config API and its config will be loaded from its configuration file.

The configuration for a plugin is provided as a dictionary.

Each plugins cofiguration will be saved inside the config directory named after the plugins module name, like `config/pluginmodule.json`.

### Accessing Plugin config

The config API is stored in the module `conf` and can be access via the singleton class `Config()`. It provides following functions to access the plugin configuration:
- `get(plugin)`: Returns the configuration of the given plugin instance. If plugin is not registered, None will be returned.
- `set(plugin, config)`: Sets the given configuration instance as configuration for the given plugin. Must be serializable to json!
- `save(plugin)`: Saves the configuration of the given plugin instance to json file. Returns if file was saved successfully or None if plugin is not registered.
- `load(plugin)`: Loads the configuration of the given plugin instance from json file. If errors occured during loading, False will be returned and the default config for the plugin will be loaded. If configuration is successfully loaded, True will be returned, and None if plugin is not registered.
- `load_all()`: Loads the configuration of all current registered plugins. If a configuration for a plugin can't be loaded, the plugins default configuration will be loaded. It's a function provided for core plugins, SO NEVER CALL IT FROM A REGULAR PLUGIN!

### Plugin storage

The Config API provides a storage access for plugins. The function `Config().storage_dir(plugin)` provides the storage directory for the given plugin to load additional resources. The resources has to be saved in a directory named `storage/<pluginname>/`.

Resources can be accessed like:

```python
file = discord.File(f"{Config().storage_dir(self)}/mimimi.mp3")
```

### Language/Strings

The Config API provides a language/string feature to get strings from a stringfile or string dictionary to output it for user in their language. The string file has to be provided in the storage directory of the plugin in a module named lang, like `storage/<pluginname>/lang.py`. The module must have a dictionary also named `lang` where the key is the 2-letter-code of the language. Each key needs also have the strings with its identifier and content:

```python
lang = {
    'en': {
        'kicker_title': "Kicker.de-Tabellenlinks",
        'nico_output' : "***{}  A U F S   M A U L !***   :right_facing_fist_tone1::cow:"
        }
    }
```

As you can see, you can use brakets to insert additional content like in the `str.format()` function. To access the language based string use `Config().lang(plugin, str_name, *args)`. The plugin instance is needed to get the plugins string file, in which will be searched for current system language, which is saved in `Config().LANGUAGE_CODE`. So it's possible to support multiple languages. If current system language is not found in the string file, the english (`en`) strings will be used. Inside the language the string with the identifier `str_name` will be returned with `*args` as `str.format()` arguments to insert, like:

```python
>> print(Config().lang(self, 'kicker_title'))
Kicker.de-Tabellenlinks
>> print(Config().lang(self, 'nico_output', "N I C O"))
***N I C O  A U F S   M A U L !***   :right_facing_fist_tone1::cow:
```

Instead of a string file a string dictionary can be provided. It must have the same structure as the string file, but the dictionary must not named `lang`. If a string dictionary has to be used for a plugin, it has to be returned via the plugins `get_lang()` function:

```python
lang = {
    'en': {
        'kicker_title': "Kicker.de-Tabellenlinks",
        'nico_output' : "***{}  A U F S   M A U L !***   :right_facing_fist_tone1::cow:"
        }
    }

class Plugin(BasePlugin)
    ...
    def get_lang(self):
        return lang
```

### Emoji collection

The Config API also provides a emoji collection for the letter based emojis and for success and error marks. It can be accessed via the `Config().EMOJI` dictionary. The success and error emojis also have aliases as `Config().CMDSUCCESS` and `Config().CMDERROR` for faster access likewise for reaction based command answers. Theres also a `Config().CMDNOCHANGE` fast access for an emoji if nothing changed during executing a command.

### Bot system configuration

The general bot system configuration is accessable via the `Config()` class. The general data is loaded from `config/geckarbot.json`:

```json
{
    "DISCORD_TOKEN": "",
    "SERVER_ID": 0,
    "CHAN_IDS": {
        "admin": 0,
        "bot-interna": 0,
        "announcements": 0,
        "music": 0
    },
    "ROLE_IDS": {
        "admin": 0,
        "botmaster": 0,
        "songmaster": 0
    },
    "DEBUG_MODE": false,
    "DEBUG_WHITELIST": [ ],
    "GOOGLE_API_KEY": "",
    "LANG": 'de"
}
```

### Necessary configuration keys

The following keys are neccessary to use the bot:
- `DISCORD_TOKEN`: The bot token provided from Discord to connect with the bot
- `SERVER_ID`: The ID of the server to connect
- `CHAN_IDS`: The IDs for channels on the server, important channels are:
  - `admin`: The channel for admin log messages
  - `bot-interna`: The channel for output error messages
- `ROLE_IDS`: The IDs for roles on the server, important roles are:
  - `admin`: The server admin role
  - `botmaster`: The role for (main) bot developer

The `CHAN_IDS` and `ROLE_IDS` dictionaries can extended to provide extra channel features for plugins. The `Config()` attributes to get the general system configuration are named like in the json file, so you can access the server id via `Config().SERVER_ID` for example.

For fast access to some special channel and role IDs, there are following additional attributes provided by `Config()`:
- `DEBUG_CHAN_ID`: Channel ID for channel `bot-interna`
- `ADMIN_ROLE_ID`: Role ID for role `admin`
- `BOTMASTER_ROLE_ID`: Role ID for role `botmaster`
- `FULL_ACCESS_ROLES`: List with role IDs for admin and botmaster

For debugging purposes there are following configuration keys:
- `DEBUG_MODE`: For debugging, if `true` print debug output like full exception trace to console instead of a shorter version to `bot-interna` channel
- `DEBUG_WHITELIST`: Only affected if `DEBUG_MODE` is `true`, provides a list of the IDs of the only users, the bot should react

### Additional configuration keys

Some plugins needs following roles or channel ids:
- DSC: `music` channel id and `songmaster` role id
- Role Management: `announcements` channel id

If a plugin or command needs direct access to one of Google's APIs, the `GOOGLE_API_KEY` is necessary. A Key can be created at [Googles Dev Console](https://console.developers.google.com/apis/credentials) and must have access to the needed APIs like Google Sheets API.

To change the bots output language (as far as supported) the `LANG` key can be used to set the 2-char language code like `en` or `de`.

## Tips, tricks and some notes

### Fast access to plugin config

To fast access without typing `Config().get(self)['config_key']` every time to access the plugins configuration, you can create a function for it:

```python
    def conf_a(self):
        return Config().get(self)['a']
```

Don't create a instance attribute to save the configuration in it, it won't work. Well, technically yes, but the config API has no access to it and can't save the configuration. If you want to handle a config object by yourself, don't forget to use `Config().set()` to save the data to the Config API!

The same also works for access to language/string file.

### PluginSlot class technical information

Each plugin configuration data is saved in a `conf.PluginSlot` instance. The `PluginSlot` is like a tuple to access the plugins instance, its module name and its config inside the Config API. During plugin registration, for every registered plugin a `PluginSlot` instance will be created and filled and saved in `Config().plugins` list.