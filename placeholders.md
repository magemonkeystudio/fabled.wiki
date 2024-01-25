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