Placeholders allow you to display information about our plugin in lore and menus. Our placeholders are compatible with PlaceholderAPI.
## Default Placeholders
* These placeholders are for the players current/default group.
* These placeholders start with `%sapi_default_<variable>%`
| PLACEHOLDER                                                        | DESCRIPTION                                            |
|--------------------------------------------------------------------|--------------------------------------------------------|
| %sapi_default_currentlevel%                                        | The players current level.                             |
| %sapi_default_maxlevel%                                            | The players max level.                                 |
| %sapi_default_currentmaxmana%                                      | The players maximum mana.                              |
| %sapi_default_scurrentmaxmana%                                     | The players maximum mana formatted.                    |
| %sapi_default_currentmana%                                         | The players available mana.                            |
| %sapi_default_scurrentmana%                                        | The players available mana formatted.                  |
| %sapi_default_currentmaxhealth%                                    | The players maximum health.                            |
| %sapi_default_scurrentmaxhealth%                                   | The players maximum health formatted.                  |
| %sapi_default_currenthealth%                                       | The players available health.                          |
| %sapi_default_scurrenthealth%                                      | The players available health formatted.                |
| %sapi_default_currentmananame%                                     | The players current groups mana name.                  |
| %sapi_default_scurrentmananame%                                    | The players current groups mana name formatted.        |
| %sapi_default_currentgroupname%                                    | The players current group name.                        |
| %sapi_default_currentclassname% II The players current class name. |
| %sapi_default_currentavailableattributepoints%                     | The players available attribute points.                |
| %sapi_default_currentprefix%                                       | The players current groups prefix.                     |
| %sapi_default_scurrentprefix%                                      | The players current groups prefix formatted.           |
| %sapi_default_currentexp%                                          | The players exp.                                       |
| %sapi_default_scurrentexp%                                         | The players exp formatted.                             |
| %sapi_default_currentrequiredexp%                                  | The players required exp for the next level.           |
| %sapi_default_scurrentrequiredexp%                                 | The players required exp for the next level formatted. |
| %sapi_default_currentavailableskillpoints%                         | The players available skill points.                    |
| %sapi_default_skillpoints%                                         | The players max available skill points.                |
## Player Placeholders
* These placeholders only work of the player has data in the chosen group.
* These placeholders start with `%sapi_player_<groupname>_<variable>%`
| PLACEHOLDER                                         | DESCRIPTION                                                 |
|-----------------------------------------------------|-------------------------------------------------------------|
| %sapi_player_<groupname>_attribute:<attributename>% | How many points the player has in that attribute.           |
| %sapi_player_<groupname>_availableattributepoints%  | How many available attribute points the player has.         |
| %sapi_player_<groupname>_investedattributepoints%   | How many available attribute points the player has.         |
| %sapi_player_<group>_availableskillpoints%          | How many available skillpoints the player has.              |
| %sapi_player_<groupname>_mainclass%                 | The name of the group.                                      |
| %sapi_player_<groupname>_currentexp%                | The current exp of the player in that group.                |
| %sapi_player_<groupname>_requiredexp%               | The required exp of the player in that group.               |
| %sapi_player_<groupname>_scurrentexp%               | The current exp of the player in that group formatted       |
| %sapi_player_<groupname>_srequiredexp%              | The required exp of the player in that group formatted.     |
| %sapi_player_<groupname>_level%                     | The level of the player in that group.                      |
| %sapi_player_<groupname>_currentmana%               | The available mana of the player in that group.             |
| %sapi_player_<groupname>_maxmana%                   | The maximum mana of the player in that group.               |
| %sapi_player_<groupname>_scurrentmana%              | The available mana of the player in that group formatted.   |
| %sapi_player_<groupname>_smaxmana%                  | The available mana of the player in that group formatted.   |
| %sapi_player_<groupname>_scurrenthealth%            | The available health of the player in that group formatted. |
| %sapi_player_<groupname>_smaxhealth%                | The maximum health of the player in that group formatted.   |
| %sapi_player_<groupname>_skillevel:<skillname>%     | The players skill level of that skill in that group.        |
## Group Placeholders
* These placeholders display information about a group. (the player does not have to be in that group to view)
* These placeholders start with `%sapi_group_<groupname>_<variable>%`
| PLACEHOLDER                                    | DESCRIPTION                                                               |
|------------------------------------------------|---------------------------------------------------------------------------|
| %sapi_group_<groupname>_basehealth%            | The health at level 1 of this group.                                      |
| %sapi_group_<groupname>_sbasehealth%           | The health at level 1 of this group formatted.                            |
| %sapi_group_<groupname>_basemana%              | The mana at level 1 of this group.                                        |
| %sapi_group_<groupname>_sbasemana%             | The mana at level 1 of this group formatted.                              |
| %sapi_group_<groupname>_healthat:<level>%      | The health you would have at chosen level.                                |
| %sapi_group_<groupname>_shealthat:<level>%     | The health you would have at chosen level formatted.                      |
| %sapi_group_<groupname>_healthscale%           | How much health scales per level of this group.                           |
| %sapi_group_<groupname>_manaat:<level>%        | The mana you would have at chosen level.                                  |
| %sapi_group_<groupname>_smanaat:<level>%       | The mana you would have at chosen level formatted.                        |
| %sapi_group_<groupname>_mananame%              | The mana name for this group.                                             |
| %sapi_group_<groupname>_smananame%             | The mana name for this group formatted.                                   |
| %sapi_group_<groupname>_manaregen%             | The mana regen for this group.                                            |
| %sapi_group_<groupname>_manascale%             | How much mana scales per level of this group.                             |
| %sapi_group_<groupname>_maxlevel%              | The max level for this group.                                             |
| %sapi_group_<groupname>_parent%                | The parent group of this group. (Human > Blacksmith).                     |
| %sapi_group_<groupname>_prefix%                | The prefix for this group.                                                |
| %sapi_group_<groupname>_sprefix%               | The prefix for this group formatted.                                      |
| %sapi_group_<groupname>_requiredexpat:<level>% | The required exp you would need at the chosen level.                      |
| %sapi_group_<groupname>_children%              | Returns the children of this group as a list. [Human, Orc, Troll]         |
| %sapi_group_<groupname>_schildren%             | Returns the children of this group as formatted a list. Human, Orc, Troll |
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
| PLACEHOLDER                     | DESCRIPTION                                                     |
|---------------------------------|-----------------------------------------------------------------|
| %sapiparty_max_size%            | Displays the max party size.                                    |
| %sapiparty_invite_timeout%      | Displays the amount of time it takes for an invite to time out. |
| %sapiparty_exp_share_radius%    | Displays the share radius for receiving experience.             |
| %sapiparty_exp_member_modifier% | Displays the experience modifier for party members.             |
| %sapiparty_exp_level_modifier%  | Displays the the experience level modifier.                     |
| %sapiparty_item_share_radius%   | Displays the share radius for item distribution.                |
### Placeholders for players in a party
These placeholders display information about a party when using the ProSkillAPIParties plugin.
| PLACEHOLDER             | DESCRIPTION                                              |
|-------------------------|----------------------------------------------------------|
| %sapiparty_leader_name% | Displays the leader of the party.                        |
| %sapiparty_leader_uuid% | Displays the leader's UUID.                              |
| %sapiparty_size%        | Displays the party size.                                 |
| %sapiparty_name_<pos>%  | Displays the position of the player.                     |
| %sapiparty_uuid_<pos>%  | Displays the position of the player based on their UUID. |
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