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
* %fabled_[f]requiredexp[_group]%
    - Result: Player's required experience points for their next class level.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]requiredexpat_[level][_group]%
    - Result: Player's required experience points for the specified class level.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_skillpoints[_group]%
    - Result: Player's skill points.
    - Default Value: "0"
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
* %fabled_[f]manacost_[skillname]%
    - Result: Mana cost of the specified skill.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]cooldown_[skillname]%
    - Result: Cooldown of the specified skill.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]cooldownleft_[skillname]%
    - Result: Remaining cooldown of the specified skill.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_skillmessage_[skillname]%
    - Result: The cast message of the specified skill.
    - Default Value: ""
* %fabled_skillmodeldata_[skillname]%
    - Result: The model data of the specified skill.
    - Default Value: "0"
* %fabled_skilllist%
    - Result: Returns a list of all the skills the player currently owns.
    - Default Value: "[]"
    - Formatted: Removes Brackets
* %fabled_skilllistname_[slot]%
    - Result: Returns the name of the skill at the specified index that the player currently owns. Starts at 1 and has no upper bound.
    - Default Value: ""
* %fabled_skilllistinfo_[slot]_[Skill Placeholder]%
    - Result: Returns information of the skill at the specified index that the player currently owns. Starts at 1 and has no upper bound.
    - Usage: %fabled_skillinfo_1_manacost% will return the mana cost for the first skill in the Skill List.
* %fabled_textcasting%
    - Result: Whether the player currently has their skill casting visible or not. Can only be used with the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
    - Default Value: "false"
* %fabled_textcastingname_[slot]%
    - Result: Returns the name of the skill for a given slot ID (1-8). Can only be used with the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
    - Default Value: ""
* %fabled_textcastinginfo_[slot]_[Skill Placeholder]%
    - Result: Returns the specified Skill Placeholder for a given slot ID (1-8). Can only be used with the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
    - Usage: %fabled_castinginfo_1_manacost% will return the mana cost for the skill in slot 1.

## Casting
These placeholders contain information regarding player skill casting. These specific Placeholders can only be used when using the "ACTION_BAR", "TITLE", "SUBTITLE", or "CHAT" casting modes in config.yml.
* %fabled_iscasting%
    - Result: Whether the player currently has their skill casting visible or not.
    - Default Value: "false"
* %fabled_castingname_[slot]%
    - Result: Name of the skill found in the specified slot.
    - Default Value: ""
* %fabled_[f]castinglevel_[slot]%
    - Result: Level of the skill found in the specified slot.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]castingmana_[slot]%
    - Result: Mana cost of the skill found in the specified slot.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]castingcooldown_[slot]%
    - Result: Cooldown of the skill found in the specified slot.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
* %fabled_[f]castingcooldownleft_[slot]%
    - Result: Remaining cooldown of the skill found in the specified slot.
    - Default Value: "0.0"
    - Formatted: Converts to Integer
```
## Dynamic Editor Placeholders

The following placeholders can only be used in our Dynamic Editor, they cannot be used with PAPI supported plugins.
```yaml
* {attr:cooldown}
   - Result: Displays the cooldown for the skill before it can be cast again.
* {attr:mana} 
   - Result: Displays the required amount of mana points needed to cast the skill.
* {attr:cost}
    Result: Displays the current amount of skill points allocated to the skill.
* {req:cost}
    Result: Displays the required skill point cost to level up the skill.
* {attr:level} 
    Result: Displays the current level of the skill.
* {req:level} 
    Result: Displays the required level for the skill.
* {level}/{max}
    Result: Displays the skill’s current level and maximum level.
* {type} 
    Result: Displays the “Type” from the skill details page.
* {name} 
    Result: Displays the “Name” from the skill details page.
* {skill_points} 
    Result: Displays the player’s available skill points.
```