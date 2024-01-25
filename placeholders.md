Placeholders allow you to display information about our plugin in lore and menus. Our placeholders are compatible with PlaceholderAPI.
## Default Placeholders
* These placeholders are for the players current/default group.
* These placeholders start with `%sapi_default_<variable>%`
## Player Placeholders
* These placeholders only work of the player has data in the chosen group.
* These placeholders start with `%sapi_player_<groupname>_<variable>%`
## Group Placeholders
* These placeholders display information about a group. (the player does not have to be in that group to view)
* These placeholders start with %sapi_group_<groupname>_<variable>%.
## ProSkillAPIParties placeholders
* where <pos> is the index of the player in a party, starting at 1.
* Allow other players in Placeholders
* You can add `_{sapiparty_uuid_<pos>}` at the end of ProSkillAPI's placholders.
```
'Default' and 'Player' placeholders can now have a "_<player_name>" or "_<player_uuid>" attached at the end, to parse the data for the corresponding player.
Also supports brackers ({}) for nested placeholders.

After mana and health for teammates can be obtained from ProSkillAPI's placeholders, for example:
%sapi_default_currentmana_{sapiparty_uuid_<pos>}%
```
### Global Placeholders
These placeholders display information about a party when using the ProSkillAPIParties plugin.
### Placeholders for players in a party
These placeholders display information about a party when using the ProSkillAPIParties plugin.
## Placeholder Examples
These are from popular plugins. 
* VentureChat: `{sap_default_currentlevel}`
* DeluxChat: `%sap_default_currentlevel%`
* ChatControlPlus: `{sap_group_human_children}`
* Maximvdw's ActionBar, Featherboard, etc: `{placeholderapi_sap_default_currentlevel}`
## Editor Placeholders
These placeholders can be used in the [Dynamic Editor](https://promcteam.github.io/proskillapi/).
| Placeholder     | Description                                                          |
|-----------------|----------------------------------------------------------------------|
| {attr:cooldown} | Displays the cooldown for the skill before it can be cast again      |
| {attr:mana}     | Displays the required amount of mana points needed to cast the skill |
| {attr:cost}     | Displays the current amount of skill points allocated to the skill   |
| {req:cost}      | Displays the required skill point cost to level up the skill         |
| {attr:level}    | Displays the current level of the skill                              |
| {req:level}     | Displays the required level for the skill                            |
| {level}/{max}   | Displays the skills level and max level                              |
| {type}          | Displays the "Type" from the skill details page                      |
| {name}          | Displays the "Name" from the skill details page                      |
| {skill_points}  | Displays the players available skill points                          |