# 💾 Config: Saving

The `Saving` section in `config.yml` controls how player data (skills, XP, attributes, etc.) is saved.

File location:

    /plugins/Fabled/config.yml

---

## ⚙️ Save Triggers

### `interval: <seconds>`

- Interval for autosaving all player data.

### `on-quit: true|false`

- Save player data when they log out.

### `on-shutdown: true|false`

- Save all player data during server shutdown.

---

## ⚙️ SQL Storage (optional)

### `use-mysql: true|false`

- If `true`, data will be saved to MySQL instead of flat files.

### `sql:` *(when `use-mysql` is true)*

```yaml
sql:
  host: "localhost"
  port: "3306"
  database: "fabled"
  username: "user"
  password: "pass"
```

---

## 🔗 Related Pages

- [[Exporting Files|exporting-files]]
- [[Creating Classes|creating-classes]]
