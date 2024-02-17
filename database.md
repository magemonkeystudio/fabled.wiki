## General Database Settings
You can edit the general database settings in the `/plugins/proskillapi/config.yml` file in the `Saving` section.
| Settings | Description |
| :---: | :---: |
| auto-save | If set to true the database settings will save periodically based on wheat you set in the `minutes` settings |
| minutes | How often the database is saved in minutes |
| sql-database | If set to true, data will be saved to a mysql database |
| sql-details | These are the details from your mysqal database. If you do not know how to fill this part out get with your server host provider |


## MySQL Database
If you would like to save all your data in MySQL, you will need to configure your MySQL settings. If you do not know what MySQL is you probably don't need this, but feel free to reach out to your server host for more information. In order to support a cross-server setup you will need to configure the MySQL database settings.

## Schema
For those planning on reading data from the database for a website or similar function, the schema used by SkillAPI is a lazy schema with 3 columns. This section is for experienced developers. 

| Reward Type | Description |
| :---: | :---: |
| name | VARCHAR(64) | The player's UUID  |
| id | INT KEY AUTO_INCREMENT | Increment index of the entry   |
| data | TEXT | The YAML data for the player   |