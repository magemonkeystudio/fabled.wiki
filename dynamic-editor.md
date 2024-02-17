[Groups](groups) and [skills](skills) are created using the [dynamic editor](https://promcteam.github.io/proskillapi/).
## Dynamic Editor
You can get to the Dynamic Editor homepage [here](https://promcteam.github.io/proskillapi/)

## Groups
The dynamic editor displays [groups](groups) as classes, but technically classes are just [groups](groups).

## Skills
Skills are made of multiple components called triggers, targets, conditions and mechanics.
### Triggers
Triggers are how skills are activated. Every skill needs a trigger.
### Targets
Targets tells the skill what it's going to target.
### Conditions
Conditions are like requirements before something can happen. If the condition is met, then the children of the condition will execute.
### Mechanics
Mechanics control what is going to happen in your skill.

## Exporting Classes & Skills
In order to get your classes & skills onto your server you'll need to export them in the [dynamic editor](https://promcteam.github.io/proskillapi/):

In the bottom right corner of the [dynamic editor](https://promcteam.github.io/proskillapi/) there is a blue icon. Clicking the icon will export a backup of all your skills and [groups](groups). These files need to be uploaded to your dynamic folder on your server in `plugin/proskillapi/dynamic` in order to get your skills onto your server. After you upload them to your server you'll need to restart the server or use the [command](command) `/class reload`.