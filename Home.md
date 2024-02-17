ProSkillAPI is a Minecraft RPG plugin that adds the ability to enhance your server with creating custom [skills](skills) and [groups](groups). [Groups](groups) can be anything like a class, race, profession, etc. You can have unlimited custom [groups](groups). [Groups](groups) can [level](level) up with [experience](experience) and upgrade to another [group](groups) or list of [groups](groups). You can also have unlimited [skills](skills).

## Quick Links
* [Dynamic Editor](dynamic-editor) Information about using the Online Editor
* [Commands](commands) All commands listed
* [Permissions](permissions) Control features, classes, skills, etc with permissions
* [Placeholders](placeholders) Supports PlaceholderAPI (PAPI)
* [Database](database) MySQL and multi-server supported!

## Features
* [Accounts](accounts) Let players have multiple accounts for leveling up their groups
* [Attributes](attributes) Let players level up attributes that effect various stats.
* [Experience](experience) There are several ways to gain experience for leveling 
* [Groups](groups) A class, a race, etc is a group
* [GUI Menu](gui-menu) These menus are accessed by players for managing their groups, skills and attributes
* [Items](items) items can have restrictions and bonuses
* [PVP Options](pvp-options) Determine how PVP is handled on your server
* [Scoreboard](scoreboard) Show stats to the player in real time
* [Skills](skills) Create and manage skills that players interact with
* [Skill Casting](skill-casting) There are multiple casting options, find the one that is best suited for your server
* [Visual Skill Trees](visual-skill-trees) Skill trees determine how skills are displayed and managed on your server
* [Worlds](worlds) ProSkillAPI can be restricted by worlds

## Download ProSkillAPI
You can download the ProSkillAPI plugin [here](https://www.spigotmc.org/resources/prorpgitems-most-powerful-custom-items-generator-gems-repair-drops-sets-and-more.99713/).

## Required Dependency
You can download the required core plugin [here](https://www.spigotmc.org/resources/promccore.93608/).

## Supported Plugins
The following plugins are supported by ProSkillAPI

### PlaceholderAPI
Adds support for using PAPI supported placeholders from other plugins within ProSkillAPI.

### ProRPGItems
Adds an [attribute](attribute) stat for modifying damage and defense with ProSkillAPI's [attribute](attribute) system. You need ProRPGItems for this feature.
| stat | description |
| :---: | :---: |
| `rpgdamage-amount` | Replace `<damage>` with the damage from ProRPGItems defined in `/plugins/prorpgitems/item_stats/damage.yml` |
| `rpgdefense-amount` | Replace `<defense>` with the defense from ProRPGItems defined in `/plugins/prorpgitems/item_stats/defense.yml` |

### ProSkillAPI Parties
ProSkillAPI Parties is an addon plugin for ProSkillAPI. Allow your players to create parties that share [experience](experience) and loot drops. There are also several [placeholders](placeholders) available for ProSkillAPI Parties.

### Vault
[Skills](skills) can set permissions.

### Lib's Disguises
You can create a wolf summon [skill](skills) that can be disguised using the Libs Disguises plugin.

### Mythic Mobs 
Mythic Mobs is supported with giving [experience](experience) in Mythic Mob's skills and the ability to cast ProSkillAPI [skills](skills) with Mythic Mob's skills.

The following is an example mythicmob skill that would give the [group](groups) 10 [experience](experience) when the mob dies.
```
  Skills:
  - command{c="class exp %player% 10"} @trigger ~onDeath
```

The following is an example mythicmob skill that allows mythic mob's to cast ProSkillAPI skills.
```
  #The only thing you need to do is change "skillname" to the name of your skill.
  #With this skill the mythic mob would cast the skill every 100 ticks.
  Skills:
  - command{c="class mobcast <mob.uuid> skillname"} @Target ~onTimer:100
```
### Beton Quest
Beton Quests provides built-in options for use with PROSKILLAPI.
### Quests
ProSkillAPI adds a module for the Quests plugin that allows quests to require or reward players for participating in quests.
#### Rewards
| Reward Type | Description |
| :---: | :---: |
| Experience | This provides Quests with a reward option that gives a player class experience for PROSKILLAPI  |
| Classs | This provides Quests with a reward option that sets the class of a player, allowing for quests that can progress a player through their class progression.  |
#### Requirements
| Reward Type | Description |
| :---: | :---: |
| Class Level Requirement | This provides Quests with a requirement option that requires a player to be a certain class level.   |
| Class Requirement | This provides Quests with a requirement option that requires a player to be a certain class or a profession of that class. Multiple classes are also supported by separating them with commas (e.g. Warrior,Wizard,Mage) |
### Citizens
You can create citizens with the following traits.
| Trait | Description |
| :---: | :---: |
| essences-merchant | Opens Essences Merchant Socketing GUI. |
| gems-merchant | Opens Gems Merchant Socketing GUI. |
| runes-merchant | Opens Runes Merchant Socketing GUI.  |
| dismantle | Opens Dismantle module GUI.  |
| extractor | Opens Extractor module GUI. |
| magicdust | Opens Magic Dust module GUI. |
| repair | Opens Repair module GUI.  |
| sell | Opens Sell module GUI. |

### World Guard
From within the `/plugins/proskillapi/worldGuard.yml` file you can control what world guard regions can cast skills and determine which world guard regions can gain class experience.

## For Developers
If you wish to use ProSkillAPI as a dependency in your projects, ProSkillAPI is available through Maven Central or snapshots through Sonatype. [Java docs](https://promcteam.github.io/proskillapi/javadocs/) are located [here](https://promcteam.github.io/proskillapi/javadocs/).
```
<repository>
    <id>sonatype</id>
    <url>https://s01.oss.sonatype.org/content/repositories/snapshots</url>
</repository>
...
<dependency>
    <groupId>com.promcteam</groupId>
    <artifactId>proskillapi</artifactId>
    <version>1.3.0-R0.1-SNAPSHOT</version>
</dependency>
```