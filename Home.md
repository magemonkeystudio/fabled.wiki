# 🧙 Fabled Wiki

**Fabled** is a Minecraft RPG plugin that lets you create custom classes, skills, and attributes using a powerful web-based editor — no programming required.
This wiki will guide you through everything you need to install, configure, and master Fabled for your server.
---

## 📘 Getting Started

- [[Getting Started|getting-started]] – How to install the plugin, access the web editor, and understand the basic workflow.
- [[Web Editor Overview|web-editor-overview]] – Learn how the web editor connects to the backend, manages sessions, and exports YAML files.
---

## ⚔️ Creating Custom Content

### 🏹 Classes
- [[Creating Classes|creating-classes]] – How to define class trees and profession paths.
### ✨ Skills
- [[Creating Skills|creating-skills]] – How to build skills using mechanics, triggers, and effects.
- [[Blockly Mode (Optional)|blockly-mode]] – Use a visual block-based skill editor instead of the node system.
### 📊 Attributes
- [[Creating Attributes|creating-attributes]] – Create stat categories players can invest in.
- [[Attribute Scaling Guide|attributes-guide]] – How formulas work and affect gameplay balance.
### 💾 Exporting
- [[Exporting Files|exporting-files]] – Properly exporting files from the web editor into your server directory.
---

## ⚙️ Plugin Configuration

Each section below corresponds to part of `config.yml` or other YAML files in the Fabled plugin directory.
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

- [[attributes.yml|attributes-yml]] – Global attribute definitions and scaling logic.
- [[commands.yml|commands-yml]] – Custom command structure and syntax.
- [[effects.yml|effects-yml]] – Defines custom particle shapes for skills.
- [[exp.yml|exp-yml]] – Per-entity XP configuration.
- [[groups.yml|groups-yml]] – Class group definitions and point scaling.
- [[gui.yml|gui-yml]] – Auto-generated GUI layouts.
- [[language.yml|language-yml]] – Message customization.
- [[levels.yml|levels-yml]] – Leveling behavior per group.
- [[tool.yml|tool-yml]] – Defines extra icon items for GUI menus.
- [[tool-config.json|tool-config]] – Stores icon caching and editor visuals.
- [[worldGuard.yml|worldguard-yml]] – Region rules when using WorldGuard.

---

## 📂 Plugin Data Folders

- [[data folder|data-folder]] – Internal storage of generated backups, logs, and cache.
- [[images folder|images-folder]] – Contains PNGs used for Particle Image mechanic.
- [[players folder|players-folder]] – Holds player stats, skills, and account data (do not edit manually).
---

## 🎯 Skills System

- [[Targeting Types|skill-targeting]] – Describes all target types and logic.
- [[Conditions & Mechanics|conditions-and-mechanics]] – Full list of mechanics, triggers, and conditions.
- [[Status Effects|status-effects]] – Explains core statuses like stun, root, silence, and absorb.
- [[Formulas & Scaling|formulas-and-scaling]] – Math expressions used in dynamic skill scaling.
---

## 🔌 Integration & Permissions

- [[Commands|commands]] – List of all commands, arguments, and permissions.
- [[Permissions|permissions]] – Permission nodes for each feature and command.
- [[PlaceholderAPI Placeholders|placeholderapi]] – All usable placeholders for scoreboards and GUIs.
- [[Supported Plugins|supported-plugins]] - Other plugins that can be used with Fabled, like Divinity and Mythicmobs.
- [[Deprecated Placeholders]] - These placeholders are no longer supported and need to updated ASAP with [[PlaceholderAPI Placeholders|placeholderapi]]

---

## 🧪 Troubleshooting & Help

- [[Common Errors|common-errors]] – Problems and solutions for skill setup, placeholders, and more.
- [[Debugging & Testing Skills|testing-and-debugging]] – How to test signal paths, effects, and GUI behavior.
- [[Frequently Asked Questions|faq]] – Quick answers to common player and admin questions.
---

## 🧩 Menu Editor

- [[class-customize]] – Learn to customize skill/class GUI menus using `/class customize`.
---

## 🌟 Extras

- [[Example Classes & Skills|example-classes]] – Sample content to inspire your design.