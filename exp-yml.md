# 📈 exp.yml

The `exp.yml` file defines experience requirements per level and how much XP players gain from various sources.

File location:
```
/plugins/Fabled/exp.yml
```

---

## 🧮 Level Curve

### `leveling:`  
Maps each level to its required XP.

```yaml
leveling:
  1: 0
  2: 100
  3: 300
  4: 600
  5: 1000
  ...
```

You can define XP all the way up to your server’s maximum level (as set in `config.yml`).

---

## 🎯 XP Sources

```yaml
sources:
  mobs: true
  blocks: false
  exp-orbs: true
  commands: true
```

- `mobs`: Gain XP from killing mobs
- `blocks`: Gain XP from breaking blocks (e.g., mining)
- `exp-orbs`: Collecting vanilla XP orbs contributes to Fabled XP
- `commands`: XP can be granted with `/class exp <amount>`

---

## 🔗 Related Pages

- [[Creating Classes|creating-classes]]
- [[Creating Skills|creating-skills]]
- [[Config: General|config-general]]
