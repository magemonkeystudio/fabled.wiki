## Requirements and Bonuses
Item requirements and bonus attributes are disabled by default. To enable them, open the '/plugins/proskillapi/config.yml' file and locate the `Items` section and set `lore-requirements` to `true`. If you would like to also check for skill requirements you need to set `skill-requirements` to `true` also.

## Requirements
The following requirement checks need to be enabled in the config for them to work and is found by opening the '/plugins/proskillapi/config.yml' file and locate the `Items` section.

### Available Requirements
| Requirement Type | Description |
| :---: | :---: |
| Class Req: {class} | Requires the specified class to use the item |
| Class Req: {class1}, {class2} | Requires any of the specified classes to use the item |
| Excluded Class: {class} | Requires the player to not be the specified class to use the item  |
| Level Req: {level} | Requires the player to be at least the given level to use the item |
| Requires {skill}: {level} | Requires a skill to have a certain rank before using the item |
| {attr} Req: {amount} | Requires a player to have enough attribute points to use the item |

## Attribute Bonuses
Items can provide bonuses to attributes while the items are being used. This is done using this format `{attr}: {amount}`.

### Example Attribute Bonus
Using the format `{attr}: {amount}` you would put the attributes name and the amount like: `Vitality: 10` in the items lore. This would give the player +10 to their Vitality attribute while using the item.

## ProRPGItems
The PROMCTeam offers a custom items plugin that makes adding restrictions, bonuses and skills very easy through an in game editor. This allows you to have items dynamically generated with random stats like in other MMORPG's with support for ProSkillAPI built in.

You can get check out ProRPGItems by [clicking here](https://www.spigotmc.org/resources/prorpgitems-most-powerful-custom-items-generator-gems-repair-drops-sets-and-more.99713/).




