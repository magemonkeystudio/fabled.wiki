Skills are like spells in other RPG and MMORPG games. There are literally millions of possibilities when creating skills. Skills are created using components in the [dynamic editor](dynamic-editor). Components are made up of triggers, targeters, conditions, and mechanics.

**Steps for getting your skills to your server:**
1. After creating your skills in the dynamic editor you will need to download them from the editor using the download icons that can be found at the bottom right of the editor.
2. If you click on the `Backup all Data` button you will get two files: `classes.yml` and `skills.yml`. You will need to upload these files to your server and place into the `/plugins/proskillapi/dynamic` folder. If you are prompted to overwrite the existing files you can say yes, just make sure you make any backups needed before overwriting your files.
3. If you click on the `Save` icon you will get your individual skill file. This file needs to be uploaded to your `/plugins/proskillapi/dynamic/skills` folder.
4. After using either method mentioned above you will need to restart your server or reload the plugin using `/class reload`.
5. After you restart or reload the plugin you will need to setup your skills in `/class customize`. This sets up the GUI menu that your players will access for managing their skills.

After you have your skills ready players can manage their skills with the command `/class skill`

