Groups are defined in `/plugins/proskillapi/groups.yml` and created in the [dynamic editor](dynamic-editor).

## Creating Groups
Groups are created in the dynamic editor by clicking on the New Class button. Don't be confused, a class is just a group that's defined in the `/plugins/proskillapi/groups.yml` file. You create a group by clicking on the create group button in the editor. You can also create folders and sort your groups in folders on the editor by clicking the new folder icon.

The following options are available when creating groups in the dynamic editor:
| Type | Description |
| :---: | :---: |
| Name | The unique name of the class. Do not use color codes! |
| Prefix | This is the prefix for the class that will show up in chat if you have it enabled. You can use color codes here! |
| Action Bar | This is the formatting for the action bar. Adding info here will override the global action bar settings in the config.yml. See note about the action bar below. |
| Group | The group assigned to this group. Group names are defined in groups.yml. Groups can profess to other groups. Example: A mage could profess to a fire mage or cold mage by setting the groups parent to mage. |
| Mana Name | This defines the name for mana for this group. Example: You could use `Rage` as the mana name for a barbarian. Anytime mana is given to the Barbarian it would increase it's rage. |
| Max Level | This is the max level of the group. If this group can profess to another group the player will need to reach the max level set here before they can profess to the new group. |
| Parent | This would be the group that turns into this group. If Fighter turns into Barbarian, the Barbarian would have it's parent set to Fighter. |
| Permission | Can be true or false. If set to true, then the player will need the permission `skillapi.class.<class-name>` in order to have access to to this group.|
| Exp Sources | Experiences sources determines how the class will receive experience. |

**Steps for getting your groups (don't be confused, groups are just classes, races, etc and are defined in groups.yml) to your server:**
1. After creating your groups in the dynamic editor you will need to download them from the editor using the download icons that can be found at the bottom right of the editor.
2. If you click on the `Backup all Data` button you will get two files: `classes.yml` and `skills.yml`. You will need to upload these files to your server and place into the `/plugins/proskillapi/dynamic` folder. If you are prompted to overwrite the existing files you can say yes, just make sure you make any backups needed before overwriting your files.
3. If you click on the `Save` icon you will get your individual group file. This file needs to be uploaded to your `/plugins/proskillapi/dynamic/classes` folder.
4. After using either method mentioned above you will need to restart your server or reload the plugin using `/class reload`.
5. After you restart or reload the plugin you will need to setup your groups in `/class customize`. This sets up the GUI menu that your players will access for joining groups.

After you have your groups ready players can manage join groups with the command `/class profess`

## Group General Settings
General settings for groups are in the `/plugins/proskillapi/config.yml` file under the `Classes` section.

| Type | Description |
| :---: | :---: |
| modify-health | If set to true this will use ProSkillAPI's health system |
| classless-hp | This determines how much health a player will have if they have not joined any groups |
| show-auto-skills | If set to false, skills that cannot be cast and auto level will not be shown the skills menu to players |
| attributes-enabled | If set to true, attributes are enabled. |
| attributes-downgrade | If set to false, players will not be able to remove points from their attributes |
| attributes-downgrade-price | If an amount is set here this is the cost of removing points from the players attributes. If set to 0, this will have no effect. If attributes are not enabled this will have no effect |
| level-up-skill | This allows you to create a skill that is executed when the player levels up their group |

## Mana
Mana can be defined separately in the dynamic editor for each specific group. Defining mana options in the dynamic editor will override the global mana settings.

The global mana settings are found in the `/plugins/proskillapi/config.yml` file under `Mana`. 

The following options allow you to define the global mana settings:
| Type | Description |
| :---: | :---: |
| enabled | If set to true this will enable the mana system. Mana allows you to set a virtual currency for casting skills. The cost is in mana. |
| freq | Setting an amount here is how often 1 mana is regenerated per second. This can also be defined for each group specifically in the dynamic editor. |