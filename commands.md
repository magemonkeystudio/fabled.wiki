Commands allow you to control various settings. All of our commands support tab complete. 

## Commands.yml
Within the commands.yml file located in `/plugins/proskillapi/commands.yml` you are able to alter the following:

| Type | Description |
| :---: | :---: |
| Name: | This is the name of the command. All commands start with `/class`, however you can also change `/class` to something else in this file. |
| Description | Short description of the command. This is also shown in `/class help` where applicable. |
| args | This is a placeholder and can be changed. |
| Sender | This determines if a command can be sent by player only, anyone or console only. See below for more info. |
| Enabled | Setting this to false would disable this command. |
| Cooldown | This would set a cooldown in seconds for this command before it can be used again by the same player. |
| Messages | These are the messages shown in chat. Not all commands have messages, however you can alter the messages that are available. |

**Note about `Sender`:**
* **PLAYER_ONLY**: Can only be executed by the player.
* **CONSOLE_ONLY**: Can only be executed in the console.
* **ANYONE**: Can be executed by player or console.

## Player Only Commands
These commands can only be sent by the player.
| Commands | Sender | Description |
|---|---|---|
| `/class acc accountId>` | PLAYER_ONLY | Changes the current active account for the player |
| `/class attr` | PLAYER_ONLY | Opens the menu to invest points in and view attributes |
| `/class bar` | PLAYER_ONLY | Toggles skill bar on/off (if enabled in the config) |
| `/class bind <skill>` | PLAYER_ONLY | Binds the skill to the player's held item if they have the skill unlocked |
| `/class cast <skill>` | PLAYER_ONLY | Causes the player to cast the skill if all conditions are met |
| `/class changeclass <player> <group> <class>` | PLAYER_ONLY | Changes the class of a player within the specified group to the target class. Levels remain the same. |
| `/class clearbind` | PLAYER_ONLY | Clears all bound skills the player has set |
| `/class combo <skill> <combo>` | PLAYER_ONLY | Sets the click combo for the skill |
| `/class customize` | PLAYER_ONLY | Opens an in-game editor for customizing all of the plugin's GUIs with options for pages, dimensions, positioning, which icons to include, etc.</br>Use tools.yml to create extra items for GUIs. |
| `/class options` | PLAYER_ONLY | Displays the available classes that the player can turn into |
| `/class profess <class>` | PLAYER_ONLY | Changes the player's class to the specified one unless they are not able to do so at the time |
| `/class refund` | PLAYER_ONLY | Refunds all spent skill points for the player |
| `/class reset` | PLAYER_ONLY | Resets the player's active account data, wiping all their professed classes |
| `/class skill` | PLAYER_ONLY | Opens the skill tree for the player if available |
| `/class switch <class>` | PLAYER_ONLY | Changes the active account of the player to be the account with the given class |
| `/class unbind` | PLAYER_ONLY | Removes any binds on the player's held item |
| `/class world <world>` | PLAYER_ONLY | Teleports the player to the given world |

## Player & Console Commands
These commands can be sent by the player or by the console.
| Commands | Sender | Description |
|---|---|---|
| `/class backup` | ANYONE | Saves all data from SQL database to the local files (requires SQL to be enabled, will fail if using invalid credentials) |
| `/class exp [player] <amount>` | ANYONE | Gives experience to yourself or a specified player |
| `/class info [player]` | ANYONE | Displays class information about yourself or a specified player |
| `/class level [player] <amount></span>` | ANYONE | Gives levels to yourself or a specified player |
| `/class list [player]` | ANYONE | Provides a list of the player's accounts along with what their main class and level is |
| `/class lore <lore>` | ANYONE | Adds a line of lore to the held item (mostly for testing purposes) |
| `/class mana [player] <amount>` | ANYONE | Gives yourself or a specified player mana that cannot exceed their max amount |
| `/class points [player] <amount>` | ANYONE | Gives a player skill points for all classes that accept command points |

## Console Only Commands
These commands can only be sent by the console.
| COMMANDS | USER | DESCRIPTION |
|---|---|---|
| `/class mobcast <mob.uuid> <skill>` | CONSOLE_ONLY | When using plugins like MythicMobs you can use this command to let the mob cast Proskillapi skills. |
| `/class forceaccount <player> <accountId>` | CONSOLE_ONLY | Sets the active account for a specified player |
| `/class forceattr <player> [attr] [amount]` | CONSOLE_ONLY | Resets all attributes for a specified player</br>Resets a specific attribute for a player if an attribute is specified</br>Gives a player attribute points if an attribute and an amount is specified. Supports negative numbers for subtracting attributes. |
| `/class forcecast <player> <skill> [level]` | CONSOLE_ONLY | Causes a player to cast a skill, ignoring any requirements to do so |
| `/class forceprofess <player> <class>` | CONSOLE_ONLY | Forces a player to try to profess as the specified class |
| `/class forcereset <player> [accountId]` | CONSOLE_ONLY | Forces a player to reset all of their progress on their current or specified account |
| `/class forceskill <player> <up/down/reset> <skill>` | CONSOLE_ONLY | "up" causes the skill to be upgraded</br>"down" causes the skill to be downgraded</br>"reset" causes the skill to be fully refunded |
