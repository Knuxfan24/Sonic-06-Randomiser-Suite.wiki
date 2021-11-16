[[images/tab_general.png]]

When the Randomiser Suite is launched, the selected tab will always be the first, General tab. This tab is for configuring the basic settings for the randomiser to function.

***

### Mods Directory

This is the folder where your Sonic '06 Mods are stored, done on the assumption that you already have one from prior usage of the [Sonic '06 Mod Manager](https://github.com/Knuxfan24/Sonic-06-Mod-Manager).

### Game Executable

This is the game executable for your copy of Sonic ‘06. Depending on the platform you intend to use, this file should be named either `default.xex` (for Xbox 360) or `EBOOT.BIN` (for PlayStation 3). Like with the Mods Directory, this assumes you already have an extracted copy of the game for usage with the Sonic '06 Mod Manager, if not, then check out the [First Time Setup guide](https://github.com/Knuxfan24/Sonic-06-Mod-Manager/wiki/First-Time-Setup) for information on the Mod Manager.

### Randomisation Seed

This is the Seed that the Randomiser functions will use to base their selections on. On launch, a random number is picked for this, but it can be overridden with anything of the user's choice. Clicking the button on the right of the Seed Textbox will generate a new number.

The Randomisation Seed is also used to identify the created mod file for the Mod Manager.

### Wildcard

An option that, if enabled, will have the Randomiser choose the various randomisation options itself (except for some that are likely to frequently crash the game or cause massive performance hitches). The `Weight` value below this checkbox controls how likely the Wildcard is to enable an option.

***

The following buttons are present no matter which tab is selected, but are documented here due to their more generic nature.

### Documentation

Simply opens the home page of this Wiki.

### About

Displays a box showing the credits to the Randomiser.

### Save and Load Config

These two buttons do exactly what they say on the tin. Allowing the user to save or load a Configuration File to reuse previous settings. The load option can also load the Wildcard's log files, in case the user wishes to see what options it ended up enabling.

### Randomise

Begins the randomisation process. Progress is logged and presented to the user within the main window, disabling all other window interaction besides the `Documentation`, `About` and `Save Config` buttons.