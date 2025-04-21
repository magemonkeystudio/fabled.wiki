# 🧱 Config: Items

The `items` section of `config.yml` configures how skill and casting items behave when used by players.

File location:
```
/plugins/Fabled/config.yml
```

---

## 🧰 Item Settings

### `skill-use-delay: <seconds>`

- Delay between each use of a **skill item** to prevent spam.
- Example:  
  `skill-use-delay: 0.25`

---

### `cast-item-name: "<name>"`

- Name of the custom casting item (shown in tooltips).
- Example:  
  `cast-item-name: "&dSkills"`

---

### `cast-item-lore:`

- Lore displayed when hovering over the casting item.
```yaml
cast-item-lore:
  - "&6Left Click - First skill set"
  - "&6Right Click - Second skill set"
  - "&6Q - Organize skills"
```

---

### `cast-item-slot: <1-9>`

- Determines which hotbar slot the cast item is placed in by default.

> Make sure this slot is not occupied by another essential item.

---

## 🔗 Related Pages

- [[Casting Modes|casting-modes]]
- [[Creating Skills|creating-skills]]
- [[Web Editor Overview|web-editor-overview]]
