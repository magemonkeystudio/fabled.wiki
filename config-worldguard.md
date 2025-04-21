# 🏰 Config: WorldGuard Integration

The `WorldGuard` section in `config.yml` controls which WorldGuard regions allow skill usage, class changes, and XP gain.

File location:
```
/plugins/Fabled/config.yml
```

---

## 🧱 Region Restrictions

### `blocked-skill-regions:`

```yaml
blocked-skill-regions:
  - "safezone"
```

- Players cannot use **skills** in these regions

---

### `blocked-class-regions:`

```yaml
blocked-class-regions:
  - "spawn"
```

- Players cannot **change class or profess** in these regions

---

### `blocked-exp-regions:`

```yaml
blocked-exp-regions:
  - "noexp"
```

- Players cannot gain **class experience** in these regions

---

## 🔗 Related Pages

- [[WorldGuard Plugin Setup|supported-plugins]]
- [[Creating Skills|creating-skills]]
- [[Creating Classes|creating-classes]]
