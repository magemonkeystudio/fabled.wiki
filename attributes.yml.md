* Attributes have been moved to the online editor
* You no longer need to edit attributes.yml manually.

```yaml
# Attributes.yml

# For full details, visit
# http://dev.bukkit.org/bukkit-plugins/skillapi/pages/attributes/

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
strength: 
  display: 'Strength'
  max: '999'
  cost_base: '1'
  cost_modifier: '0.0'
  icon: 'ink sack'
  'icon-data': '14'
  'icon-lore': 
  - '&6Strength &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7non-skill damage per'
  - '&7point invested.'
  global: 
    condition: '{ }'
    mechanic: '{ }'
    target: '{ }'
  stats: 
    'physical-damage': 'a*0.025+1*v'
constitution: 
  display: 'Constitution'
  max: '999'
  cost_base: '1'
  cost_modifier: '0.0'
  icon: 'ink sack'
  'icon-data': '14'
  'icon-lore': 
  - '&6Strength &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7non-skill damage per'
  - '&7point invested.'
  global: 
    condition: '{ }'
    mechanic: '{ }'
    target: '{ }'
  stats: 
    'physical-damage': 'a*0.025+1*v'
dexterity: 
  display: 'Dexterity'
  max: '999'
  cost_base: '1'
  cost_modifier: '0.0'
  icon: 'ink sack'
  'icon-data': '10'
  'icon-lore': 
  - '&6Dexterity &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7range per point invested.'
  global: 
    condition: '{ }'
    mechanic: '{ }'
    target: 
      'Cone-range': 'a*0.025+1*v'
      'Linear-range': 'a*0.025+1*v'
      'Location-range': 'a*0.025+1*v'
      'Nearest-radius': 'a*0.025+1*v'
      'Single-range': 'a*0.025+1*v'
intelligence: 
  display: 'Intelligence'
  max: '999'
  cost_base: '1'
  cost_modifier: '0.0'
  icon: 'ink sack'
  'icon-data': '5'
  'icon-lore': 
  - '&6Intelligence &7(&2{amount}&7)'
  - ''
  - '&7Grants 2.5% increased'
  - '&7skill damage per point'
  - '&7invested.'
  global: 
    condition: '{ }'
    mechanic: 
      'Damage-value': 'a*0.025+1*v'
    target: '{ }'
Wisdom: 
  display: 'Wisdom'
  max: '999'
  cost_base: '1'
  cost_modifier: '0.0'
  icon: 'ink sack'
  'icon-data': '6'
  'icon-lore': 
  - '&6Spirit &7(&2{amount}&7)'
  - ''
  - '&7Grants 1 mana and 2.5%'
  - '&7mana regeneration per'
  - '&7point invested.'
  global: 
    condition: '{ }'
    mechanic: '{ }'
    target: '{ }'
  stats: 
    mana: 'a+v'
    'mana-regen': 'a*0.025+1*v'
charisma: 
  display: 'Charisma'
  max: '999'
  cost_base: '1'
  cost_modifier: '0.0'
  icon: 'ink sack'
  'icon-data': '1'
  'icon-lore': 
  - '&6Vitality &7(&2{amount}&7)'
  - ''
  - '&7Grants 1 health per'
  - '&7point invested.'
  global: 
    condition: '{ }'
    mechanic: '{ }'
    target: '{ }'
  stats: 
    health: 'a+v'

```