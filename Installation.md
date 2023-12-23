== Step 1 - Download ==
The latest versions of PROSKILLAPI and it's dependency MCCORE support many server versions, so regardless of what server you are running, you will want the latest build. You can download the latest PROSKILLAPI and MCCORE . They can be found here:
* [https://www.promcteam.com/marketplace/resources/proskillapi-custom-classes-skills-with-online-editor.7/ PROSKILLAPI]
* [https://www.promcteam.com/marketplace/resources/mccore.8/ MCCORE]

== Step 2 - Install ==
Installing PROSKILLAPI is the same as any other plugin, just add it to your server's plugin folder along with MCCORE. The first time you run the server will generate all of the config files and folders needed.

== Step 3 - Configuration ==
There is a large amount of available configuration available. Each file has commented options so you can easily read through them to see what you can change. Most major features are disabled by default to make the plugin as lightweight as possible, so you should look through them to see what you want enabled. The available files are:
{| class="wikitable"
|-
| config.yml || The main config file with general plugin settings (START HERE)
|-
| attributes.yml || Can customize attributes, including effects and names 
|-
| commands.yml || Can enable/disable commands and change messages or what to type 
|-
| groups.yml || Has class options such as exp lost on death, mana regen, and profess options
|-
| language.yml || Contains most messages sent to players 
|-
| schemes.yml || Has settings for map menus such as used fonts 
|}

== Step 4 - Making Skills and Classes ==
Once you have the plugin set up, it's time to make your own skills and classes or [[Examples|choose examples]] to use. Developers can create them using the Code API and non-developers can use the Dynamic Editor. You can find tutorials for either of these methods here:
* [[DynamicEditor|Dynamic Editor]]
