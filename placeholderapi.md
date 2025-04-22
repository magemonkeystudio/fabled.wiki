# 🌐 PlaceholderAPI Placeholders

This page lists all available placeholders provided by Fabled that can be used inside PlaceholderAPI-supported plugins, menus, scoreboards, and GUIs.

> 🛠️ Most placeholders support optional formatting by adding `[f]` to display cleaner numbers or remove color codes.

---

## 📚 Overview

Some important notes:

- `[_group]` is optional. If left out, it defaults to the player's `main-class-group` set in `config.yml`.
- `[_attribute]` is optional where relevant.
- `[f]` is optional and changes the output into a GUI-friendly format.
- Other placeholders **must** have all required parameters or they may return unexpected results.

---

## 🧙‍♂️ Class Placeholders

```yaml
%fabled_level[_group]%
%fabled_maxlevel[_group]%
%fabled_totallevel%
%fabled_totalmaxlevel%
%fabled_[f]prefix[_group]%
%fabled_[f]class[_group]%
%fabled_group%
%fabled_parent[_group]%
%fabled_[f]children[_group]%
```

---

## ❤️ Health Placeholders

```yaml
%fabled_[f]health%
%fabled_[f]maxhealth%
%fabled_[f]basehealth[_group]%
%fabled_[f]healthat_[level][_group]%
%fabled_healthscale[_group]%
```

---

## 🔵 Mana Placeholders

```yaml
%fabled_[f]mana%
%fabled_[f]maxmana%
%fabled_[f]mananame%
%fabled_[f]basemana[_group]%
%fabled_[f]manaregen[_group]%
%fabled_[f]manaat_[level][_group]%
%fabled_manascale[_group]%
```

---

## 📈 Leveling Placeholders

```yaml
%fabled_attribute[_attribute]%
%fabled_attributepoints%
%fabled_[f]currentexp[_group]%
%fabled_[f]requiredexp[_group]%
%fabled_[f]requiredexpat_[level][_group]%
%fabled_skillpoints[_group]%
%fabled_maxskillpoints%
```

---

## 👤 Account Placeholders

```yaml
%fabled_accounts%
%fabled_accountlimit%
%fabled_currentaccount%
%fabled_accountinfo_[id]_[Fabled Placeholder]%
```

---

## 📋 Variables and Flags

```yaml
%fabled_flag_[flagname]%
%fabled_flagleft_[flagname]%
%fabled_[f]value_[valuename]%
```

---

## ⚔️ Skill Placeholders

```yaml
%fabled_skilllevel_[skillname]%
%fabled_skillmaxlevel_[skillname]%
%fabled_skillrequiredlevel_[skillname]%
%fabled_skilltype_[skillname]%
%fabled_skillcost_[skillname]%
%fabled_[f]skillmanacost_[skillname]%
%fabled_[f]skillcooldown_[skillname]%
%fabled_[f]skillcooldownleft_[skillname]%
%fabled_[f]skillmessage_[skillname]%
%fabled_skillmodeldata_[skillname]%
%fabled_[f]skills%
%fabled_skillsname_[slot]%
%fabled_skillsinfo_[slot]_[Fabled Skill Placeholder]%
%fabled_casting%
%fabled_castingname_[slot]%
%fabled_castinginfo_[slot]_[Fabled Skill Placeholder]%
```

> 📢 Some casting placeholders (`%fabled_casting%`, etc.) only work when using `ACTION_BAR`, `TITLE`, `SUBTITLE`, or `CHAT` casting modes in your config.yml.

---

## ⚙️ Dynamic Editor Placeholders

These are **only usable inside the Dynamic Editor** (not in PlaceholderAPI-supported plugins).

```yaml
{attr:cooldown}
{attr:mana}
{attr:cost}
{req:cost}
{attr:level}
{req:level}
{level}/{max}
{type}
{name}
{skill_points}
```

---

## 🔥 Deprecated Placeholders

These placeholders have been replaced and are not recommended for new setups:

```yaml
%fabled_default_currentlevel%
%fabled_default_maxlevel%
%fabled_default_currentmaxmana%
%fabled_default_scurrentmaxmana%
%fabled_default_currentmana%
%fabled_default_scurrentmana%
%fabled_default_currentmaxhealth%
%fabled_default_scurrentmaxhealth%
%fabled_default_currenthealth%
%fabled_default_scurrenthealth%
%fabled_default_currentmananame%
%fabled_default_scurrentmananame%
%fabled_default_currentgroupname%
%fabled_default_currentclassname%
%fabled_default_currentavailableattributepoints%
%fabled_default_currentprefix%
%fabled_default_scurrentprefix%
%fabled_default_currentexp%
%fabled_default_scurrentexp%
%fabled_default_currentrequiredexp%
%fabled_default_scurrentrequiredexp%
%fabled_default_currentavailableskillpoints%
```

---

## 🔗 Related Pages

- [[PlaceholderAPI Placeholders|placeholderapi]]
- [[Creating Skills|creating-skills]]
- [[Config: GUI|config-gui]]
