In order for a [group](groups) to level up it needs to gain experience. Experience is defined using multiple sources. Experience can come from killing mobs, crafting, breaking blocks, etc.

## Levels
The max level for [groups](groups) is defined in the [dynamic editor](dynamic-editor) within the class settings. In order to level up you need to gain experience. Usually, each time you reach the next level you will need to gain more experience than the previous level to gain another level until you reach the max level.

## Defining Experience Needed
There are 2 options for deciding how much experience is needed to gain levels.
### Experience
In the `/plugins/proskillapi/config.yml` you will find this section:
```
  # The formula used for calculating required experience
  # The formula is: x*lvl*lvl + y*lvl + z
  formula: 
    x: '1'
    y: '8'
    z: '16'

  # Whether to use a custom equation
  use-custom: 'false'

  # The custom formula to use with 'lvl' being the current player level
  # Note: this formula does not use x, y, or z. Use numbers directly
  # in the formula instead.
  custom-formula: '25(1.1^(lvl-1))'
```
#### formula
This is the default experience formula. You can edit the x, y and z settings to adjust the rate you gain experience.
#### use-custom
If you would like to use your own custom formula, then you will need to set this to true.
#### custom-formula
This is where you set your own custom formula, `use-custom` needs to be set to true for this to work.
### Experience Formulas
**Custom Operations**
The available options are:
* Addition ( + )
* Subtraction ( - )
* Multiplication ( * )
* Division ( / )
* Exponent ( ^ )
* Log ( _ )

Formulas can also use functions: 

| Function | Description| Example |
| :---:  | :---: | :---: |
| abs(x)  | Absolute value | abs(-1 * lvl) |
| ceil(x) | Rounds up | ceil(0.25 * lvl) + 4 |
| cos(x)  | Cosine using degrees | cos(360 / lvl) |
| floor(x)| Rounds down | floor(lvl * 2.25 ^ 2) |
| sqrt(x) | Square root | root(lvl * 0.3 + 2) |
| sign(x) | 1 if positive, -1 if negative, 0 if 0 | sign(cos(lvl * 20)) |
| sin(x)  | Sine using degrees | sin(lvl ^ 2) |
| sq(x)   | Square (x * x) | sq(lvl) * 2 |
| tan(x) | Tangent using degrees | tan(lvl ^ 0.1) |
### Levels
If you prefer to define the amount of experience manually for each level you can use the levels.yml file located in `/plugins/proskillapi/levels.yml`. You'll need to set this to true to enable this feature.
```
  # If false use formula
  # If true use levels.yml
  use-levels: 'false'
```
#### use-levels
If you set this to true you define experience needed using the `/plugins/proskillapi/levels.yml` file. Within this file you can set the amount of experience that is needed for each level. Each level needed is a new line in this file. You only need to list the experience needed to level up on each line. It will automatically calculate the max levels based on how many lines you add.
#### Levels.yml Example
```
level-exp: 
- '50'
- '105'
- '167'
- '235'
- '311'
```
## Exp Sources 
Experience sources are set in the dynamic editor within the class settings. These sources allow [groups][groups] to gain experience. You can enable multiple sources for each [group](groups).
| Exp Type | Description |
| :---:  | :---: |
| Mob | Gain experience when killing mobs. Experience gained from mobs and is defined in `/plugins/proskillapi/config.yml` |
| Block Break | Experience gained from breaking blocks and is defined in `/plugins/proskillapi/exp.yml` |
| Block Place | Experienced gained from placing blocks and is defined in `/plugins/proskillapi/exp.yml` |
| Craft | Experience gained from crafting and is defined in `/plugins/proskillapi/exp.yml` |
| Command | Allows giving experience using the `/class exp` command.|
| Special | If you give experience from other sources enable this. |
| Exp Bottle | Gives experience from exp bottles. |
| Smelt | Gives experience from smelting. |
| Quest | Gives experience from the Quest plugin |

## Experience File
In the `/plugins/proskillapi/exp.yml` file you will be able to define how much experience can be gained using multiple sources. Each experience source type can define [group](groups) conditions, so that only certain groups can gain experience for certain actions. The instructions for how to use [group](groups) conditions is explained in the `/plugins/proskillapi/exp.yml` file.
## break
This allows gaining experience from breaking blocks/crops.
## place
This allows gaining experience from placing blocks/crops.
## craft
This allows gaining experience from crafting items.

## Experience Boosters
Experience boosters gives a bonus to how much experience a player receives to leveling their group. (Remember, a group can be a class, race, etc and is defined in `/plugins/proskillapi/groups.yml`)

Boosters are given using permissions with any permissions plugin. We recommend using the LuckPerms permissions plugin.

### Example Experience Booster Usage
Experience can be any amount and is defined by `skillapi.exp.booster.<amount>` Where <amount> is the multiplier that modifies the base experience gained. The higher experience booster will always take higher priority over the lower amounts and they do not stack.
* Using the permission `skillapi.exp.booster.150` would give 150% multiplied by experience, which would be the same as `exp * 1.5`, which would result in a bonus to experience gains.
* Using the permission 'skillapi.exp.booster.50' would give 50% multiplied by experience, which be the same as `exp * 0.5`, which would result in less experience gained.
