See [skill casting](skill-casting) for information about the several casting options.

Skills are like spells in other RPG and MMORPG games. There are literally millions of possibilities when creating skills. Skills are created using components in the [dynamic editor](dynamic-editor).

## Creating Skills
### General Info
| Type | Description |
| :---: | :---: |
| Name | The unique name of the skill. Do not use color codes! |
| Type | This describes the type of skill. Example: AOE, Buff, Debuff, Utility, etc. It can be whatever you want it to be |
| Max Level | The maximum level the skill can reach |
| Cost | The amount of skill points needed to unlock and upgrade this skill |
| Cooldown | The time in seconds before the skill can be cast again. (only works with the cast trigger) |
| Cooldown Message | Whether to send a message when attempting to run the skill while in cooldown |
| Mana | The amount of mana it takes to cast the skill (only works with the cast trigger) |
| Cast Message | The message to display to players around the caster when the skill is cast. The radius of the area to send the message is set in the `/plugins/proskillapi/config.yml` file |
| Combo | The click combo to assign the skill. (only works if enabled in the `/plugins/proskillapi/config.yml` file) Use L, R, S, LS, RS, P, Q and F for the types of clicks separated by spaces. For example, `L L R R` would work for 4 click combos. |
| CustomModelData | The CustomModelData of the item that represents the skill in GUI's. CustomModelData is defined in resource packs. If you are not using a resource pack ignore this option |
| Icon Lore | The description shown for the item in skill trees. Include values of mechanics such as damage dealt using their `Icon Key` values |
| Incompatible | List of skills that must not be upgraded by the player in order to upgrade this skill |

### Requirements
| Type | Description |
| :---: | :---: |
| Skill Requirement | The skill that needs to be upgraded before this one can be unlocked |
| Skill Req Level | The level that the required skill needs to reach before this one can be unlocked |
| Permission | Whether this skill requires a permission to unlock: The permission would be `skillapi.skill.<nameOfSkill>` |
| Level Req | The class level the player needs to be before unlocking or upgrading this skill |
| Min Spent | The amount of skill points that need to be spent before upgrading this skill |

### Attribute Requirements
| Type | Description |
| :---: | :---: |
| Attribute Name | The name of the attribute required to unlock the skill. You can require multiple attributes required to unlock this skill by clicking on the `Add Attribute` button below the attribute options |
| Value | This is the level the attribute needs to reach in order to unlock the skill. |

**Steps for getting your skills to your server:**
1. After creating your skills in the dynamic editor you will need to download them from the editor using the download icons that can be found at the bottom right of the editor.
2. If you click on the `Backup all Data` button you will get two files: `classes.yml` and `skills.yml`. You will need to upload these files to your server and place into the `/plugins/proskillapi/dynamic` folder. If you are prompted to overwrite the existing files you can say yes, just make sure you make any backups needed before overwriting your files.
3. If you click on the `Save` icon you will get your individual skill file. This file needs to be uploaded to your `/plugins/proskillapi/dynamic/skills` folder.
4. After using either method mentioned above you will need to restart your server or reload the plugin using `/class reload`.
5. After you restart or reload the plugin you will need to setup your skills in `/class customize`. This sets up the GUI menu that your players will access for managing their skills.

After you have your skills ready players can manage their skills with the command `/class skill`

## Skill Points
Skill points can be given with a command. Skill points can also be given by setting up how many skill points you gain while leveling in the groups.yml file.

Players increase the level of their skills using skill points. The skill points menu is accessed with /class skill. Players can only increase skills that are available to their group if they meet the right conditions setup for the group in the [dynamic editor](dynamic-editor). Remeber, classes are just a group that is defined in the `/plugins/proskillapi/groups.yml` file.

## Components
Skills are created in the [dynamic editor](dynamic-editor) and are made up of components. Components are divided up into categories called Triggers, Targets, Conditions and Mechanics.

### Triggers
Every skill needs a trigger. Skills will not work without a trigger.

### Targets
Targets select what the skill is going to effect.

### Conditions
Conditions are like requirements that need to be met in order for the skill to function.

### Mechanics
Mechanics make up the rest of your skills. Mechanics can be particles, damage, buffs/debuffs and more.

#### Projectile Mechanics
Projectile Mechanics are listed within the Mechanics section of the [dynamic editor](dynamic-editor). When using projectile mechanics they do not need a target component. They target whatever the projectile hits and will execute any child components that are available on the projectile mechanic.