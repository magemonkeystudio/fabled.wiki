# 🔮 Config: Mana

The `mana` section in `config.yml` controls global mana regeneration and behavior.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ Mana Options

### `regen-interval: <ticks>`

- How often (in ticks) players regenerate mana.
- Example:  
  `regen-interval: 40` → regenerates every 2 seconds (20 ticks = 1 second)

---

### `regen-in-combat: true|false`

- If `true`, players will regenerate mana while in combat.
- If `false`, regeneration pauses during combat.

---

### `regen-out-of-combat: true|false`

- If `true`, players regenerate mana when not in combat.

---

## 🔗 Related Pages

- [[Creating Classes|creating-classes]]
- [[Creating Attributes|creating-attributes]]
- [[Creating Skills|creating-skills]]
