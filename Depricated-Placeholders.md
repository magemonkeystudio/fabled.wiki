# 🔣 Deprecated Placeholders

Fabled supports PlaceholderAPI (PAPI), allowing you to display RPG information in external plugins like TAB, DeluxeMenus, scoreboards, holograms, and more.

This page lists older `%fabled_default_...%`, `%fabled_player_...%`, and `%fabled_group_...%` style placeholders that have been deprecated in favor of a cleaner, unified `%fabled_...%` system.

> ⚠️ These placeholders are no longer recommended. Use the updated versions listed on [[placeholderapi]] instead.

---

## 🧍 Default Player Placeholders (deprecated)

These refer to the player’s current (default) group/class:

```yaml
%fabled_default_currentlevel%
%fabled_default_maxlevel%
%fabled_default_currentmana%
%fabled_default_scurrentmana%
%fabled_default_currentmaxmana%
%fabled_default_scurrentmaxmana%
%fabled_default_currenthealth%
%fabled_default_scurrenthealth%
%fabled_default_currentmaxhealth%
%fabled_default_scurrentmaxhealth%
%fabled_default_currentexp%
%fabled_default_scurrentexp%
%fabled_default_currentrequiredexp%
%fabled_default_scurrentrequiredexp%
%fabled_default_currentgroupname%
%fabled_default_currentclassname%
%fabled_default_currentprefix%
%fabled_default_scurrentprefix%
%fabled_default_currentmananame%
%fabled_default_scurrentmananame%
%fabled_default_currentavailableskillpoints%
%fabled_default_currentavailableattributepoints%
%fabled_default_skillpoints%
```

---

## 👤 Player Group Placeholders (deprecated)

These apply to specific groups the player is in:

```yaml
%fabled_player_<group>_attribute:<attribute>%
%fabled_player_<group>_availableattributepoints%
%fabled_player_<group>_investedattributepoints%
%fabled_player_<group>_availableskillpoints%
%fabled_player_<group>_skillevel:<skill>%
%fabled_player_<group>_mainclass%
%fabled_player_<group>_level%
%fabled_player_<group>_currentexp%
%fabled_player_<group>_requiredexp%
%fabled_player_<group>_scurrentexp%
%fabled_player_<group>_srequiredexp%
%fabled_player_<group>_currentmana%
%fabled_player_<group>_maxmana%
%fabled_player_<group>_scurrentmana%
%fabled_player_<group>_smaxmana%
%fabled_player_<group>_scurrenthealth%
%fabled_player_<group>_smaxhealth%
```

---

## 🏷️ Group Placeholders (deprecated)

These display info about a class/group regardless of player status:

```yaml
%fabled_group_<group>_basehealth%
%fabled_group_<group>_sbasehealth%
%fabled_group_<group>_basemana%
%fabled_group_<group>_sbasemana%
%fabled_group_<group>_healthat:<level>%
%fabled_group_<group>_shealthat:<level>%
%fabled_group_<group>_manaat:<level>%
%fabled_group_<group>_smanaat:<level>%
%fabled_group_<group>_healthscale%
%fabled_group_<group>_manascale%
%fabled_group_<group>_manaregen%
%fabled_group_<group>_mananame%
%fabled_group_<group>_smananame%
%fabled_group_<group>_maxlevel%
%fabled_group_<group>_requiredexpat:<level>%
%fabled_group_<group>_parent%
%fabled_group_<group>_children%
%fabled_group_<group>_schildren%
%fabled_group_<group>_prefix%
%fabled_group_<group>_sprefix%
```

---

## 🔗 Related Pages

- [[placeholderapi]] – Full list of supported and current placeholders
- [[Formulas & Scaling|formulas-and-scaling]]
- [[Testing & Debugging|testing-and-debugging]]
