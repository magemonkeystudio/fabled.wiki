Skills are like spells in other RPG and MMORPG games. There are literally millions of possibilities when creating skills. Skills are created using components in the [dynamic editor](dynamic-editor).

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