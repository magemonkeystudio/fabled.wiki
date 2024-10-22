## Download and Install Fabled and CodexCore

1. Visit the Spigot pages for [CodexCore](https://www.spigotmc.org/resources/codex-core-plugin-by-magemonkey-studio-formerly-promccore.93608/) and [Fabled](https://www.spigotmc.org/resources/fabled-an-rpg-engine-by-magemonkey-studio-formerly-proskillapi.91913/) to acquire the stable versions of the plugins.
1. Transfer the obtained Fabled and Codex plugin files to your server’s designated plugins directory.
1.  Start your server to generate essential folders and configurations required by the Fabled plugin.

#### Optionally, you can access development builds with more experimental features and updates through the [Discord](https://discord.gg/6UzkTe6RvW) server.

## Configure Plugin Settings

1. Open the `config.yml` file located within the /plugins/fabled/ directory.
1. Enable automated data saving by setting `auto-save` to `true`.
1. Adjust the frequency of data saving by modifying the `minutes` parameter (default is every 30 minutes).
#### Optionally, Fabled supports MySQL by configuring the MySQL settings.
1. Activate MySQL integration by toggling `sql-database` to `true`.
1. Fill in MySQL database details under `sql-details`, including host address, port number, database name, username, and password.
1. You can synchronize data across multiple servers by adjusting the `delay` setting.
#### Remember to save any alterations made to the `config.yml` file before restarting the server to enact the changes!
## Next Steps
* Further refine your server’s setup by thoroughly exploring remaining [configuration files](config-files).
* Explore Fabled’s extensive customization options to effectively manage your server's needs.
* Utilize Fabled’s [Dynamic Editor](https://fabled.magemonkey.studio) to craft unique skills and classes seamlessly integrated within the plugin.
* [Making Your First Class](first-class)
* [Making Your First Skill](first-skill)
* Consider other plugin [integrations](https://github.com/magemonkeystudio/fabled/wiki/supported-plugins) such as [Fabled Parties](https://www.spigotmc.org/resources/fabled-addon-fabled-parties-by-magemonkey-studio-formerly-proskillapi-parties.96932/) and [Fabled Enchants](https://www.spigotmc.org/resources/fabled-addon-fabled-enchants-by-magemonkey-studio-formerly-proenchantmetapi.98425/).