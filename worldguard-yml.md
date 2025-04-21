# 🏰 worldGuard.yml

The `worldGuard.yml` file controls which WorldGuard regions restrict skill usage, XP gain, or class switching.

File location:
```
/plugins/Fabled/worldGuard.yml
```

---

## 🔒 Region Restrictions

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

- Players cannot **switch or profess** classes in these regions

---

### `blocked-exp-regions:`

```yaml
blocked-exp-regions:
  - "noexp"
```

- Players cannot **gain class experience** in these regions

---

## 🧠 Tips

- Region names must match WorldGuard-defined region IDs
- You can combine these restrictions for full control over PvE/PvP zones

---

## 🔗 Related Pages

- [[Config: Experience|config-experience]]
- [[Config: Classes|config-classes]]
- [[Supported Plugins|supported-plugins]]
