# ✨ Config: Casting Modes

The `casting` section of `config.yml` defines how players **activate skills** in-game. This allows you to choose between action bar, item-based casting, or GUI menus.

File location:
```
/plugins/Fabled/config.yml
```

---

## 🎮 Casting Mode Types

Set under:
```yaml
casting:
  mode: <type>
```

### `ACTION_BAR` (default)
- Press **F** to enter casting mode
- Use hotbar number keys to cast skills
- Skills appear in the action bar

---

### `ITEM`
- Cast skills using a designated item (e.g., a book)
- Left/right click cycles skill sets
- Drop (Q) to reorganize

---

### `BARS`
- Uses two hotbars: hover (left-click) and instant (right-click)
- Drop key opens GUI for skill binding

---

### `COMBAT`
- Two modes: Passive and Combat
- Skills only show while in Combat mode
- Passive mode hides UI for immersion

---

### `TITLE`, `SUBTITLE`, `CHAT`
- Skills display in the selected UI location
- Press **F** to enter casting mode
- Use number keys to cast

---

## 🔧 Other Casting Options

### `enabled: true|false`
- Enables or disables the casting system entirely

### `cooldown: <seconds>`
- Global cooldown between any skill cast (unless overridden per skill)

### `slot: <1-9>`
- Determines which hotbar slot the casting item occupies (for ITEM mode)

### `item:`  
Custom casting item definition:
```yaml
item:
  type: BOOK
  name: "&dSkills"
  lore:
    - "&6Left Click - First skill set"
    - "&6Right Click - Second skill set"
    - "&6Q - Organize skills"
```

---

## 🔗 Related Pages

- [[Creating Skills|creating-skills]]
- [[Config: Items|config-items]]
- [[Web Editor Overview|web-editor-overview]]
