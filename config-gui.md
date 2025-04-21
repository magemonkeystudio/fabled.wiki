# 🖼️ Config: GUI

The `GUI` section of `config.yml` controls visual settings for in-game interfaces such as health bars, mana displays, binding tooltips, and other visual cues.

File location:
```
/plugins/Fabled/config.yml
```

---

## ⚙️ GUI Settings

### `use-text-icons: true|false`

- If `true`, the GUI will use text-based icons instead of item materials
- Recommended when using minimal or clean menus

---

### `scroll-skill-description: true|false`

- If `true`, skill descriptions that are too long will scroll
- If `false`, long lines may be truncated

---

### `class-icon-size: <int>`

- Controls the size of icons shown in the class GUI
- Example: `class-icon-size: 2`

---

### `bind-text-format: "<format>"`

- Controls how bound skill names appear in the hotbar
- Example:  
  `bind-text-format: "&e{skill}"`

---

### `skill-unlock-format: "<format>"`

- Controls how skill names are displayed in menus when not yet unlocked
- Example:  
  `skill-unlock-format: "&7{skill}"`

---

### `health-bar-mode: "<mode>"`

- Sets the health display style in GUI menus
- Options:
  - `BAR` – displays a full bar
  - `NUMERIC` – shows exact health numbers
  - `NONE` – disables display

---

### `visual-text-mode: "<mode>"`

- Determines how visual text is rendered when using skills
- Options:
  - `ACTION_BAR`
  - `TITLE`
  - `SUBTITLE`
  - `CHAT`

---

## 🔗 Related Pages

- [[Creating Skills|creating-skills]]
- [[PlaceholderAPI Placeholders|placeholderapi]]
- [[Web Editor Overview|web-editor-overview]]
