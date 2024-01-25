Commands allow you to control various settings. All of our commands support tab complete. 

## Commands.yml
Within the commands.yml file located in `/plugins/proskillapi/commands.yml` you are able to alter the following:

| Type | Description |
| :---: | :---: |
| Name: | This is the name of the command. All commands start with `/class`, however you can also change `/class` to something else in this file.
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
| COMMANDS | USER | DESCRIPTION |
|---|---|---|
| /class acc <span style="color:#4f3e11"><accountId></span> | player | Changes the current active account for the player |
| /class ap <span style="color:#0e5c18">[player]</span> <span style="color:#4f3e11"><amount></span> | player/console | Gives attribute points to yourself or a specified player |
| /class attr | player | Opens the menu to invest points in and view attributes |
| /class backup | player/console | Saves all data from SQL database to the local files (requires SQL to be enabled, will fail if using invalid credentials) |
| /class bar | player | Toggles skill bar on/off (if enabled in the config) |
| /class bind <span style="color:#4f3e11"><skill></span> | player | Binds the skill to the player's held item if they have the skill unlocked |
| /class cast <span style="color:#4f3e11"><skill></span> | player | Causes the player to cast the skill if all conditions are met |
| /class mobcast <mob.uuid> <skill> | console | When using plugins like MythicMobs you can use this command to let the mob cast Proskillapi skills. |
| /class changeclass <span style="color:#4f3e11"><player></span> <span style="color:#4f3e11"><group></span> <span style="color:#4f3e11"><class></span> | player | Changes the class of a player within the specified group to the target class. Levels remain the same. |
| /class clearbind | player | Clears all bound skills the player has set |
| /class combo <span style="color:#4f3e11"><skill></span> <span style="color:#4f3e11"><combo></span> | player | Sets the click combo for the skill |
| /class customize | player | Opens an in-game editor for customizing all of the plugin's GUIs with options for pages, dimensions, positioning, which icons to include, etc.</br>Use tools.yml to create extra items for GUIs. |
| /class exp <span style="color:#0e5c18">[player]</span> <span style="color:#4f3e11"><amount></span> | player/console | Gives experience to yourself or a specified player |
| /class info <span style="color:#0e5c18">[player]</span> | player/console | Displays class information about yourself or a specified player |
| /class level <span style="color:#0e5c18">[player]</span> <span style="color:#4f3e11"><amount></span> | player/console | Gives levels to yourself or a specified player |
| /class list <span style="color:#0e5c18">[player]</span> | player/console | Provides a list of the player's accounts along with what their main class and level is |
| /class lore <span style="color:#4f3e11"><lore></span> | player/console | Adds a line of lore to the held item (mostly for testing purposes) |
| /class mana <span style="color:#0e5c18">[player]</span> <span style="color:#4f3e11"><amount></span> | player/console | Gives yourself or a specified player mana that cannot exceed their max amount |
| /class options | player | Displays the available classes that the player can turn into |
| /class points <span style="color:#0e5c18">[player]</span> <span style="color:#4f3e11"><amount></span> | player/console | Gives a player skill points for all classes that accept command points |
| /class profess <span style="color:#4f3e11"><class></span> | player | Changes the player's class to the specified one unless they are not able to do so at the time |
| /class refund | player | Refunds all spent skill points for the player |
| /class reload | player/console | Unloads all data then reloads it to apply config changes (VERY SLOW) |
| /class reset | player | Resets the player's active account data, wiping all their professed classes |
| /class skill | player | Opens the skill tree for the player if available |
| /class switch <span style="color:#4f3e11"><class></span> | player | Changes the active account of the player to be the account with the given class |
| /class unbind | player | Removes any binds on the player's held item |
| /class world <span style="color:#4f3e11"><world></span> | player | Teleports the player to the given world |
| /class forceaccount <span style="color:#4f3e11"><player></span> <span style="color:#4f3e11"><accountId></span> | console | Sets the active account for a specified player |
| /class forceattr <span style="color:#4f3e11"><player></span> <span style="color:#0e5c18">[attr]</span> <span style="color:#0e5c18">[amount]</span> | console | Resets all attributes for a specified player</br>Resets a specific attribute for a player if an attribute is specified</br>Gives a player attribute points if an attribute and an amount is specified |
| /class forcecast <span style="color:#4f3e11"><player></span> <span style="color:#4f3e11"><skill></span> <span style="color:#0e5c18">[level]</span> | console | Causes a player to cast a skill, ignoring any requirements to do so |
| /class forceprofess <span style="color:#4f3e11"><player></span> <span style="color:#4f3e11"><class></span> | console | Forces a player to try to profess as the specified class |
| /class forcereset <span style="color:#4f3e11"><player></span> <span style="color:#0e5c18">[accountId]</span> | console | Forces a player to reset all of their progress on their current or specified account |
| /class forceskill <span style="color:#4f3e11"><player></span> <span style="color:#4f3e11"><up/down/reset></span> <span style="color:#4f3e11"><skill></span> | console | "up" causes the skill to be upgraded</br>"down" causes the skill to be downgraded</br>"reset" causes the skill to be fully refunded |


## Player & Console Commands

## Console Only Commands