Skills are like spells in other RPG and MMORPG games. There are literally millions of possibilities when creating skills.
## Components
Skills are created using components in the [dynamic editor](https://promcteam.github.io/proskillapi/). Components are made up of triggers, targeters, conditions, and mechanics.
### Triggers
Triggers are how skills are activated. Every skill needs a trigger.
### Targeters
Targeters tells the skill what it's going to target.
### Conditions
Conditions are like requirements before something can happen. If the condition is met, then the children of the condition will execute.
### Mechanics
Mechanics control what is going to happen in your skill.

## Exporting Skills
In order to get your skills onto your server you'll need to export them in the dynamic editor. There's a couple ways to do this.
1. In the bottom right corner of the [dynamic editor](dynamic-editor) there is a blue icon. Clicking the icon will export a backup of all your skills and [groups](groups). These files need to be uploaded to your dynamic folder on your server in `plugin/proskillapi/dynamic` in order to get your skills onto your server. After you upload them to your server you'll need to restart the server or use the [command](command) `/class reload`.

## Casting Modes
The custom mode is set in the config.yml. Only 1 casting mode can be active at a time.
### Combos
### Item
### Bars
### Combat
### Action Bar
The action bar casting mode allows you to cast skills from the action bar. Before you can start casting skills they need to be loaded. You load your skills by typing the command, `/class skills` into the chat.
### Title
### Subtitle
### Chat