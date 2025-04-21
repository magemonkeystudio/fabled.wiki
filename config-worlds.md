# 🌍 Config: Worlds

The `Worlds` section in `config.yml` defines world-specific behavior and restrictions for Fabled classes and skills.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ Worlds Options

### `blocked-worlds:`

```yaml
blocked-worlds:
  - "minigames"
```

- Players cannot use Fabled features in these worlds

---

### `disabled-features:` *(Optional)*

```yaml
disabled-features:
  - "skills"
  - "exp"
```

- Used per world if advanced per-world config is supported

> Not all builds of Fabled may support feature toggling by world — check plugin version.

---

## 🔗 Related Pages

- [[WorldGuard|config-worldguard]]
- [[Creating Classes|creating-classes]]
