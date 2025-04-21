# 🧾 Config: Items

The `Items` section of `config.yml` defines how item requirements and bonuses are handled using item lore. This includes class/skill restrictions, attribute bonuses, and slot checking.

File location:
```
/plugins/Fabled/config.yml
```

---

## 📜 Lore-Based Requirements

### `'lore-requirements': true|false`
Enable to check for **class**, **level**, and **attribute** requirements in item lore.

---

### `'skill-requirements': true|false`
Enable to check for **skill requirements** in item lore.

---

### `'lore-attributes': true|false`
Enable to detect **stat bonuses** from item lore.

---

### `'drop-weapon': true|false`
If enabled, players will drop weapons they don’t meet requirements for.

---

## 🏷️ Lore Text Formats

These settings define the text used in item lore for different types of requirements:

```yaml
lore-class-text: "Class Req: "
lore-skill-text: "Requires {skill}: "
lore-level-text: "Level Req: "
lore-exclude-text: "Excluded Class: "
lore-attribute-text: "{attr} Req: "
attribute-text: "{attr}: "
```

---

## 🎒 Inventory Slot Checks

Defines which equipment or inventory slots will have requirements enforced.

```yaml
slots:
  - '36'  # boots
  - '37'  # leggings
  - '38'  # chestplate
  - '39'  # helmet
  - '40'  # offhand
```

> Slot Reference:
> - `0–8` = hotbar
> - `9–35` = main inventory
> - `36` = boots
> - `37` = leggings
> - `38` = chestplate
> - `39` = helmet
> - `40` = offhand

---

## 🔗 Related Pages

- [[creating-classes]]
- [[attributes-guide]]
- [[placeholderapi]]
