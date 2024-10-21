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
To transfer your classes and skills to your server, you must export them from the Dynamic Editor:

1. Locate the blue icon in the bottom right corner of the Dynamic Editor.
1. Clicking the icon will generate a backup of all your skills and groups.
1. Upload these files to the dynamic folder on your server, typically located at `plugin/fabled/dynamic`
1. After uploading, restart your server or use the command `/class reload` to apply the changes.
