Attributes give modifiers to stats that players can invest points into. Players gain [attribute points](attributes#Attribute-Points) as they level. Attributes can be enabled or disabled in the `/plugins/proskillapi/attributes.yml` file.

## Attribute Points
Attribute points are defined in the `/plugins/proskillapi/attributes.yml` file using the following settings:
```
  # Number of attribute points players start with
  starting-attribs: 1

  # How many attribute points a player gains every level.
  # You can use decimal values for one point every few levels.
  # 0.2, for instance, would give one point every 5 levels.
  # If use-custom-attribute-points is enabled, this is ignored.
  attribs-per-level: 1.0
```
### starting-attributes
The `starting-attributes` setting defines how many attribute points a new player stats with when they join a [group](groups).

### attribs-per-level
The `attribs-per-level` is how many attribute points you gain as you [level](levels) up.

## Custom Attribute Points

```
  # whether to use custom attribute point distribution.
  # When enabled, attribute points are given based on custom-attribute-points
  # instead of attribs-per-level
  use-custom-attribute-points: 'false'

  # Defines how many skill points players get at specific levels.
  # This only applies when use-custom-points is set to "true".
  # Numbers on the left are the level the skill points are given.
  # Numbers on the right are how many skill points are given.
  custom-points: 
    5: 1
    10: 1
    15: 1
    20: 1
```
### Use Custom Attribute Points
The `use-custom-attribute-points` setting enables or disables the use of the custom attribute settings. If set to true, then the `custom-points` setting will be enabled.

### Custom Points
The `custom-points` setting allows you to define skill points based on the level of the player. Example: If you set `10:3` at level 10 the player will gain 3 attribute points. You can add more levels or change the default levels that are shown by default.

## Disabling Attributes
Attributes can be enabled or disabled in the `/plugins/proskillapi/config.yml` file.

```
  # Whether attributes are enabled
  attributes-enabled: 'true'
```
### Attributes Enabled
The `attributes-enabled` setting defines if the attributes feature is enabled or disabled. If set to true, then attributes will be enabled.

## Attribute Stats
Attributes are defined in `/plugins/proskillapi/attributes.yml. `Attributes can directly modify the stats below. The format for these is the following:
```
<stat>: '<formula>'
```
The `<stat>` part is the stat to modify, which can be one of these stats: 
| Stats | Description |
| :---: | :---: |
| `armor` | 1.9+ Vanilla damage mitigation  |
| `armor-toughness` | 1.9+ Secondary vanilla damage mitigation  |
| `attack-speed` | 1.9+ Weapon recharge time  |
| `cooldown` | Modifies skill cooldowns   |
| `defense-<type>` | Reduces damage taken from various damage sources. See the [Spigot DamageCause docs](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) for supported types. Use lower-case versions of it, such as "defense-block_explosion".   |
| `exp` | Increases all [groups](groups) [experience](experience) gained  |
| `health` | The max health of the player   |
| `hunger` | Increases how long hunger lasts.</br>This attribute is always based off of a base value of 1.</br>A resulting value of 2 would double how long the hunger bar lasts, for example.   |
| `hunger-heal` | Increases how much you heal while satiated  |
| `knockback-resist` | 1.9+ Probability of resisting knockback as a decimal (1.0 is 100% change to resist) |
| `luck` | 1.9+ loot table chances |
| `mana` | The max mana of the player  |
| `mana-regen` | The amount of mana regeneration the player has  |
| `move-speed` | The movement speed of the player |
| `physical-damage` | The amount of damage done by physical (basic or projectile) attacks |
| `physical-defense` | The amount of damage taken by physical (basic or projectile) attacks   |
| `skill-damage` | The amount of damage done by skills  |
| `skill-damage-<classification>` | The amount of damage done by skills with the specified classification, use custom elemental types for `<classification>`  |
| `skill-defense` | The amount of damage taken by skills  |
| `skill-defense-<classification>` | The amount of damage taken by skills with the specified classification, use custom elemental types for `<classification>`  |
| `rpgdamage-<classification>` | If using ProRPGItems this will modify the damage defined in `/plugins/prorpgitems/item_stats/damage.yml`. Replace `<classification>` with the damage type you defined in ProRPGItems |
| `rpgdefense-<classification>` | If using ProRPGItems this will modify the damage defined in `/plugins/prorpgitems/item_stats/defense.yml`. Replace `<classification>` with the defense type you defined in ProRPGItems  |

### Dynamic Settings
Attributes can modify the settings for dynamic skills. They are organized by their category (Mechanic, Target, or Condition) and have the following format:
```
<componentName>-<valueKey>: '<formula>'
``` 
An example which raises damage by 2% per attribute point: 
```
Damage-value: 'a*0.02+1*v'
```
And another which causes more particle projectiles to be fired out: 
```
Particle Projectile-amount: 'a*0.5+v'
```
You can add conditions to affect certain samples as well. Here's an example that only changes damage when the component has an Icon Key set to "example": 
```
Damage-value: 'a*0.05+1*v:icon-key=example'
```
You can add multiple statements as well to target different groups. This example increases damage by 5% if the Icon Key is "example", and 2% for all other skills: 
```
Damage-value: 'a*0.05+1*v:icon-key=example|a*0.02+1*v'
```
### Formulas
See [formulas](formulas) for examples.
### Formula Examples
#### Flat Change
where `<num>` is the amount to change by per attribute point 
```
a*<num>+v
```
#### Percentage Change
where `<num>` is the pertentage as a decimal (e.g. 0.01 for 1%) 
```
v(a*<num>+1)
```
