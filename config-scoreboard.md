# 🧮 Config: Scoreboard

The `Scoreboard` section in `config.yml` controls what appears in the sidebar or player display related to Fabled stats.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ Scoreboard Settings

### `enabled: true|false`

- Enables the scoreboard

---

### `format:`

Defines the display format of scoreboard lines.

```yaml
format:
  - "&aClass: &f{class}"
  - "&bLevel: &f{level}"
  - "&9Mana: &f{mana}/{maxmana}"
```

- Supports PAPI and internal placeholders

---

### `update-interval: <ticks>`

- How often the scoreboard updates (20 ticks = 1 second)

---

## 🔗 Related Pages

- [[PlaceholderAPI Placeholders|placeholderapi]]
- [[Creating Classes|creating-classes]]
