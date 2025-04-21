# 🧙 Config: Classes

The `classes` section of `config.yml` affects how players interact with the class system.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ Class Options

### `reprofess-level: <number>`

- The minimum level required to **reclass** into a new class.
- Example:  
  `reprofess-level: 5`

Players below this level cannot switch unless the class has no parent.

---

### `reset-on-reclass: true|false`

- If `true`, players will lose current XP, attribute points, and skill points when they reclass.

---

### `keep-attribs-on-reclass: true|false`

- If `true`, attribute points carry over when switching classes.

---

### `keep-skills-on-reclass: true|false`

- If `true`, learned skills carry over when reclassing.

---

### `reset-on-profess: true|false`

- If `true`, XP and points reset when switching **within a class group**.

---

### `keep-same-group: true|false`

- Restricts players from switching outside of their current class group.

---

### `required-level-to-profess: true|false`

- If `true`, players must be the max level of their current class to profess into another.

---

## 🔗 Related Pages

- [[Creating Classes|creating-classes]]
- [[Config: Accounts|config-accounts]]
