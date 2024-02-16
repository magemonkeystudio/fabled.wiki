ProSkillAPI can be set to only work in certain worlds or disable them in other worlds. This is good when you don't want ProSkillAPI's skills interfering with other game modes.

## World Restrictions
World restrictions are controlled in the `/plugins/proskillapi/config.yml` file within the `Worlds` section of the config.

If you want to enable world restrictions set `enable` to true.

## Enabling
After setting the world restriction option to true you will need to determine how you want to restrict worlds.
* If `use-as-anabling` is set to true, then only worlds in the list will let players use proskillapi.
* If `use-as-anabling` is set to false, then only worlds not in the list will let players use proskillapi.

## Worlds
The worlds list is where you determine which worlds will be in the list. You can have unlimited worlds listed.