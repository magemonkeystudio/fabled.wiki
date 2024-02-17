Skill casting allows you to execute your skills. There are several options available for casting your skills by selecting a casting mode in the `/plugins/proskillapi/config.yml`

## Skill Targeting
When casting skills you will be casting them on other players or mobs. The `Targeting` section in the `/plugins/proskillapi/config.yml` file allows you to control what is targeted by skills.

When creating skills in the dynamic editor there are options to set your skills to target only enemies, passive mobs, etc. The following settings determine how monsters, passive mobs, players etc are affected by the targeting options.

| Target Type | Description |
| :---: | :---: |
| monsters-enemy by world | This is a whitelist of worlds where monsters (aggressive mobs) targeting options are defined. If you want to add worlds to this list you will need to uncomment these lines |
| monsters-enemy | If set to true all monsters would be an enemy of the player. If you have custom passive mobs that the player can attack (passive mobs are mobs that do not normally attack a player) set this to false. |
| passive-ally by world | This is a whitelist of worlds where passive mobs targeting options are defined. If you want to add worlds to this list you will need to uncomment these lines |
| passive-ally | If set to true all passive mobs would be an ally of the player. If you have custom passive mobs that the player can attack (passive mobs are mobs that do not normally attack a player) set this to true.  |
| player-ally by world | This is a whitelist of worlds where player's targeting options are defined. If you want to add worlds to this list you will need to uncomment these lines |
| player-ally | If set to true all players would be an ally of the player. If you have PVP on your server set this to false. |
| affect-npcs | If set to true, skills will hurt NPC's. |
| affect-armor-stands | If set to true, skills will hurt armor stands. |

## Casting Modes
Only 1 casting mode should be used at a time.
### Combos
With this casting mode skills are executed by using click combinations. Most skills cannot be cast until they are assigned! Skills are assigned by the player through the `/class skill` menu. If you are using the item binding cast mode, then skills are assigned directly to the item.

#### Combo Starters
Combos can be set to use combo starters, which requires a certain key to be pressed before you can start your combo. This prevents accidentally triggering your combos when you are not ready to trigger them. Combo starters are defined in the [dynamic editor](https://promcteam.github.io/proskillapi/) for each group. (Remember, groups are just a class that is defined in `/plugins/proskillapi/groups.yml`)
### Item
You can bind your skills to items. You do this by holding the item you want to bind the skill to and type `/class bind` and then a GUI menu will open that allows you to assign multiple skills to the item.
### Bars
The casting slot is set to a casting item and the item can be defined in the `/plugins/proskillapi/config.yml` file. While holding the item left clicking opens the hover bar. While in this casting mode particle previews are shown that shows where the skill will cast. 
### Combat
The casting slot becomes a toggle item. and the item can be defined in the `/plugins/proskillapi/config.yml` file. 
### Action Bar
This mode is enabled by default on fresh installs. The action bar casting mode allows skills to be cast from the action bar. Casting mode is enabled/disabled using the `F` key. Players can change this by modifying the swap key in their client. After entering casting mode click on the number key that corresponds to the skill you want to cast. 
### Title
The title casting mode allows skills to be cast from the title message. Casting mode is enabled/disabled using the `F` key. Players can change this by modifying the swap key in their client. After entering casting mode click on the number key that corresponds to the skill you want to cast.
### Subtitle
The sub title casting mode allows skills to be cast from the sub title message. Casting mode is enabled/disabled using the `F` key. Players can change this by modifying the swap key in their client. After entering casting mode click on the number key that corresponds to the skill you want to cast. 
### Chat
The chat casting mode allows skills to be cast from chat messages. Casting mode is enabled/disabled using the `F` key. Players can change this by modifying the swap key in their client. After entering casting mode click on the number key that corresponds to the skill you want to cast. 