# ⚙️ tool-config.json

The `tool-config.json` file is an **internal file used by Fabled** to store metadata related to decorative icons used in the GUI editor. It works alongside `tool.yml` to manage the icons that appear in your inventory when customizing menus.

This file is created and maintained automatically by the plugin.

---

## 📂 File Location

```
/plugins/Fabled/tool-config.json
```

---

## 🧠 Purpose

- Caches editor-related data for tool icons
- Supports GUI editor behavior for loading and displaying icons
- Helps track icons created or modified during menu customization

---

## ⚠️ Do Not Edit

You should **not edit this file manually**. If it's empty or missing, Fabled will regenerate it automatically the next time you use:

```
/class customize
```

---

## 🧰 Related Files

- [[tool.yml|tool-yml]] – Defines the actual icon entries available in the GUI editor
- [[Class Customize|class-customize]] – Opens the in-game menu editor

---

## 🔗 Related Pages

- [[tool.yml|tool-yml]]
- [[Class Customize|class-customize]]
