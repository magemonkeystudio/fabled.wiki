# 🧩 Supported Plugins

Fabled supports several third-party plugins to enhance compatibility and gameplay. These plugins are not developed specifically for Fabled, but integrate through APIs or general plugin features.

If you're looking for plugins made *specifically* for Fabled, see:  
👉 [[Addon Plugins|addon-plugins]]

---

## 📦 PlaceholderAPI

- **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)**  
  Lets you display Fabled data (class, level, mana, skill names, etc.) in other plugins like:
  - TAB
  - FeatherBoard
  - DeluxeMenus
  - Scoreboards

> See [[PlaceholderAPI Placeholders|placeholderapi]] for a full list of usable placeholders.

---

## 🌍 WorldGuard

- **[WorldGuard](https://enginehub.org/worldguard/)**  
  Supported via `worldGuard.yml` to restrict or allow:
  - Skill usage in specific regions
  - Experience gain in certain zones

This makes it easy to create safe zones, PvP-free regions, or training areas.

---

## 👾 MythicMobs

- **[MythicMobs](https://www.spigotmc.org/resources/mythicmobs.5702/)**  
  MythicMobs can be used with Fabled classes and skills to:
  - Trigger Fabled skills from MythicMobs events
  - Give mobs class-like mechanics
  - Enhance boss fights with RPG-style abilities

> Some server owners use Fabled skills to simulate mob abilities or scaling.

**Fabled Skill Example:**
```
Dummy:
  Type: ZOMBIE
  Display: 'Dummy'
  Health: 400000000
  Damage: 5
  Equipment:
    - leather_chestplate{color=BROWN} CHEST (Where to add Divinity Equipment)
  Disguise: armorstand
  Skills:
  - skill{s=BasicMeleeAttack} @Target ~onAttack 0.5
```
Called Skill:
```
BasicMeleeAttack:
  Skills:
  - cancelevent
  - command{c="class mobcast <mob.uuid> basis_melee_attack"} @Target
```
---

## 👤 Citizens

- **[Citizens](https://www.spigotmc.org/resources/citizens.13811/)**  
  Allows creation of scripted NPCs. While not directly integrated, Citizens can:
  - Run `/class`, `/skill`, or other Fabled commands via traits or scripts
  - Act as trainers, quest givers, or class vendors

---

## 🧾 TAB, FeatherBoard, and Scoreboards

- **[TAB](https://www.mc-market.org/resources/14009/)**  
- **[FeatherBoard](https://www.spigotmc.org/resources/featherboard.2691/)**  

Both support PlaceholderAPI and can show:
- Player class
- Level
- Attributes
- Mana
- Skill bar data

> These make it easy to create dynamic HUDs for RPG tracking.

---

## 🔗 Related Pages

- [[Addon Plugins|addon-plugins]]
- [[Getting Started|getting-started]]
- [[PlaceholderAPI Placeholders|placeholderapi]]
- [[worldGuard.yml|worldguard-yml]]
