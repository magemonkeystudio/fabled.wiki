> [!NOTE]
> For a direct list of legacy placeholders and their new counterparts, see [Legacy Placeholders](https://github.com/magemonkeystudio/fabled/wiki/Placeholder-Rework#legacy-placeholders)

# Overview

Placeholders enable you to showcase details about our plugin within lore, menus and huds. All placeholders, except the dynamic editor ones, will seamlessly integrate with PlaceholderAPI and can be used anywhere in which it is supported.

Some important things to know:

- [_group] is optional and if left out, the Placeholder will default to the main-class-group in config.yml.
- [_attribute] is optional and if left out, the Placeholder will default to all attributes if applicable.
- [f] is optional and will change the result to be formatted for GUI displays, etc. For example, including [f] where viable will remove color codes, use an integer, or make a nice list.
- All other Placeholder fill-ins are mandatory and failure to include them may cause unexpected results.

## Class
These placeholders contain information related to a player's class and leveling. They can be used to get information regarding specific groups, etc.
```yaml
* %fabled_level[_group]%
    - Result: Player's current class level.
    - Default Value: "0"
* %fabled_maxlevel[_group]%
    - Result: Player's current class maximum level.
    - Default Value: "0"
* %fabled_totallevel% 
    - Result: Player's combined level of all groups.
    - Default Value: "0"
* %fabled_totalmaxlevel%
    - Result: Player's maximum combined level of all groups.
    - Default Value: "0"
* %fabled_[f]prefix[_group]%
    - Result: Player's class prefix.
    - Default Value: ""
    - Formatted: Removes Color Code
* %fabled_[f]class[_group]%
    - Result: Player's current class name.
    - Default Value: ""
    - Formatted: Removes Color Code
* %fabled_group%
    - Result: Player's group of their main class.
    - Default Value: ""
* %fabled_parent[_group]%
    - Result: Player's parent of their class.
    - Default Value: ""
* %fabled_[f]children[_group]%
    - Result: Player's children of their class.
    - Default Value: "[]"
    - Formatted: Removes Brackets
```
## Health
These placeholders contain information related to a player's health. They can be used to get information regarding specific groups, etc.
```yaml
* %fabled_[f]health%
    - Result: Player's current health.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]maxhealth%
    - Result: Player's current max health.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]basehealth[_group]%
    - Result: Player's current base health of their class.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]healthat_[level][_group]%
    - Result: Player's health at the specified level of their class.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_healthscale[_group]%
    - Result: Player's amount of health that increases per level.
    - Default Value: "0.0"
```

## Mana
These placeholders contain information related to a player's mana. They can be used to get information regarding specific groups, etc.
```yaml
* %fabled_[f]mana%
    - Result: Player's current mana.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]maxmana%
    - Result: Player's current max mana.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]mananame%
    - Result: Player's current mana name.
    - Default Value: ""
    - Formatted: Removes Color Code
* %fabled_[f]basemana[_group]%
    - Result: Player's current base mana of their class.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]manaregen[_group]%
    - Result: Player's current mana regeneration rate.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]manaat_[level][_group]%
    - Result: Player's mana at the specified level of their class.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_manascale[_group]%
    - Result: Player's amount of mana that increases per level.
    - Default Value: "0.0"
```
## Leveling
These placeholders contain information related to a player's leveling. They can be used to get information regarding specific groups, etc.
```yaml
* %fabled_attribute[_attribute]%
    - Result: Player's points invested in an attribute. If no attribute is specified, all invested points are shown instead.
    - Default Value: "0"
* %fabled_attributepoints%
    - Result: Player's unspent attribute points.
    - Default Value: "0"
* %fabled_[f]currentexp[_group]%
    - Result: Player's current experience points for their class.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_requiredexp[_group]%
    - Result: Player's required experience points for their next class level.
    - Default Value: "0"
* %fabled_requiredexpat_[level][_group]%
    - Result: Player's required experience points for the specified class level.
    - Default Value: "0"
* %fabled_skillpoints[_group]%
    - Result: Player's skill points.
    - Default Value: "0"
* %fabled_maxskillpoints%
```
## Accounts
These placeholders contain information related to a player's accounts. They can be used to get information regarding specific groups, etc.
```yaml
* %fabled_accounts%
    - Result: The number of accounts a player currently has.
* %fabled_accountlimit%
    - Result: The maximum number of accounts a player can have.
* %fabled_currentaccount%
    - Result: The current account the player is using.
* %fabled_accountinfo_[id]_[Fabled Placeholder]%
    - Result: Returns the specified Fabled Placeholder for a given account ID.
    - Usage: %fabled_accountinfo_1_class% will return the class name for the account with an ID of 1.
```
## Variables
These placeholders contain information related to Flags and Variables. They can be used to get additional information for Players.
```yaml
* %fabled_flag_[flagname]%
    - Result: Whether the specified flag is set or not.
    - Default Value: "false"
* %fabled_flagleft_[flagname]%
    - Result: Remaining time that the specified flag is set for.
    - Default Value: "0"
* %fabled_[f]value_[valuename]%
    - Result: Value stores for the specified value.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
```
## Skill
These placeholders contain information regarding player skills. Specific Placeholders can only be used when using the "ACTION_BAR" mode in config.yml.
```yaml
* %fabled_skilllevel_[skillname]%
    - Result: Current level of the specified skill.
    - Default Value: "0"
* %fabled_skillmaxlevel_[skillname]%
    - Result: Maximum level of the specified skill.
    - Default Value: "0"
* %fabled_skillrequiredlevel_[skillname]%
    - Result: The required class level to be able to unlock the specified skill.
    - Default Value: "0"
* %fabled_skilltype_[skillname]%
    - Result: Defined type of the specified skill.
    - Default Value: ""
* %fabled_skillcost_[skillname]%
    - Result: Number of skill points needed to upgrade the specified skill.
    - Default Value: "0"
* %fabled_[f]skillmanacost_[skillname]%
    - Result: Mana cost of the specified skill.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]skillcooldown_[skillname]%
    - Result: Cooldown of the specified skill.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_skillcooldownleft_[skillname]%
    - Result: Remaining cooldown of the specified skill.
    - Default Value: "0"
* %fabled_[f]skillmessage_[skillname]%
    - Result: The cast message of the specified skill.
    - Default Value: ""
    - Formatted: Removes Color Code
* %fabled_skillmodeldata_[skillname]%
    - Result: The model data of the specified skill.
    - Default Value: "0"
* %fabled_[f]skills%
    - Result: Returns an alphabetized list of all the skills the player can level.
    - Default Value: "[]"
    - Formatted: Removes Brackets
* %fabled_skillsname_[slot]%
    - Result: Returns the name of the skill at the specified index that the player can level. Starts at 1 and has no upper bound.
    - Default Value: ""
* %fabled_skillsinfo_[slot]_[Fabled Skill Placeholder]%
    - Result: Returns information of the skill at the specified index that the player currently owns. Starts at 1 and has no upper bound.
    - Usage: %fabled_skillinfo_1_skillmanacost% will return the mana cost for the first skill in the Skill List.
* %fabled_casting%
    - Result: Whether the player currently has their skill casting visible or not. Can only be used with the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
    - Default Value: "false"
* %fabled_castingname_[slot]%
    - Result: Returns the name of the skill for a given slot ID (1-8). Can only be used with the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
    - Default Value: ""
* %fabled_castinginfo_[slot]_[Fabled Skill Placeholder]%
    - Result: Returns the specified Skill Placeholder for a given slot ID (1-8). Can only be used with the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
    - Usage: %fabled_castinginfo_1_skillmanacost% will return the mana cost for the skill in slot 1.
```
## Dynamic Editor Placeholders

The following placeholders can only be used in our Dynamic Editor, they cannot be used with PAPI supported plugins.
```yaml
* {attr:cooldown}
   - Result: Displays the cooldown for the skill before it can be cast again.
* {attr:mana} 
   - Result: Displays the required amount of mana points needed to cast the skill.
* {attr:cost}
   - Result: Displays the current amount of skill points allocated to the skill.
* {req:cost}
   - Result: Displays the required skill point cost to level up the skill.
* {attr:level} 
   - Result: Displays the current level of the skill.
* {req:level} 
   - Result: Displays the required level for the skill.
* {level}/{max}
   - Result: Displays the skill’s current level and maximum level.
* {type} 
   - Result: Displays the “Type” from the skill details page.
* {name} 
   - Result: Displays the “Name” from the skill details page.
* {skill_points} 
   - Result: Displays the player’s available skill points.
```

## Legacy Placeholders
The following placeholders are marked for removal and not recommended for usage. Here you will be able to find their old usage as well as the new Placeholder that has replaced them.

### Default
```yaml
* %fabled_default_currentlevel% 
   - Result: Player’s current level
   - New Placeholder: %fabled_level%
* %fabled_default_maxlevel% 
   - Result: Player’s maximum level
   - New Placeholder: %fabled_maxlevel%
* %fabled_default_currentmaxmana% 
   - Result: Player’s maximum mana
   - New Placeholder: %fabled_maxmana%
* %fabled_default_scurrentmaxmana% 
   - Result: Player’s maximum mana formatted
   - New Placeholder: %fabled_fmaxmana%
* %fabled_default_currentmana% 
   - Result: Player’s available mana
   - New Placeholder: %fabled_mana%
* %fabled_default_scurrentmana% 
   - Result: Player’s available mana formatted
   - New Placeholder: %fabled_fmana%
* %fabled_default_currentmaxhealth% 
   - Result: Player’s maximum health
   - New Placeholder: %fabled_maxhealth%
* %fabled_default_scurrentmaxhealth% 
   - Result: Player’s maximum health formatted
   - New Placeholder: %fabled_fmaxhealth%
* %fabled_default_currenthealth% 
   - Result: Player’s available health
   - New Placeholder: %fabled_health%
* %fabled_default_scurrenthealth% 
   - Result: Player’s available health formatted
   - New Placeholder: %fabled_fhealth%
* %fabled_default_currentmananame% 
   - Result: Player’s current group’s mana name
   - New Placeholder: %fabled_mananame%
* %fabled_default_scurrentmananame% 
   - Result: Player’s current group’s mana name formatted
   - New Placeholder: %fabled_fmananame%
* %fabled_default_currentgroupname% 
   - Result: Player’s current group name
   - New Placeholder: %fabled_group%
* %fabled_default_currentclassname% 
   - Result: Player’s current class name
   - New Placeholder: %fabled_class%
* %fabled_default_currentavailableattributepoints% 
   - Result: Player’s available attribute points
   - New Placeholder: %fabled_attributepoints%
* %fabled_default_currentprefix% 
   - Result: Player’s current group’s prefix
   - New Placeholder: %fabled_prefix%
* %fabled_default_scurrentprefix% 
   - Result: Player’s current group’s prefix formatted
   - New Placeholder: %fabled_fprefix%
* %fabled_default_currentexp% 
   - Result: Player’s experience points (exp)
   - New Placeholder: %fabled_currentexp%
* %fabled_default_scurrentexp% 
   - Result: Player’s experience points (exp) formatted
   - New Placeholder: %fabled_fcurrentexp%
* %fabled_default_currentrequiredexp% 
   - Result: Player’s required experience points for the next level
   - New Placeholder: %fabled_requiredexp%
* %fabled_default_scurrentrequiredexp% 
   - Result: Player’s required experience points for the next level formatted
   - New Placeholder: %fabled_requiredexp%
* %fabled_default_currentavailableskillpoints% 
   - Result: Player’s available skill points
   - New Placeholder: %fabled_skillpoints%
```
### Player
```yaml
* %fabled_player_[group]_attribute:[attributename]% 
   - Result: Indicates how many points the player has in the specified attribute within the group.
   - New Placeholder: %fabled_attribute[_attribute]%
* %fabled_player_[group]_availableattributepoints% 
   - Result: Shows the number of available attribute points the player has within the group.
   - New Placeholder: %fabled_attributepoints%
* %fabled_player_[group]_investedattributepoints% 
   - Result: Specifies the number of invested attribute points the player has within the group.
   - New Placeholder: %fabled_attribute%
* %fabled_player_[group]_availableskillpoints% 
   - Result: Displays the available skill points the player has within the group.
   - New Placeholder: %fabled_skillpoints[_group]%
* %fabled_player_[group]_mainclass% 
   - Result: Provides the name of the group for the player.
   - New Placeholder: %fabled_class[_group]%
* %fabled_player_[group]_currentexp% 
   - Result: Represents the current experience points of the player within the group.
   - New Placeholder: %fabled_currentexp[_group]%
* %fabled_player_[group]_scurrentexp% 
   - Result: Displays the current experience points of the player within the group in a formatted manner.
   - New Placeholder: %fabled_fcurrentexp[_group]%
* %fabled_player_[group]_requiredexp% 
   - Result: Represents the required experience points for the player within the group.
   - New Placeholder: %fabled_requiresexp[_group]%
* %fabled_player_[group]_srequiredexp% 
   - Result: Displays the required experience points of the player within the group in a formatted manner.
   - New Placeholder: %fabled_requiredexp[_group]%
* %fabled_player_[group]_level% 
   - Result: Indicates the level of the player within the group.
   - New Placeholder: %fabled_level[_group]%
* %fabled_player_[group]_currenthealth% 
   - Result: Displays the available health of the player within the group.
   - New Placeholder: %fabled_health%
* %fabled_player_[group]_scurrenthealth% 
   - Result: Displays the available health of the player within the group in a formatted manner.
   - New Placeholder: %fabled_fhealth%
* %fabled_player_[group]_maxhealth% 
   - Result: Displays the maximum health of the player within the group.
   - New Placeholder: %fabled_maxhealth%
* %fabled_player_[group]_smaxhealth% 
   - Result: Displays the maximum health of the player within the group in a formatted manner.
   - New Placeholder: %fabled_fmaxhealth%
* %fabled_player_[group]_currentmana% 
   - Result: Represents the available mana of the player within the group.
   - New Placeholder: %fabled_mana%
* %fabled_player_[group]_scurrentmana% 
   - Result: Displays the available mana of the player within the group in a formatted manner.
   - New Placeholder: %fabled_fmana%
* %fabled_player_[group]_maxmana% 
   - Result: Represents the maximum mana of the player within the group.
   - New Placeholder: %fabled_maxmana%
* %fabled_player_[group]_smaxmana% 
   - Result: Displays the maximum mana of the player within the group in a formatted manner.
   - New Placeholder: %fabled_fmaxmana%
* %fabled_player_[group]_skillevel:[skillname]% 
   - Result: Indicates the skill level of the player for the specified skill within the group.
   - New Placeholder: %fabled_skilllevel_[skillname]%
```
### Group
```yaml
* %fabled_group_[group]_basehealth% 
   - Result: The health at level 1 of this group.
   - New Placeholder: %fabled_basehealth[_group]%
* %fabled_group_[group]_sbasehealth% 
   - Result: The health at level 1 of this group, formatted.
   - New Placeholder: %fabled_fbasehealth[_group]
* %fabled_group_[group]_basemana% 
   - Result: The mana at level 1 of this group.
   - New Placeholder: %fabled_basemana[_group]%
* %fabled_group_[group]_sbasemana% 
   - Result: The mana at level 1 of this group, formatted.
   - New Placeholder: %fabled_sbasemana[_group]%
* %fabled_group_[group]_healthat:[level]% 
   - Result: The health the player would have at the chosen level.
   - New Placeholder: %fabled_healthat_[level][_group]
* %fabled_group_[group]_shealthat:[level]% 
   - Result: The health the player would have at the chosen level, formatted.
   - New Placeholder: %fabled_fhealthat_[level][_group]
* %fabled_group_[group]_healthscale% 
   - Result: How much health scales per level of this group.
   - New Placeholder: %fabled_healthscale[_group]
* %fabled_group_[group]_manaat:[level]% 
   - Result: The mana the player would have at the chosen level.
   - New Placeholder: %fabled_manaat_[level][_group]
* %fabled_group_[group]_smanaat:[level]% 
   - Result: The mana the player would have at the chosen level, formatted.
   - New Placeholder: %fabled_fmanaat_[level][_group]
* %fabled_group_[groupname]_mananame% 
   - Result: The mana name for this group.
   - New Placeholder: %fabled_mananame[_group]
* %fabled_group_[group]_smananame% 
   - Result: The mana name for this group, formatted.
   - New Placeholder: %fabled_fmananame[_group]%
* %fabled_group_[group]_manaregen% 
   - Result: The mana regen for this group.
   - New Placeholder: %fabled_manaregen[_group]%
* %fabled_group_[group]_manascale% 
   - Result: How much mana scales per level of this group.
   - New Placeholder: %fabled_manascale[_group]%
* %fabled_group_[group]_maxlevel% 
   - Result: The max level for this group.
   - New Placeholder: %fabled_maxlevel[_group]%
* %fabled_group_[group]_parent% 
   - Result: The parent group of this group. (Example: Human ] Blacksmith).
   - New Placeholder: %fabled_parent[_group]%
* %fabled_group_[group]_prefix% 
   - Result: The prefix for this group.
   - New Placeholder: %fabled_prefix[_group]%
* %fabled_group_[group]_sprefix% 
   - Result: The prefix for this group, formatted.
   - New Placeholder: %fabled_fprefix[_group]%
* %fabled_group_[group]_requiredexpat:[level]% 
   - Result: The required experience the player would need at the chosen level.
   - New Placeholder: %fabled_requiredexpat_[level][_group]%
* %fabled_group_[group]_children% 
   - Result: Returns the children of this group as a list. (Example: [Human, Orc, Troll])
   - New Placeholder: %fabled_children[_group]%
* %fabled_group_[group]_schildren% 
   - Result: Returns the children of this group as a formatted list. (Example: Human, Orc, Troll)
   - New Placeholder: %fabled_fchildren[_group]%
```