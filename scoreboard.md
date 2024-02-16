In order to use the built in scoreboard you will need to enable it in the `/plugins/proskillapi/config.yml` file.

## Scoreboard Formatting
There are multiple ProSkillAPI [placeholders](placeholders) available and the scoreboard supports PAPI [placeholders](placeholders) for using papi supported placeholders from other plugins.
```
  #setting this to false will disable/hide the scoreboard in game.
  enabled: 'true'
  title: '&6&l%sapi_default_currentclassname%'
  format: 
  - '&2Health &c%sapi_default_scurrenthealth%'
  - '&2Level &a%sapi_default_currentlevel%'
  - '&2Exp &a%sapi_default_scurrentexp%'
  - '&2AP &a%sapi_default_attributepoints%'
```
