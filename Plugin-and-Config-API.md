The Geckarbot is a modular Bot. Each command and functionality is provided by plugins. Each plugin is loaded via the Plugin API. To manage configurations for plugins there's also a Config API to provide loading and saving different configurations for different plugins.

## Plugin API

We differ two types of plugins: Core plugins and regular plugins. Core plugins are allowed to provide functions for all plugins including the bot itself while regular plugins aren't. To do this, core plugins are loaded directly at program start while regular plugins are loaded after establishing the connection to the discord server.

### Provide and load a plugin

To provide a plugin, its module file has to be saved in the `plugins` directory. Inside the module, a own Cog class named `Plugin` must be defined with the following __init__ function:

```python
from discord.ext import commands

class Plugin(commands.Cog):
    def __init__(self, bot):
        self.bot = bot
        super(commands.Cog).__init__()
        bot.register(self)
```

The Plugin API creates the Cog instance and gives the bot instance to instantiate the Cog. The Cog must register itself on the Plugin API, Config API and the bots Cog list via `bot.register(self)`. During registering, the Config API loads its configuration.

More information about Cogs can be found at [discord.py Documentation](https://discordpy.readthedocs.io/en/latest/ext/commands/cogs.html#ext-commands-cogs).

### Core plugins

Core plugins are allowed to provide some extra features for other plugins and the bot itself. To provide this, the given feature has to be added to `bot.coredata` dictionary like:

```python
    def __init__(self, bot):
        self.bot = bot
        super(commands.Cog).__init__()
        bot.register(self)
        
        self.blacklist = Blacklist(self)
        bot.coredata['blacklist'] = self.blacklist
```

After registration the coreplugin functions can be accessed.
Note: You can't be sure, that a core plugin has features provided in `bot.coredata`. So check before accessing, if feature is available!

## Config API

The Config API provides configuration management for plugins. To access the Config API the plugin as to be registered via the Plugin API. Like mentioned before, during registration on the Plugin API, a plugin will also be registered on the Config API and its config will be loaded from its configuration file.

The configuration for a plugin is provided as a dictionary.

Each plugins cofiguration will be saved inside the config directory named after the plugins module name, like `config/plugins.pluginmodule.json`.

### Accessing Plugin config

The config API is stored in the module `conf` and can be access via the singleton class `Config()`. It provides following functions to access the plugin configuration:
- `get(plugin)`: Returns the configuration of the given plugin instance. If plugin is not registered, None will be returned.
- `save(plugin)`: Saves the configuration of the given plugin instance to json file. Returns if file was saved successfully or None if plugin is not registered.
- `load(plugin)`: Loads the configuration of the given plugin instance from json file. If errors occured during loading, False will be returned and the default config for the plugin will be loaded. If configuration is successfully loaded, True will be returned, and None if plugin is not registered.
- `load_all()`: Loads the configuration of all current registered plugins. If a configuration for a plugin can't be loaded, the plugins default configuration will be loaded. It's a function provided for core plugins, SO NEVER CALL IT FROM A REGULAR PLUGIN!

### Default configuration

If a plugin has no configuration json file or the json file can't be readed, a default configuration for the plugin will be loaded. Currently it's for all plugins an empty dictionary, so each plugin must handle a default configuration by itself, like:

```python
class Plugin(commands.Cog)
    def __init__(self, bot):
        ...
        self.load_def_config()

    def load_def_config(self):
        Config().get(self)['a'] = Config().get(self).get('a', {})

        Config().get(self)['a']['aa'] = Config().get(self)['a'].get('aa', "default aa")
        Config().get(self)['a']['ab'] = Config().get(self)['a'].get('aa', "default ab")
```

### Bot system configuration

The general bot system configuration is accessable via the `Config()` class. The general data is loaded from `config/geckarbot.json`:

```json
{
    "DISCORD_TOKEN": "",
    "SERVER_ID": 0,
    "CHAN_IDS": {
        "bot-interna": 0
    },
    "ROLE_IDS": {
        "admin": 0,
        "botmaster": 0
    },
    "DEBUG_MODE": "False",
    "DEBUG_WHITELIST": [ ]
}
```

- `DISCORD_TOKEN`: The bot token provided from Discord to connect with the bot
- `SERVER_ID`: The ID of the server to connect
- `CHAN_IDS`: The IDs for channels on the server
  - `bot-interna`: The channel for output error messages
- `ROLE_IDS`: The IDs for roles on the server
  - `admin`: The server admin role
  - `botmaster`: The role for (main) bot developer
- `DEBUG_MODE`: For debugging, if True print debug output like full exception trace to console instead of a shorter version to `bot-interna` channel
- `DEBUG_WHITELIST`: Only affected if `DEBUG_MODE` is True, provides a list of the IDs of the only users, the bot should react

The `CHAN_IDS` and `ROLE_IDS` dictionaries can extended to provide extra channel features for plugins. The `Config()` attributes to get the general system configuration are named like in the json file, so you can access the server id via `Config().SERVER_ID` for example.

For fast access to some special channel and role IDs, there are following additional attributes provided by `Config()`:
- `DEBUG_CHAN_ID`: Channel ID for channel `bot-interna`
- `ADMIN_ROLE_ID`: Role ID for role `admin`
- `BOTMASTER_ROLE_ID`: Role ID for role `botmaster`

### Tips, tricks and some notes

#### Fast access to plugin config

To fast access without typing `Config().get(self)['config_key']` every time to access the plugins configuration, you can create a function for it:

```python
    def conf_a(self):
        return Config().get(self)['a']
```

Don't create a instance attribute to save the configuration in it, it won't work. Well, technically yes, but the config API has no access to it and can't save the configuration.

#### PluginSlot class technical information

Each plugin configuration data is saved in a `conf.PluginSlot` instance. The `PluginSlot` is like a tuple to access the plugins instance, its module name and its config inside the Config API. During plugin registration, for every registered plugin a `PluginSlot` instance will be created and filled and saved in `Config().plugins` list.