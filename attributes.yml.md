## General
* Attributes have been moved to the online editor
* You no longer need to edit attributes.yml manually.

## Stat Modifiers
* These can also be used in the stat mechanic in the editor.
```yaml
# List of available stats to modify:
#   armor            | Vanilla damage mitigation
#   armor-toughness  | Secondary vanilla damage mitigation
#   attack-speed	 | Weapon recharge time
#   cooldown         | Modifies skill cooldowns
#   defense-<type>   | educes damage taken from various damage sources.
#                    |     See the DamageCause docs to see supported types.
#                    |     Use lower-case versions of it, such as "defense-block_explosion".
#   exp              | increases all class experience gained
#   health           | The max health of the player
#   hunger           | Increases how long hunger lasts. This attribute is always based off of a base value of 1. A resulting value of 2 would double how long the hunger bar lasts, for example.
#   hunger-heal      | Increases how much you heal while satiated
#   knockback-resist | Probability of resisting knockback as a decimal (1.0 is 100% change to resist)
#   luck	         | loot table chances
#   mana	         | The max mana of the player
#   mana-regen       | The amount of mana regeneration the player has
#   move-speed       | The movement speed of the player
#   physical-damage  | The amount of damage done by physical (basic or projectile) attacks
#   physical-defense | The amount of damage taken by physical (basic or projectile) attacks
#   rpgdamage-<damage>  | Replace <damage> with Divinity's custom damage
#   rpgdefense-<defense> | Replace <defense> with Divinity's custom defense
#   skill-damage	 | The amount of damage done by skills
#   skill-defense    | The amount of damage taken by skills
#   skill-damage-<classification>  | The amount of damage done by skills with the specified classification
#   skill-defense-<classification> | The amount of damage taken by skills with the specified classification
# iomatix proposes
# cost_base - initial cost of an attr upgrade
# cost_modifier - incremental value increasing cost_base for each of the attr upgrade
# New placeholders for icon-lores:
# {amount} - the stage value for invested points.
# {total} - the stage value for invested points and class modifiers.
# {max} - max stage value player can invest the attr points.
# {cost} - cost in attr points for an upgrade to the next stage.
# {invested} - total spent attr points for the attr.
# {ap} - current value of attr points.
```
## Dynamic Settings
  
Attributes can modify the settings for dynamic skills. They are organized by their category (Mechanic, Target, or Condition) and have the following format:
  
`<componentName>-<valueKey>: '<formula>'`

An example which raises damage by 2% per attribute point:

`Damage-value: 'a*0.02+1*v'`

And another which causes more particle projectiles to be fired out:

`Particle Projectile-amount: 'a*0.5+v'`

You can add conditions to affect certain samples as well. Here's an example that only changes damage when the component has an Icon Key set to "example":

`Damage-value: 'a*0.05+1*v:icon-key=example'`

You can add multiple statements as well to target different groups. This example increases damage by 5% if the Icon Key is "example", and 2% for all other skills:

`Damage-value: 'a*0.05+1*v:icon-key=example|a*0.02+1*v'`

## Formulas

### Flat Change

```yaml
a*<num>+v
where <num> is the amount to change by per attribute point
```
### Percentage Change
```yaml
v(a*<num>+1)
where <num> is the percentage as a decimal (e.g. 0.01 for 1%)
```