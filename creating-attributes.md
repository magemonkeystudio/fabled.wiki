# 🧬 Creating Attributes

Attributes define player stats like Strength, Dexterity, Vitality, etc. These values can influence player health, mana, regeneration, skill effects, movement speed, damage, and more.

Attributes are created and managed using the **Fabled Web Editor**, which allows you to visually configure scaling, stat modifiers, and skill integration — no YAML editing required.

---

## ➕ Creating an Attribute

1. Click the **Attributes** tab at the top of the web editor.
2. Click **➕ Add Attribute** in the sidebar.
3. Enter a **name** (internal key) and a **display name**.
4. Choose an icon material and optionally set model data and lore.

---

## 📦 Attribute Fields

| Field | Description |
|-------|-------------|
| **Name** | Internal key used in logic and placeholders |
| **Display Name** | What players see in menus |
| **Max** | Maximum number of points the player can invest |
| **Base Cost** | Skill point cost for level 1 |
| **Cost Modifier** | How much the cost increases per level |
| **Icon** | Material and optional lore/model used for display |

---

## 📐 Stat Modifiers

You must select one or more **Stat Modifiers** in the editor to apply attribute effects globally or passively. These directly modify a player's statistics using a formula you define.

### General Modifiers

| Stat Modifier           | Description                                                                          |
| :---------------------- | :----------------------------------------------------------------------------------- |
| `health`                | Modifies the player's maximum health.                                                |
| `mana`                  | Modifies the player's maximum mana.                                                  |
| `mana-regen`            | Modifies the rate at which the player regenerates mana.                              |
| `cooldown`              | Reduces the cooldown time for skills. A value of `0.1` represents a 10% reduction.   |
| `exp`                   | Increases the amount of class experience gained from all sources.                    |
| `move-speed`            | Modifies the player's movement speed.                                                |
| `attack-speed`          | Modifies the player's attack speed (weapon recharge time). _(1.9+)_                   |
| `armor`                 | Modifies the player's base armor points for damage mitigation.                       |
| `armor-toughness`       | Modifies the player's armor toughness, which reduces damage from high-damage attacks. _(1.9+)_ |
| `melee-damage`          | Increases damage dealt by melee attacks.                                             |
| `melee-defense`         | Reduces damage taken from melee attacks.                                             |
| `physical-damage`       | Increases damage dealt by physical attacks (both melee and projectile).              |
| `physical-defense`      | Reduces damage taken from physical attacks (both melee and projectile).              |
| `projectile-damage`     | Increases damage dealt by projectile attacks.                                        |
| `projectile-defense`    | Reduces damage taken from projectile attacks.                                        |
| `skill-damage`          | Increases damage dealt by all skills.                                                |
| `skill-defense`         | Reduces damage taken from all skills.                                                |
| `skill-damage-<type>`   | Increases damage for skills of a specific `<type>` (e.g., `skill-damage-fire`).      |
| `skill-defense-<type>`  | Reduces damage from skills of a specific `<type>` (e.g., `skill-defense-magic`).     |
| `defense-<damagecause>` | Reduces damage from a specific vanilla damage cause (e.g., `defense-fall`, `defense-block_explosion`). |
| `rpgdamage-<type>`      | Increases RPG damage of a specific type. _(Requires Divinity)_                       |
| `rpgdefense-<type>`     | Increases RPG defense against a specific type. _(Requires Divinity)_                 |
| `hunger`                | Modifies how long the hunger bar lasts.                                              |
| `hunger-heal`           | Modifies the amount of health regained while satiated.                               |
| `knockback-resist`      | Modifies the chance to resist knockback. A value of `1.0` is 100% resistance. _(1.9+)_ |
| `luck`                  | Modifies the player's luck, affecting loot tables. _(1.9+)_                          |

### 1.21+ Generic Attributes

These modifiers correspond to the vanilla Minecraft attribute system introduced in version 1.21.

| Stat Modifier                     | Description                                                                  |
| :-------------------------------- | :--------------------------------------------------------------------------- |
| `attack-damage`                   | Modifies the base damage of all attacks.                                     |
| `attack-knockback`                | Modifies the amount of knockback dealt by attacks.                           |
| `absorption`                      | Modifies the maximum amount of absorption hearts a player can have.          |
| `scale`                           | Modifies the entity's visual size.                                           |
| `step-height`                     | Modifies the maximum height an entity can step up without jumping.           |
| `jump-strength`                   | Modifies the height of an entity's jump.                                     |
| `gravity`                         | Modifies the gravitational force applied to the entity.                      |
| `safe-fall-distance`              | Modifies the fall distance from which an entity can land without taking damage. |
| `fall-damage-multiplier`          | Modifies the amount of damage taken from falling.                            |
| `burning-time`                    | Modifies the duration an entity stays on fire.                               |
| `explosion-knockback-resistance`  | Modifies resistance to knockback from explosions.                            |
| `water-movement-efficiency`       | Modifies movement speed efficiency while in water.                           |
| `movement-efficiency`             | Modifies movement speed efficiency on land.                                  |
| `oxygen-bonus`                    | Modifies how long an entity can stay underwater before drowning.             |

### 1.21+ Player-Only Attributes

These are special attributes from the 1.21 update that only apply to players.

| Stat Modifier                | Description                                                |
| :--------------------------- | :--------------------------------------------------------- |
| `block-interaction-range`    | Modifies the player's reach for interacting with blocks.   |
| `entity-interaction-range`   | Modifies the player's reach for interacting with entities. |
| `block-break-speed`          | Modifies how fast the player can mine or break blocks.     |
| `mining-efficiency`          | Alias for `block-break-speed`.                             |
| `submerged-mining-speed`     | Modifies mining speed while the player is submerged in water. |
| `sneaking-speed`             | Modifies the player's movement speed while sneaking.       |
| `sweeping-damage-ratio`      | Modifies the damage dealt by sweeping sword attacks.       |

---

## 🎯 Skill Component Modifiers

Attributes can scale parts of a skill by modifying specific **Mechanic**, **Target**, or **Condition** components.

### Format:

```
<Component>-<Key>: 'formula'
```

#### Examples:

- `Damage-value: 'a * 0.02 + 1 * v'`  
  → Damage increases 2% per attribute point.

- `Particle Projectile-amount: 'a * 0.5 + v'`  
  → Fires more particles based on attribute.

#### Conditional Targeting:
Apply formulas only when certain metadata is present:

```
Damage-value: 'a*0.05+1*v:icon-key=fireball|a*0.02+1*v'
```

- 5% increase for `icon-key=fireball`
- 2% increase for all other cases

---

## ✍️ Formula Variables

These variables can be used in any scaling formula:

- `a` — Attribute value
- `v` — Skill level
- `c` — Player class level
- `t` — Target’s class level

---

## 💬 Placeholders in Icon Lore

Use the following placeholders in the attribute’s icon lore to show dynamic info:

| Placeholder | Description |
|-------------|-------------|
| `{amount}`   | Stage value for invested points only |
| `{total}`    | Stage value for invested + class bonuses |
| `{max}`      | Max value that can be invested |
| `{cost}`     | Cost to upgrade to next level |
| `{invested}` | Total attribute points spent |
| `{ap}`       | Current unspent attribute points |

---

## 💾 Saving & Exporting

When you’re finished configuring the attribute:

1. Click 💾 **Save** to export the current attribute.
2. Or use the **Backup All** button to download all attributes, classes, and skills to your device.
3. Place the `attributes.yml` file in:
   ```
   /plugins/Fabled/
   ```
4. Reload with:
   ```
   /fabled reload
   ```

---

## 🔗 Related Pages

- [[Creating Classes|creating-classes]]
- [[Creating Skills|creating-skills]]
- [[Formulas & Scaling|formulas-and-scaling]]
- [[Conditions & Mechanics|conditions-and-mechanics]]
