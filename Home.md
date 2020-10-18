**Welcome to the Geckarbot wiki and dev documentation!**

The most important at first: The [discord.py Documentation](https://discordpy.readthedocs.io/en/latest/) and Stackoverflow are your best friends!

### Some of currently available Plugins:
- [Bot Management](Commands#Bot-Management): Basic bot management features
- [Role Management](Role-Management-Plugin): Provides the bot role management and self-assignable roles via reactions
- [DSC Plugin](Commands#DSC): DSC related commands and data
- [Feedback Plugin](Commands#Feedback): Provides and saves bot feedback for the devs
- [Kwiss Plugin](Commands#Kwiss): Provides a Quiz
- [Misc Plugin](Commands#Misc): Miscellaneous commands
- [Number Guessing Plugin](Commands#Number-Guessing): Provides a number guessing game
- [Testing/Debug Plugin](Commands#TestingDebug): Some testing and debug commands

### For developer:
We have following branches:
- Release branch for all releases, the release tags are based on this branch
- Hotfixes can be created as own branch or (if they are small) directly commited into Release branch
- Development branch as common development branch for all developer
- Each developer can make own dev branches or feature branches
- Pull Requests for new features are made into Development branch
- Hotfixes must also be merged into Development branch
- Before a release, the current Development branch will be merged into the release branch

Before a Pull Request, made a rebase/merge based on the branch you want to merge into to your branch.

**After the Pull Request into Development branch is merged, please add the new features to the current upcoming release notes draft and update the documentation in the wiki!**

All commands must be compliant to the [Command Guidelines](Command-Guidelines).

- [Plugin and Data API](Plugin-and-Data-API): Basic usage of Plugin and Data API
- [Useful functions and information](Useful-functions-and-information): Some useful function and information for developing new bot features
- [Listeners](Listeners): Listeners for Reaction handling, Timer scheduling and DM handling
- [Ignoring](Ignoring-Subsystem): Ignoring Subsystem to block users, commands and commands for specific users
- [Presence Messages](User-defined-presence-messages): Manage status messages which are displayed in the user list
- [Help Command](Modify-the-help-command): Providing data for `!help` command

Note on our basic structure, that the bot provides a framework to create own plugins which are providing the bots features.

- Plugins are modular files that provide commands for the user. They are completely optional from a technical standpoint.
- Core plugins are modular files that rely on specific global states in the bot itself or modify the behaviour of all other plugins. They don't have to be optional.
- Utils are tools that don't require a global state management and can be used by plugins at will. Since plugins rely on them, they are not optional once implemented (and used).
- Subsystems are tools that require a global state management and can be used by plugins at will. They are not optional and their global state is handled by the bot itself.
