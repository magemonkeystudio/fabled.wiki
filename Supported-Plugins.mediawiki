== ProSkillAPI Parties ==
* Allows you to create parties that shares experience/items with party members
* Available placeholders for ProSkillAPI parties are [[Proskillapi:Placeholders#Global_Placeholders|here]].

== [http://dev.bukkit.org/bukkit-plugins/vault/ Vault] ==
ProSkillAPI allows for skills setting permissions through Vault

== [https://www.spigotmc.org/resources/libs-disguises.81/ Lib's Disguises] ==
PROSKILLAPI allows for disguising players and mobs in skills through Lib's Disguises

== [http://dev.bukkit.org/bukkit-plugins/skillapi-parties/ Parties] ==
Parties is a SkillAPI-specific party plugin that allows for shared experience between members. It also has built-in support for the "Instances" plugin.

== [http://dev.bukkit.org/bukkit-plugins/mythicmobs/ Mythic Mobs] ==
* The following is an example mythicmob skill that would give 10 class experience when the mob dies.
<pre>
  Skills:
  - command{c="class exp %player% 10"} @trigger ~onDeath
</pre>

* The following is an example mythicmob skill that allows mythic mobs to cast ProSkillAPI skills.
* The only thing you need to do is change "skillname" to the name of your skill.
* With this skill the mythic mob would cast the skill every 100 ticks.
<pre>
  Skills:
  - command{c="class mobcast <mob.uuid> skillname"} @Target ~onTimer:100
</pre>
* In the online editor you will find a condition that will check for a Mythic Mob.
* This allows you to require parts of your skill to require a certain mythic mob in order for the skill to execute.

== [http://dev.bukkit.org/bukkit-plugins/betonquest/ Beton Quest] ==
Beton Quests provides built-in options for use with PROSKILLAPI.

== [https://www.spigotmc.org/resources/quests.3711/ Quests] ==
PROSKILLAPI adds a module for the Quests plugin, allowing quests to require or reward players with PROSKILLAPI features.

'''Rewards'''
{| class="wikitable"
|-
| Experience || This provides Quests with a reward option that gives a player class experience for PROSKILLAPI
|-
| Class || This provides Quests with a reward option that sets the class of a player, allowing for quests that can progress a player through their class progression.
|}

'''Requirements'''
{| class="wikitable"
|-
| Class Level Requirement || This provides Quests with a requirement option that requires a player to be a certain class level.
|-
| Class Requirement || This provides Quests with a requirement option that requires a player to be a certain class or a profession of that class. Multiple classes are also supported by separating them with commas (e.g. Warrior,Magician)
|}

== Citizens ==
{| class="wikitable"
|-
! TRAIT !! DESCRIPTION
|-
| essences-merchant || Opens Essences Merchant Socketing GUI.
|-
| gems-merchant || Opens Gems Merchant Socketing GUI.
|-
| runes-merchant || Opens Runes Merchant Socketing GUI.
|-
| dismantle || Opens Dismantle module GUI.
|-
| extractor || Opens Extractor module GUI.
|-
| magicdust || Opens Magic Dust module GUI.
|-
| repair || Opens Repair module GUI.
|-
| sell || Opens Sell module GUI.
|}