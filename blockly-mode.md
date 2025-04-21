# 🧱 Blockly Mode (Optional)

**Blockly Mode** allows you to visually build skills using a drag-and-drop logic system instead of the standard form editor. This mode is ideal for complex skills that involve multiple triggers, mechanics, conditions, or nested logic.

---

## 🎮 Enabling Blockly Mode

1. Click the ⚙️ **Settings** button in the bottom-right corner of the Web Editor.
2. In the settings modal, toggle **Blockly Mode** to `ON`.
3. Return to the Skills tab — you will now see Blockly editing panels instead of standard forms.

> Blockly can be toggled on or off at any time from the settings menu. Switching modes won’t delete your existing work.

---

## 🧱 How Blockly Works

In Blockly Mode, each **skill** is built by linking together visual blocks. These blocks represent:

- **Triggers** – Events that start the skill (e.g., `Cast`, `Initialize`, `OnKill`)
- **Targets** – What the skill affects (e.g., `Self`, `Area`, `Location`, `Projectile`)
- **Conditions** – Logic gates that check for specific rules (e.g., "if health < 50%")
- **Mechanics** – The actual effects (e.g., `Damage`, `Heal`, `Teleport`, `Message`)

These are arranged in a tree:
```
Trigger → Target → [Conditions] → Mechanics
```

Each block can contain nested logic, scaling formulas, and input fields.

---

## 🛠 Features

- 🧩 **Component-Based Blocks** – Every skill function is available as a modular block.
- 🔄 **Collapse/Expand** – Double-click any block to collapse or expand it for readability.
- 🔍 **Search Toolbox** – Use the search filter to quickly find mechanics or conditions.
- 🔧 **Preview Mode** – Hover to see what each block configures.
- ⚡ **Live Updates** – Changes are instantly reflected in the YAML export.
- 🧠 **Smart Grouping** – Conditions and mechanics automatically nest based on block order.

---

## ⚠️ Notes

- Blockly skills are saved and exported just like form-based skills.
- You do not need to convert blocks to YAML — the editor handles this automatically.
- Form-mode-only fields (e.g., name, icon, cooldown) are still configured outside the Blockly panel.

---

## 🔁 Switching Between Modes

- You can switch back to Form Mode at any time by toggling Blockly Mode off in ⚙️ **Settings**.
- Your Blockly structure will be retained, but not visible in Form Mode.
- Form-mode-only mechanics cannot be edited visually.

---

## 📤 Exporting

Once you're satisfied with your Blockly-built skill:

- Click 💾 **Save** to download the skill.
- Or use the **Backup All** button to download all content to your device.
- Place the resulting `skills.yml` in `/plugins/Fabled/` and reload the plugin.

---

## 🔗 Related Pages

- [[Creating Skills|creating-skills]]
- [[Conditions & Mechanics|conditions-and-mechanics]]
- [[Formulas & Scaling|formulas-and-scaling]]
- [[Web Editor Overview|web-editor-overview]]
