# 📈 Config: Experience

The `Experience` section of `config.yml` controls how players gain class experience, whether XP orbs are used, and how experience values are calculated or displayed.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ Experience Settings

### `'use-exp-orbs': true|false`

- Enables vanilla XP orb collection for class experience
- If `false`, uses defined mob yields only

---

### `'block-mob-spawner': true|false`

- Prevents XP gain from mobs spawned via spawners

---

### `'block-mob-egg': true|false`

- Prevents XP gain from mobs spawned by spawn eggs

---

### `'block-creative': true|false`

- Prevents players in Creative Mode from earning XP

---

## 💬 Messaging

| Setting | Description |
|--------|-------------|
| `'exp-message-enabled'` | Show message when XP is gained |
| `'level-message-enabled'` | Show message when leveling up |
| `'lose-exp-message'` | Show message when XP is lost |
| `'lose-level-message'` | Show message when level is lost |

---

## 🌍 Blacklist: No XP Loss

```yaml
'lose-exp-blacklist':
  - 'pvpWorld'
```

- Players in these worlds will not lose XP on death

---

## 📊 Leveling Curve

### `'use-levels': true|false`

- `true` = Uses external `leveling.yml`
- `false` = Uses formula below

### `'formula':`

```yaml
formula:
  x: '1'
  y: '8'
  z: '16'
```

Used if `use-levels` is `false`. Formula:  
```
x * lvl * lvl + y * lvl + z
```

---

### `'use-custom': true|false`

- If `true`, the custom formula is used instead of x/y/z

### `'custom-formula':`

```yaml
'custom-formula': '25(1.1^(lvl-1))'
```

Use `lvl` as the player's current level

---

## 🧟 Mob XP Yields (if `use-exp-orbs: false`)

```yaml
yields:
  zombie: '2'
  blaze: '10'
  wither: '500'
  player: '5'
```

---

## 🔗 Related Pages

- [[exp.yml|exp-yml]]
- [[leveling.yml|leveling-yml]]
- [[Creating Classes|creating-classes]]
