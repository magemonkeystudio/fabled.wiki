Groups are defined in `/plugins/proskillapi/groups.yml` and created in the [dynamic editor](dynamic-editor).

## Creating Groups
Groups are created in the dynamic editor by clicking on the New Class button. Don't be confused, a class is just a group that's defined in the `/plugins/proskillapi/groups.yml` file. You create a group by clicking on the create group button in the editor. You can also create folders and sort your groups in folder on the editor by clicking the new folder icon.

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
