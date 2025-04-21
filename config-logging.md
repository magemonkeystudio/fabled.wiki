# 🧾 Config: Logging

The `Logging` section in `config.yml` controls debug output for specific systems during plugin runtime and startup.

File location:

    /plugins/Fabled/config.yml

---

## ⚙️ Logging Levels

Each field accepts a **numeric level from 0 to 5**.

- `0` = No logging
- `1`–`5` = Increasing levels of verbosity (for testing or debugging)

```yaml
Logging:
  'attribute-load': '2'
  buff: '1'
  registration: '3'
  gui: '1'
  mana: '2'
```

| Key              | Description                                                   |
|------------------|---------------------------------------------------------------|
| `attribute-load` | Logs when attributes are loaded or applied                    |
| `buff`           | Logs when attack/defense buffs or debuffs apply               |
| `registration`   | Logs the loading/registration of classes, skills, and config  |
| `gui`            | Logs GUI-related events (menus, buttons, updates)             |
| `mana`           | Logs mana regen, usage, and changes                           |

> 📌 These logs appear in the server console. Use higher levels during development, then reduce for production.

---

## 🔗 Related Pages

- [[Testing & Debugging|testing-and-debugging]]
- [[Common Errors|common-errors]]
- [[Creating Skills|creating-skills]]
