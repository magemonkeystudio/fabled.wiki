# 🛠️ Config: Skills

The `Skills` section of `config.yml` controls how skills behave in terms of downgrading, messages, refunds, and certain block-related mechanics.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ Skill Behavior

### `'allow-downgrade': true|false`
Allows players to downgrade previously upgraded skills to reallocate points.

---

### `'show-messages': true|false`
Displays a message when a player casts a skill.

---

### `'message-radius': <blocks>`
Sets how far from the player a skill's cast message is shown to others.

---

### `'knockback-no-damage': true|false`
Applies knockback even when skill-based damage is blocked.

---

### `'refund-on-change': true|false`
Refunds skill points to the player when using `/class changeclass`.

---

## ⛏️ Block Mechanic Filter

### `'block-filter':`
A list of block names to ignore when using the **Block** mechanic in dynamic skills.  
Wildcards (`*`) can be used to match groups of materials.

```yaml
block-filter:
  - 'chest'
  - 'ender chest'
  - 'trapped chest'
  - 'redstone*'
  - 'oak sign'
  - 'spruce sign'
  - 'birch sign'
  - 'jungle sign'
  - 'acacia sign'
  - 'dark oak sign'
  - 'crimson sign'
  - 'warped sign'
  - 'spruce wall sign'
  - 'birch wall sign'
  - 'jungle wall sign'
  - 'acacia wall sign'
  - 'dark oak wall sign'
  - 'crimson wall sign'
  - 'warped wall sign'
```

---

## 🔗 Related Pages

- [[creating-skills]]
- [[formulas-and-scaling]]
- [[conditions-and-mechanics]]
