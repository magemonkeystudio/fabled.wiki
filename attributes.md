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