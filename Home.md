# 🧙 Fabled Wiki

[cite_start]**Fabled** is a Minecraft RPG plugin that lets you create custom classes, skills, and attributes using a powerful web-based editor — no programming required. [cite: 163]
[cite_start]This wiki will guide you through everything you need to install, configure, and master Fabled for your server. [cite: 164]
---

## 📘 Getting Started

- [cite_start][[Getting Started|getting-started]] – How to install the plugin, access the web editor, and understand the basic workflow. [cite: 165]
- [cite_start][[Web Editor Overview|web-editor-overview]] – Learn how the web editor connects to the backend, manages sessions, and exports YAML files. [cite: 166]
---

## ⚔️ Creating Custom Content

### 🏹 Classes
- [cite_start][[Creating Classes|creating-classes]] – How to define class trees and profession paths. [cite: 167]
### ✨ Skills
- [cite_start][[Creating Skills|creating-skills]] – How to build skills using mechanics, triggers, and effects. [cite: 168]
- [cite_start][[Blockly Mode (Optional)|blockly-mode]] – Use a visual block-based skill editor instead of the node system. [cite: 169]
### 📊 Attributes
- [cite_start][[Creating Attributes|creating-attributes]] – Create stat categories players can invest in. [cite: 170]
- [cite_start][[Attribute Scaling Guide|attributes-guide]] – How formulas work and affect gameplay balance. [cite: 171]
### 💾 Exporting
- [cite_start][[Exporting Files|exporting-files]] – Properly exporting files from the web editor into your server directory. [cite: 172]
---

## ⚙️ Plugin Configuration

[cite_start]Each section below corresponds to part of `config.yml` or other YAML files in the Fabled plugin directory. [cite: 173]
### 🔧 config.yml Sections

- [[Accounts|config-accounts]]
- [[Targeting|config-targeting]]
- [[Saving|config-saving]]
- [[Classes|config-classes]]
- [[Mana|config-mana]]
- [[Skills|config-skills]]
- [[Items|config-items]]
- [[GUI|config-gui]]
- [[PVP|config-pvp]]
- [[Casting|casting-modes]]
- [[Interaction|config-interaction]]
- [[Click Combos|config-click-combos]]
- [[Skill Bar|config-skill-bar]]
- [[Experience|config-experience]]
- [[Logging|config-logging]]
- [[Scoreboard|config-scoreboard]]
- [[Worlds|config-worlds]]

### 📁 Other Config Files

- [cite_start][[attributes.yml|attributes-yml]] – Global attribute definitions and scaling logic. [cite: 174]
- [[commands.yml|commands-yml]] – Custom command structure and syntax.
- [cite_start][[effects.yml|effects-yml]] – Defines custom particle shapes for skills. [cite: 175]
- [cite_start][[exp.yml|exp-yml]] – Per-entity XP configuration. [cite: 176]
- [cite_start][[groups.yml|groups-yml]] – Class group definitions and point scaling. [cite: 177]
- [[gui.yml|gui-yml]] – Auto-generated GUI layouts.
- [[language.yml|language-yml]] – Message customization.
- [cite_start][[levels.yml|levels-yml]] – Leveling behavior per group. [cite: 178]
- [[tool.yml|tool-yml]] – Defines extra icon items for GUI menus.
- [[tool-config.json|tool-config]] – Stores icon caching and editor visuals.
- [cite_start][[worldGuard.yml|worldguard-yml]] – Region rules when using WorldGuard. [cite: 179]

---

## 📂 Plugin Data Folders

- [cite_start][[data folder|data-folder]] – Internal storage of generated backups, logs, and cache. [cite: 180]
- [cite_start][[images folder|images-folder]] – Contains PNGs used for Particle Image mechanic. [cite: 181]
- [cite_start][[players folder|players-folder]] – Holds player stats, skills, and account data (do not edit manually). [cite: 182]
---

## 🎯 Skills System

- [cite_start][[Targeting Types|skill-targeting]] – Describes all target types and logic. [cite: 183]
- [cite_start][[Conditions & Mechanics|conditions-and-mechanics]] – Full list of mechanics, triggers, and conditions. [cite: 184]
- [cite_start][[Formulas & Scaling|formulas-and-scaling]] – Math expressions used in dynamic skill scaling. [cite: 185]
---

## 🔌 Integration & Permissions

- [cite_start][[Commands|commands]] – List of all commands, arguments, and permissions. [cite: 186]
- [cite_start][[Permissions|permissions]] – Permission nodes for each feature and command. [cite: 187]
- [cite_start][[PlaceholderAPI Placeholders|placeholderapi]] – All usable placeholders for scoreboards and GUIs. [cite: 188]
- [[Supported Plugins|supported-plugins]]
- [cite_start][[Deprecated Placeholders]] [cite: 189]

---

## 🧪 Troubleshooting & Help

- [cite_start][[Common Errors|common-errors]] – Problems and solutions for skill setup, placeholders, and more. [cite: 190]
- [cite_start][[Debugging & Testing Skills|testing-and-debugging]] – How to test signal paths, effects, and GUI behavior. [cite: 191]
- [cite_start][[Frequently Asked Questions|faq]] – Quick answers to common player and admin questions. [cite: 192]
---

## 🧩 Menu Editor

- [cite_start][[class-customize]] – Learn to customize skill/class GUI menus using `/class customize`. [cite: 193]
---

## 🌟 Extras

- [[Example Classes & Skills|example-classes]] – Sample content to inspire your design.